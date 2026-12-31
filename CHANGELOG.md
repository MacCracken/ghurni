# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.8.2] - 2026-12-31

**Memory that can be given back: every constructor takes an `Allocator`, if you hand it one.**
A game builds a synth for every engine that somebody comes near to, and `alloc()` keeps all of
them until the program ends. kiran filed that
([issue](docs/development/issues/2026-12-30-constructors-that-take-an-allocator.md)).

**The audio is byte-identical to 2.8.1 on x86_64**: 2,110,560 samples of all ten synths at four
rates, the twelve presets and the mixer match, and no golden moved. No pin moves, and no
existing function changes its name or arguments.

This patch adds public names, which the roadmap keeps for a minor. The maintainer releases
every repair that kiran asked for as a patch.

### Added

- **Forms that take an `Allocator`**, `..._a(al, ...)` as in the stdlib and hisab
  ([ADR-013](docs/architecture/adr-013-an-allocator-in-the-constructors.md)):
  - `ghurni_engine_new_a`, `_gear_`, `_motor_`, `_turbine_`, `_clock_`, `_transmission_`,
    `_differential_`, `_forced_induction_`, `_belt_drive_` and `_chain_drive_new_a`;
  - the twelve `ghurni_preset_*_a`;
  - `ghurni_mixer_new_a`, `ghurni_event_new_a`, `ghurni_smooth_new_a`, `ghurni_dcblocker_new_a`,
    `ghurni_additive_new_a`, `ghurni_zeros_a`, `ghurni_vec_copy_a` and
    `ghurni_engine_compute_even_firing_a`.
- **Everything comes from `al`**, naad's parts included, and what is needed later too: the output
  of a synth's one-shots, and a mixer's channels, names and buffers. Nothing is held in a global,
  so threads can build side by side. `alloc_push` refuses once a program has started a thread.
  These don't mind. The names without `_a` pass `default_alloc()`, so an `alloc_push` scope
  works as before.

  ```cyrius
  var arena = arena_allocator(0x10000);
  var engine = ghurni_engine_new_a(arena, GH_ENGINE_DIESEL, 6, rate);
  # ... play it ...
  reset_via(arena);    # the engine is gone, and its memory is back
  ```
- `tests/allocator.tcyr`, 358 assertions. Each of the ten synths, the presets, an engine with
  events and a mixer of twenty channels gives the bits of the form without `_a`, out of memory
  full of stale bytes, while `alloc_used()` stands still. Then each request is refused in turn,
  alone and with all after it: an error every time. And each part that ghurni builds in naad's
  place is held to naad's own, word for word.

### Changed

- **A refused allocation is an error, where it ended the process.** Synth constructors, presets,
  one-shots, `ghurni_mixer_add_channel` and `ghurni_mixer_process_block` and `_stereo` return
  `GH_ERR_SYNTHESIS_FAILED`. In a block, a channel that gets no buffer stays out and the others
  play. `ghurni_smooth_new`, `ghurni_dcblocker_new`, `ghurni_event_new`, `ghurni_mixer_new`,
  `ghurni_zeros`, `ghurni_vec_copy` and `ghurni_engine_compute_even_firing` have no error to
  return and still end it. ADR-013 replaces ADR-011's decision for the first ones.
- **`tests/alloc_refused.tcyr` expects that error** from a one-shot whose buffer is refused. It
  expected the process to end. It still holds `ghurni_zeros` to that.
- **ghurni builds naad's noise generator, filter, oscillator, LFO, delay line and additive synth
  itself**, because naad's constructors only know `alloc()`. naad has an issue for forms of its
  own, and with those the copies go.
- Every synth, `GhMixer` and `GhMixerChannel` has a new last field, `allocator`.
- **What the bundle needs**: naad 2.3.4 or newer, for `NAAD_ERR_ALLOCATION`, and cyrius 6.7.21 or
  newer, for the stdlib's `vec_with_capacity_a`. It was naad 2.3.2 and an older cyrius. The set
  this project pins needs 6.7.23 anyway.
- A one-shot's buffer takes 128 bytes less.

### Verified

- 19 suites, 1,642 assertions, on x86_64 and on aarch64 under qemu. `allocator` and `goldens` pass on
  Windows under wine, `allocator` and `allocation` under mirshi for agnos. The fuzz harness passes its
  2,902 checks, with poisoned allocations too.
- With any one of 172 uses of `al`, or checks of what it gave, taken back, `tests/allocator.tcyr` fails.

### Not covered

- The three JSON loaders still take their 24 bytes from `alloc()`.

## [2.8.1] - 2026-12-24

**Cyrius 6.7.24, about half the time per sample, and one-shots that allocate once.** No
public function is added and none changes.

**On x86_64 the audio is byte-identical to 2.8.0**: 1,343 raw-bit renders match, so do
1,680 more (8 configurations of each synth at 21 sample rates from 200 Hz to 192 kHz), and
no golden moved.

**On aarch64 it changes in its last digits at some sample rates.** cyrius 6.7.24 rounds
`f64_exp` better there than 6.7.18, and ghurni takes the coefficients of the engine's
exhaust duct and of every smoother from it. Of the same 1,680 renders, 48 changed:

| Changed, of the 21 rates | Largest difference | Peak of that render |
|---|---|---|
| every engine at 8,000, 11,025, 12,000 and 32,000 Hz | 1.6e-15 | 0.74 |
| every belt drive at 200 Hz | 1.4e-14 | 0.38 |
| every chain drive at 200 Hz | 1.2e-11 | 0.34 |

The renders were of 2,728 samples, and the 48 again of 19,096. The figures are what those
showed, not bounds. Rates outside the 21 change as well: up to 192 kHz an engine has a new
coefficient at one integer rate in ten, a supercharger at two in a thousand, and a belt, a
chain, a transmission, a differential or a turbo at fewer. At all 21 rates aarch64 now
renders the bits x86_64 does.

### Fixed

- **A one-shot allocates its output once, at its length.** Each `synthesize` grew its
  result by `vec_push`, which rounds the storage up to a power of two and, on cyrius before
  6.7.21, left every smaller buffer behind it as well. `ghurni_zeros` now uses naad's
  `naad_vec_zeros`:

  | `ghurni_gear_synthesize` | 2.8.0 | 2.8.0 on cyrius 6.7.24 | 2.8.1 |
  |---|---|---|---|
  | 2,205 samples (17,640 bytes of audio) | 65,432 bytes | 32,792 | 17,792 |
  | 44,100 samples (352,800 bytes of audio) | 1,048,472 bytes | 524,312 | 352,952 |

  A mixer channel's scratch buffer is made the same way, at the length of its first block.
  A refused buffer still ends the process, as
  [ADR-011](docs/architecture/adr-011-allocation-failure.md) decides, now by a fault in the
  null page instead of the stdlib's "vec: alloc failed" and exit 1. It needed a line of its
  own: `naad_vec_zeros` answers 0, and a `synthesize` that returned that 0 would have read
  as success.
- **On agnos the smoke program ran twice.** It ended in a literal `syscall(60, ..)`, which is
  not `exit` there, so the program went on past its last line. It ends in `SYS_EXIT` now, as
  do the tests, the benchmark, the fuzz harness, the examples and the README's sample.
- **Two test suites faulted on agnos.** `alloc_refused` and `sweep_2_7_2` asked for memory
  by Linux's syscall numbers and arguments. Both use agnos's own calls there now, and all 18
  suites pass on its kernel.
- **The README and the integration guide promised a check that does not exist.** They said a
  failed constructor's result is refused by any function it is passed to. Only the mixer
  refuses it; a synth's own methods fault on it, as SECURITY.md has said since 2.7.2.

### Changed

- **The gear, motor and turbine tones are rendered a block at a time**, with naad's
  `additive_fill_buffer` straight into the output. The pitch of each is constant over a
  block, and naad holds the block form to the per-sample one bit for bit.
- **cyrius 6.7.18 -> 6.7.24, naad 2.3.5 -> 2.3.6, hisab 3.5.0 -> 3.6.0, goonj 2.3.2 ->
  2.4.0**, the set naad 2.3.6 pins. sakshi, a stdlib leaf, goes from 2.5.10 to 2.7.1. The
  set needs cyrius 6.7.23 or newer, measured: hisab 3.6.0 has functions that return f32,
  which 6.7.22 refuses. It was 6.7.2.
- **The bundle needs naad 2.3.2 or newer**, for `naad_vec_zeros`.
- `lib/` loses the `unicode` folder and gains `alloc_scope`, `cpuid` and `mmap`: that is what
  the 6.7.24 toolchain vendors for the leaves this project declares.
- **The workflows download the cyrius installer before they run it.** In `curl ... | sh` a
  failed download is an empty script, which succeeds, and the job stops later at a missing
  `cyrius`.

### Performance

Paired runs, 2.8.0 and 2.8.1 back to back on the same core of a busy machine, each with
the toolchain it pins. The figure is the median of time after over time before.

| `cyrius bench`, 33 pairs | 2.8.1 / 2.8.0 |
|---|---|
| `ghurni_dcblocker_process` | 0.50 |
| `ghurni_smooth_next_value` | 0.45 |
| `engine` 0.05 s | 0.53 |
| `gear` 0.05 s | 0.48 |
| `motor` 0.05 s | 0.44 |
| `turbine` 0.05 s | 0.48 |
| `clock` 0.05 s | 0.47 |
| `transmission` 0.05 s | 0.53 |
| `forced_induction` 0.05 s | 0.49 |
| `belt_drive` 2,205 samples | 0.53 |
| mixer, 4 channels of 512 | 0.52 |

Most of it is the new toolchain and dependencies: 2.8.0's own source, built on them, takes
0.52 to 0.58 of its old time on 512-sample blocks. A consumer gets that part when it moves
its own pin. The block tones are ghurni's part: on the same toolchain the gear takes 0.92,
the motor 0.85 and the turbine 0.90 (120 pairs). The other seven synths' block loops did not change.

### Added

- **`LICENSE`.** The manifest and the README always said GPL-3.0-only, but the repository had
  no license file. It has the notice its sibling projects carry: version 3 of the License
  only.
- **`tests/allocation.tcyr`** (133 assertions). A consumer can now hold what ghurni allocates
  in an `alloc_push` scope (cyrius 6.7.19), whose memory is not zeroed. Every synth, the
  events, the mixer and the JSON pairs give the same bits in a scope full of stale bytes, and
  again after its reset, as on the global heap. The suite also bounds what a one-shot and
  a mixer channel allocate, and holds that a mixer built before a scope allocates nothing in
  it once every channel has played. The integration guide shows how to render one-shots in an
  arena, and what a mixer needs first: a block with no channel muted.
- `tests/alloc_refused.tcyr` refuses each request of a one-shot's output buffer in turn, in a
  child process, and each stops it. `tests/sweep_2_7_2.tcyr` also refuses `null` and a quoted
  number where the JSON readers expect an integer.
- 17 suites / 1,143 assertions -> 18 / 1,283. Fuzz is unchanged at 2,902 checks.

### Documentation

- **`#derive(Serialize)` stays out.** cyrius 6.7.19 fixed the read past the NUL that drove
  ghurni off it in 2.7.2, but at 6.7.24 the derived reader still accepts `{}`, a missing or an
  unknown member, trailing text, `null`, 5.5 for an integer, and a number past 2^63.
- Statements that cyrius has since made false are corrected in the source comments,
  CLAUDE.md, CONTRIBUTING.md, the guides and the ADRs: that a `#` comment inside a struct
  breaks the parser, that no duplicate definition is ever reported, that there is no
  `private` and no trait object, that `f64_to` overflows to `INT64_MIN`, and the size limits
  of `#inline`. ADR-004 also said that cyrius has no `Result`; the stdlib had one when the
  port was made.
- `state.md` no longer says that 12 binaries are tracked under `build/`. They were removed on
  2026-08-27.
- The roadmap's "Throughput" arc loses what this release did, and records that no consumer
  holds the rest up.

### Verified

- **dhvani 2.11.3** with this bundle, on its own cyrius 6.7.18 / naad 2.3.5 set: its
  `tests/mechanical.tcyr` passes 23 of 23, as it does with ghurni 2.8.0. On that set the
  smoke, the fuzz harness and all of ghurni's suites but `allocation`, which needs
  `alloc_push`, pass too.
- **aarch64**, under `qemu-aarch64`: all 18 suites pass, and the 1,343 and the 1,680 renders
  match x86_64's bit for bit.
- **agnos**, on the 1.58.2 kernel in QEMU: all 18 suites pass, 1,283 assertions, and the
  smoke runs once. Under mirshi 1.14.0, which has no `fork`, `alloc_refused` leaves out the 4
  assertions that need a child process and says so; the rest pass.

## [2.8.0] - 2026-11-16

**"Phase Continuity": the defects 2.7.2 could not fix in a patch, because fixing them
changes audio.** All were found by the 2.7.2 sweep, three of them independently by more
than one auditor. [ADR-012](docs/architecture/adr-012-phase-continuity.md) records the
decision. Also moves to the newest tag of every dependency.

**At a speed held from the first sample, audio is byte-identical to 2.7.2.** It differs
only where a speed or rate changed, which is where the old phase was wrong. A raw-bit
render of 1,344 cases (about 16.8M samples) confirms it:

- **Unchanged:** all 140 gear, 140 motor and 105 turbine cases; all 20 default-rate
  clock cases; every engine case at its 800 rpm start speed; every hybrid case except
  STARTUP; and every synth at rpm 0.
- **Changed:** every case where a rate changed.
- **Newly working:** 54 cases whose constructors used to fail at 8 kHz and 1 kHz.

**17 goldens moved**, each in a synth this release changes on purpose, and
`tests/goldens.tcyr` records why. Level changes run from -2.65 dB (a fresh transmission
now fades in alongside its pitch) to +0.77 dB (SHUTDOWN).

### Changed — audio, on purpose

- **Phase is integrated, not position × current speed.** Six synths computed a periodic
  phase as the absolute sample position times the rate in force now: the engine's crank,
  the gear's ring envelope, the clock's beat, the differential's ring gear, the chain, and
  the belt loop. Any speed change moved the phase by an amount that grew with stream age.
  A minute in, the 2.7.2 sweep measured the engine's firing slots changing 3,462 times in a
  200 ms ramp where 19 firings were due, and the differential's 16 Hz warble running at
  96 Hz. The engine also ran its crank backward while it slowed.

  Each phase is now **anchored**: a phase, a position and a rate, re-anchored whenever the
  rate changes, so it advances by the speed in force for each sample. While a rate holds
  from the first sample on, the anchor is 0 and the expression is the old one term for term,
  which is what keeps steady audio bit-identical. **No synth's audio depends on its
  `sample_position` any longer.**

  | Measure (black box) | 2.7.2 | 2.8.0 |
  |---|---|---|
  | Wall clock ramped 1→2 Hz over 10 s, 100 s in: ticks (16 due), blocks of 4410 / 441 / 1000 | 19 / 25 / 19 | 16 / 16 / 16 |
  | Chain impacts in a 200 ms ramp, 1 s in / 60 s in | 119 / 94 | 125 / 126 |

- **A clock tick has a duration.** The attack, the ring and the decay are measured in the
  type's default beat, not the current one, so slowing a clock changes the beat and not
  the tick. A wristwatch tick stayed above 0.01 for 89 samples at 8 Hz and for 1,201 at
  0.1 Hz; it is 89 at both now. Bit-identical at each type's default rate. The beat itself
  counts samples since the last tick, and the next tick comes one new period after the last.
- **A misfire skips the whole firing.** It cleared its flag after one sample, so 140 of the
  141 samples of the misfired firing still fired. A five-state flag now arms on the next
  firing to start, and holds through its window.
- **HYBRID STARTUP no longer drives one synth at two pitches.** The starter whir has its own
  synth. It is built exactly as the whine synth is, so a non-hybrid STARTUP keeps its bits.
- **Block-stepped terms ramp.** Mean |x| over the 5 ms after a step at a block edge, against
  the 5 ms before:

  | Step | 2.7.2 | 2.8.0 |
  |---|---|---|
  | transmission, rpm 3000 → 0 | 0.025 | 0.982 |
  | belt, rpm 2000 → 0 | 0.004 | 0.826 |
  | differential, load 1 → 0 | 0.713 | 0.975 |
  | differential, power → coast | 0.604 | 0.960 |

  The transmission's loudness reads a 50 ms smoothed input rpm, and its load a 20 ms
  smoother. The differential smooths load and its coast flank over 20 ms. The belt's
  smoother, which it always advanced and then discarded, now drives its loudness, flap and
  loop rate. At load 0, under power, every factor is exactly 1.0 as before.
- **Partials survive low sample rates.** naad zeroes an additive partial at or above Nyquist
  and never restores it, and every synth built its additive tone at 100 Hz. Below a 612 Hz
  rate the top partial was gone for the life of the object. Additive tones are now built
  where every partial fits, and the 1 Hz floor on a fundamental yields to the ceiling at
  rates under about 6 Hz.
- **Every constructor works at every valid rate.** Four centres were fixed and failed their
  constructor when the rate fell low enough: the transmission's synchro at 4 kHz (fails at
  8 kHz), the blow-off valve at 2 kHz (4 kHz), the belt's flap at 500 Hz (1 kHz) and the turbo
  whine at 100 Hz (200 Hz). The engine's exhaust filter was unclamped too. All are held under
  Nyquist now, so all ten synths build and render finite audio from 1 Hz up.
- **A negative ratio is a reverse gear.** `ghurni_transmission_output_rpm` returns
  `rpm / |ratio|`. It returned a negative speed, which the mesh clamp played as a 1 Hz tone
  and every downstream `set_rpm` clamps to silence.

### Fixed

- **A refused noise generator built a synth that faulted on its first render.** naad
  2.3.4 made `noise_new` report a refused allocation as `NAAD_ERR_ALLOCATION` (-6), and
  every ghurni constructor stored its result unchecked, on the old premise that it never
  fails. All ten now return `GH_ERR_SYNTHESIS_FAILED`, as they already did for every
  other naad constructor. `tests/alloc_refused.tcyr` refuses exactly that request in each
  constructor, and fails all ten with the checks removed. ADR-011 carries the amendment;
  ghurni still adds no checks on its own allocations.

### Changed — behaviour a consumer can notice

- `ghurni_clock_set_tick_rate` changes the beat, not the length of each tick.
- MISFIRE silences a whole firing of the cylinder named.
- A fresh transmission or belt fades in over its smoother instead of starting at full
  level, and a step to rpm 0 glides out.
- `ghurni_transmission_output_rpm` is positive for a reverse gear.
- `sample_position` no longer affects audio. It still counts rendered samples.
- `ghurni_synth_process_block` returns the synth's own code.

### Added

- `ghurni_zeros(n)`, the shared zero-fill for the ten `synthesize` paths. It is the one place
  2.10.0's presized buffers will change.
- `ghurni_below_nyquist`, `ghurni_fund_clamp` and `ghurni_additive_new`, the low-rate helpers.
- `ghurni_kind_method(kind, method)` and `ghurni_kind_row`. The four tag dispatchers, and
  `ghurni_mixer_add_channel`, now read one table instead of four ten-arm chains, so a new
  synth is registered in one place. They use `&fn` and `callptr`, compiler builtins since
  cyrius 6.0.70, so the bundle needs no new stdlib leaf. The table is filled on first use.
- `ghurni_mixer_mix`, the one channel loop for mono and stereo mixing.
- Struct fields, each a public `#derive(accessors)` pair:
  - the anchors on the engine, gear, differential, chain and belt;
  - `beat_pos` and `beat_count` on the clock;
  - `starter_synth` on the engine;
  - `smooth_in_rpm` and `smooth_load` on the transmission;
  - `smooth_load` and `smooth_coast` on the differential.

### Dependencies

- **naad 2.3.3 -> 2.3.5, hisab 3.4.1 -> 3.5.0, goonj 2.3.1 -> 2.3.2**, the set naad 2.3.5
  pins. Each is its project's newest tag, and all three pin exactly cyrius 6.7.18, which
  stays the newest.
- **sakshi is a stdlib leaf.** hisab 3.4.2 dropped its sakshi package, and a `[deps.sakshi]`
  package now collides with the leaf. ghurni lists `sakshi` in `[deps].stdlib` instead.
  `lib/sakshi.cyr` is the same bytes (2.5.10).
- ghurni calls no hisab symbol, so 3.5.0's 16 retired names do not reach it.
- **The dependency move alone is byte-identical:** the same 1,344 cases, rendered on the new
  set before any 2.8.0 source change, match 2.7.2 bit for bit.

### Performance

Median of 3 alternating runs against 2.7.2, 0-5% spread:

| Path | 2.7.2 | 2.8.0 | Change |
|---|---|---|---|
| `transmission` 0.05 s | 681 us | 773 us | +13% |
| `engine` 0.05 s | 1,383 us | 1,426 us | +3% |
| `belt_drive` 2,205 samples | 563 us | 578 us | +3% |
| `clock` 0.05 s | 397 us | 375 us | -6% |
| `forced_induction` 0.05 s | 272 us | 259 us | -5% |
| gear, motor, turbine, mixer, `engine_process_block` | | | within 2% |

The transmission's cost is its two new per-sample smoothers. While its rpm moves, the
loudness law is also recomputed every sample, which is the price of ramping it. The engine
re-anchors every sample while its smoother glides.

### Tests

- **15 suites / 1,013 assertions -> 17 / 1,143.** New: `tests/continuity.tcyr` (73), which
  pins every item above, and `tests/alloc_refused.tcyr` (33), which replaces the stdlib
  `alloc` as naad's own suite does.
- **12 new goldens:** mid-stream ramps on six synths, a set clock rate, a clock rate changed
  every block, the hybrid's STARTUP, the reverse gear, and two low rates.
- **One oracle pin measured a transient 2.7.2 rendered wrong.** "Engine at rest is well
  under running" compared 0.1 s one-shots whose "rest" was the glide from 800 to 100 rpm.
  The crank really turns about 241° in that time, so a second cylinder fires; the old crank
  ran backward and never reached it, and the transient alone reached 0.23 of running. The pin
  now measures the settled 100 rpm floor over a full cycle.
- **Every change was reverted one at a time** in a scratch copy, 39 in all, and the suite
  caught each one. The first run let three through: the 1 Hz fundamental floor only wins
  below 1 Hz, which the 3 Hz tests never reached at 3000 rpm. They now run near rest.
- Fuzz: 2,235 -> 2,902 checks, adding hostile `sample_position` values and hostile speed
  sequences on every synth at 1 Hz to 44.1 kHz, and a misfire armed on every cylinder
  through a stall.

### Verified

- **Consumers.** dhvani 2.3.1 has reached naad 2.3.3 and cyrius 6.7.18. Its
  `tests/mechanical.tcyr` passes 10 of 10 with this bundle, and all 65 of its suites pass,
  on its own naad 2.3.3 / hisab 3.4.1 / goonj 2.3.1 set. The control, on its pinned
  ghurni 2.7.2, passes the same.
- **The bundle on the oldest consumer toolchain.** On cyrius 6.6.3 with naad 2.2.2
  (jalwa, through dhvani 2.2.4), the bundle builds and runs the smoke binary, and 15
  suites (992 assertions, goldens and `continuity` included) pass. `tests/hardening.tcyr` stops at its
  naad 2.3.2 delay-line group there, exactly as 2.7.2's bundle does.
- **The toolchain floor of the full set is still cyrius 6.7.2.** 6.7.1 fails at compile time
  inside naad's bundle.
- **Real-time path:** 0 bytes allocated across 40 changing-speed blocks on each of the ten
  synths, now a test.
- `cyrius audit`, `cyrius fuzz`, `cyrius fuzz --poison`, `cyrius deny`,
  `cyrius distlib --check`, `cyrius deps --locked`, `cyrius coverage --min 65` (75%) and all
  five examples are clean.

### Found, not fixed

- **STARTUP on a running engine cuts its combustion term at the trigger.** The gate is
  `1 - ufrac`, which is about 0 on the first sample, so a running hybrid's electric whine
  stops instantly: a 0.097 step in the A/B render. Until 2.8.0 the shared synth masked it.
  Scheduled; see the roadmap.

## [2.7.2] - 2026-11-07

**P(-1) sweep: audit, hardening, optimization, refactor, security sweep and repair.**
Four independent audits by module cluster, each required to reproduce a defect before
reporting it, plus mechanical sweeps of the whole public surface. Every defect whose fix
keeps valid audio is fixed here. The ones whose fix would change it are scheduled for
2.8.0 and 3.0.0 instead.

**Rendered audio on valid input is byte-identical to 2.7.1**, over three raw-bit
sweeps and about 10.6M samples: every synth, engine event, preset and mixer path, every
setter mid-stream at three sample rates and varied block sizes, and a dense drivetrain
sweep. No golden moved, and 22 new ones were recorded from the 2.7.1 render.

### Fixed — memory safety and crashes

- **`GhEvent_from_json_str` read past the end of its string.** An unterminated key ran
  `#derive(Serialize)`'s scanner past the NUL and into the next allocation, and
  reproduced, it parsed `kind = 3` out of a neighbouring buffer. The derive is gone from
  `GhEvent`, `GhDcBlocker` and `GhSmoothedParam`, and the same names are hand-written
  over one strict reader: every read stops at the NUL, each key appears exactly once,
  the values are integers, and nothing may follow the closing brace. The fault is in
  cyrius's generator, filed there as
  `docs/development/issues/2026-11-07-derive-serialize-key-scan-reads-past-nul.md`.
- **Every `*_from_name` faulted on a null or an error code.** Rust's `&str` could not be
  null. All eight now return their not-found value.
- **A failed result passed on faulted.** A failed `synthesize` or parse returns a
  negative code, so passing it on is reachable. Every `process_block`, both
  `trigger_event`s, `set_firing_order`, `transmission_new`, the mixer and the four tag
  dispatchers now refuse it with `GH_ERR_INVALID_PARAMETER`.
- **`ghurni_engine_compute_even_firing` ended the process** on a large count, because it
  was public here where Rust kept it private behind a clamped caller. It clamps to 1..16.
- **A failed parse looked like success.** The JSON readers return 0 on failure no longer;
  they return `GH_ERR_INVALID_PARAMETER`, as the rest of the library does.

### Fixed — wrong output and persistent damage

- **A restart after STALL or SHUTDOWN could click at up to +60 dB.** As rpm collapses,
  the integrated combustion pulse divides one ulp by a step of about 1e-21, and the
  result latched in the exhaust duct's loop. Reproduced on 2.7.1: duct state 261 where
  1.2 is normal, and 7 of 100 restarts peaking above full scale, the worst at 33. The
  exact pulse lies in [0, 2], since the envelope is at most 1 and the window at most two
  steps wide, so it is clamped there. Only rounding ever escapes that bound, so valid
  audio cannot move. Now: duct state 1.2, 0 of 100 restarts over 1.0.
- **An integer sample rate built a synth that rendered NaN for life.** `44100` passed
  where `f64_from(44100)` belongs is a positive subnormal, which passed validation. So
  did any rate below 1 Hz. `ghurni_validate_sample_rate` now refuses below 1 Hz.
- **The mixer leaked its scratch buffers whenever the block size changed**: 16 MB over
  500 alternations of two channels. It reuses them in place now, at 0 bytes.
- **One NaN or Inf latched in a smoother or the DC blocker for good.** A non-finite
  target or start is ignored, a finite step that overflows lands on the target, and a
  non-finite DC-blocker output clears its state. A stray sample used to silence a synth
  for the rest of its life.
- **A gear ratio of 0, a natural way to write neutral, froze the mesh pitch for good.**
  So did NaN or an integer pushed by mistake. An unusable ratio now leaves the shaft
  undriven.
- **A finite firing offset of 1e60 rendered Inf for good.** `ghurni_fmod` loses its range
  that far out. Offsets beyond ±1e6 degrees, or non-finite ones, leave the order
  unchanged.
- **`+Inf` channel or master gain rendered a whole block non-finite**, and NaN or ±Inf
  pan went hard left. Non-finite gain is now 0 and non-finite pan is centre.
- **NaN belt tension chose the loudest setting**, a +30 dB squeal, because
  `ghurni_finite_clamp`'s low end is slack. It means tight now. A `+Inf` turbine duct
  built a duct oscillator at 0.49 of the sample rate; it now means no duct, as NaN did.
- **`ghurni_engine_rpm` reported a speed the engine was not at** after STALL, SHUTDOWN
  or STARTUP: 3000 two seconds into a stall. It reads the smoother's target.
- **`ghurni_rpm_gain` escaped its documented 2.0 ceiling** on finite input.
- **The tag dispatchers reported success for an unknown tag**, and
  `ghurni_synth_process_block` discarded the synth's own error code.
- **One synth could sit in two mixer channels**, stepping twice per block. Rust moved the
  `Box`. `add_channel` refuses the second.
- **A channel kept the caller's name pointer**, so reusing the buffer renamed the
  channel. The name is copied.
- **`set_firing_order` leaked 152 bytes per call.** It overwrites in place.
- **Smoothers and the DC blocker stuck in subnormals** after decaying toward 0, costing
  up to 23% on the affected synths on this Zen 3 and more on CPUs with a slower
  subnormal path. They now reach exactly 0. Exact zeros keep their sign, which is what
  keeps every normal sample bit-identical.

### Security — CI and release

- `ci.yml` had no `permissions` block, and `release.yml` granted `contents: write` to
  the CI gate as well. Both default to read now; only the publishing job writes.
- **The cyrius installer was fetched from `main`** while the toolchain itself was pinned,
  so the script that runs with the job's token in reach was the one thing not pinned. It
  is fetched at the pinned tag, after a check that the pin is a plain version.
- **The changelog step put the tag inside an awk program as source text.** A legal tag
  name ran a command through it, reproduced. The tag now goes in as data. Low severity:
  the version check that runs first rejects any tag that is not the version, and pushing
  a tag needs write access already.
- CI also runs `cyrius deps --locked`, `cyrius fuzz --poison`, and the smoke binary, which
  `cyrius test` never ran.

### Changed

- **Engine rendering is 8 to 11% faster**, and the mixer and forced induction about 5%,
  all bit-identical. The engine evaluates `ghurni_fmod` directly on the two ranges where
  its result is exact, and hoists per-sample constants. Transmission, differential, chain
  and forced induction skip work while the smoothed rpm is unchanged. All ten synths now
  share `ghurni_dcblocker_process_buffer`, which had no caller. The new per-sample guards
  cost about 1 ns on the DC blocker and smoother. Median of 3 alternating runs:

  | Path | 2.7.1 | 2.7.2 | Change |
  |---|---|---|---|
  | `engine_process_block` 4096 | 3,417 us | 3,055 us | -11% |
  | `engine` 0.05 s | 1,419 us | 1,303 us | -8% |
  | `mixer` 4 channels, 512 | 1,040 us | 992 us | -5% |
  | `forced_induction` 0.05 s | 263 us | 251 us | -5% |
  | DC blocker, smoother | 9 ns | 10 ns | +1 ns |

- **Error codes**: a sample rate below 1 Hz now fails with `GH_ERR_INVALID_PARAMETER`
  (-1) on every constructor. Some used to return `GH_ERR_SYNTHESIS_FAILED` (-2) from naad.
- **New top-level names, which are not API**: the `GhJson_*` reader, the three
  `Gh*_from_vals` builders, and `GHURNI_F64_EXP_MASK`, `GHURNI_F64_ABS_MASK` and
  `GHURNI_FIRING_OFFSET_MAX`. Cyrius has no visibility control. No `ghurni_*` function
  was added.
- **Raw bits change only on input that was already broken**: the stall tail above, engine
  sample rates of 1e20 and up (the same pulse rounding), samples below 2.2e-308, and the
  `+Inf` duct.
- `#inline` came off the four functions the compiler ignored it on, and two stray
  `#must_use` lines that bound to `set_load` are gone, so the build has no warnings.

### Tests

- **10 suites / 642 assertions -> 15 suites / 1,013.** New: `sweep_2_7_2` (every repair,
  each shown to fail on 2.7.1), `mixer_contract`, `recovery`, `names_events` and
  `boundaries`.
- **The suite could not see the mixer.** Deleting all of `ghurni_mixer_set_rpm`, ignoring
  every gain, or overwriting instead of summing all stayed green. `mixer_contract`
  compares mixer output bit for bit against the synths rendered alone.
- **A STALL rendering 44,100 NaN samples passed.** `assert_gt` and `assert_lt` compare
  raw i64s, so a NaN passes whichever its sign bit favours. The 95 float comparisons now
  compare as floats; none was hiding a failure.
- **22 new goldens**, recorded from the 2.7.1 render: every engine event, two-stroke,
  two more motor types, three more clock types, load on gear, transmission and differential, a
  shift, blow-off, supercharger, a slack belt, and the mixer's gain and pan law. The audit
  found 55 of 176 decimal literals could be doubled with the suite green.
- **Every repair was reverted one at a time** in a scratch copy, 35 in all, and the suite
  caught each one. The first run let four through, and they were the useful part: the
  JSON overrun only proves itself against an unmapped page, so the test now places each
  prefix there.
- Fuzz: 1,628 -> 2,235 checks, now including every event kind, hostile firing orders and
  ratios, every truncation and one-byte corruption of a JSON document, and non-finite
  rpm and load. That last was exempted as "a documented open item" since before 2.1.0
  fixed it.

### Docs

- [ADR-011](docs/architecture/adr-011-allocation-failure.md): a refused allocation is
  fail-stop, on measurement. That closes the item the roadmap carried as blocked upstream.
- New guides: [adding a synth](docs/guides/adding-a-synth.md), which takes 22 steps where
  the roadmap counted eight, and [moving the toolchain pin](docs/guides/toolchain-bump.md).
- The roadmap is reorganized: completed work removed, arcs `2.8.0` through `2.13.0`, and
  a `3.0.0` backlog.
- Corrected the integration guide (smoothing, GEAR_SHIFT numbering, the silent turbo
  through the mixer, seed collisions), `SECURITY.md` (the attack surface, and limits it
  did not admit), and the source comments that described code as it used to be.

### Not fixed: changes audio, scheduled

[Roadmap](docs/development/roadmap.md) `2.8.0`: phase is position × current frequency, so
RPM ramps scramble the engine's firing order and the chain's impact rate a minute into a
stream; clock ticks lengthen as the rate drops; a misfire skips one sample; HYBRID STARTUP
drives one synth at two pitches; block-stepped terms click; partials vanish below a 612 Hz
sample rate; a negative ratio plays a 1 Hz mesh. `3.0.0`: GEAR_SHIFT's `to` is 0-based while
`from` is 1-based, so top gear cannot be reached by event.

### Verified

- **API sweep**: all 177 public functions with all-zero arguments, then with a live object
  and 11 hostile values each. 2,113 cases, no hang. All-zero faults went from 115 to 87,
  all in the null page; process aborts on hostile values from 5 to 0; functions leaving
  non-finite output from 3 to 0.
- **Refused allocation**: 690 cases, 0 silently wrong, 0 hangs, faults at offset 16 at most.
- **Real-time path**: 0 bytes per block on every synth and on the mixer at any mix of
  block sizes. No denormal slowdown over 120 s at rest.
- **294 extreme inputs**: no abort or hang. 34 changed behaviour: 28 report the clearer
  error code and 6 sub-1 Hz rates are now refused. 16 more changed output only, all in the
  regions listed under *Changed*.
- **Consumers**: the 2.7.2 regression suite passes 138 of 138 against the bundle on cyrius
  6.6.3 with naad 2.2.2, the oldest toolchain carrying it. dhvani's `tests/mechanical.tcyr`
  passes 10 of 10 on its 6.6.10 pin. The dependency set is unchanged from 2.7.1, so its
  6.7.2 floor stands.
- `cyrius audit`, `cyrius fuzz`, `cyrius fuzz --poison`, `cyrius deny`,
  `cyrius distlib --check`, `cyrius deps --locked`, `cyrius coverage --min 65` (76%, from
  73%) and all five examples are clean.

## [2.7.1] - 2026-11-07

Toolchain and dependency release, onto the newest tag of everything. `cyrius` 6.7.9 ->
**6.7.18**, `naad` 2.3.0 -> **2.3.3**, `hisab` 3.4.0 -> **3.4.1**, `goonj` 2.1.0 ->
**2.3.1**, `sakshi` 2.5.8 -> **2.5.10**, with bayan 1.5.13 -> 1.11.1 from the 6.7.18
snapshot and ganita staying 1.2.15. Each is its project's newest tag, and they agree:
naad 2.3.3 pins the rest, and hisab 3.4.1 and goonj 2.3.1 pin exactly 6.7.18.

**Rendered audio is byte-identical to 2.7.0, and the toolchain floor stays cyrius 6.7.2.**

### Fixed

- **`ghurni_engine_new` kept a refused delay line as its exhaust duct.** `delay_line_new`
  can return a negative code since naad 2.3.2, and it was the one fallible naad
  constructor there left unchecked. Unreachable at the constant 2048-sample length, so
  no caller could hit it, but the code would have been stored as a pointer and faulted
  on render. It now returns `GH_ERR_SYNTHESIS_FAILED`. `tests/hardening.tcyr` forces the
  refusal, and that test fails with the guard removed.

### Changed

- **Most synths got faster without a line changing here.** naad 2.3.2 sped up
  `additive_next_sample`, 183 -> 154 ns for three partials. `pow` did not change, so
  the paths it dominates stay flat. Median of 3 alternating runs, 0-3% spread:

  | Path | 6.7.9 | 6.7.18 | Change |
  |---|---|---|---|
  | `motor` 0.05 s | 600 us | 537 us | -10% |
  | `transmission` 0.05 s | 650 us | 584 us | -10% |
  | `turbine` 0.05 s | 804 us | 724 us | -10% |
  | `gear` 0.05 s | 1,121 us | 1,039 us | -7% |
  | `belt_drive` 2,205 samples | 533 us | 499 us | -6% |
  | `mixer` 4 channels, 512 | 998 us | 942 us | -5.5% |

  `engine`, `clock` and `forced_induction` are flat. These numbers do not use naad
  2.3.3's new block forms: ghurni still calls the per-sample paths.
- Compiled binaries grow about 41% for the same program, 2.71 MB to 3.82 MB. naad
  records `dist/hisab.cyr` growing from 2.64 to 3.66 MB in this move.
- `lib/` gains `simd`, `slice` and `unicode/`, pulled in by bayan 1.11 and goonj, and
  loses `hashmap_fast`, which `lib sync` vendored through 6.7.9 and 6.7.18 no longer
  counts in the declared footprint.

### Verified

- **Audio is byte-identical to 2.7.0** over the same sweep, 715 streams and 2,227,790
  samples, with the duct guard in place.
- **The language changes do not reach ghurni's results.** naad's review of 6.7.10 to
  6.7.18 does not carry over, because it rests on naad having no float literals or type
  annotations and ghurni has both. The sweep is the evidence here: every exercised path
  renders the same bits, and everything compiles unchanged.
- **The extreme-input sweep is unchanged.** All 294 cases behave the same on both
  toolchains, output included, with no abort or hang and the same 113 clean refusals.
- `lib/` is re-vendored from a regenerated lock: all 49 files are byte-identical to the
  6.7.18 snapshot or to their tag's `dist/`, the four commit pins match origin, and `cyrius
  deps --locked` confirms `lib/` and the lock are what the tags resolve.
- **The toolchain floor is re-measured, not inherited.** Resolving the whole 2.7.1 set
  from scratch builds and runs on 6.7.2, 6.7.3, 6.7.9, 6.7.17 and 6.7.18. 6.7.1 and 6.6.20
  fail at compile time.
- **The bundle still compiles for older consumers.** It builds and passes smoke under
  6.6.3, the oldest toolchain carrying it (jalwa, through dhvani). dhvani's own
  `tests/mechanical.tcyr` passes 10 of 10 on its 6.6.10 pin with this bundle resolved
  through `cyrius deps`, on naad 2.2.4 / hisab 2.11.2.
- `cyrius audit`, `cyrius fuzz` (1,628 checks), `cyrius fuzz --poison`, `cyrius deny`,
  `cyrius distlib --check`, `cyrius coverage --min 65` and all five examples are clean.
  Tests: **10 suites / 642 assertions**.

## [2.7.0] - 2026-11-07

Onto the cyrius 6.7.x language minor. Toolchain and dependency release. `cyrius` 6.6.20
-> **6.7.9**, `naad` 2.2.5 -> **2.3.0**, `hisab` 3.3.7 -> **3.4.0**, `goonj` 2.0.6 ->
**2.1.0**, `sakshi` 2.5.7 -> **2.5.8**, with ganita 1.2.15 and bayan 1.5.13 from the
6.7.9 snapshot. This is the set naad 2.3.0 pins for 6.7.9: hisab 3.4.0 and goonj 2.1.0
pin it exactly, and the next tag of each, like naad 2.3.1 onward, needs 6.7.18.

**Nothing under `src/`, `tests/`, `fuzz/` or `benches/` changed, and rendered audio is
byte-identical to 2.6.2.** It is a minor because the toolchain floor moves.

### Changed

- ⚠ **ghurni's own dependency set now needs cyrius 6.7.2 or later.** sakshi 2.5.8
  declares its syscall numbers `const`, which arrives at 6.7.2, and goonj pulls sakshi
  in. Measured by resolving the whole 2.7.0 set from scratch on each toolchain: 6.7.2
  and 6.7.9 build and run, 6.7.1 and 6.6.20 fail at compile time (`undefined variable
  'SK_OUT_STDERR'`). The failure is loud, not silent.
- **`dist/ghurni.cyr` itself does not raise that floor.** It differs from 2.6.2 only in
  its version line, so a consumer can take it on an older toolchain with its existing
  naad set. See Verified.
- **Consumers that move to naad 2.3.0 move hisab and goonj with it.** hisab 3.4.0 retires
  27 public names, and hisab's changelog has the replacements. ghurni calls none of them.
- Compiled binaries grow about 14% for the same program, 2.37 MB to 2.71 MB.

### Verified

- **Audio is byte-identical to 2.6.2.** The same sweep as 2.6.2, 715 streams and 2,227,790
  samples across every synth, engine event, preset and the mixer, shows no difference.
  That sweep moved 1,140,261 samples last release, so it can see a change.
- **The language changes do not reach ghurni's source.** There is no lone `!` (a no-op
  until 6.7.3, so a real one would have flipped), no `~`, no `impl` or `trait`, and no
  unary `-` on a constant. Reserved words such as `dyn` would be compile errors, and
  everything compiles unchanged.
- **The extreme-input sweep is unchanged.** All 294 cases behave the same on both
  toolchains, output included, with no abort or hang and the same 113 clean refusals.
- `lib/` is re-vendored from a regenerated lock: all 41 files are byte-identical to the
  6.7.9 snapshot or to their tag's `dist/`, the four commit pins match origin, and `cyrius
  deps --locked` confirms `lib/` and the lock are what the tags resolve.
- **The bundle still compiles for older consumers.** It builds and passes smoke under
  6.6.3, the oldest toolchain carrying it (jalwa, through dhvani). dhvani's own
  `tests/mechanical.tcyr` passes 10 of 10 on its 6.6.10 pin with this bundle resolved
  through `cyrius deps`, on naad 2.2.4 / hisab 2.11.2.
- **Benchmarks are flat to slightly faster**: -2% to -6% across the synths, with 1-9%
  spread, median of 3 alternating runs. `f64_pow` did not change, so the envelope cost
  recorded in 2.6.2 stands.
- `cyrius audit`, `cyrius fuzz` (1,628 checks), `cyrius deny`, `cyrius distlib --check`,
  `cyrius coverage --min 65` and all five examples are clean. Tests: **10 suites / 640
  assertions**.

## [2.6.2] - 2026-11-07

Toolchain and dependency release. `cyrius` 6.6.3 -> **6.6.20**, `naad` 2.2.2 ->
**2.2.5**, `hisab` 2.11.2 -> **3.3.7**, `goonj` 2.0.4 -> **2.0.6**, `sakshi` 2.4.11 ->
**2.5.7**, with ganita 1.2.14 and bayan 1.5.12 from the 6.6.20 snapshot. This is the
set naad 2.2.5 pins for 6.6.20: hisab 3.3.7 and goonj 2.0.6 pin it exactly, and the
next tag of each needs cyrius 6.7.x. No DSP source changed; the only `src/` edits are
comments.

⚠ **Rendered audio is not bit-identical, and no golden moved.** The differences arrive
with the toolchain and dependency move. The expected source is the math, though it was
not bisected: cyrius 6.6.9 moved x86 `f64_sin` / `f64_cos` off x87 `fsin` onto fdlibm,
and 6.6.10 replaced `f64_pow` with fdlibm's `e_pow`. The goldens truncate to 1e-6 before
hashing, so green goldens cannot show this. A raw-bit sweep can, across 715 streams and
2,227,790 samples (every synth, engine event, preset and the mixer):

| | |
|---|---|
| samples that differ | 1,140,261 (51.2%) |
| largest difference | 8.9e-16, about -301 dBFS |
| moved at the golden quantizer (1e-6) | **0** |
| non-finite, or sign-of-zero changes | 0 |
| bit-identical | `forced_induction`, turbo and supercharger presets |

This stays a patch release under the golden rule. The regenerated bundle compiled on
6.6.3 renders bit-identically to 2.6.1 on 6.6.3, so none of it comes from ghurni.

### Changed

- **Envelopes cost more, because `pow` got correct.** `naad_db_to_amplitude` is
  `f64_pow(10, db/20)` and `clock`, `gear` and `engine` call it per sample. `f64_pow`
  was up to 909 ulp out before 6.6.10 and is now within 1 ulp, at 1.9x the cost (99 ->
  190 ns; `naad_db_to_amplitude` 102 -> 226 ns). `sin`, `cos`, `exp`, the biquad and
  noise are flat or faster. Median of 3 alternating runs, 1-4% spread:

  | Path | 6.6.3 | 6.6.20 | Change |
  |---|---|---|---|
  | `clock` 0.05 s | 280 us | 371 us | **+32%** |
  | `gear` 0.05 s | 987 us | 1,214 us | **+23%** |
  | `engine_process_block` 512 | 358 us | 426 us | **+19%** |
  | `mixer` 4 channels, 512 | 964 us | 1,084 us | **+12%** |
  | `engine` 0.05 s | 1.27 ms | 1.42 ms | **+12%** |
  | `transmission` 0.05 s | 758 us | 709 us | -6% |
  | `forced_induction` 0.05 s | 295 us | 257 us | -13% |

  `motor`, `turbine`, `belt_drive`, the DC blocker and the smoother are flat. The
  four-channel mixer still runs about 10x faster than real time.
- **`dist/ghurni.deps` shrinks from 17 stdlib leaves to `bayan`**, and the bundle now
  opens with `include "lib/bayan.cyr"`. `cyrius distlib` 6.6.18 and later names only
  what the fold needs beyond its named deps. A consumer's `cyrius deps` handles this;
  one that vendors the bundle by hand needs `lib/bayan.cyr` beside it.
- **28 public fns gained the doc comment they never had.** cyrdoc used to read
  `#must_use` as documentation, so `cyrius audit` exits 1 on 6.6.20 without them.
- **`f64_to` saturates since cyrius 6.6.8**: +Inf and anything past 2^63 give
  `INT64_MAX` where they gave `INT64_MIN`. The comments that described the old result
  as current are corrected, and `fuzz/ghurni.fcyr` gains an `INT64_MAX` row, so it now
  runs 1,628 checks (3 fewer: that value is above the pointer floor, so the
  non-pointer check skips it).
- Past about 1e19 Hz, an event length overflows to `INT64_MAX` instead of a negative
  value, so the event stays armed rather than being ignored. No such rate is usable,
  and the output stays finite.

### Fixed

- `chain_drive` at a 1e-300 Hz sample rate emitted 4,047 non-finite samples in four
  1,024-sample blocks and now emits none. This arrived with the toolchain move, not a
  change here.

### Verified

- **naad's regression does not reach ghurni.** naad 2.2.5 found public entry points that
  aborted on 6.6.20 behind guards that only had a floor, with every assertion green.
  `ghurni_sample_count` compares in f64 before the cast, so it was never exposed. Probed
  directly: 294 extreme-input cases (f64::MAX, +/-Inf, NaN, subnormal and 1e300 sample
  rates and parameters, across every synth and event, one process each) ran on both
  toolchains with no abort and no hang, and the same 113 cases were refused cleanly.
- `lib/` is re-vendored from a regenerated lock: all 41 files are byte-identical to the
  6.6.20 snapshot or to their tag's `dist/`, and the four commit pins match origin.
- **The bundle still compiles for older consumers.** It builds and passes smoke under
  6.6.3, the oldest toolchain carrying it (jalwa, through dhvani). dhvani's own
  `tests/mechanical.tcyr` passes 10 of 10 on its 6.6.10 pin with this bundle resolved
  through `cyrius deps`, on naad 2.2.4 / hisab 2.11.2.
- `cyrius audit`, `cyrius fuzz`, `cyrius deny`, `cyrius distlib --check`, `cyrius coverage
  --min 65` and all five examples are clean. Tests: **10 suites / 640 assertions**.

## [2.6.1] - Unblocked by cyrius 6.6.3

Toolchain-pin release. `cyrius` 6.6.2 -> **6.6.3**; no source change.

6.6.2 could not compile this project. `#inline` became a real directive at cyrius
v6.5.63, which taught the compiler's PASS 2 to arm the directive — but PASS 1, the
declaration-collection scan, was never taught to CONSUME the token. An unconsumed
directive there falls through to the catchall and **terminates the scan**, so every
declaration after the first `#inline` went unregistered and the next `#derive`d
struct reached the parser as an unknown top-level token. The error named the struct,
which was innocent, hundreds of lines from the real trigger.

cyrius 6.6.3 closes both halves in all seven per-target compiler forks. Re-vendored
and rebuilt against it; tests green.

## [2.6.0] - 2026-08-28

**Arc 3c — "Radiation Paths."** The engine gets a pipe. This is the largest
deliberate audio change in the project's history, and it was **listened to**
before it shipped. Recorded in
[ADR-010](docs/architecture/adr-010-radiation-paths.md).

⚠ **This changes rendered audio.** Three of 28 goldens move — gasoline, diesel
and hybrid. All nine non-engine synths are bit-identical.

### Added — the exhaust is a quarter-wave waveguide

ADR-009 measured that ghurni had nothing to split: the exhaust was a bandpass on
a *separate white-noise bed*, the combustion pulse train never went through it,
and the buffer labelled EXHAUST carried 3.6% of the energy with **negative**
firing-period autocorrelation.

A pipe closed at the exhaust valve and open at the tailpipe is a quarter-wave
resonator — standing waves at odd harmonics of `c/4L`, fixed by the *pipe*, while
the firing rate sweeps with RPM. One naad `DelayLine` per engine, used
bidirectionally, with a **negative** loop gain (that is what puts the resonances
on the odd series), a one-pole loop loss so high modes die faster than low ones,
and a first-order radiation highpass on what escapes the open end.

- exhaust energy share **3.59% → 64.3%**
- exhaust firing-period autocorrelation **−0.040 → +0.717**
- mono autocorrelation **0.654 → 0.664** — the engine got *more* periodic, not
  less; it did not sacrifice itself to buy a periodic exhaust
- level **+0.21 dB**
- muting the exhaust now moves the engine **−4.39 dB**, where 2.5.1 moved −0.11 dB

`exhaust_resonance` is **reinterpreted, not replaced**: it was a bandpass centre,
it is now the quarter-wave fundamental `f1 = c/4L`. Same field, units and
accessors — and the shipped per-type constants turn out to imply sensible
geometry at c ≈ 550 m/s (gasoline 4cyl 230 Hz = 0.60 m, diesel 6cyl 170 Hz =
0.81 m). A consumer who tuned it by ear in 2.5.x will get a different result.

The duct sits **after** the rev-limiter, stall, shutdown and startup gates, so a
fuel cut and a stall now reach the tailpipe. No `noise_next_sample` draw was
added, removed or reordered.

### Corrected — ADR-009's acceptance criterion is passed by a wire

The criterion that authorised this release cannot detect a duct. Routing
combustion straight into the exhaust term with **no delay, no filter and no
resonance** measures **66.12% share and +0.743 autocorrelation** — both bars
cleared with no pipe present. Three further controls confirm it (feedback = 0,
reflection = 0, and swinging the share 64% → 44% while the autocorrelation stays
bit-for-bit identical).

It is a **routing test** — sound as the gate it was written to be, worthless as
evidence a radiation path exists. 2.6.0 met it, but is justified on two
assertions that **fail against 2.5.1 and pass against 2.6.0**:

- **the series is odd** — at 3300 rpm with f1 = 250 Hz, neither 2·f1 = 500 nor
  3·f1 = 750 is a firing harmonic, so any difference comes from the pipe, and
  3·f1 is louder. A bandpass has one peak and no series.
- **it booms where the physics says** — a firing harmonic lands on the 230 Hz
  mode at rpm = 6900/m, so 2300 rpm booms and 2000 rpm does not. The bar is 1.6,
  chosen to *discriminate*: a bare "boom > no-boom" passes on 2.5.1 too, because
  the source's own harmonic lands there regardless. Only the depth separates them
  (1.318 bandpass vs 1.937 duct).

### Removed — the 2.5.0 tripwire, because it was wrong

ADR-009 pinned "detuning both bodies to 60 Hz moves the engine under 0.45 dB —
they are not ducts", expecting a real duct to break it. **It didn't** — measured
−0.27 dB with the duct in place. The premise was wrong physics: a waveguide's
throughput is level-invariant under retuning, because the escape coefficient and
the radiation filter do not care where the modes sit. Detuning a pipe moves its
**colour**, not its level. Replaced rather than deleted, with an explicit pin
that the level is *not* what moves.

### Changed — cyrius 6.5.35 → 6.5.36

Toolchain pin bumped and `lib/` re-resolved clean (`cyrius deps --verify`: 35
verified, 0 failed).

### Tests

640 assertions across 10 suites, up from 633. Both new duct assertions were
mutation-verified against 2.5.1.

### Notes for consumers

- **The hybrid golden moves for an inaudible reason.** `duct_drive` is 0 for
  HYBRID, so the EM whine is untouched; only the small `bed_gain = 0.25`
  flow-noise term now traverses the duct. Measured level change **−0.004 dB**.
  The checksum moves; the sound does not. This is not an electric-drive regression.
- **The timbral rebalance is larger than the +0.21 dB level change suggests**:
  −4.55 dB in both the 45–90 and 90–180 Hz bands, +0.4 to +0.8 dB above 355 Hz,
  and the first five firing harmonics fall from 8.1% to 4.2% of total energy.
  The engine trades some bottom end for a radiated character. This was reviewed
  by ear and judged close to a real exhaust before shipping.
- **Cost is negligible** — measured +24 ns/sample on `synthesize`, +10 ns on
  64-sample blocks, within noise at 512 and 4096, against a 22.68 µs budget.
- **Memory**: 16 KB per `GhEngine` for the delay line, allocated even for HYBRID.
- **14 new public symbols** (8 `GHURNI_DUCT_*` constants, 3 fields + accessors).

### Deferred

The **intake duct** and **stems** both slide to 2.7.0, and breadth to 2.8.0.
ADR-009's criterion is met and is no longer the blocker — but the intake lane is
still 1.3% of noise, and shipping a stem taxonomy keyed on radiation path would
hand consumers two real lanes and one fake, which is the exact failure ADR-009
refused. The **two-stroke expansion chamber** is characterised, not papered over:
it is a different device and misses the share bar at 21.9%.

## [2.5.1] - 2026-08-28

Patch. **No API change and no rendered-audio change** — all 28 golden checksums
hold byte-for-byte.

### Changed — naad 2.2.1 → 2.2.2

Pulls the convolution fix ghurni's own ADR-009 investigation turned up.
`naad_convolution_process_block` wrote only the first `block_len` samples of the
convolution and discarded the rest — the impulse response still ringing — so it
truncated the tail at every block boundary. naad fixed it with overlap-save
(naad ADR 0003), which also makes `process_block` and `process_sample` share one
history so they can be interleaved.

**ghurni's audio is unaffected, and that was predicted rather than hoped for:**
ghurni calls no convolution symbol at all — it models resonant bodies with
biquads, which is exactly what ADR-009 decided to keep. The goldens passing
unchanged confirms it.

### Fixed — the assertion counts in 2.3.0, 2.4.0 and 2.5.0 were overstated

Each was produced by summing the per-suite `N passed` lines, and the summation
also picked up the run's final `10 passed, 0 failed` line — which is the **suite**
count, not assertions. So every figure was inflated by exactly 10.

Re-measured from the tagged trees, not inferred:

| release | claimed | actual |
|---|---|---|
| 2.3.0 | 556 | **546** |
| 2.4.0 | 600 | **590** |
| 2.5.0 | 643 | **633** |

The suites and their contents were never wrong — only the reported totals. The
counting method is now `grep -E '^[0-9]+ passed, [0-9]+ failed \([0-9]+ total\)$'`,
which cannot match the aggregate line.

## [2.5.0] - 2026-08-28

**Arc 3b — "Output Path."** The release that does not ship the feature it was
scheduled to ship, and says why with numbers. Recorded in
[ADR-009](docs/architecture/adr-009-no-stems-yet.md).

✅ **Rendered audio is unchanged** at every golden, and **no public symbol was
added**. A release whose headline is "we are not shipping the API" must not grow
the API by accident.

### Not shipped — per-component stems, deferred on measurement

Four API designs were argued and all four fail. Taxonomies keyed on signal
character structurally cannot separate exhaust from intake — `engine.cyr:527` and
`:532` are the same operation on the same noise source. The taxonomy keyed on
radiation path separates them correctly and then hands a consumer 3.6% and 1.3%
of the signal with none of its periodicity.

Measured, A/B on source with the RNG sequence preserved:

| case | full | both apertures muted | Δ |
|---|---|---|---|
| gasoline 4cyl @3000 load 0.6 | 0.03849662 | 0.03757428 | **−0.211 dB** |
| diesel 6cyl @1500 load 0.9 | 0.05177036 | 0.05118233 | **−0.099 dB** |

Deleting *both* aperture paths outright moves the engine about a fifth of a
decibel, against a ~1 dB JND. Worse, the firing-period periodicity that *is* the
exhaust note sits in the unfiltered structural sum (+0.625) and not in the exhaust
bed (−0.051) — so a consumer would wire occlusion to a buffer labelled EXHAUST,
hear nothing while driving, then lose a whole backfire behind a wall.

The obvious repair was prototyped and fails too: routing combustion through the
exhaust body at 100% costs **−10.6 dB** and leaves that path *less* periodic than
today's mono. A resonant biquad is a tone control; a pipe is a resonant delay.
**The blocker was never the API shape** — ghurni does not model a radiation path.

Re-pointed to **Arc 3c (`2.6.0`, "Radiation Paths")** with an acceptance criterion
that is a number, pinned in the suite so it cannot be deferred a fifth time by
inattention: the exhaust path must carry >25% of mean-square energy and a positive
firing-period autocorrelation above today's mono (+0.597).

### Decided — keep the bandpass, do not add convolution

Closed, not deferred. [ADR-002](docs/architecture/adr-002-scope-boundaries.md)
forbids reverb (dhvani's) and spatialization (goonj's), and naad's type is
literally `ConvolutionReverb` — a room model, not a body model. Measured cost is
21×–7161× a biquad, and `cyrius distlib` ships by concatenating `.cyr` **text**
modules, so the format cannot carry a binary IR at all.

### Fixed — `GhEngine_set_intake_resonance` was a dead store

`engine.cyr:354` retunes the exhaust body from its field every block; the intake
filter was built once in `_new` from a constructor *local* and never retuned.
Cyrius has no visibility control, so that accessor is public API — a public engine
parameter that provably did nothing. Measured before the fix: `intake_resonance =
9999 Hz` changed **0 of 4410 samples**, while `exhaust_resonance` changed **4410
of 4410**. Bit-identical by default: the field holds exactly the value the filter
was built with, and naad's `filter_biquad_set_params` only recomputes coefficients.

### Fixed — transmission's load tilt was computed and never used

`transmission.cyr:163` computed `tx_tilt` and no line read it; the variable
occurred exactly once in the file, while gear and differential both wire theirs.
Transmission gained `set_load` in 2.4.0 and so got load's amplitude half with none
of its spectral half — a pure fader, the exact behaviour ADR-007 exists to remove.
The 2.4.0 entry's claim that all three drivetrain synths "apply the ADR-007
broadband tilt" was true of two of them.

Audio changes only at load > 0; the tilt is exactly 1.0 at the default load of 0,
so the golden holds. That is why this is a MINOR and not a patch.

### Tests

643 assertions across 10 suites, up from 600.

- **Every load-taking synth is now asserted to get brighter under load** — engine,
  motor, forced_induction, gear, transmission, differential. Testing transmission
  alone would have fixed the instance and left the class, and it is the absence of
  exactly this check that let the defect sit through two releases.
- **Block-size independence for all ten synths**, sample-by-sample. The previous
  continuity test compared total *energy*, which is too weak to catch what it aims
  at: injecting a per-block `filter_biquad_reset` into gear fails the new
  assertion at sample 441 — the first block boundary — while the old test still
  passed 13/13. Consumers stream at whatever block size their host supplies.
- **A tripwire pinning the deferral**, in the spirit of 2.0.3's rest-state pins:
  detuning both engine bodies to 60 Hz moves the level under 0.45 dB. The day the
  engine gets a real duct, that fails and the stems question reopens on evidence.
- Hostile input on the newly-live resonance setters (NaN, zero, negative,
  far-above-nyquist) leaves audio finite *and* audible.

### Corrected

`sample_position` is **not** vestigial — ADR-008 already narrowed that claim from
three synths to two, and two is still wrong. Nothing *inside* transmission or
forced_induction reads it, but the accessors are public API returning
samples-rendered; deleting the write would make a consumer read return 0 forever,
and deleting the accessor would be a breaking change a MINOR may not make.
Documented, not removed — the item is closed.

Also corrected: the roadmap's "every synth sums exhaust + intake + mechanical"
(false for nine of ten), ADR-006's "stems is an API change, not a timbral one"
(exactly backwards), and ADR-008's "needs a shape decision across all ten synths"
(the premise that generated four failed designs).

### Queued

`naad_convolution_process_block` was proven to **drop its tail** across block
boundaries — 4-tap all-ones IR, one impulse: sample path `1,1,1,1`, block path
`1, 1−1ULP, 0, 0`. The `_direct` fallback is correct; only the fast path is
broken. ghurni calls no convolution symbol today, so nothing shipping is affected.
Queued for a naad patch, then a `2.5.x` here to pull it.

## [2.4.0] - 2026-08-28

**Arc 3 — "Events & Control."** The previous three releases changed how ghurni
*sounds*. This one is about what it lets you *do* — specifically, about API that
was advertised and did nothing. Recorded in
[ADR-008](docs/architecture/adr-008-events-and-control.md).

✅ **Rendered audio is unchanged.** Every golden checksum holds. That was a design
constraint, not luck: each addition either is new API or defaults to a no-op.

### Fixed — five of the eight `MechanicalEvent` kinds did nothing

`STALL`, `REV_LIMITER_HIT`, `GEAR_SHIFT`, `STARTUP` and `SHUTDOWN` were accepted
and silently discarded. Constructors shipped for every one of them, so you could
build and fire an event that provably had no effect. The Rust oracle ignored them
too — but the oracle retired in 2.0.4.

- `STALL` — RPM collapses and combustion sputters out **gated by noise** over
  0.6 s. The irregularity is the point; a smooth fade reads as a fade-out.
- `SHUTDOWN` — the same collapse, smooth, over 1.6 s, so it reads as deliberate.
- `STARTUP` — RPM climbs to the idle floor with a starter whir over the top for
  1.1 s while combustion ramps in.
- `REV_LIMITER_HIT` — combustion **chopped** at 18 Hz for 0.35 s. A limiter
  bounces an engine; it does not mute it.
- `GEAR_SHIFT` — routed to the new `ghurni_transmission_trigger_event`, because a
  shift is not the engine's business. It had nowhere to land before.

The three RPM sequences drive through the existing `smooth_rpm` smoother rather
than a bespoke envelope, so the ramp is click-free by construction.

### Added — load on the three drivetrain synths

`gear`, `transmission` and `differential` — the three synths whose entire purpose
is transmitting torque — accepted no load input at all.

- `ghurni_gear_set_load` / `ghurni_gear_load`
- `ghurni_transmission_set_load` / `ghurni_transmission_load`
- `ghurni_differential_set_load` / `ghurni_differential_load`

Clamped 0..1 through `ghurni_finite_clamp`; load raises the tonal amplitude and
applies the ADR-007 broadband tilt. **Both terms are exactly 1.0 at the default
load of 0**, so an unloaded synth is bit-identical to 2.3.0.

### Added — differential drive/coast

`ghurni_differential_set_coasting` / `_coasting`. A hypoid gearset meshes on the
opposite tooth flank on overrun, and that flank is cut differently — which is why
a worn diff often whines in one direction only. Deferred out of Arc 2 because it
needs a torque *direction*, which `load` (0..1) cannot express; a separate flag
keeps `load`'s meaning intact.

### Added — clock speed control

`ghurni_clock_set_tick_rate` / `ghurni_clock_tick_rate`, clamped 0.1..50 Hz. A
clock's beat was fixed at construction and could not be changed at all. `set_rpm`
remains a deliberate no-op: an escapement is not a driven shaft.

### Added — the missing `name` / `from_name` halves

`GH_KIND_*` had **neither** (`traits.cyr` had no functions at all);
`MechanicalEvent` had only the forward half. CLAUDE.md requires the pair on every
public enum — 2.0.2 fixed `GhurniError` for the same reason.

- `ghurni_kind_name` / `ghurni_kind_from_name`
- `ghurni_event_from_name`

Both return `-1` for an unknown name, and that sentinel is safe to pass straight
into the API: `ghurni_mixer_add_channel` range-checks its tag, which the tests
assert.

### Tests

600 assertions across 10 suites, up from 556 — the new events changing the render
(and *no* event leaving it byte-identical), the load clamps including NaN, the
coast flank being quieter than the drive flank, the tick-rate clamps, and both
round-trips.

### Corrected — two roadmap items were stale when written

`ghurni_differential_ratio` is not dead API; `tests/oracle_pins.tcyr` has called
it since 2.0.3. And `sample_position` is vestigial in **two** synths, not three —
`differential` became a live reader in 2.3.0.

### Deferred

**Per-component stems** is the one Arc 3 item not shipped. It needs a shape
decision across all ten synths at once, and it pairs with the source-body
convolution question ADR-007 left open — so both become **Arc 3b (`2.5.0`,
"Output Path")** and the breadth arc moves to `2.6.0`.

## [2.3.0] - 2026-08-28

**Arc 2b — "Depth II."** The rest of Arc 2, split out of 2.2.0 so each piece
could be designed on its own terms. Recorded in
[ADR-007](docs/architecture/adr-007-load-tilt-and-diesel.md).

⚠ **This changes rendered audio.** Six goldens moved. The six synths that take no
load are bit-identical to 2.2.0.

### Changed — load tilts the spectrum instead of moving a fader

Load was a pure gain control, and on the engine it went the *wrong way*:

| | load 0.1 | load 0.5 | load 0.9 | RMS |
|---|---|---|---|---|
| motor | 2061.2 Hz | 2061.2 Hz | 2061.2 Hz | ×1.94 |
| engine | 8882.5 Hz | 8800.1 Hz | **8689.5 Hz** | ×2.70 |

The motor's spectral centroid was **identical to four figures** across the whole
load range while its level nearly doubled — `amp` scaled the tonal hum and the
broadband noise by the same factor, so the spectrum could not change shape. The
engine got *duller* under load, because `base_amp` scales the low-frequency
combustion thump too and the intake bed is scaled by `load` directly, growing
~31× where the broadband bed grows ~6×.

A shared `tilt(load, k) = 1 + k·load` now scales each synth's **broadband** term
and not its tonal one — that asymmetry is the whole mechanism. After:

| | load 0.1 | load 0.5 | load 0.9 |
|---|---|---|---|
| motor | 2077.7 Hz | 2157.3 Hz | **2252.8 Hz** |
| engine | 8892.1 Hz | 8914.0 Hz | **9031.1 Hz** |

Both monotonic, and RMS still rises — harder work is louder *and* brighter.

The engine uses k = 3 rather than the default 1. Not tuning to hit a number:
with k = 1 the centroid still *fell*, because its own LF terms grow so much
faster. k = 3 is independently defensible — piston slap, valvetrain clatter and
injector noise all rise steeply with cylinder pressure.

**`tilt(0) = 1.0` exactly**, so an unloaded machine is bit-identical to 2.2.0 —
the same bounded-review property ADR-005 used for the reference RPM.

### Changed — diesel finally sounds like a diesel

`Diesel` differed from `Gasoline` in exactly **three numbers** (two resonances
and a roughness base) — a retuned petrol engine. Nothing modelled the sharp
metallic clatter from near-instant pressure rise after injection delay, which is
the thing that identifies a diesel from across a car park.

It now has a second, sharper impulse riding behind the main combustion pulse,
starting after an injection delay and decaying 8× faster. Measured at 2000 rpm /
load 0.8: **diesel 9747.4 Hz centroid vs gasoline 8531.3 Hz** — a 14% margin, far
more than a resonance retune could produce.

Point-sampled deliberately, unlike the combustion pulse ADR-005 had to integrate:
this is broadband noise shaped by an envelope, so lattice alignment cannot notch it.

### Changed — the differential's teeth are individually audible

Only the *ratio* mattered before: a 40/10 and an 80/20 axle — different hardware,
same 4.0 ratio — rendered identically apart from their noise seed. The driveshaft
turns the pinion, so the ring turns slower by the axle ratio and its runout
modulates the whine once per **ring** revolution. That modulation is now
modelled, and the two axles sound different.

This also makes `sample_position` **live** in `differential.cyr`, where it had
been vestigial — written every block, read by nothing — since the port. The
comment saying so has been corrected.

### Correction to ADR-006

ADR-006 deferred source-body impulse responses as "needs a convolution path and
IR assets; larger than the rest of this arc combined." **That estimate was
wrong.** naad already ships a full convolution engine
(`naad_convolution_from_ir` / `_process_block` / an FFT partition engine), so the
path exists. The real obstacle is different: ghurni *already* models exhaust
resonance with a bandpass filter, so convolution would be a second, redundant
mechanism. The genuine question is whether to **replace** the bandpass — an
architectural change that deserves its own ADR rather than being smuggled in.

### Re-scoped

**Turbine rotor slap and multi-spool → Arc 4 (breadth).** ADR-006 flagged the
open question of whether these are a deeper turbine or new machines; the answer
is new machines. Helicopter blade slap is an impulsive phenomenon with its own
physics, and multi-spool is a jet architecture.

### Testing

`tests/spectral.tcyr` grows 29 → 41 assertions: centroid ordering by load for
both motor and engine, `tilt(0) = 1.0` exactly, NaN load never propagating, and
the diesel margin being *substantial* (>1.05×) rather than merely present.
`tests/oracle_pins.tcyr` pins the 40/10-vs-80/20 differential distinction with a
determinism control. 556 assertions across 10 suites, up from 539.

## [2.2.0] - 2026-08-28

**Arc 2 — "Depth."** Breadth stays frozen; five of the ten synths were missing
something structural about the machine they model. Recorded in
[ADR-006](docs/architecture/adr-006-acoustic-depth.md).

⚠ **This changes rendered audio.** Five goldens moved and two were *fixed* — see
below. Every claim was verified against the source before being accepted.

### Changed — mesh whine is no longer a pure sine

`gear`, `transmission` and `differential` all used a single `WAVEFORM_SINE`,
which is the one thing meshing gears never sound like. All three now use a
3-partial additive mesh (the pattern `motor` and `turbine` already used).

Gear's upper partials scale with **`brightness`** — the per-material constant
that until now only fed the resonance filter — so material finally changes
timbre:

| material | brightness | h2/h1 | h3/h1 |
|---|---|---|---|
| steel | 0.9 | 0.546 | 0.278 |
| brass | 0.7 | 0.426 | 0.219 |
| cast iron | 0.5 | 0.307 | 0.153 |
| nylon | 0.2 | 0.124 | 0.063 |

The fundamental is identical across all four, so this is a timbre change and not
a pitch change — `tests/spectral.tcyr` asserts the peak still lands at the mesh
frequency. The fundamental is clamped to **nyquist/3** so the third partial
cannot alias.

### Changed — `GH_ENGINE_HYBRID` is now actually electric

It is documented "electric-with-whine" and ran the full combustion path; the only
per-type differences were two resonance constants and a roughness factor. So the
one engine type advertised as electric was a quiet petrol engine.

The combustion loop no longer runs for HYBRID at all. In its place: a 2-partial
EM whine at `(rpm/60) × 8` poles — the relationship `motor.cyr` uses — with
amplitude driven by load, because traction motors whine louder under torque. The
exhaust and intake beds drop to 0.25; an EV still moves air but has no exhaust
note. Measured: **398.4 Hz @3000 rpm and 199.2 Hz @1500** (predicted 400/200,
within one bin), where gasoline and diesel peak at 102.3 Hz.

### Changed — turbo and supercharger are no longer the same sound

Both whined at plain shaft rate and differed *only* in spool lag, so at the same
spool speed they were spectrally identical. A turbo's centrifugal wheel has
roughly ten blades and whistles high; a Roots blower's three lobes give the low,
hard whine it is known for. Whine is now `(spool/60) × order`. Measured at
6000 rpm × ratio 2.0: **turbo 1798 Hz, supercharger 538 Hz** — a ratio of 3.34,
which is 10/3 as intended.

### Changed — chain link count is finally audible

`engagement_frequency` uses *sprocket_teeth*, so `links` was stored, clamped and
documented ("typically 100–120") while affecting **nothing but the noise seed**:
a 40-link and a 500-link chain rendered identically. A chain is a closed loop, so
link-to-link variation recurs once per lap (`engage_freq / links`); a shallow
modulation at that rate is the slow wobble a worn chain has.

### Changed — clock tick and tock differ

Every beat was identical and perfectly periodic, which is what made a clock read
as a metronome rather than a mechanism. An escapement alternates between two
pallets and the two impacts are not the same sound. Odd beats are now 0.82×
amplitude and 0.78× decay. Measured peaks: **0.205 / 0.172 / 0.216 / 0.177** — an
alternation, not a decay, and the tests assert that distinction explicitly.

### Fixed — two goldens that were blind

Both were exposed *by* this release rather than broken by it:

- **The clock golden ran for 0.5 s**, but a grandfather clock beats at 1 Hz — so
  it contained only beat 0 and **never covered a tock**. The tick/tock change did
  not move it. Widened to 3 s.
- **HYBRID had no golden at all** — the engine type whose behaviour changed most
  had nothing pinning it. Added.

### Testing

`tests/spectral.tcyr` grew 13 → 29 assertions: harmonic ratios strictly ordered
by material, the hybrid EM whine tracking RPM, gasoline and hybrid no longer
sharing a spectrum, and the turbo/blower ratio being *specifically* 10/3 rather
than merely different. `tests/oracle_pins.tcyr` pins the chain-lap audibility
(with a determinism control) and the clock alternation.

### Deferred — Arc 2 split into 2.2.0 and 2.3.0

Six of the original eleven Arc 2 items are **not** in this release, deliberately:
load→spectral tilt, diesel valvetrain content, differential ring modulation,
turbine rotor slap, and source-body impulse responses each need their own design
decision, and bundling them would have made this release unreviewable. They are
now **Arc 2b — `2.3.0` "Depth II"**.

Two items moved out of the timbral track entirely, to Arc 3: **per-component
stems** is an API change, and **differential drive/coast asymmetry** needs a
torque-direction input the API does not have. Downstream arcs renumbered
accordingly.

## [2.1.0] - 2026-08-28

**Arc 1 — "Rest State."** The first deliberate acoustic divergence from the
retired Rust oracle, and the first release since 2.0.0 that changes how ghurni
sounds. Recorded in [ADR-005](docs/architecture/adr-005-rpm-loudness-law.md).

⚠ **This changes rendered audio.** Six of eleven goldens moved; they were
updated in the same commit, each with its reason. See "What moved" below.

### The defect

ghurni's thesis is that RPM is the fundamental parameter. Measurement said
otherwise — **loudness was very nearly RPM-independent across the entire
operating range**, and three synths were non-monotonic:

| synth | @ 0 RPM | nominal | |
|---|---|---|---|
| motor | 0.184407 | 0.185256 | as loud stopped as running |
| belt_drive | 0.084913 | 0.069786 | **louder** stopped than running |
| turbine | 0.106632 | 0.251488 @8000 | 99.5% of nominal at 5% of nominal speed |
| gear | 0.026472 | 0.106961 @1500 | 94% of nominal at 3% of nominal speed |

Structural, not a bug: `gear.cyr` set `var amp = 0.3` and never varied it;
`belt_drive`'s `squeal_amp = (1 - tension) * 0.3` had no RPM term at all. These
were faithful ports — the oracle did the same — which is exactly why the fix
needed an ADR rather than a patch.

### Added — one loudness law, applied uniformly

`ghurni_rpm_gain(rpm, ref_rpm)` = `2r / (r + 1)` where `r = rpm / ref_rpm`.

Chosen for four properties, in this order: **exactly 1.0 at the reference RPM**
(so nominal audio is unchanged and the release stays reviewable), 0 at rest,
monotonic everywhere, and saturating at +6 dB so a 10× overspeed cannot produce
a 10× louder signal. Reference speeds are each mechanism's typical operating
point — engine/motor/transmission/differential/chain 3000, gear 1500, belt 2000,
turbine 8000.

**clock and forced_induction are deliberately exempt**: an escapement runs at a
fixed tick rate and is not RPM-driven, and forced_induction already scales
through `spool_rpm`, so a second gain would double-count.

### Fixed — the combustion pulse is integrated across each sample

The engine's envelope `e^(-a·t)` (a = 8·ln(10)² ≈ 42.4) decays to 1% within
about **three samples** at 7000 rpm — narrower than the sample grid resolves. So
the rendered peak depended on where the lattice fell, and at RPMs where
samples-per-cycle is an integer (`5292000/rpm` at 44.1 kHz) the lattice repeats
exactly: if no sample landed near the peak, none ever did.

| rpm | before | after |
|---|---|---|
| 6950 | 1.0388 | 0.7819 |
| **7000 (resonant)** | **0.3082** | **0.7896** |
| 7050 | 1.1127 | 0.7661 |

A 70% dropout in a notch ~50 rpm wide, at twenty RPMs between 2250 and 7000 —
audible as a hole during a sweep. Now the envelope is integrated across each
sample, `(e^(-a·lo) − e^(-a·hi)) / (a·dt)`, which is **energy-conserving**: the
integral over the cycle is invariant to lattice offset, so the notch cannot
exist. A 1000→9000 rpm sweep is smooth (0.99 → 0.68, no notches). Peaks are
lower than the old best case because that best case was an aliasing artefact.
**No measurable benchmark cost** — the extra exponential replaced a `pow` inside
the same guard.

### Fixed — NaN at the parameter boundary

`f64_clamp` **propagates** NaN where `f64_max`/`f64_min` absorb it, so every
public setter written in the oracle's idiom (`rpm.clamp(0.0, 50000.0)`) let a
NaN into synth state, where it poisoned oscillator phase and filter memory
permanently — one NaN `set_rpm` made every subsequent sample non-finite for the
life of the object. New `ghurni_finite_clamp` collapses non-finite input to the
"off" end; applied at all **18** public-parameter clamps. Measured: every NaN
entry point now renders 0/2205 non-finite samples, down from 2205/2205.

### Fixed — seed resolution unified

`turbine` folded `duct_resonance` into its noise seed with a bare `f64_to`,
keeping only whole Hz, so two turbines under 1 Hz apart shared a stream. Now
×1000, matching `belt_drive` and `forced_induction` — both fixed earlier for the
same defect. That convention is now stated once and applied everywhere.

### What moved, and what deliberately did not

The five unchanged goldens are the evidence the design did what it claimed:
**gear @1500, transmission @3000 and belt @2000 sit exactly at their reference
RPM, so their audio is bit-identical.** clock is exempt; forced_induction already
scaled. The six that moved: both engine goldens, motor @4000 (gain is 1.14
there, not 1), turbine @8000 (gain exactly 1 — it moved only because its seed
gained resolution), and differential/chain @3000, whose per-sample smoothers
converge to within an ULP of target so the gain is 0.9999999… rather than 1.

**`tests/spectral.tcyr` passed unchanged throughout**, which is the check that
this is a loudness change and not a pitch change: every peak still lands where
the RPM physics says.

### Testing

- The rest-state assertions added in 2.0.3 deliberately pinned the **wrong**
  behaviour so it could not be fixed silently. They are now the invariant:
  exact silence at rest for the six synths whose RPM floor is 0, rest under 5%
  of running for those with a floor (engine idles at 100 rpm, gear and turbine
  at 1), and monotonicity for the three that failed it.
- New groups covering the law itself, `ghurni_finite_clamp`, NaN at every entry
  point, and seed decorrelation. 509 assertions across 10 suites, up from 450.

## [2.0.4] - 2026-08-28

**Arc 0b — "Delete the Oracle."** `rust-old/`, the Rust 1.0.0 crate that served
as ghurni's parity oracle since the port, is removed from the tree.

**No API change, no audio change.** Every one of the 450 assertions stayed green
and **every golden checksum was unchanged** across the deletion — which is the
proof that the removal was purely documentary. Nothing built against the
directory; the coupling was 118 references in comments and docs.

### Removed

- `rust-old/` — 33 files, 3,934 lines (3,054 of them `src/`), 256 KB.

### Where the oracle went

It is not lost, and the citations that point at it still resolve:

| | |
|---|---|
| As `rust-old/` | tags `2.0.0` … `2.0.3` — `git show 2.0.3:rust-old/src/engine.rs` |
| As `src/*.rs` | tag `1.0.0`, the original crate layout |
| Relocation commit | `c9a0a02` |

Line citations of the form `rust-old/src/gear.rs:33` are **kept deliberately**
throughout `src/`, `tests/` and the docs. They are provenance — they record
where a pinned value came from — and they resolve against the tags above. What
changed is the framing: nothing now claims the directory is present.

### Changed — the correctness bar moved

This is the substance of the release, not the deletion itself. Until now
`CLAUDE.md` read *"Cross-check against `rust-old/` — the correctness bar is
'matches what the Rust naad-backend path did'"*. That stopped being checkable
the moment the directory went, so the bar is now the suite that 2.0.3 landed
precisely to replace it:

- **`tests/goldens.tcyr`** — rendered-audio checksums. **If a golden moves, it is
  not a patch release.** Work out *why* before touching the value; never "fix" a
  golden to make CI pass.
- **`tests/oracle_pins.tcyr`** (187 assertions) — every constant and contract the
  oracle proved, each citing its originating source line.
- **`tests/spectral.tcyr`** — rendered audio sits where the RPM physics says.

Deliberate audio changes still require an ADR and still belong in a MINOR.

> **This unblocks Arc 1 (`2.1.0` "Rest State").** While the oracle existed, every
> deliberate divergence had to argue against the project's own stated rule. The
> bar is now the goldens — which is the bar acoustic work actually wants.

### Documentation

Reframed everywhere the directory was described as present, rather than merely
cited: `CLAUDE.md` (identity, correctness bar, DO-NOT list, doc index),
`README.md`, `CONTRIBUTING.md` (prerequisites and the Parity section),
`docs/architecture/overview.md` (module tree), `adr-001`, `adr-004` (which now
records the recovery tags), `docs/development/state.md`, and
`docs/guides/testing.md` — whose suite table was also still missing the three
suites 2.0.3 added.

`docs/development/rust-old-retirement.md` is now a completed record rather than a
checklist: where the oracle went, what replaced it, and the audit trail.

`.gitignore` drops the now-meaningless `rust-old/target/` rule.

## [2.0.3] - 2026-08-27

**Arc 0 — "Pin the Oracle."** The deck-clearing patch that makes `rust-old/`
deletable and the coming audio work safe. Every behaviour the oracle currently
proves is now proved by an assertion instead.

**No public API change and no audio change.** Two guards were added at the
boundary (below); neither alters output for any valid input, and the new golden
suite proves it.

| | before | after |
|---|---|---|
| test suites | 7 | **10** |
| assertions | 224 | **450** |
| reference coverage | 49% | **66%** |
| benchmarks | 6 | **14** |
| fuzz checks | 0 (no harness) | **1631** |
| CI gates | build + test | **+ audit, deny, distlib --check, fuzz, coverage ratchet, examples RUN** |

### Added — test machinery

- **`tests/goldens.tcyr`** — rendered-audio regression goldens for all ten
  synths. This is the gate that makes ghurni's semver rule enforceable: a patch
  release may not change audio, but **2.0.1 and 2.0.2 both did and nothing
  caught it**. Verified against the real failures — reintroducing the 2.0.1
  `GHURNI_DB_SCALE` miscompile, the 2.0.2 belt-seed collapse, or a one-part-in-a-
  million gain change all fail the suite. Samples are quantized to 1e-6 before
  hashing so a different platform's libm cannot cause a false alarm, and four
  self-checks prove the hash reacts to magnitude, order and length.
- **`tests/oracle_pins.tcyr`** (166 assertions) — every value that lived only in
  `rust-old/`: all 12 preset parameter sets, the 36 per-material / per-type
  property constants, engine resonances and even-firing offsets, event
  durations, the auto-BOV trigger triple, the differential's ring/pinion
  asymmetry, the equal-power pan law, ChainDrive's sub-1 Hz silence and
  non-advancing RNG, the stereo tail contract, and the empty-ratios fallback.
  Every expected value was read from the oracle's source, never from what ghurni
  prints — a value transcribed from current output freezes today's bugs as
  "correct", which is exactly how `GHURNI_DB_SCALE` survived.
- **`tests/spectral.tcyr`** — FFT assertions that rendered audio actually sits
  at the frequency the physics predicts. Nothing checked this before: every
  audio assertion was finite / has-energy / an ordering, all of which hold for a
  synth emitting entirely the wrong pitch. Gear mesh, motor EM hum, turbine
  blade pass and differential whine each land within one 5.4 Hz bin of
  `(rpm/60) × count`, and frequency is asserted to *scale* with both rpm and
  tooth/pole/blade count.
- **`fuzz/ghurni.fcyr`** — 1631 adversarial checks over the public boundary,
  following naad's separated-sweep design (correlating an enum id with its
  numeric parameters makes the harness prove nothing — naad measured that).

### Fixed

- **The fuzz harness found a SIGSEGV on its first run.** `ghurni_mixer_add_channel`
  rejected error codes and null, but a small positive integer — a `GH_KIND_*`
  tag or a channel index passed where a synth pointer belongs — passed both
  guards and was dereferenced. Now rejected below `GHURNI_MIN_VALID_PTR` (the
  null page). This is a heuristic, not pointer validation; the contract's real
  limit is documented in SECURITY.md and the integration guide.
- **`ghurni_dcblocker_new` produced a non-finite pole for a NaN sample rate.**
  `f64_clamp` propagates NaN where `f64_max`/`f64_min` absorb it, so the filter
  and everything downstream went non-finite. A non-positive rate needed no fix —
  the oracle's expression already floors it at 0.9. `DcBlocker` was `pub(crate)`
  in Rust and unreachable from outside; Cyrius's flat namespace exposes it.

### Fixed — release machinery

- **`scripts/version-bump.sh` was Rust-era and would have corrupted this
  release.** It wrote `VERSION`, then `sed`'d a root `Cargo.toml` that does not
  exist and ran `cargo generate-lockfile`; with `set -e` it **half-bumped the
  repo and died**. Rewritten for Cyrius: validates semver, refuses a no-op bump,
  restamps the bundle, verifies the tree agrees, and prints the release checklist.
- **`.gitignore` was still the Rust crate's** and had no `/build/` — which is how
  **12 compiled ELF binaries (11 MB) came to be tracked and shipped inside every
  release tarball**, including 5 stale `build/err_*` from an old naming scheme.
  ⚠ The ignore rule is in place, but untracking them needs
  `git rm -r --cached build/`.
- **CI ran no quality gates.** Added `cyrius audit`, `cyrius deny`,
  `cyrius distlib --check` (nothing prevented `dist/ghurni.cyr` drifting from
  `src/`, and `dist/` is what consumers compile), `cyrius fuzz`, and a coverage
  ratchet. The examples are now **run**, not merely built — a demo that compiled
  and then faulted used to pass. The fuzz step guards against its own vacuity:
  `cyrius fuzz` exits 0 when it finds no harnesses, so the absence of `fuzz/` is
  now itself a failure.

### Fixed — documentation

- **README advertised a wastegate** that appears nowhere in `src/` or `dist/`.
- **`src/dsp.cyr` cited `tests/dsp.tcyr`, which does not exist** — and the
  comment shipped to consumers inside `dist/ghurni.cyr`.
- **ADR-004's serde justification was false.** It said the synth structs dropped
  deep serialization because "nothing meaningful survived the Rust
  `#[serde(skip)]`". `MixerChannel` skipped only `synth` and `scratch` —
  `name`, `gain`, `pan` and `muted` all serialized, so a Rust consumer could
  persist a whole mixer configuration. The drop is a real capability cut taken
  deliberately, not a no-op.
- **SECURITY.md claimed RPM/load were clamped to valid ranges.** They are, but
  NaN is not absorbed; that is now stated, with the workaround, and scheduled.
- **A missing `2.0.0` CHANGELOG entry** meant a re-cut of that tag shipped an
  empty release body. Written retroactively.
- The contracts that lived only in the oracle's doc comments are now in the
  source: `smooth_time_s` is **tau** (63%), not a settling time; `MechanicalEvent`
  cylinders are 0-indexed and `GearShift.from` 0 = neutral; the cross-plane V8
  offsets are uneven *on purpose* (that is the burble); the supercharger preset's
  `spool_inertia` argument is inert; `sample_position` is vestigial in three
  synths; and the clamps are the *legal* bounds, not the *typical* ones.

### Notes

- `docs/development/rust-old-retirement.md` now has **zero open items**. The
  deletion itself is 2.0.4.
- Coverage rose 49% → 65% as a side effect of the pinning suite; it is tracked
  as a CI **ratchet**, not a target. 2.0.1 shipped a 76.9×-wrong constant through
  a fully green suite — coverage is a floor, never a correctness proof.

## [2.0.2] - 2026-08-27

A P-1 audit / refactor / hardening / optimization / security sweep, plus the
repair of every Rust-era document left behind by the 2.0.0 port.

**Nothing here changes audio output.** Every functional fix is a rejection of
input that previously crashed, corrupted state, or lied about success; the two
refactors were proved bit-identical by checksumming rendered audio before and
after. Suite: **7 suites / 205 assertions** (was 6 / 135). `cyrius audit` exits
**0** for the first time.

### The two defect classes

Both come from Cyrius's single signed `i64`, and both are invisible in a
straight transliteration — the same two shapes naad 2.1.3 found:

1. **Rust `usize`/`u32`/enum guarantees erased.** Where the oracle typed a
   parameter `usize` or as an enum, a bad value is *unrepresentable*, so the
   Rust body validates nothing and a transliterated guard is only **half a
   bound**.
2. **`f64_to` truncates where Rust's `as` casts SATURATE.** Rust maps an
   over-range f64 to `usize::MAX`; `f64_to` overflows to `INT64_MIN`, which is
   neither `> MAX` nor `== 0`, so one-sided clamps let it straight through.

### Fixed — crashes

- **The mixer dereferenced a failed constructor's error code (SIGSEGV).**
  `ghurni_mixer_add_channel` stored whatever `i64` it was handed, and the tag
  dispatch then used it as a struct base pointer — confirmed under gdb faulting
  at `base + 0x90` with base `-1`. The oracle's field is
  `Option<Box<dyn Synthesizer>>`: a `Box` is always a live synth (`Engine::new`
  returns `Result`, so the caller must unwrap first) and all three use sites are
  guarded by `if let Some(synth)` (`rust-old/src/mixer.rs:101,123,156`).
  `add_channel` now rejects an error code, a null synth, and an out-of-range
  `GH_KIND_*` tag; the three dispatch loops skip an absent synth.
- **A caller-supplied `duration` could abort the process.** Every
  `*_synthesize` grew its output with `vec_push` past the stdlib's
  `VEC_CAP_MAX`, and `vec_push` calls `_vec_die()` → `exit(1)`. Above ~6087 s at
  44.1 kHz this killed the host process out of library code.
- **A desynchronised firing order aborted the process.** `set_firing_order`
  stored the *caller's* vec where Rust moved it, so a later push by the caller
  left `vec_len(firing_offsets)` larger than `misfire_flags`, and the per-sample
  loop indexed out of bounds into `_vec_die()`. The oracle is defensive at both
  spots (`.get(cyl).unwrap_or(false)`, `knock_remaining.iter_mut()`).
  `set_firing_order` and `ghurni_transmission_new` now **copy** their vec
  (restoring Rust's move semantics), and the engine's event loops are bounded by
  their own lengths.

### Fixed — silent corruption

- **`synthesize` returned an empty buffer and called it success** (CLASS 2). All
  ten one-shot functions computed `f64_to(sample_rate * duration)`; past 2^63
  that is `INT64_MIN`, the fill loop never ran, and the length-0 vec is a heap
  pointer so `ghurni_is_err` reported `GH_ERR_NONE`. New shared guard
  `ghurni_sample_count` (`src/dsp.cyr`) compares in f64 **before** the
  conversion, caps at `GHURNI_MAX_SAMPLES` (2^26 ≈ 25 min at 44.1 kHz), and
  rejects a count below 1. Wired into all ten, **before** the state-mutating
  setters — matching the oracle, which validates first.
- **Out-of-range enum ids fell through to a wrong default** (CLASS 1). All five
  enum constructors accepted any `i64`. `ghurni_forced_induction_new` was the
  sharpest: the `inertia = 0.01` default was only overridden inside the Turbo
  branch, so an unrecognised type **silently discarded the caller's
  `spool_inertia`**. Each constructor now range-checks its id.
- **`ghurni_transmission_shift_to` accepted a negative gear** (CLASS 1), setting
  `current_gear = -1` and firing the 200 ms shift transient. Rust typed the
  parameter `u32`, which made its one-sided `< ratios.len()` a complete bound.
- **Every Turbo shared one bit-identical noise stream.** The oracle seeds with
  `induction_type as u32 * 777 + drive_ratio.to_bits()`
  (`rust-old/src/forced_induction.rs:95`); the port dropped the ratio term
  entirely, collapsing the seed space to two values, so two layered turbos summed
  coherently (~+6 dB, phasey) instead of decorrelating. The seed now folds in
  `f64_to(ratio * 1000)` — the same behavioural-integer-seed convention
  `belt_drive` and `turbine` already document.

### Performance

Measured with interleaved A/B runs against the pre-fix bundle; run-to-run
variance on this machine is ±30%, so single measurements were not trusted.

- **The mixer leaked its scratch buffer on every block.** It built a fresh vec
  per channel per `process_block` and dropped the previous one; this library
  never frees. Measured: **278 MB of unreclaimable heap per 100 s of 4-channel
  audio → now 0**. The oracle reuses a grow-only buffer
  (`rust-old/src/mixer.rs:124-131`); the port now rebuilds only when the block
  size actually changes, since Cyrius vecs have no sub-slice and `process_block`
  must see a vec of exactly `len`. Also ~7% faster on the streaming path
  (1.239 ms → 1.155 ms, 4ch × 512).
- **The engine scanned its event vecs every sample even when idle.** Skipping
  the knock scan while nothing is armed is ~4% off engine synthesis
  (1.448 ms → 1.389 ms). Noise-stream consumption is unchanged — the old loop
  consumed no noise when nothing was armed either, so output is bit-identical.
- **belt_drive** hoisted `osc_set_frequency` and `belt_omega` out of the
  per-sample loop (both block-invariant; `osc_set_frequency` only validates and
  stores a field, so it cannot touch the phase). **Bit-identical**, but honestly:
  **no measurable time win**.

### Testing

- **New `tests/hardening.tcyr`** (70 assertions) pins every defect above.
  **Each assertion was mutation-checked**: the fix was reverted and the suite
  confirmed to fail. That pass caught one **vacuous test of my own** — the
  forced-induction seed test compared rendered audio, but `drive_ratio` also
  sets the compressor speed, so it passed with the defect reintroduced. It now
  pulls from the noise generator directly.
- **`GHURNI_DB_SCALE` is pinned** to its exact bit pattern and to the envelope
  value it produces. The 2.0.1 post-mortem showed the entire 135-assertion suite
  passed with that constant 76.9× wrong; that gap is now closed permanently.
- New benchmarks for the streaming 4-channel mixer path and belt_drive's block
  loop — the bench header had claimed mixer coverage it did not have.

### Documentation — the Rust-era backlog, cleared

Every one of these described the 1.x Rust crate and contradicted `CLAUDE.md`:

- **`README.md`** — sold a Rust crate (crates.io link, Rust quick start, a
  feature-flag table that does not exist, and a "~1,000× real-time" claim that
  benchmarks put at **~43×**). Rewritten against the real API.
- **`CONTRIBUTING.md`** — told contributors to run `cargo fmt/clippy/test/audit`
  and to write synthesizers "following the dual-impl pattern" with a
  `Synthesizer` trait. Rewritten around `cyrius audit`, plus the two defect
  classes above.
- **`SECURITY.md`** — the dependency table was `rust-old/Cargo.toml` verbatim
  (serde, thiserror, tracing, libm, naad "Optional"), none of which are in the
  graph. Now lists the real pinned set, and its attack-surface table reflects
  the guards this release actually added, with the known limitations stated.
- **`docs/architecture/overview.md`** — listed 20 `.rs` files under a
  `ghurni/src/` header, including the deliberately-unported `math.rs`/`rng.rs`,
  and documented a "Dual Code Paths" backend that does not exist.
- **`docs/architecture/adr-001-naad-backend.md`** — status `Accepted`, specifying
  naad as *optional* behind a feature flag with a libm/PCG32 fallback. Now marked
  **Superseded by ADR-004**, retained as history.
- **`docs/architecture/adr-002-scope-boundaries.md`** — promised consumers a
  `Synthesizer` trait; corrected to the `(GH_KIND_*, pointer)` tag dispatch.
- **`docs/development/integration-guide.md`** — all five code blocks were Rust.
  Rewritten in Cyrius, error handling first.
- **`docs/guides/testing.md`** — documented `cargo test` and a no-naad fallback
  path that cannot exist. Rewritten around the real gates, with the
  "a vacuous test is worse than no test" rules this sweep learned the hard way.
- **`docs/development/roadmap.md`** — planned `cargo-fuzz`, rayon and portable
  SIMD. Re-scoped to what the toolchain provides.

### Also

- Wrapped the 7 over-120-character lines that `cyrius lint` had always flagged,
  and documented the 7 public functions `cyrius doc --check` had always flagged
  (the logging wrappers, `main`, `ghurni_synth_set_rpm`). Both were pre-existing;
  with them fixed `cyrius audit` exits 0. The line wrapping was verified
  bit-identical by checksum.
- New helper `ghurni_vec_copy` (`src/error.cyr`) for restoring the oracle's
  move semantics at vec-taking boundaries.

### Port completion — items `rust-old/` still held alone

A module-by-module sweep of `rust-old/` against the port, to clear the oracle
for deletion. **83/83** portable public functions, 7/7 enums (29 variants),
40/40 trait accessors, 44/44 integration tests and 5/5 examples are ported, and
every constant, clamp bound, frequency formula and envelope shape was compared
with **zero numeric mismatches**. Four things were genuinely still missing:

- **`belt_drive`'s noise seed dropped its tension term** — the same defect
  class as forced_induction's, and unfixed. Tension is clamped to 0..1, so
  `f64_to(tens)` truncated to 0 for every tension below 1.0: every belt of a
  given integer diameter shared one bit-identical pink-noise realisation, and
  the documented slack-vs-tight layering summed perfectly correlated flap noise
  (~+6 dB and phasey) where the oracle decorrelated it. Now scaled ×1000 to
  match `forced_induction`. ⚠ **This changes belt_drive audio output**, toward
  the oracle's intent.
- **`ghurni_synth_rpm` / `ghurni_synth_sample_rate` added.** The tag dispatch
  covered only 2 of the `Synthesizer` trait's 4 methods
  (`rust-old/src/traits.rs:17,20`), so a consumer holding a heterogeneous
  `(GH_KIND_*, pointer)` collection could not read RPM or sample rate
  generically — the exact `Vec<Box<dyn Synthesizer>>` shape the oracle's
  `test_synthesizer_trait_dispatch` exercised.
- **`ghurni_err_from_name` added.** `GhurniError` was the only public enum with
  just the forward half, breaking CLAUDE.md's `_name`/`_from_name` rule, though
  the oracle derived `Deserialize` on it and round-tripped it.
- **`ghurni_fmod`'s doc comment was wrong, and dangerously so.** It claimed the
  operands are non-negative. `engine.cyr` passes a **negative** dividend on
  every sample for every cylinder whose firing offset exceeds the current crank
  angle — i.e. most cylinders, most of the time — and the floored behaviour is
  what makes that correct. The oracle spells the negative-safe idiom out by hand
  (`((a % m) + m) % m`); the port collapses it to one `ghurni_fmod` call. A
  "simplification" to a truncated remainder would silently drop most firing
  events on every multi-cylinder engine, and the one existing assertion
  (`370 mod 360`) would not have noticed. Four negative-dividend assertions now
  pin it.

Also recorded, not changed: `GHURNI_DB_SCALE`'s comment now states that the
oracle *divides* by `LOG10_E` where an exp→dB conversion would multiply, making
the naad decay 5.30× steeper than the `exp(-8t)` its own fallback arm used. That
asymmetry is the oracle's quirk, reproduced deliberately — without the note it
reads as a bug worth "fixing", which would rewrite every engine, gear and clock
envelope. And `belt_drive`'s RPM smoother is now documented as deliberately
inert (the oracle discards it with `let _smooth = ...` and uses raw RPM).

New: [`docs/development/rust-old-retirement.md`](docs/development/rust-old-retirement.md)
— the deletion checklist. `rust-old/` is **not yet clear to remove**: a body of
knowledge still lives only there (all 12 preset parameter sets, 32 per-material
property constants, the auto-BOV trigger triple, the differential's ring/pinion
asymmetry, the pan law's channel assignment), two claims in `state.md` are
actively wrong and become uncheckable once it goes, and 4 of the oracle's 10
benchmarks are unported.

### Known — still open

- **Allocation failure is unhandled.** No `alloc()` result is null-checked
  anywhere in the port, and no sibling library checks either; the contract wants
  deciding ecosystem-wide rather than patching here alone.
- **Presized output buffers.** `*_synthesize` still grows one `vec_push` at a
  time (~2× heap waste). The stdlib has no `vec_with_capacity`; this wants an
  upstream `vec` API, not a reach into vec internals.
- **Resonant-RPM combustion amplitude** is characterised but deliberately NOT
  changed — the fix would alter audio output and needs its own ADR. See
  `docs/development/state.md`.
- No fuzz harness (`cyrius fuzz` runs `fuzz/*.fcyr`; ghurni has none), and CI
  still does not run `audit`/`deny`.

## [2.0.1] - 2026-08-27

Toolchain and dependency refresh. **ghurni's public API is unchanged** — the
naad renames below are internal to ghurni's own call sites. Audio output *does*
change for gear / clock / engine, but only because the toolchain bump repairs a
silently miscompiled constant (see **Fixed**); the change moves output toward
`rust-old/` parity, not away from it.

### Changed

- **Toolchain**: cyrius `6.4.2` → `6.5.35`.
- **Dependencies** bumped to the coherent set naad 2.2.1 itself pins:

  | dep | from | to |
  |-----|------|----|
  | naad | 2.1.0 | 2.2.1 |
  | hisab | 2.6.7 | 2.11.2 |
  | goonj | 2.0.0 | 2.0.4 |
  | sakshi | 2.4.3 | 2.4.11 |

  naad 2.2.1 pins hisab 2.11.2 + goonj 2.0.4; goonj 2.0.4 pins hisab 2.11.2;
  hisab 2.11.2 pins sakshi 2.4.11 — so the vendored bundles are mutually
  consistent rather than merely individually latest.
- **Vendored `lib/` bundles refreshed.** This is the coordinated consumer
  refresh naad 2.2.0 called for; ghurni was one of the five named copies.
- **Migrated onto naad's namespace wave** (naad 2.1.3 + 2.2.0 renamed bare
  top-level symbols to escape Cyrius's flat distlib namespace). Values and
  behaviour are unchanged — these are pure renames:

  ```
  FILTER_BANDPASS  -> NAAD_FILTER_BANDPASS   (10 call sites)
  db_to_amplitude  -> naad_db_to_amplitude   ( 4 call sites)
  ```

  `naad_db_to_amplitude` is body-identical to the old `db_to_amplitude`; it is
  *not* the separate approximate `db_to_amplitude_lut`.
- `dist/ghurni.cyr` regenerated (2,904 lines, v2.0.1).

### Fixed — `GHURNI_DB_SCALE` was silently miscompiled (audible)

⚠ **This changes gear / clock / engine audio output**, in the direction of
`rust-old/` parity. It is a toolchain fix, not a naad one.

`src/error.cyr` declared `GHURNI_DB_SCALE = 46.051701859880914` (20 / LOG10_E).
Cyrius **≤ 6.5.27** packed a decimal float literal as a 32/32 rational,
`(denom << 32) | (numer & 0xFFFFFFFF)`; past ~9 fractional digits *both* fields
overflowed and the literal **compiled clean to a different number** — here
`0.598756873065743`, 76.9× too small. Fixed upstream in **cyrius 6.5.28**,
which this release's 6.4.2 → 6.5.35 bump crosses.

The constant is a live per-sample audio value, not a diagnostic. It feeds
`naad_db_to_amplitude(-x * GHURNI_DB_SCALE)` = `10^(-x·S/20)` at four sites —
`gear.cyr:196` (mesh ring), `clock.cyr:203` / `clock.cyr:207` (tick body ring),
`engine.cyr:312` (combustion pulse). At `x = 1` the envelope was **0.9334**
(essentially undamped) where it should be **0.00498**: a 187× difference, so the
ring/pulse decay shaping was effectively absent.

Scope — this is a property of the **compiling** toolchain, not of the shipped
source. `dist/ghurni.cyr` always carried the correct decimal *text*, so anyone
who compiled it with cyrius ≥ 6.5.28 already had the right value and has nothing
to regenerate. Affected artifacts are those built by cyrius ≤ 6.5.27, which
includes ghurni's own committed `build/*` binaries at 2.0.0. A consumer still on
an older toolchain pin should regenerate any stored reference renders.

`GHURNI_DB_SCALE` is now stored as the IEEE-754 bit pattern
`0x4047069E2AA2AA5B` — the idiom `GHURNI_EPSILON` / `GHURNI_POS_INF` /
`GHURNI_NEG_INF` in the same file already use — so the value cannot be re-broken
by a consumer compiling the bundle on an older toolchain. It was the only
decimal float literal past the threshold anywhere in the link unit (ghurni
sources, all four dep bundles, and the stdlib leaves were swept; every other hit
is a comment beside a hex pattern).

No test caught this in either direction: the suite asserts finiteness, non-zero
energy and one relative energy ordering, all of which hold for both values.

### Verified

- Old-vs-new top-level symbol diff across all four refreshed bundles,
  intersected against every identifier ghurni references: **zero** remaining
  references to a removed symbol.
- `cyrius build` · `cyrius test` (6 suites, 135 assertions + 6 from the smoke
  entry, 0 failures) · `cyrius bench` · all 5 `docs/examples/*.cyr` build and run.

## [2.0.0] - 2026-07-04

**The Cyrius port.** ghurni is rewritten from Rust to [Cyrius](https://github.com/MacCracken/cyrius)
for AGNOS, alongside its sibling libraries. The Rust crate (1.0.0) is preserved
at `rust-old/` as the parity oracle. See
[ADR-004](docs/architecture/adr-004-cyrius-port.md).

*(This entry was written retroactively in 2.0.3. The 2.0.0 tag shipped without
one, so `release.yml`'s changelog extraction produced an empty release body.)*

### Changed — the port

- **naad is the only backend.** The Rust crate was feature-gated: a default
  `naad-backend` path and a fallback using a local PCG32 (`rng.rs`) plus libm
  wrappers (`math.rs`). AGNOS always ships naad, so only the naad path is
  ported — 18 of the oracle's 20 modules. `rng.rs`, `math.rs` and every
  per-synth fallback loop are dropped, and naad's `NoiseGenerator` owns all
  stochastic content. [ADR-001](docs/architecture/adr-001-naad-backend.md),
  which specified the dual path, is superseded.
- **f32 → f64 throughout.** naad and hisab are f64-only, so the widening is
  forced. It is a precision improvement but a real behavioural difference in a
  few places; the divergence list lives in `docs/development/state.md`.
- **Integer error codes replace `GhurniError`.** Cyrius has no
  `Result<T, String>`. Fallible functions return a heap pointer on success or a
  negative `GH_ERR_*` code, distinguished by `ghurni_is_err`.
- **Tag dispatch replaces trait objects.** Cyrius has no vtables, so
  `Box<dyn Synthesizer>` becomes a `(GH_KIND_*, pointer)` pair plus a
  hand-written switch in `mixer.cyr` — the explicit equivalent of the trait's
  vtable.
- **Serde parity where it is meaningful.** Public enums map to `GH_<ENUM>_*`
  integers with `name` / `from_name` helpers using serde's externally-tagged
  variant names. POD structs (`GhDcBlocker`, `GhSmoothedParam`, `GhEvent`) get
  `#derive(Serialize)`. Deep serialization of the synth structs is dropped.
- **All symbols are `ghurni_` / `GHURNI_` / `Gh`-prefixed** so the distlib
  bundle coexists with naad, hisab, goonj and sakshi in one flat namespace.

### Ported

All ten synthesizers (engine, gear, motor, turbine, clock, transmission,
differential, forced induction, belt drive, chain drive), the mixer, the twelve
presets, the L0 foundations (error, logging, dsp, smooth, event, traits), all 44
Rust integration tests reproduced as behavioural-parity `.tcyr` suites, all five
examples, and the benchmark harness.

## [1.0.0] - 2026-03-28

### Changed

- **Breaking**: All constructors now take `sample_rate: f32` and return `Result<Self>`
- **Breaking**: `synthesize()` methods no longer take `sample_rate` (stored in struct)
- Replaced hand-rolled DSP with naad primitives (oscillators, filters, noise generators, additive synthesis)
- Engine exhaust uses `BiquadFilter` bandpass for resonance shaping
- Motor EM hum uses `AdditiveSynth` (3 partials) instead of manual sin loops
- Turbine blade pass uses `AdditiveSynth` (2 partials), duct uses `Oscillator`
- Gear resonance uses `BiquadFilter` for material coloring
- Clock tick uses `BiquadFilter` for body resonance

### Added

- **`Synthesizer` trait** — common interface (`process_block`, `set_rpm`, `rpm`, `sample_rate`) enabling generic composition, mixers, and wrappers. Implemented by all synthesizer types.
- **`MechanicalMixer`** — multi-component mixer with per-channel gain, pan, mute. Supports `process_block` (mono) and `process_block_stereo` (equal-power pan law).
- **`MechanicalEvent` enum** — discrete event triggers: Backfire, Misfire, Knock, Stall, RevLimiterHit, GearShift, Startup, Shutdown.
- **`SmoothedParam`** — one-pole exponential parameter smoother for click-free RPM/load transitions.
- **`DcBlocker`** — one-pole highpass DC blocker applied to all synthesis output.
- **Engine enhancements**:
  - Multi-cylinder firing order — per-cylinder crank-angle offsets (V8 burble vs inline-4 drone)
  - `set_firing_order()` for custom firing patterns (e.g., cross-plane V8)
  - Intake manifold Helmholtz resonance — separate BiquadFilter path
  - Deceleration crackle/pop — stochastic impulses on sharp load drop at high RPM
  - Load-dependent timbre — roughness, harmonic content scale with load
  - `trigger_event()` for backfire, misfire, knock events
  - Parameter smoothing on RPM and load
- **New synthesizer types**:
  - `ForcedInduction` — turbocharger (spool lag, wastegate) and supercharger (direct drive) with blow-off valve burst
  - `Transmission` — gear mesh at current ratio, synchronizer whine during shifts, `shift_to()` method
  - `Differential` — hypoid gear whine with housing resonance
  - `ChainDrive` — periodic link engagement rattle on sprocket teeth
  - `BeltDrive` — friction squeal and belt flap with tension control
- **Preset system** (`presets` module) — shipped factory presets: `v8_muscle_car`, `inline4_economy`, `diesel_truck`, `motorcycle_single`, `electric_vehicle`, `turbocharger`, `supercharger`, `manual_5speed`, `manual_6speed`, `steel_spur_gear`, `industrial_turbine`, `propeller`
- `naad-backend` feature flag (default on) — enables naad DSP primitives
- `process_block(&mut self, output: &mut [f32])` streaming API on all synthesizers
- Real-time parameter setters: `set_rpm()`, `set_load()`, `set_tension()`, `shift_to()`
- `sample_position` tracking for seamless streaming across `process_block()` calls
- `ComputationError` variant on `GhurniError`
- `dsp` module with `DcBlocker`, `validate_sample_rate`, `validate_duration`
- Fallback path when `naad-backend` is disabled (original math.rs + rng.rs)
- 44 integration tests: all types, events, presets, mixer, trait dispatch, parameter sweeps, continuity, serde roundtrips
- Benchmarks: block size sweep (64-4096), mixer, turbocharger, transmission

### Removed

- Direct `hisab` dependency (unused; naad depends on it transitively)

## [0.1.0] - 2026-03-27

### Added

- Initial scaffold of the ghurni crate
- **Engine**: 4 types (Gasoline, Diesel, TwoStroke, Hybrid) with combustion pulses, exhaust resonance, mechanical noise. RPM-driven firing frequency with cylinder count
- **Gear**: 4 materials (Steel, CastIron, Brass, Nylon) with tooth mesh frequency, resonant ringing, material-specific decay and brightness
- **Motor**: 4 types (DcBrushed, AcInduction, Brushless, Servo) with electromagnetic hum harmonics, commutator/bearing noise, pole-count-driven frequency
- **Turbine**: Blade pass frequency synthesis with harmonic content, whoosh noise, optional duct resonance
- **Clock**: 4 types (Wristwatch, WallClock, GrandfatherClock, PocketWatch) with escapement tick, resonant decay, type-specific frequency and amplitude
- `GhurniError` with serde roundtrip
- PCG32 PRNG for stochastic mechanical noise
- Integration tests: all engine/gear/motor/clock types, firing/mesh frequency verification, energy comparison, serde roundtrips
- Criterion benchmarks: V8 gasoline, diesel 6-cyl, steel gear, brushless motor, turbine, wristwatch
- `no_std` support via `libm` + `alloc`
- Strict `deny.toml` matching hisab production patterns
- Send/Sync compile-time assertions on all public types
