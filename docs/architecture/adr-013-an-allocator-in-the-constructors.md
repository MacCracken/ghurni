# ADR-013: Constructors take an Allocator, and a refusal is an error

**Status**: Accepted (replaces the decision of [ADR-011](adr-011-allocation-failure.md) for
constructors, one-shots and the mixer)
**Date**: 2026-12-31
**Release**: 2.8.2

## Context

ghurni never frees, and took all its memory from `alloc()`, which keeps it until the program
ends. A game builds a synth for every engine that somebody comes near to. kiran led `alloc()`
into an arena for each sound with `alloc_push` and gave the arena back at the end of it. But
`alloc_push` refuses for good once the program has started a thread, by the stdlib's design,
and kiran has a job pool. It filed
[`constructors-that-take-an-allocator`](../development/issues/2026-12-30-constructors-that-take-an-allocator.md).

Two things stood in the way:

- **A synth is made of naad's parts**, and naad's constructors only know `alloc()`. ghurni is
  pinned to naad 2.3.6, and a naad that has such forms doesn't exist yet.
- **ADR-011 ends the process on a refused allocation**, because nobody could act on it and no
  test could reach it. An arena of one sound's size runs out as a matter of course.

## Decision

**Every constructor has a form `..._a(al, ...)` that takes all it needs from the Allocator `al`,
as the stdlib, hisab, shabda and shravan name theirs.** The form without `_a` calls it with
`default_alloc()`.

- The ten synths, the twelve presets, `ghurni_mixer_new`, `ghurni_smooth_new`,
  `ghurni_dcblocker_new`, `ghurni_additive_new`, `ghurni_event_new`, and the helpers
  `ghurni_zeros`, `ghurni_vec_copy` and `ghurni_engine_compute_even_firing`.
- **What is allocated later comes from the same one.** A synth keeps its Allocator in a new last
  field, and its one-shots take their output from it. A mixer's channels, the copies of their
  names and their buffers come from the mixer's. A synth in a channel keeps to its own.
- `alloc_push` works as before, since `default_alloc()` follows it.

**ghurni builds naad's parts itself**: a noise generator, a filter, an oscillator, an LFO, a
delay line and an additive synth, field for field as naad 2.3.6 does. `tests/allocator.tcyr`
holds each to what naad's own constructor makes, word for word, at every type and at refused
arguments, so a naad that adds a field or changes a value fails there when the pin moves. naad
has an issue for forms of its own (`2026-12-31-constructors-that-take-an-allocator`). With
those, the copies go.

**A refused allocation is `GH_ERR_SYNTHESIS_FAILED`** from every synth constructor, preset,
one-shot, `ghurni_mixer_add_channel` and `ghurni_mixer_process_block`, with or without `_a`.
It is the code they already gave for a part that naad could not make. Seven functions never had a
code to give (`ghurni_smooth_new`, `ghurni_dcblocker_new`, `ghurni_event_new`,
`ghurni_mixer_new`, `ghurni_zeros`, `ghurni_vec_copy`, and the firing order). Without `_a` they
still end the process, as ADR-011 has it. Their `_a` forms report it.

## Consequences

- **Positive**: a program can give a synth's memory back, with threads or without. A thousand
  diesel engines built in one arena leave nothing on the global heap.
- **Positive**: heap exhaustion can be survived, where ADR-011 ended the process.
- **Positive**: no sample changes. 2,110,560 samples of every kind, every preset and the mixer
  are the same bits as 2.8.1's.
- **Negative**: a second copy of six naad constructors, until naad has its own forms.
- **Negative**: nothing is freed one by one, and a constructor that fails half way leaves what
  it had taken. The memory comes back with the reset of the Allocator. An arena is what this is
  for. One that only frees block by block keeps everything.
- **Negative**: a new public name in a patch release, which the roadmap's contract forbids. The
  maintainer releases every repair that kiran asked for as a patch (2026-12-30).
- **Neutral**: the JSON loaders still take their 24 bytes from `alloc()`.

## Alternatives considered

- **Wait for naad.** Its pin would have to move here first, and kiran's games keep every sound
  until then.
- **A global that holds the current Allocator.** Two threads that build at once would share it,
  which is what stops `alloc_push`.
- **An Allocator argument on `synthesize`.** The caller would have to name again what the synth
  already knows, on ten functions. Whoever wants the samples elsewhere can fill a vec of their
  own with `process_block`.
- **An error code of its own for a refusal.** `GhurniError` has three, with names that travel
  through JSON, and constructors already gave this one for a refused noise generator.
