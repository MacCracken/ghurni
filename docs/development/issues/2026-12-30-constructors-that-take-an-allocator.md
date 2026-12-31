# Memory that can be given back: constructors that take an Allocator

**Status:** repaired in 2.8.2, 2026-12-31 (see *Repaired* at the end).
**Placement:** 2.8.2. garjan has the same on its roadmap for 3.0.0 ("Allocator ownership in the API").
**Discovered:** 2026-12-30, sound in kiran (phase 7.1).
**Severity:** Medium for a program that runs for hours and has threads.
**Affects:** ghurni 2.8.1 (tag `2.8.1`, also `main`).
**Needed by:** kiran 2.0.0. It has a stand-in (`src/mix.cyr`, `_kiran_heap_open`, `UPSTREAM(L33)`).

## Summary

A synth is built for every engine, motor and gear that somebody comes near to. All of it comes from `alloc()`, which keeps everything until the program ends. A game makes such things all the time.

kiran leads `alloc()` into an arena for each sound with `alloc_push`, and gives the arena back at the end of the sound. That works until the program starts its first thread: from then on `alloc_push` refuses for good, by the stdlib's design, and every sound stays in memory. kiran has a job pool, so a game that uses it is in that state from its first second.

## What would do

An `_a` form of the constructors, `..._new_a(al, ...)`, that draws all it needs from `al`, as the stdlib, hisab and shabda have it. The present ones would call it with `default_alloc()`. What a synth or a buffer takes later, while it runs, has to come from the same one.

## Repaired

In **2.8.2**, by [ADR-013](../../architecture/adr-013-an-allocator-in-the-constructors.md). The ten synths, the
twelve presets, the mixer, events and the helpers below them have `_a` forms. All memory comes from `al`, that
of naad's parts included, and later the output of one-shots and a mixer's channels and buffers. When `al` has
nothing left, they return `GH_ERR_SYNTHESIS_FAILED`. The present names call them with `default_alloc()`.

A thousand diesel engines built in one arena leave the global heap where it was. The samples are 2.8.1's, bit
for bit. `tests/allocator.tcyr` holds all of it, and refuses every single request once.
