# Changing dirs-as-categories

_Last modified: 2026-12-28_

This page is for someone changing dirs-as-categories itself: fixing a bug,
adding a rule, improving an error message. It covers the development
shell, the checks, and the test-first loop every change follows. Agents
have the same procedure as skills under `.agents/skills/`
(`change-a-rule`, `review`, `ship`); this page is the version for people.

dirs-as-categories is **experimental**: a change may break flakes that
use it, and the [CHANGELOG](../CHANGELOG.md) says how.

## Contents

- [Quick facts](#quick-facts)
- [Setting up](#setting-up)
- [Where things are](#where-things-are)
- [The loop: test, change, check](#the-loop-test-change-check)
- [Adding an error](#adding-an-error)
- [Before you open a pull request](#before-you-open-a-pull-request)

## Quick facts

| You want to | Run |
|---|---|
| a shell with every tool | `nix develop ./dev` |
| everything CI runs | `just preflight` |
| see how the main fixture's result changed | `just expected-diff` |
| record the new result | `just expected-accept` |
| start an error fixture | `just new-error <name> '<message>'` |
| check the docs | `just docs` |
| scan the workflows and history for security problems | `just security` |
| check the links in the Markdown | `just links` |
| check that the skills shared through helen are unedited | `just helen` |
| see what is due, such as newer files in helen | `just repo-status` |
| update one lock file and see whether anything moved | `just update-inputs` |
| check every published graph against the schema | `just schema` |
| check evaluation time grows with the tree, not faster | `just bench` |
| evaluate the example flakes' hosts with real nixpkgs | `just examples` |

## Setting up

```sh
git clone https://github.com/NireBryce/dirs-as-categories
cd dirs-as-categories
nix develop ./dev     # just, python3, the linters and scanners, nixd
just preflight
```

To see in one line after each `git pull` what is due here, such as newer files in helen, turn
on the git hook. It runs `just repo-status --brief`, and prints nothing when nothing is due:

```sh
git config core.hooksPath .githooks
```

In VS Code, the recommended extension (Nix IDE) uses `nixd` from the
development shell for completion and errors as you type; start VS Code
from inside `nix develop ./dev` so it finds `nixd`.

The development shell is a flake of its own, in `dev/`, so a flake using
dirs-as-categories never inherits its nixpkgs input.

**Run `git add` on every new file before any check.** A flake sees only
the files git knows, so an untracked fixture doesn't exist to
`nix flake check`. `just docs` fails while anything under `nix/`, `tests/`
or `example-flake/` is untracked.

## Where things are

Read [`../nix/README.md`](../nix/README.md) first: it shows how the five
files in `nix/` fit together and explains the Nix they use. In short:

| Path | Holds |
|---|---|
| `nix/default.nix` | `lib.tree`, `addClasses` and `withClasses`: hands import-tree's file list to `module.nix` |
| `nix/scan.nix` | every rule: what each file is, which folders are categories, every error. Never reads `config` |
| `nix/module.nix` | builds `flake.modules` from the scan |
| `nix/publish.nix` | builds one tree's `flake.moduleGraph` |
| `nix/shared.nix` | loaded once per flake: the options, `flake.moduleGraph`, the orphan check |
| `tests/fixtures/main/` | one tree exercising every behaviour; `tests/expected/main.json` is its result |
| `tests/fixtures/err-*/` | one tree per error; `tests/errors.json` holds the message each must produce |
| `example-flake/` | the example flakes, to read, evaluate and draw; `nix flake check` checks their trees |

## The loop: test, change, check

1. **Write the case first.** For a behaviour, add files to
   `tests/fixtures/main/modules/` whose `probe` strings show it. For an
   error, see [below](#adding-an-error).
2. **Watch the case fail** against the current code: `just check`, or
   `just errors` for an error.
3. **Change the code.**
4. **Read the difference.** `just expected-diff` shows every line of
   `tests/expected/main.json` your change moves. Each one should be a
   difference you meant; then `just expected-accept`.
5. **Break it on purpose.** Undo the core of your change and confirm that
   a check fails, and that it fails because of what you undid.
6. **Fix the docs in the same change**: the rule in
   `doc/convention.md`, a published field in `doc/format.md`, the guide in
   `wiki/`, and a line in the [CHANGELOG](../CHANGELOG.md).

## Adding an error

```sh
just new-error enables-class 'a/c/one/y.nix: enables.nixOS: unknown class'
```

The recipe creates `tests/fixtures/err-enables-class/modules/a/c/one/x.nix`
(one valid module) and adds the message to `tests/errors.json`. Make the
tree wrong in exactly one way, `git add` it, and run `just errors`: the
new case fails until the code raises that message. `tests/errors.json`
holds part of the message; the message the code raises must contain it.

Each error then needs a row in two tables, or `just docs` fails: the
errors table in [`../doc/convention.md`](../doc/convention.md#errors), and
the fixes table in
[Using the flake](using-the-flake.md#when-evaluation-stops). Write the
message so it says how to fix the mistake, not only what the mistake is.

## Before you open a pull request

- `just preflight` passes. CI runs the same recipe on Linux, and on macOS after the merge.
- For a change an example flake could notice, `just examples` passes too.
- The pull request fills in the template's sections, including
  **Breaks**.
- The [CHANGELOG](../CHANGELOG.md)'s `Unreleased` section says what
  changed, and under **Breaks**, what a flake using dirs-as-categories has
  to change.
- A change to `flake.moduleGraph` follows
  [`../doc/format.md`](../doc/format.md): adding a field is fine; removing,
  renaming or changing one increments `version`.
