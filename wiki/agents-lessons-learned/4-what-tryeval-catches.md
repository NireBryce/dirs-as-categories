# 4. What `builtins.tryEval` catches
_Last modified: 2026-12-26_

`builtins.tryEval` catches only `throw` and a failed `assert`. Every other
error stops evaluation, `tryEval` or not:

| Expression | Result of `(builtins.tryEval …).success` |
|---|---|
| `throw "x"` | `false` |
| `assert false; 1` | `false` |
| `({ a }: a) { }` (missing argument) | error |
| `{ }.a` (missing attribute) | error |
| `"x" + 1` (type error) | error |
| `abort "x"` | error |

Code that calls a user's function to look at the result must make every
stand-in it passes `throw`, and must not pass too few arguments: a missing
argument is an error `tryEval` can't catch. Checked on 2026-10-19 with
Nix 2.34.6.
