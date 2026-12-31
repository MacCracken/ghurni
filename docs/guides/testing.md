# Testing Guide

## Running

```sh
cyrius test                  # every tests/*.tcyr suite + the [build] entry
cyrius test tests/engine.tcyr    # one suite
cyrius bench                 # benches/*.bcyr
cyrius coverage              # reference coverage of src/
cyrius audit                 # fmt + lint + docs + tests + bench (the CI gate)
```

`cyrius audit` must exit 0 before a release. It is the same gate naad's CI
enforces.

The suites also build with `cyrius build --aarch64` and `cyrius build --agnos`. CI runs
neither, so run both before a release: aarch64 under `qemu-aarch64`, agnos on its kernel or
under mirshi. A syscall number or argument list written for Linux means something else on
agnos, so give a suite that needs one an arm of its own under `#ifdef CYRIUS_TARGET_AGNOS`.

## Suite Layout

Each `tests/*.tcyr` file includes the `src/*.cyr` modules it needs directly
(not the `dist/` bundle), defines its own small audio helpers, and ends with
`assert_summary()`.

| Suite | Covers |
|-------|--------|
| `foundations` | error codes/helpers, validation, DcBlocker, SmoothedParam, MechanicalEvent + serde |
| `engine` | all engine types, firing frequency, custom firing order, events, decel pop, load ordering, param sweep, EngineType serde |
| `synths` | gear / motor / turbine / clock / transmission / differential / forced_induction / belt / chain |
| `serde` | EngineType / GearMaterial / MotorType / ClockType / InductionType roundtrips + GhurniError name mapping |
| `mixer` | mono / stereo / mute, tag dispatch, process-block continuity, presets |
| `smoke_all` | full-unit integration: every synth + mixer + preset produce finite audio |
| `hardening` | the P-1 regression suite — every defect fixed in 2.0.2, plus bit-identical block-size independence for all ten synths and hostile input on the engine resonance setters |
| `oracle_pins` | every constant and contract the retired Rust oracle used to prove, each citing its source line; extended each release with the behaviour that release made real |
| `goldens` | rendered-audio checksums — the gate that makes "a patch may not change audio" enforceable |
| `sweep_2_7_2` | every defect the 2.7.2 P(-1) sweep repaired, each shown to fail on 2.7.1 |
| `mixer_contract` | mixer output compared bit for bit against the synths rendered alone |
| `recovery` | a bad value (NaN rpm, load, tension) must not silence a synth for life |
| `names_events` | every enum's wire name both ways, the GH_EVENT_* values, event constructors |
| `boundaries` | each constructor's error code, over-long synthesize, both ends of every clamp |
| `spectral` | FFT assertions that audio lands where the RPM physics says — peak frequencies, load brightening for every load-taking synth, and the exhaust duct's odd-harmonic series and boom depth |
| `continuity` | ADR-012 (2.8.0): no synth's audio depends on its `sample_position`; the crank and ring track a replica integral of the speed; tick counts through a ramp and tick length at any rate; whole-firing misfires; ramps across block edges; every synth at every rate from 1 Hz; 0 bytes per block |
| `alloc_refused` | replaces the stdlib `alloc` (cycc keeps the last definition) and refuses exactly the noise generator's request in each constructor, located by its logged allocation pattern; and refuses a one-shot's output buffer in a child process, which must get an error, and `ghurni_zeros`'s own, which must stop (left out, with a note, where agnos has no `fork`, as under mirshi 1.14.0) |
| `allocation` | no result depends on what fresh memory holds: every synth, the mixer, the events and the JSON pairs give the same bits in an `alloc_push` scope full of stale bytes as on the global heap; a one-shot allocates its output once, at its length; a mixer built before a scope allocates nothing in it once every channel has played |
| `allocator` | the `_a` forms (ADR-013): the bits of the forms without `_a` out of an `Allocator` full of stale bytes, nothing from `alloc()`, an error for every request refused, and naad's parts as naad builds them |

## Writing Assertions That Are Worth Having

**A vacuous test is worse than no test, because it makes the gap invisible.**
ghurni has shipped proof of this: `GHURNI_DB_SCALE` was wrong by a factor of
76.9 for the whole of 2.0.0, flattening the gear / clock / engine decay
envelopes — and all 135 assertions passed, because every audio assertion was
`audio_all_finite` / `audio_has_energy` / an energy ordering, and all three hold
for both the right and the wrong value.

So:

**And a test can be non-vacuous and still measure the wrong thing.** ADR-009 set
a numeric gate for reopening the stems question: the exhaust path must carry
>25% of the energy with positive firing-period autocorrelation. Both halves were
real measurements, neither could pass by accident, and the gate was still
worthless — because a **literal wire** routing combustion into the exhaust term,
with no delay, no filter and no resonance, scores 66.12% and +0.743. It measured
*routing*, not whether a duct existed. What replaced it in `spectral` are two
assertions that were checked to **fail against the previous release**: the
odd-harmonic series a bandpass cannot produce, and a boom depth with its bar set
*between* the two implementations (1.318 vs 1.937) rather than at a value both
clear.

So the check on a new assertion is not only "can this fail?" but **"does it fail
for the thing I am claiming?"** Run it against the code from before the change.
If it passes there, it is measuring something else.

- **Assert exact values wherever the arithmetic is exact.** Firing frequency is
  `cylinders * rpm / 120` for a 4-stroke — a 4-cylinder at 3000 RPM is exactly
  100 Hz, not "approximately". Pick fixtures that make values exact: sample
  rates and RPMs that give whole-number periods, dyadic coefficients, short
  tables.
- **Derive the expected value from first principles or from the oracle, never
  from what ghurni prints.** A value transcribed from current output freezes
  whatever bug is there today as "correct" — the worst possible outcome. The
  Rust oracle was retired in 2.0.4 but is still readable in git history
  (`git show 2.0.3:rust-old/src/gear.rs`), and `tests/oracle_pins.tcyr` already
  carries the values it proved, each citing its source line.
- **Prefer structural facts over audio predicates**: error codes, buffer
  lengths, gear indices, "this call no longer aborts the process", "these two
  noise streams differ". They fail loudly and for one reason.
- **Guard against `0 == 0`.** If a loop compares two buffers, first assert the
  reference actually contains signal. Several assertions in `hardening.tcyr`
  exist only to prove another assertion is not vacuous.
- **Isolate what you claim to test.** The first version of the
  forced-induction seed test compared rendered audio from two drive ratios — but
  drive ratio also sets the compressor speed, so the audio differed even with
  the seed defect reintroduced. It had to pull from the noise generator directly.

**Compare floats as floats.** `assert_gt` and `assert_lt` compare raw i64s, so on an
f64 a NaN passes whichever its sign bit favours: a STALL rendering 44,100 NaN samples
passed "STALL kills the engine" until 2.7.2. Use `assert_f_gt` / `assert_f_lt`, or
`assert_eq(f64_lt(a, b), 1, ...)`.

**A refusal is not proof that nothing was read.** An overrun can still end in a
refusal. To prove a parser stops at the NUL, put the input against an unmapped page,
as `tests/sweep_2_7_2.tcyr` does.

## Mutation-Check Every New Assertion

Before a fix ships, revert it and confirm the new test **fails**. A test that
passes both with and without the fix is pinning nothing. Every assertion in
`tests/hardening.tcyr` was verified this way — the mutation pass is what caught
the vacuous seed test described above.

```sh
# revert the guard in src/…, then:
cyrius test tests/hardening.tcyr    # must FAIL
# restore it, then:
cyrius test tests/hardening.tcyr    # must PASS
```

## Verifying a Refactor Changed No Audio

For any edit to a synthesis path that is supposed to be behaviour-preserving
(hoisting a block-invariant, extracting a subexpression, wrapping a long line),
prove it rather than reasoning about it: build the bundle before and after, run
the same fixture through both, and compare a checksum over every sample. The
2.0.2 sweep did this for the belt-drive hoist and for the engine/clock line
wrapping; both came back bit-identical.

## Coverage

```sh
cyrius coverage
```

Reports reference coverage of `src/` — a floor, not a correctness proof. A
function being referenced by a test says nothing about whether the assertion
around it is meaningful; read the section above before treating a percentage as
progress.

## Benchmarks

```sh
cyrius bench
```

`benches/ghurni.bcyr` has 14 entries: the per-sample primitives (DC blocker,
smoother), one-shot synthesis for all the major synths, the **streaming**
4-channel mixer path a real audio callback uses, belt-drive's block loop, and a
64 / 512 / 4096 block-size sweep.

Never claim a performance improvement without a measurement, and interleave the
A/B runs — run-to-run variance on the per-sample benchmarks is comfortably
±30%, enough to invent or hide a small win if you measure once each.
