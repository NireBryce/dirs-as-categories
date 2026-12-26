# 6. A flake-parts module's keys can't depend on `config`
_Last modified: 2026-12-26_

A fixture meant to show a module whose keys `nix/scan.nix` can't see
stopped evaluation in flake-parts itself:

```
error: infinite recursion encountered
```

The module system reads every module's top-level keys (`imports`,
`options`, `config`) before `config` exists. A module that builds its
top level from `config`, such as
`{ config, lib, ... }: lib.optionalAttrs (config.systems != [ ]) { … }`,
is never valid, with or without dirs-as-categories. To hide a module's
keys from the scan in a valid way, make them depend on `self`, a
flake-parts argument that exists early but is a stand-in during the scan
(`tests/fixtures/main/modules/general/_wrapped.nix`). Checked on
2026-10-19.
