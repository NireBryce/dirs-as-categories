# record-a-lesson in dirs-as-categories

- The page is `wiki/agents-lessons-learned.md`. Every lesson has an article in
  `wiki/agents-lessons-learned/`, so an entry has no "Seen".
- It is for what Nix, flake-parts, import-tree, an input or a cloud session does
  differently from what you expected. Record it without being asked: the user asked for
  this on 2026-10-19.
- If no file but the article states the rule, write "Home: the article."
- Put `_Last modified: YYYY-MM-DD_` under the title of the article, and set the date of the
  page.
- Print an error in the article as Nix printed it. A `nix` block has to parse, which `just
  docs` checks.
- Name the version or the revision that you checked with: "Checked on 2026-10-19 with Nix
  2.34.6."
- If the lesson would have prevented a mistake that any session can make, propose a hard
  rule in `AGENTS.md` to the user. Do not add it yourself.
- Step 6: run `just docs`. CI also runs `factcheck lessons-index` and `factcheck
  lesson-refs`.
