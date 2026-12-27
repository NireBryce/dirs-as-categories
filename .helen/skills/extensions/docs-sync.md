# docs-sync in dirs-as-categories

- Run it before the commit, for every change to behaviour, a name, an option, a command, an
  error message or where a file lives.
- Step 1: `git diff --name-only origin/main...` lists what you changed.
- Step 2: search for every name, key, flag, message and path that the diff changed or removed,
  in `README.md`, `doc/`, `wiki/`, `AGENTS.md`, `.agents/skills/`, code comments and test
  descriptions. A claim in the present tense about another file can be wrong after your change
  (skill `fact-hygiene`).
- Step 5: list a new skill, doc or recipe where `AGENTS.md` lists them.
- Step 6: run `just preflight`. Its `just docs` step catches a skill missing from `AGENTS.md`,
  a broken link or anchor, an error without a fixture or a wiki row, and a `nix` block that
  does not parse.
- Step 7: name the docs in the commit message.
