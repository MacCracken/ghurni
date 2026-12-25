# ADR-004: Port ghurni from Rust to Cyrius

**Status**: Accepted
**Date**: 2026-07-04
**Context**: ghurni is being ported to the Cyrius language for AGNOS, alongside
its sibling libraries (naad, prani, svara, …). The Rust crate (1.0.0) is
preserved at `rust-old/` as the parity oracle.

**Oracle retired in 2.0.4.** It had served its purpose: everything it proved is
now pinned by `tests/oracle_pins.tcyr`, `tests/goldens.tcyr` and
`tests/spectral.tcyr` (see `docs/development/rust-old-retirement.md`). It remains
recoverable from git — `git show 2.0.3:rust-old/src/engine.rs` for the relocated
copy present in tags `2.0.0`–`2.0.3`, or tag `1.0.0` where the same crate lives
at `src/*.rs`. The relocation commit is `c9a0a02`. Citations of the form
`rust-old/src/gear.rs:33` throughout the source and tests still resolve against
those tags and are kept deliberately as provenance.

## Decision

Port the **naad-backend path only**, to f64, with integer error codes and
tag-based synth dispatch, mirroring the conventions of the already-ported
siblings (naad, prani). Bump to **2.0.0** on full parity.

## Rationale & consequences

1. **naad is the only backend.** The Rust crate was feature-gated: a default
   `naad-backend` path and a fallback that used a local PCG32 (`rng.rs`) + libm
   wrappers (`math.rs`). Since AGNOS always ships naad, only the naad path is
   ported; `rng.rs` / `math.rs` and every per-synth fallback loop are dropped.
   naad's `NoiseGenerator` owns the stochastic content.

2. **f32 → f64 throughout.** naad and hisab are f64-only, so widening is forced
   and is a precision improvement. Decimal float literals lex to f64 bit
   patterns; the `f64_*` builtins do the arithmetic. The Rust tests asserted
   *behaviour* (finite output, non-zero energy, energy ordering, frequency
   math) rather than exact samples, so parity is preserved without bit-exactness.

3. **Integer error codes**, not the stdlib's `Result`; the `GhurniError`
   enum becomes negative `GH_ERR_*` codes. Fallible functions return a heap
   pointer (success) or a negative code (failure), distinguished by
   `ghurni_is_err`. naad's own constructors follow the same convention, so a
   failed `filter_biquad_new` is caught and mapped to `GH_ERR_SYNTHESIS_FAILED`
   (ports the Rust `.map_err(GhurniError::SynthesisFailed)`).

4. **Tag dispatch, not trait objects.** Cyrius had no vtables or dynamic dispatch
   (Cyrius ADR-004: method dispatch is convention-based and compile-time). The
   Rust `Box<dyn Synthesizer>` (mixer channels + the heterogeneous dispatch test)
   is replaced by a `(GH_KIND_*, pointer)` pair and a hand-written tag-dispatch
   switch (`ghurni_synth_process_block` / `_set_rpm` in `mixer.cyr`). This is the
   explicit equivalent of the trait's vtable.

   *Since then:* the switch became one table in 2.8.0, and cyrius 6.7.8 added checked
   trait objects (`dyn`). The pair stays: it is the mixer's public API.

5. **Serde parity where it is meaningful.** Public enums map to `GH_<ENUM>_*`
   integers with `name`/`from_name` helpers that use serde's externally-tagged
   variant names — so the enum roundtrip tests port directly. POD structs
   (DcBlocker, SmoothedParam, MechanicalEvent) get `#derive(Serialize)` (hand-written
   codecs since 2.7.2). Deep
   serialization of the synth structs is **dropped** — they hold opaque naad
   backend pointers, which cannot be serialized and would have to be rebuilt on
   load regardless.

   ⚠ **Correction (2.0.3).** An earlier revision of this item justified the drop
   with "the Rust already `#[serde(skip)]`ped the live backend + scratch fields,
   so deep serialization carried no meaningful state". That is **false**, and it
   understated what was given up. `MixerChannel` skipped only `synth` and
   `scratch` (`rust-old/src/mixer.rs:24,27`) — `name`, `gain`, `pan` and `muted`
   all serialized, and `MechanicalMixer` serialized `channels` + `master_gain`,
   so a Rust consumer could persist a whole mixer configuration as a reloadable
   template. Transmission, Differential and ForcedInduction round-tripped their
   live DSP state too. Dropping all of this is a real capability cut, taken
   deliberately because rebuilding naad objects on load is the harder half and
   no consumer has asked for it — not a no-op. If a consumer does ask, the
   config-only half (names, gains, pans, mutes, ratios) is the tractable part.

## Notes for future edits

- Document fields in a comment block above the struct. (An inline `#` comment inside a
  `struct { }` body broke the parser when the port was written. It parses today.)
- All ghurni symbols are `ghurni_` / `GHURNI_` / `Gh`-prefixed so the distlib
  bundle coexists with naad's flat namespace.
- The correctness bar is now `tests/` (goldens + oracle_pins + spectral), not the
  retired oracle; diverge only with a new ADR.
