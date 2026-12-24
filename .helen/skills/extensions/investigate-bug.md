# investigate-bug in dirs-as-categories

- To find the last commit where it worked, run `git bisect` over a fixture or a `nix
  eval` expression.
- The smallest failing case is a fixture, a document or an expression. `just new-error`
  starts an error fixture.
- "Evaluates", "the checks pass" and "CI is green" are the claims to keep apart.
- A problem in someone's own flake starts with skill `help-a-user`.
- Record what surprised you about Nix or an input with skill `record-a-lesson`.
