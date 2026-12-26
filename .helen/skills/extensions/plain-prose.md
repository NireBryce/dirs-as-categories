# plain-prose in dirs-as-categories

The step numbers here are the skill's.

- The writing rules of this repository are in `doc/style.md`, and those for wiki pages in
  `wiki/styleguide.md`.
- Step 1: a request to lint "the docs" means `README.md`, `doc/`, `wiki/`, `AGENTS.md`,
  `.agents/skills/*/SKILL.md`, the extensions, the templates in `.github/`, and code
  comments. Do not edit files that helen wrote: `.helen/skills/remote/`, and the files that
  `.helen/*-lock.json` lists.
- Steps 2 and 7: run `just docs`, and `just preflight` at the end. Without the dev shell, run
  `python3 tests/docs.py` and `nix flake check`.
- Step 6: wrap Markdown and comments at about 75 columns. Keep the comment of a `justfile`
  recipe on one line, because `just --list` shows only that line.
- Do not change the `name` in the frontmatter of a skill.
- A change to a file `nix/*.nix` needs a line in `CHANGELOG.md` under `Unreleased`, even if it
  changes only comments. Write it under "No change for users". The CI job `changelog` fails
  without it.
