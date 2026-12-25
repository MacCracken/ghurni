# Moving the toolchain pin

How to move `[package].cyrius` and the dependency set together. Written down after
2.6.2, 2.7.0 and 2.7.1, each of which found something a green `cyrius test` did not.

## 1. Pick the set

naad decides it. Find the naad tag that pins the target cyrius, then take what it pins:

```bash
git -C ../naad tag --sort=-v:refname | head
```

```bash
git -C ../naad show 2.3.6:cyrius.cyml | grep -E '^cyrius|^tag'
```

Read the tags in the sibling clone, not `~/.cyrius/deps`, which holds only tags
something has already resolved. goonj pins hisab, so check that the chain agrees.
naad's `CHANGELOG.md` names the set in its entry. sakshi is a stdlib leaf of the
toolchain, not a git package, since hisab 3.4.2: it is listed in `[deps].stdlib`,
and a `[deps.sakshi]` package would collide with the leaf. Before running `git tag`
in a sibling, `git fetch --tags` there, or read the tags from the GitHub API, because
a stale clone shows an old newest tag.

Then read naad's changelog from the current tag to the new one. Look for **new
failure returns** in anything ghurni calls: naad 2.3.2 made `delay_line_new` fallible,
and ghurni held it unchecked until 2.7.1; naad 2.3.4 did the same to `noise_new`.

Do not reuse naad's review of language changes. It rests on what naad's source does
not contain, and ghurni uses float literals and type annotations that naad does not.

## 2. Move the pins and re-vendor

Edit `cyrius` and the three `tag` lines in `cyrius.cyml`, and the comment above
`[deps.naad]`. Then:

```bash
rm cyrius.lock
```

```bash
cyrius lib sync
```

```bash
cyrius deps
```

```bash
cyrius deps --verify
```

```bash
cyrius deps --locked
```

Remove the lock first. From 6.7.18 `lib sync` writes nothing while the lock records
the old pin, and `--relock` keeps dead `commit` rows for old tags. If `cyrius deps`
notes a file outside the declared footprint, remove it and run `cyrius deps --lock`.

Traps:

- `cyrius build` re-vendors `lib/` before it compiles, so a patched `lib/` file in a
  scratch tree is silently restored. To test one, put the patched copy in `src/`, point
  the includes at it, and check that the binary differs.
- Plain `cyrius` runs the compiler the manifest pins. An older version's `bin/` on
  `PATH` does not: it still runs the active compiler, so a baseline made that way is
  not one.

## 3. Prove what moved

Green goldens do not mean bit-identical, because they truncate to 1e-6. Render the
same cases on both toolchains and compare raw f64 bits, and put that number in the
changelog. The golden rule still decides the version: if a golden moves, it is not a
patch.

Do it on aarch64 as well, under `qemu-aarch64`, with a build made by
`cyrius build --aarch64`, and at many sample rates: a coefficient that comes from
`f64_exp` moves at some rates and not at others. At 2.8.1 x86_64 did not move at all. On
aarch64 every engine moved in its last digits at 8,000, 11,025, 12,000 and 32,000 Hz, and
at none of the other 17 rates tried.

Run every gate in `.github/workflows/ci.yml`, not only `cyrius test`. At 2.6.2 the
tests were green while `cyrius audit` exited 1.

Compare `cyrius bench` against the old tree in alternating runs on a quiet machine.
Numbers taken inside `cyrius audit` are not comparable.

## 4. Check consumers

`dist/ghurni.cyr` is compiled by the **consumer's** toolchain. Measure two things
separately:

- **The bundle on the oldest consumer pin.** Copy the consumer to a scratch directory
  and run its tests there first, on the tag it pins, or a failure proves nothing. Then
  add `path = "<this checkout>"` under its `[deps.ghurni]` tag and run them again with
  `CYRIUS_LOCAL=1`, without which the path is ignored (cyrius 6.7.6). The local copy
  lands in `build/local-deps/lib/`: check the version in its header.
- **The floor of the full set.** In scratch copies of this tree, set the pin to each
  candidate, then remove the lock, sync, resolve and build. Report the lowest that
  builds and runs.

## 5. Finish

```bash
scripts/version-bump.sh <version>
```

Update `CHANGELOG.md`, `docs/development/state.md`, the dependency tables in
`README.md` and `SECURITY.md`, the pin in `CONTRIBUTING.md`, and the shipped table in
`docs/development/roadmap.md`.
