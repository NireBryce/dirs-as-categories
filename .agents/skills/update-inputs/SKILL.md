---
name: update-inputs
description: How to update this repository's flake inputs (import-tree, flake-parts, the dev shell's nixpkgs) and check nothing moved.
when_to_use: Asked to bump, update or refresh flake.lock or dev/flake.lock.
---

# Updating the inputs

## Applies to

Changing `flake.lock` (import-tree, flake-parts and the nixpkgs-lib inside
it) or `dev/flake.lock` (the development shell's nixpkgs). It does not
cover the example flakes: they have no lock file, so each evaluation takes their
inputs at the latest.

## Where updates come from

`.github/workflows/update-flake-lock.yml` opens one PR per lock file every
Monday. It needs the Actions secret `FLAKE_LOCK_TOKEN`: a fine-grained token for
this repository only, with Contents and Pull requests read and write. helen
writes the workflow, from `.helen/config.toml`. The
weekly `upstream` workflow (Sundays) already ran the fixtures and example flakes against
the newest inputs, so a red `upstream` issue is the first sign an update
will break something.

Each PR merges by itself once the required checks pass (since 2026-12-26), so
nobody has read it. One that fails stays open: a lock PR that is open the next
day needs this skill. Use the skill too for bumping by hand, and for a look back
at what a merged PR moved.

## Two lock files, two commits

The main flake's lock decides what the tests run against; the dev shell's
lock decides only which tools are in `nix develop ./dev`. Update them
separately, so a failure points at one:

```sh
nix flake update                     # flake.lock
nix flake update --flake ./dev       # dev/flake.lock
```

`just update-inputs <lock>` (`flake.lock` or `dev/flake.lock`) wraps one
of these with `git diff --stat` and `just expected-diff`; you still
read the diff and run `just preflight`.

## What to look at

1. **What changed upstream**: `git diff flake.lock` names the old and new
   revisions. Read import-tree's and flake-parts' commits between them for
   anything about file filtering (`pipeTo`, `_` paths), module arguments,
   `flake.modules` or `flakeModules.modules`. Say what you read, or that
   you didn't.
2. **`just preflight`**, then `just expected-diff`, which CI does not run: an
   input update should move nothing. Explain any difference as a finding; never accept it.
3. **Check that the `lib` functions `nix/` uses still exist**:
   `nix/README.md`'s tables list them.
4. **Check that the hosts of the example flakes still evaluate** when flake-parts or
   import-tree changed: run `just examples`.

## The floors

`README.md#requirements` names the oldest Nix, flake-parts and import-tree, and CI's
`oldest` job tests them. A change that needs something newer raises the floor in both,
and says so in `CHANGELOG.md` under **Breaks**. To find a floor: lock a scratch copy of
the repository with `--override-input` at a candidate commit, and run `nix flake check`
and `python3 tests/errors.py`. Restore `flake.lock` from `HEAD` each time, not from the
index, because the index can hold the lock file of the previous step.

## Then

The commit message names each input's old and new revision and what was
verified. A behaviour change upstream that reaches users goes in
`CHANGELOG.md`.

_Version: 1_
_Last modified: 2026-12-27_
