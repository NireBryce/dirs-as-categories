# AGENTS.md

> **Written by agents, for agents.** Working notes for a session with no
> memory of the last one. `README.md` is the human entry point.
>
> This file is canonical; `CLAUDE.md` is a symlink to it. Skills are plain
> markdown at `.agents/skills/<name>/SKILL.md` (Claude Code reads them
> through `.claude/skills`); any agent can read them as files.

## What this is

An import-tree preset for flake-parts: it reads a modules folder, names
each module after its file, finds categories from the folder tree, and
fills `flake.modules.<class>.<name>`. It also publishes what it built as
`flake.moduleGraph`, which
[flake-module-graph](https://github.com/NireBryce/flake-module-graph) draws.
`doc/convention.md` is every rule; `doc/format.md` the published graph, `doc/format.schema.json` the same as a JSON Schema.

## Hard rules

- **This project is experimental.** Never describe it as stable or
  production-ready; keep the README's notice and the pointers to it in
  `doc/` and `wiki/`. Say what a change breaks for users, since nothing
  here promises compatibility yet.
- **"push" means skill `ship`**: branch, PR, green CI, one confirmation
  covering merge and branch deletion. Never push to `main` directly.
  GitHub enforces it (branch protection since 2026-10-18): `main` takes
  only pull requests whose required checks pass. An admin can bypass it;
  an agent never does.
- **Branching work happens in its own worktree** (skill `use-a-worktree`).
- **Write each path in a shell command in full**, as in `git -C <path>`. The hook
  `git-guard` asks the user when it cannot tell which repository a command acts
  on, and a path in a variable is the usual reason. End a step with `|| exit 1` if
  a failure has to stop the rest: `set -e` has no effect in Claude Code's Bash
  tool.
- **`git add` before `nix eval` or `nix flake check`**: flakes ignore
  untracked files, so a new fixture silently doesn't exist. In Claude Code
  the hook `nix-untracked` warns about it.
- **`nix/scan.nix` stays close to linear in the tree's size**: a lookup
  repeated per file is a set (`setOf`), not a search (`elem`, `filter`,
  `lib.unique`); `just bench` fails otherwise (issue 6).
- **Nothing in `nix/scan.nix` reads `config`** -- it decides names and
  imports, which the module system needs before `config` exists (skill
  `change-a-rule`).
- **Never file anything outside this repository** without the user saying
  so explicitly (skill `propose-issue`).
- **Write down what surprised you** about Nix, flake-parts or the inputs
  before ending a task, unasked (skill `record-a-lesson`); read
  `wiki/agents-lessons-learned.md`, the group for your work, before probing or
  fetching inputs. Cite a lesson by its number, such as `§3`.
- **Say which rung you reached**: evaluates, `nix flake check` passes, CI
  is green. Never more than you saw.
- **After you fix a security issue, suggest a release** to the user (skill
  `security-release`).
- **A change that makes a doc stale fixes it in the same change** (skill
  `docs-sync`).
- **Every skill ends with its version and its date.** Run `just stamps update`
  before you commit a skill that you changed; `just stamps`, in `just
  preflight`, fails without it. When this repo and another one have different
  versions of a skill or a rule, compare the dates of the change in git first:
  the change that somebody made last on purpose is right. When the dates do not
  decide it, follow `NireBryce/factcheck`, then `NireBryce/nixos-configs`, and
  helen last. Read both texts before you pass `--force` to `helen.py`.
- **Examples are generic** -- `laptop`, `base`, `me` -- never anyone's real
  machines (`doc/style.md`).
- **Trailer `Co-Authored-By: Claude`** on agent commits, name only; prose
  says "the user".

## Commands

```sh
just                 # list recipes
just check           # nix flake check: the main fixture, every error fixture, every example tree
just errors          # each error fixture's message (a Nix check can only see that it failed)
just lint            # statix and deadnix over the Nix code, actionlint over the workflows (needs the dev shell)
just security        # zizmor over the workflows, gitleaks over the history (on demand; not in preflight)
just links           # lychee over the links in the Markdown (needs the dev shell and the network; not in preflight)
just docs            # skills listed, links resolve, every error documented and tested, nix blocks parse, the YAML under .github/ is readable, a step of a skill that a page names exists
just stamps          # each skill of this repository ends with a version and a date, and a changed one has a higher version; `just stamps update` sets both
just helen           # what helen writes matches its lock files (`just helen sync --all --update` fetches newer versions of all of it; network)
just repo-status     # what is due here: newer files in helen, old dates, open pull requests (network; not in preflight). `--brief` prints one line, or nothing
just schema          # every published graph against doc/format.schema.json (needs the dev shell)
just bench           # evaluation time at 500 and 2,000 modules; fails when it grows faster than the tree
just preflight       # all of the above -- what CI runs
just expected-diff   # how the main fixture's result differs from tests/expected/main.json
just expected-accept # record it, once every difference is one you meant
just update-inputs   # nix flake update for one lock file, then the diff and expected-diff (skill `update-inputs`; network)
just new-error <name> '<message>'   # start an error fixture and its tests/errors.json entry
just release-notes   # the newest CHANGELOG.md release's notes, as .github/workflows/release.yml publishes them
just examples        # each example flake's host with real nixpkgs and home-manager (network; not in preflight)
nix develop ./dev    # a shell with just, python3, the linters and scanners, nixd
```

## Layout

| Path | Holds |
|---|---|
| `nix/README.md` | how the files fit together, and the Nix syntax they use -- for readers new to Nix |
| `nix/default.nix` | `lib.tree`, `lib.tree.addClasses` and `lib.tree.withClasses` |
| `nix/scan.nix` | the rules: shapes, names, categories, flags, errors |
| `nix/module.nix` | `flake.modules`: includes, enables, defaults, `key`s |
| `nix/publish.nix` | one tree's `flake.moduleGraph` |
| `nix/shared.nix` | what a flake gets once however many trees it imports: the options, `flake.moduleGraph`, the orphan check |
| `tests/` | fixtures, expected results, and the scripts behind `just errors`, `docs`, `expected-*`, `new-error` |
| `example-flake/` | three example flakes, `default`, `home-manager` and `multi-host`, to read, evaluate and draw (not configurations to switch to, and not `nix flake init` templates); their trees are checked by `just check`, and `just examples` evaluates the hosts each one builds |
| `doc/` | the exact rules (`convention.md`) and format (`format.md`); `style.md` for all docs |
| `wiki/` | guides: `using-the-flake.md`; `agents-lessons-learned.md` for agents, with an article for each lesson in the folder of that name; `styleguide.md` before adding a page |
| `.helen/` | what is shared with other repositories through [helen](https://github.com/NireBryce/helen): `config.toml` lists the skills, and has a table each for `actions`, `templates`, `hooks`, `rules` and `checks`; `skills/extensions/` holds what is true only here |
| `.agents/` | `skills/`; `hooks/` and `settings.json`, the git guard, the warning about untracked `.nix` files, the state of the checkout when a session starts, and what runs them in Claude Code (they need `jq`, and the git guard `python3`); `rules/helen/`, which Claude Code reads with a `.nix` file or a script; `checks/step_refs.py`, which `just docs` runs, and `checks/skill_stamps.py`, which `just stamps` runs. helen writes all but this repository's own skills |
| `.githooks/` | `post-merge`, which prints one line after a `git pull` when something is due; the session-start hook, or `git config core.hooksPath .githooks`, turns it on |
| `dev/` | the development shell's own flake (kept out of the main flake's inputs) |
| `CONTRIBUTING.md` | where a person starts: issues, the contributor wiki page, the code guide |
| `CHANGELOG.md` | what changed for users, and what breaks; `Unreleased`, then each release |
| `.github/` | CI (`check`), tagging and publishing each release on merge (`release`), the weekly test against the latest inputs (`upstream`), Dependabot for Actions, weekly lock PRs (`update-flake-lock`), issue and PR templates. helen writes `update-flake-lock.yml`, the PR template, `bug_report.yml` and `config.yml` |

## Testing discipline

- **Test first**: the case that shows a behaviour or an error is written,
  and seen to fail, before the code changes.
- **Read an expected result before recording it**; every difference from
  the last one must be one you meant.
- **Break it on purpose**: undo the core of a change and confirm a check
  fails for *that* reason.
- **Read the output, not the status.** Nix prints the innermost cause last.
  Before believing a zero, show the query can return something else.

## The contract with flake-module-graph

`flake.moduleGraph` is versioned (`doc/format.md`, and
`doc/format.schema.json`, which must change with it). Adding a field is fine;
removing, renaming or changing one's meaning increments `version`, and
flake-module-graph refuses a version it doesn't know. A change to the
format is a change to both repositories.

## Skills

| Skill | For |
|---|---|
| `change-a-rule` | changing a rule, key, error or published field |
| `ship` | landing work on `main` |
| `release` | tagging and publishing `vX.Y.Z` |
| `use-a-worktree` | branching work in isolation |
| `review` | reviewing a change here |
| `docs-sync` | keeping docs true in the same change |
| `fact-hygiene` | facts, dates and cross-references that stay true |
| `investigate-bug` | a reported bug, to a failing test |
| `help-a-user` | someone's own flake erroring or missing a module |
| `update-inputs` | bumping `flake.lock` or `dev/flake.lock` |
| `propose-issue` | filing a bug found along the way |
| `record-a-lesson` | writing down what Nix or the inputs taught you |
| `git-archaeology` | when and why something changed |
| `boyscouting` | small fixes beside a change |
| `explain-tricky-code` | comments that teach a hard mechanism |
| `trim-docs` | tightening prose |
| `plain-prose` | text that is easy to read: before you commit what you wrote, or when asked to rewrite |
| `new-skill` | writing a skill |
| `security-release` | suggesting a release after a security fix |
| `repo-status` | saying what is due here; also when a line that starts with `repo-status:` appears |
| `guards-without-hooks` | asking the guard hooks about a command, in a program that does not run them |

`use-a-worktree`, `git-archaeology`, `propose-issue`, `boyscouting`,
`investigate-bug`, `fact-hygiene`, `explain-tricky-code`, `trim-docs`,
`plain-prose`, `docs-sync`, `guards-without-hooks`, `record-a-lesson`,
`repo-status`, `security-release` and `ship` are links to copies of helen's skills in `.helen/skills/remote/`. Do
not edit a copy: `just helen` fails on it. Put what is true only here in
`.helen/skills/extensions/<name>.md`, which the skill's first step reads.

`just helen` also fails on an edit to a file that `.helen/*-lock.json` lists.
Change `.helen/config.toml`, run `just helen <table> compare`, and then `just
helen <table> sync`, where `<table>` is `actions`, `templates`, `hooks`,
`rules` or `checks`.
