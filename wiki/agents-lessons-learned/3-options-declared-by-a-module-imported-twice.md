# 3. Options declared by a module imported twice
_Last modified: 2026-12-26_

The module system raises an error when two modules declare one option:

```
error: The option `dirsAsCategories.checkOrphans' in `…/a/modules (dirs-as-categories)' is already declared in `…/b/modules (dirs-as-categories)'.
```

Nix raises the error only when something reads that option. Importing a
module twice is therefore safe for an option nobody reads and broken for
any other. A module without a `key` declares its options once per import;
a `key` makes the module system load it once.

Two traps follow for tests:

- A test that reads only `flake.modules` never reads the other options,
  and passes. On 2026-10-19 the `two-trees` test passed while reading
  `flake.moduleGraph` of the same flake failed.
- `systems = [ ]` evaluates no `perSystem`, so an error that only a
  per-system output reaches never appears. Give a test that should cover
  `checks` or `packages` at least one system.

Checked on 2026-10-19 by importing `tests/fixtures/two-trees/a/modules`
twice with `systems = [ "x86_64-linux" ]`.
