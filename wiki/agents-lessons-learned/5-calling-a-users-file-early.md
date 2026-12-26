# 5. Calling a user's file early
_Last modified: 2026-12-26_

`nix/scan.nix` calls some user files before `config` exists, to read their
keys. Two Nix facts decide what such a call can do:

- `builtins.functionArgs` returns `{ }` for both `args: …` and
  `{ ... }@args: …`. Nix can't tell what such a function will read, so a
  call with only `lib` and `inputs` fails as soon as the function forwards
  its argument to one that needs `config`:

  ```
  error: function 'anonymous lambda' called without required argument 'config'
  ```

  The same file imports cleanly into flake-parts directly. Until
  2026-10-19 `callEarly` in `nix/scan.nix` called such a function with
  only `lib` and `inputs`; it now passes throwing stand-ins (`openCall`).
- Each early call evaluates the file's top level once more. A
  `builtins.trace` there prints twice, once from the scan and once from
  flake-parts.

Checked on 2026-10-19 with probe trees in a scratch directory.
