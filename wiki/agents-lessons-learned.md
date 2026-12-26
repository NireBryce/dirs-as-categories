# Lessons agents learned the hard way
_Last modified: 2026-12-26_

This page lists what surprised agent sessions about Nix, flake-parts and this
repository's inputs, so that the next session doesn't relearn it. The lessons
are grouped by the moment at which they apply, so read the group for the work
that you are about to do. Skill `record-a-lesson` adds to this page.

Each entry has these parts:

- **a number**, such as `§3`. It never changes, because other files cite it;
- a title, which links to an article with the error, a command that shows it,
  and how the lesson was checked;
- the rule to follow;
- **Home**, the file that states the rule for those who need it. "The article"
  means that no other file states it;
- **Enforced**, the test or check that catches the mistake, or "none".

## Contents

- [Before you evaluate, lint or push in a cloud session](#before-you-evaluate-lint-or-push-in-a-cloud-session)
- [Before you write a test or a probe tree](#before-you-write-a-test-or-a-probe-tree)
- [Before you change `nix/`](#before-you-change-nix)

## Before you evaluate, lint or push in a cloud session

- **§1** [Evaluating without GitHub tarballs](agents-lessons-learned/1-evaluating-without-github-tarballs.md) — Fetch each locked revision with `git`, and point the inputs at the clones with `--override-input`. Home: the article. Enforced: none.
- **§10** [Running the linters without the dev shell](agents-lessons-learned/10-running-the-linters-without-the-dev-shell.md) — Build `statix` and `deadnix` from the nixpkgs revision that `dev/flake.lock` pins, and run them before you push. Home: the article. Enforced: `just lint` in CI, after the push.
- **§11** [A cloud session cannot push a tag or delete a branch](agents-lessons-learned/11-the-sandbox-pushes-only-its-own-branch.md) — After a push of a tag, or a push that deletes a branch, confirm it with `git ls-remote origin <ref>` before you say that it happened. Home: the article. Enforced: none.

## Before you write a test or a probe tree

- **§2** [Probing a tree outside the flake](agents-lessons-learned/2-probing-a-tree-outside-the-flake.md) — Import each input by hand in the scratch expression, because `builtins.getFlake` takes no `--override-input`. Home: the article. Enforced: none.
- **§3** [Options declared by a module imported twice](agents-lessons-learned/3-options-declared-by-a-module-imported-twice.md) — Give a module that can be imported twice a `key`, and have its test read the options and evaluate `perSystem` for at least one system. Home: `nix/module.nix`; `tests/default.nix`. Enforced: the `two-trees-checks` test in `tests/default.nix`.
- **§6** [A flake-parts module's keys can't depend on `config`](agents-lessons-learned/6-a-flake-parts-modules-keys-cant-depend-on-config.md) — To hide a module's keys from the scan in a valid way, make them depend on `self`, never on `config`. Home: `tests/fixtures/main/modules/general/_wrapped.nix`. Enforced: none.
- **§7** [Comparing two `tryEval` results](agents-lessons-learned/7-comparing-two-tryeval-results.md) — Check that one side succeeds before you compare the two, because two failures are equal. Home: the article. Enforced: none.
- **§8** [A probe tree follows the convention too](agents-lessons-learned/8-a-probe-tree-follows-the-convention-too.md) — Lay a probe tree out as the example flakes do, one folder per module, and read the error before you blame the change that you are testing. Home: `doc/convention.md`. Enforced: none.
- **§9** [Test a combination the way a user combines](agents-lessons-learned/9-test-a-combination-the-way-a-user-combines.md) — Write the case that a user would write, and run the same files as a single tree as a control. Home: the article. Enforced: none.
- **§13** [A flake read by `path:` sees untracked files](agents-lessons-learned/13-a-path-flake-sees-untracked-files.md) — Find out for each recipe whether it reads the tree through git or by `path:`, by running it with an untracked file, and list those that use git for the hook `nix-untracked`. Home: `.helen/config.toml`. Enforced: the hook `nix-untracked`, for the recipes that are listed.

## Before you change `nix/`

- **§4** [What `builtins.tryEval` catches](agents-lessons-learned/4-what-tryeval-catches.md) — Make every stand-in that you pass to a user's function `throw`, and leave no argument out, because `tryEval` catches only `throw` and a failed `assert`. Home: `nix/README.md`; `nix/scan.nix`. Enforced: none.
- **§5** [Calling a user's file early](agents-lessons-learned/5-calling-a-users-file-early.md) — Pass throwing stand-ins to a function written `args: …`, because Nix can't tell which arguments it will read. Home: `nix/scan.nix`. Enforced: `tests/fixtures/main/modules/general/cat1/open-module.nix`.
- **§12** [A table of "this namespace belongs to one class" is short](agents-lessons-learned/12-a-table-of-single-class-namespaces-is-short.md) — Check a name against the options of NixOS, Home Manager and nix-darwin before you add it to `namespaceOwner`. Home: `nix/scan.nix`. Enforced: none.
