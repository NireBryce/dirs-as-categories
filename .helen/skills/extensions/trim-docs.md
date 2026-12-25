# trim-docs in dirs-as-categories

- It covers `README.md`, `doc/`, `wiki/`, `.agents/skills/*/SKILL.md` and `AGENTS.md`. A
  stale fact is for skill `docs-sync`, and mannered prose for skill `plain-prose`.
- Steps 1 and 6: run `just docs`, and `just preflight` at the end. Nothing that a test reads
  may have moved.
- Run any command that you left in a doc, because its examples have to stay true.
