# Architecture Overview

ghurni is a Cyrius library. It has no `include` lines between its own modules —
the entry file, the test harness, or the `dist/ghurni.cyr` bundle orders them.
The order below is the dependency order declared in `cyrius.cyml [lib].modules`.

## Module Structure

```
ghurni/
├── src/                       19 modules, ~4,900 lines
│   │  -- L0 foundations (no internal deps beyond each other, in this order)
│   ├── error.cyr              GH_ERR_* codes, f64 sentinels, ghurni_fmod, ghurni_vec_copy
│   ├── logging.cyr            sakshi-backed structured logging (replaces `tracing`)
│   ├── dsp.cyr                GhDcBlocker, sample-rate/duration validation,
│   │                          ghurni_sample_count, naad error map
│   ├── smooth.cyr             GhSmoothedParam (one-pole click-free ramps)
│   ├── event.cyr              MechanicalEvent kinds + payloads + serde names
│   ├── traits.cyr             GH_KIND_* dispatch tags (Synthesizer replacement)
│   │
│   │  -- L1: the ten RPM-driven synths, each self-contained on naad + L0
│   ├── engine.cyr             combustion engines (4 types, firing order, events,
│   │                          quarter-wave exhaust waveguide)
│   ├── gear.cyr               gear mesh (4 materials)
│   ├── motor.cyr              electric motors (4 types)
│   ├── turbine.cyr            turbines / fans / propellers
│   ├── clock.cyr              clock mechanisms (4 types)
│   ├── transmission.cyr       gearbox with shift transients
│   ├── differential.cyr       hypoid whine + housing resonance
│   ├── forced_induction.cyr   turbocharger / supercharger
│   ├── belt_drive.cyr         belt squeal and flap
│   ├── chain_drive.cyr        chain link engagement
│   │
│   │  -- L2 composites
│   ├── mixer.cyr              GhMixer: tag-dispatched multi-synth mixer
│   ├── presets.cyr            12 shipped factory presets
│   └── main.cyr               smoke entry
│
├── dist/ghurni.cyr            the consumer bundle (cyrius distlib)
├── lib/                       resolved dependency bundles (cyrius deps)
```

(The Rust 1.0.0 crate that served as the parity oracle lived at `rust-old/`
until 2.0.4; it is recoverable at tag `2.0.3`.)

The oracle held 20 `.rs` files. Two of them — `math.rs` and `rng.rs` — were
deliberately **not** ported; see below.

## Synthesizer Pattern

All ten synths follow the same shape:

1. **Constructor** — `ghurni_<synth>_new(params…, sample_rate)` → heap pointer, or a negative `GH_ERR_*`. Validates the sample rate and every enum id, then builds the naad DSP objects.
2. **One-shot** — `ghurni_<synth>_synthesize(self, params…, duration)` → a fresh vec of f64, or a negative `GH_ERR_*`. The sample count goes through `ghurni_sample_count`, which bounds it before the conversion.
3. **Streaming** — `ghurni_<synth>_process_block(self, out)` fills a caller-supplied vec in place and preserves state across calls.
4. **Real-time setters** — `ghurni_<synth>_set_rpm(self, rpm)` (and `_set_load`, `_set_tension`, `shift_to`, …) take effect on the next block, smoothed through `GhSmoothedParam`.
5. **Dispatch tag** — each synth has a `GH_KIND_*` constant so the mixer can hold a heterogeneous set.

## Single Backend

**naad is the only backend.** The Rust crate was feature-gated: a default
`naad-backend` path, and a fallback using a local PCG32 (`rng.rs`) plus libm
wrappers (`math.rs`). AGNOS always ships naad, so only the naad path is ported —
`rng.rs`, `math.rs` and every per-synth fallback loop are dropped, and naad's
`NoiseGenerator` owns all stochastic content. There is no feature flag and no
second code path. See [ADR-004](adr-004-cyrius-port.md); [ADR-001](adr-001-naad-backend.md),
which described the dual-path design, is superseded.

## Dispatch Without Trait Objects

Cyrius had no trait objects when the port was made, so Rust's
`Box<dyn Synthesizer>` is replaced by a `(GH_KIND_*, pointer)` pair plus a
hand-written table in `mixer.cyr`: one row per kind, holding its `process_block`,
`set_rpm`, `rpm` and `sample_rate`. It is the explicit equivalent of the trait's
vtable. (cyrius 6.7.8 added checked trait objects. The pair stays, because it is the
mixer's public API.) The four dispatchers `ghurni_synth_process_block`, `_set_rpm`, `_rpm` and
`_sample_rate` each look up a row and call through it; until 2.8.0 each carried its
own ten-arm switch. `ghurni_mixer_add_channel` and the dispatchers check the tag
against the table and range-check the pointer, so a channel can never hold an
unknown kind or a failed constructor's error code.

## Data Flow

```
set_rpm(rpm) ──┐
set_load(load) ┤
               v
        GhSmoothedParam (one-pole exponential approach, per sample)
               │
               v
        process_block(out)
               │
               ├── naad: Oscillator / AdditiveSynth / NoiseGenerator / BiquadFilter
               │
               v
        GhDcBlocker (remove DC offset)
               │
               v
        sample_position += vec_len(out)
```

## Numeric Conventions

- **f64 everywhere.** naad and hisab are f64-only, so the Rust f32 widens. This is a precision improvement, but it is a real behavioural difference in a few places — see the divergence list in [state.md](../development/state.md).
- **High-precision float constants are stored as IEEE-754 bit patterns**, not decimal literals (`GHURNI_EPSILON`, `GHURNI_DB_SCALE`). `dist/ghurni.cyr` is compiled by the *consumer's* toolchain, and cyrius ≤ 6.5.27 miscompiled long decimal literals.
- **Signed i64 is the only integer type.** Where the oracle typed a parameter `usize`, `u32` or an enum, a bad value was unrepresentable in Rust and the Rust body validated nothing — so the port must add the bound Rust got from its type system. An over-range `f64_to` was `INT64_MIN` before cyrius 6.6.8 and saturates like Rust's `as` since, so no `f64_to` result is ever used directly as a loop bound: either value walks past a one-sided check.

## AGNOS Ecosystem

| Library | Domain |
|---------|--------|
| **ghurni** | Mechanical sound (engines, gears, motors) |
| **garjan** | Environmental sound (weather, impacts, fire) |
| **svara** | Vocal / speech |
| **naad** | Audio synthesis primitives (oscillators, filters) |
| **goonj** | Sound propagation (distance, occlusion, Doppler) |
| **dhvani** | Audio engine (mixing, buses, spatialization) |
| **kiran** | Game engine integration |

## Where the acoustic decisions live

The module map above says what exists; these say **why it sounds the way it
does**. Each one changed rendered audio deliberately and moved golden checksums.

| ADR | Decision |
|---|---|
| [002](adr-002-scope-boundaries.md) | what ghurni owns — and that reverb, Doppler and spatialization belong to goonj/dhvani |
| [004](adr-004-cyrius-port.md) | tag dispatch instead of trait objects |
| [005](adr-005-rpm-loudness-law.md) | one shared RPM loudness law; the sample-integrated combustion pulse |
| [006](adr-006-acoustic-depth.md) | mesh partials, HYBRID as a real electric drive, induction orders, chain links, tick/tock |
| [007](adr-007-load-tilt-and-diesel.md) | load tilts the spectrum instead of moving a fader; diesel clatter |
| [008](adr-008-events-and-control.md) | the control surface stops lying — five dead events made real |
| [009](adr-009-no-stems-yet.md) | why stems were deferred, and why convolution is closed |
| [010](adr-010-radiation-paths.md) | the exhaust becomes a quarter-wave duct that carries the pulse train |
| [012](adr-012-phase-continuity.md) | phase is integrated from the speed in force, not derived from position; ticks have a duration; ramps |

Two changed no audio. [ADR-011](adr-011-allocation-failure.md) records that a refused
allocation is fail-stop, on measurement. [ADR-013](adr-013-an-allocator-in-the-constructors.md)
gives every constructor a form that takes an `Allocator`, and makes a refusal an error there.

Two of those correct earlier claims made by this project, which is worth knowing
before citing them: ADR-010 records that **ADR-009's acceptance criterion is
passed by a wire** and that **its tripwire never fired**.
