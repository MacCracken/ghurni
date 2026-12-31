# Integration Guide

ghurni ships as a single Cyrius bundle, `dist/ghurni.cyr`. A consumer includes
the dependency bundles first, then ghurni:

```cyrius
include "lib/sakshi.cyr"
include "lib/hisab.cyr"
include "lib/goonj.cyr"
include "lib/naad.cyr"
include "dist/ghurni.cyr"
```

Call `alloc_init()` once before any ghurni call. Every runnable example in
[`docs/examples/`](../examples/) follows this prologue.

## Error handling comes first

Constructors return a heap pointer on success or a **negative `GH_ERR_*` code**
on failure. Check every one with `ghurni_is_err` before use:

```cyrius
var engine = ghurni_engine_new(GH_ENGINE_DIESEL, 6, f64_from(44100));
if (ghurni_is_err(engine) == 1) {
    println("engine init failed: ");
    println(ghurni_err_name(engine));
    return 1;
}
```

This is not optional politeness. `ghurni_engine_new` returns `-1` for a bad
sample rate or an unknown engine type, and `-1` is not a pointer. Only the mixer
refuses it: a synth's own methods do not check their handle, so
`ghurni_engine_set_rpm(-1, ...)` faults.

## One-Shot Synthesis

Allocates and returns a fresh vec of f64:

```cyrius
# 1 s at 3000 RPM, 60% load.
var samples = ghurni_engine_synthesize(engine, f64_from(3000), 0.6, F64_ONE);
if (ghurni_is_err(samples) == 1) { return 1; }
print_num(vec_len(samples));    # 44100
```

`duration * sample_rate` is bounded by `GHURNI_MAX_SAMPLES` (2^26 ≈ 25 min at
44.1 kHz). An over-range or sub-sample duration returns
`GH_ERR_INVALID_PARAMETER` rather than allocating unboundedly or returning an
empty buffer.

The vec is allocated once, at its length, and nothing frees it. To render one-shots in
a loop, give them an arena: everything ghurni allocates goes through the stdlib's
`alloc`, so an `alloc_push` scope (cyrius 6.7.19) holds it.

```cyrius
var scratch = arena_allocator(0x100000);    # 1 MiB: 8 bytes a sample, and a little over
if (alloc_push(scratch) != 0) { return 1; }
var hit = ghurni_gear_synthesize(gear, f64_from(1500), 0.05);
# ... copy hit's samples into your own mix buffer ...
alloc_pop();
reset_via(scratch);
```

What must outlive the scope is built before it: the synths, and a mixer with all its
channels, each of which has already rendered a block of the largest size you use. A
channel's scratch buffer is made in the first block that plays the channel, and is kept.
A muted channel is skipped, so mute none in that block and mute afterwards: a channel
that was muted from the start gets its buffer from the arena when it is unmuted inside the
scope, and writes through a dead pointer after the reset. An arena too small for the
buffer gives an error ([ADR-013](../architecture/adr-013-an-allocator-in-the-constructors.md)).

`alloc_push` works until the program starts its first thread, and refuses from then on. A
program with threads takes the next section's way.

## Memory That Can Be Given Back

Every constructor has a form with `_a` (2.8.2) whose first argument is the `Allocator` to take
all memory from, as in the stdlib. Give each synth, or each sound, an arena of its own:

```cyrius
var arena = arena_allocator(0x10000);    # an engine takes 18 KB, a gear under 1
var engine = ghurni_engine_new_a(arena, GH_ENGINE_DIESEL, 6, f64_from(44100));
if (ghurni_is_err(engine) == 1) { return 1; }
# ... stream it with ghurni_engine_process_block, which allocates nothing ...
reset_via(arena);                        # the engine is gone, and its memory is back
```

- **What a synth takes later comes from the same one**: the output of each `synthesize`, 8 bytes a
  sample. To keep it out of the arena, fill a vec of your own with `process_block`.
- **A mixer from `ghurni_mixer_new_a` keeps its channels, their names and their buffers there.** Its
  synths keep to the allocators they were built with, so none may be reset before the mixer.
- **When it has nothing left**, a constructor or a one-shot returns `GH_ERR_SYNTHESIS_FAILED`.
  `ghurni_mixer_process_block` does too, and plays the channels that have their buffers.
- Nothing is freed piece by piece. An allocator whose memory only comes back that way keeps it.
- No global holds an allocator, so two threads can build at the same time, each from its own.

## Streaming (Real-Time)

Fill a caller-owned vec repeatedly; state carries across calls:

```cyrius
var engine = ghurni_engine_new(GH_ENGINE_GASOLINE, 4, f64_from(44100));
if (ghurni_is_err(engine) == 1) { return 1; }
ghurni_engine_set_rpm(engine, f64_from(3000));
ghurni_engine_set_load(engine, 0.6);

# ~11.6 ms at 44.1 kHz
var buffer = vec_new();
var i = 0;
while (i < 512) { vec_push(buffer, 0); i = i + 1; }

var block = 0;
while (block < 100) {
    ghurni_engine_process_block(engine, buffer);
    # ... hand `buffer` to the audio output ...

    # Update parameters between blocks.
    ghurni_engine_set_rpm(engine, new_rpm);
    ghurni_engine_set_load(engine, new_load);
    block = block + 1;
}
```

Reuse one buffer across blocks. `process_block` writes exactly `vec_len(out)`
samples in place and never resizes it.

## Parameter Changes

`set_rpm` drives a `GhSmoothedParam` (a one-pole exponential approach) on the engine,
transmission, differential, chain and belt, so their pitch and level change gradually.
The engine smooths load too, the transmission and differential smooth load (and the
differential its coast flank) as of 2.8.0, and forced induction has its own spool
smoother. Read a smoothed value back with `ghurni_smooth_current`, and test for
arrival with `ghurni_smooth_is_settled`.

Not everything is smoothed. `gear`, `motor` and `turbine` take a new rpm at the next
block, pitch and level together, so a large change lands at a block edge and can
click. Ramp those across several blocks.

**Phase is integrated (2.8.0).** Every periodic phase advances by the speed in force
for each sample: the engine's crank, the gear's ring, the clock's beat, the
differential's ring gear, the chain and the belt loop
([ADR-012](../architecture/adr-012-phase-continuity.md)). A ramp a minute into a stream
renders as it would a second in, and no synth's audio depends on its
`sample_position`. Through 2.7.2 the phase was `position × current frequency`, which
was wrong during any ramp by an amount that grew with stream age.

A fresh transmission or belt fades in over its smoother rather than starting at full
level, and a step to rpm 0 glides out instead of cutting off at the block edge.

**Load** is 0..1 and drives both level and brightness — a machine working harder
is louder *and* brighter ([ADR-007](../architecture/adr-007-load-tilt-and-diesel.md)).
Six synths take it: `engine`, `motor`, `forced_induction`, and — as of 2.4.0 —
`gear`, `transmission` and `differential`. **The default is 0, where the tilt is
exactly 1.0**, so a synth you never load renders exactly as it did before 2.4.0.

Out-of-range and non-finite values are clamped, never propagated:

```cyrius
ghurni_gear_set_load(gear, f64_from(5));    # -> 1.0
ghurni_gear_set_load(gear, f64_div(0, 0));  # NaN -> 0.0, never NaN in your audio
```

### The engine's exhaust is a pipe (2.6.0)

`exhaust_resonance` **changed meaning in 2.6.0** without changing its name, units
or signature. It was the centre frequency of a bandpass on a noise bed; it is now
the **quarter-wave fundamental of the exhaust duct**, `f1 = c/4L`. If you tuned it
by ear on 2.5.x you will get a different result.

```cyrius
# f1 = 230 Hz is a 0.60 m pipe at c = 550 m/s (a hot exhaust).
# Halving f1 doubles the pipe length.
GhEngine_set_exhaust_resonance(engine, f64_from(115));   # a long, deep exhaust
```

The pipe length is **fixed**; what sweeps is the excitation. Harmonics of the
firing rate (`rpm/60 x cylinders/2` for a 4-stroke) slide through the duct's fixed
modes as RPM changes, which is why the engine now booms at some RPMs and not
others — with `f1 = 230 Hz` a harmonic lands on the mode at `rpm = 6900/m`, so
2300 rpm booms and 2000 rpm does not. You do not need to automate anything to get
that; it falls out of the model.

Two consequences worth knowing before you re-tune a mix:

- The engine trades some bottom end for a radiated character: measured −4.55 dB
  in both the 45–90 and 90–180 Hz bands against 2.5.1, with overall level
  +0.21 dB. See [ADR-010](../architecture/adr-010-radiation-paths.md).
- It stops behaving like a pipe length far above the shipped tunings (140–310 Hz).
  The in-loop damping kills the mode by roughly 1.5–2 kHz, above which you get the
  radiation slope and no resonance.

`GH_ENGINE_HYBRID` has no exhaust at all, so the duct is silent for it and the
electric drive keeps its whole level on the direct path.

Two controls are not RPM or load:

```cyrius
# A differential meshes on the opposite tooth flank on overrun, and that flank
# is cut differently -- which is why a worn diff often whines one way only.
ghurni_differential_set_coasting(diff, 1);   # 0 = driving (default), non-zero = coasting

# A clock's beat is set by its escapement, so `set_rpm` on a clock is a no-op by
# design. Use the tick rate instead (clamped 0.1..50 Hz). It changes the beat, not
# the tick: each tick keeps its own length at any rate (2.8.0), and the next tick
# comes one new period after the last.
ghurni_clock_set_tick_rate(clock, f64_from(4));
```

A **negative transmission ratio is a reverse gear** (2.8.0): the mesh runs at
`rpm / |ratio|`, and `ghurni_transmission_output_rpm` reports that speed, so it can
drive a differential directly.

Every synth builds and keeps its partials at any sample rate from 1 Hz (2.8.0). Until
then the transmission failed to construct at 8 kHz, forced induction at 4 kHz and the
belt at 1 kHz.

## Event Triggers

Discrete events are queued and consumed by the next `process_block`. All eight
kinds do something as of 2.4.0 — before that, five were accepted and silently
discarded ([ADR-008](../architecture/adr-008-events-and-control.md)).

Seven go to the engine:

```cyrius
ghurni_engine_trigger_event(engine, ghurni_event_backfire());
ghurni_engine_trigger_event(engine, ghurni_event_misfire(0));   # cylinder 0's next firing fails whole
ghurni_engine_trigger_event(engine, ghurni_event_knock(2));     # cylinder 2
ghurni_engine_trigger_event(engine, ghurni_event_startup());          # ~1.1 s
ghurni_engine_trigger_event(engine, ghurni_event_shutdown());         # ~1.6 s
ghurni_engine_trigger_event(engine, ghurni_event_stall());            # ~0.6 s
ghurni_engine_trigger_event(engine, ghurni_event_rev_limiter_hit());  # ~0.35 s
```

`STARTUP`, `SHUTDOWN` and `STALL` move the engine's RPM through its **existing
smoother**, so they compose with your own `set_rpm` calls rather than fighting
them — whichever you issue last wins, and the transition is click-free either
way. `REV_LIMITER_HIT` chops combustion at 18 Hz without touching RPM, so it
layers over whatever the engine is doing.

`GEAR_SHIFT` belongs to the **transmission**, not the engine — a shift is not the
engine's business:

```cyrius
# from first gear (1) to second gear (index 1)
ghurni_transmission_trigger_event(tx, ghurni_event_gear_shift(1, 1));
```

⚠ The two fields count differently. `from` treats 0 as neutral, so its gears start at
1, but `to` is a 0-based **index into the ratios**, exactly as
`ghurni_transmission_shift_to` takes it. So `to` is one below the gear's number, and
there is no way to shift to neutral by event. An out-of-range target is ignored.

Each event constructor allocates 24 bytes, and nothing frees it, so in a hot loop
build an event once and trigger it as often as you need. `ghurni_event_new_a(al, kind, a, b)`
takes them from an allocator of yours.

Events round-trip by name in both directions, which is what you want for a
save file or a level script:

```cyrius
var e = ghurni_event_from_name("RevLimiterHit");   # -> GH_EVENT_REV_LIMITER_HIT
var n = ghurni_event_name(GH_EVENT_STALL);         # -> "Stall"
```

`ghurni_event_from_name` returns `-1` for an unknown name — check it before use.
`ghurni_kind_name` / `ghurni_kind_from_name` do the same for `GH_KIND_*`, and the
`-1` there is safe to hand straight to `ghurni_mixer_add_channel`, which
range-checks its tag and returns an error rather than dispatching on garbage.

## Custom Firing Order

Crank-angle offsets in degrees, one per cylinder. The vec is **copied**, so you
may reuse or modify your own vec afterwards:

```cyrius
var order = vec_new();
vec_push(order, f64_from(0));   vec_push(order, f64_from(90));
vec_push(order, f64_from(270)); vec_push(order, f64_from(180));
vec_push(order, f64_from(540)); vec_push(order, f64_from(630));
vec_push(order, f64_from(450)); vec_push(order, f64_from(360));
ghurni_engine_set_firing_order(engine, order);   # cross-plane V8
```

The call is ignored unless `vec_len(order)` equals the engine's cylinder count.

## Multi-Component Mixing

`GhMixer` combines synths through the `GH_KIND_*` tag dispatch. `add_channel`
returns the channel index, or a negative `GH_ERR_*` if the synth is a failed
constructor result / null or the kind tag is out of range:

```cyrius
var mixer = ghurni_mixer_new();
var idx = ghurni_mixer_add_channel(mixer, "engine", GH_KIND_ENGINE, engine);
if (ghurni_is_err(idx) == 1) { return 1; }
ghurni_mixer_add_channel(mixer, "turbo", GH_KIND_FORCED_INDUCTION, turbo);

ghurni_mixer_set_channel_gain(mixer, idx, 0.8);
ghurni_mixer_set_channel_pan(mixer, idx, f64_neg(0.5));   # -1 = hard left
ghurni_mixer_set_master_gain(mixer, 0.9);

ghurni_mixer_set_rpm(mixer, f64_from(3000));   # broadcast to every channel

# The mixer has no load path, and a turbo with load 0 is silent. Set it directly.
ghurni_forced_induction_set_load(turbo, 0.8);

ghurni_mixer_process_block(mixer, mono);
ghurni_mixer_process_block_stereo(mixer, left, right);
```

Each channel keeps a scratch buffer sized to the block length and reuses it, so
a fixed-block-size callback allocates once per channel, not once per block. Keep
the block size stable to keep it that way. The buffer is made in the first block that
plays the channel, so one muted from the start allocates in the first block after it is
unmuted. For stereo, `left` and `right` must be distinct vecs; the shorter of the two
bounds the work, and the tail of the longer one is left untouched rather than zeroed.

> ⚠ **The `(GH_KIND_*, pointer)` pair must match.** The tag declares which struct
> the pointer addresses. `add_channel` range-checks the tag and rejects error
> codes, null, and small integers — but it **cannot** verify that a pointer is of
> the type the tag claims. Registering a gear under `GH_KIND_ENGINE` makes the
> dispatcher read engine fields off a smaller allocation, which is undefined
> behaviour. This is inherent to the design: Rust's `Box<dyn Synthesizer>`
> carried its own vtable and a raw `i64` does not. Always pass the tag that goes
> with the constructor you called.

## Presets

Twelve shipped configurations, each returning a ready synth (or a `GH_ERR_*`):

```cyrius
var engine = ghurni_preset_v8_muscle_car(f64_from(44100));
var trans  = ghurni_preset_manual_5speed(f64_from(44100));
```

`v8_muscle_car` · `inline4_economy` · `diesel_truck` · `motorcycle_single` ·
`electric_vehicle` · `turbocharger` · `supercharger` · `manual_5speed` ·
`manual_6speed` · `steel_spur_gear` · `industrial_turbine` · `propeller`

## Determinism

Identical parameters and an identical call sequence produce bit-identical
output ([ADR-003](../architecture/adr-003-deterministic-synthesis.md)) from the same
build. Another toolchain or another architecture can round a filter coefficient
differently, and the last digits of the samples then differ: at an odd rate such as
9,881 Hz an engine does not have the same bits on aarch64 as on x86_64. Noise
seeds are derived from constructor parameters, so instances with different seeds
decorrelate, and layered turbos' hiss sums incoherently, as it should.

Different parameters do not guarantee a different seed, though. Seeds keep only part
of a float and combine terms by addition, so nearby or offsetting values collide:
belts of 120.1 and 120.9 mm share a stream, as do chains of (100, 30) and (101, 13).
Vary a parameter by more than that if two layers must decorrelate.

## Logging

Diagnostics go through sakshi. Set the verbosity at runtime:

```cyrius
sakshi_set_level(0);   # quiet; raise for WARN/INFO/DEBUG
```

ghurni logs a WARN on every rejected parameter, which is the fastest way to find
out *why* a constructor returned `-1`.
