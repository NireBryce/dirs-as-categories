# 10. Running the linters without the dev shell
_Last modified: 2026-12-26_

`nix develop ./dev` needs nixpkgs as a GitHub tarball, which the cloud
session's proxy refuses, so `just lint` can't run there. On 2026-10-19
a push failed CI for that reason, with statix's
`[20] Warning: Avoid repeated keys in attribute sets`: `nix/shared.nix`
assigned `options.…` three times at the top level.

The binary cache is reachable even when GitHub tarballs are not. Fetch
the nixpkgs revision `dev/flake.lock` pins with git, then build the tools
from it; Nix copies them from `cache.nixos.org` instead of compiling:

```sh
git init -q <scratch>/nixpkgs
git -C <scratch>/nixpkgs fetch -q --depth 1 https://github.com/NixOS/nixpkgs <rev from dev/flake.lock>
git -C <scratch>/nixpkgs checkout -q FETCH_HEAD
nix build --no-link --print-out-paths -f <scratch>/nixpkgs statix deadnix
```

Then run `statix check .` and `deadnix --fail --exclude tests/fixtures -- .`
from those store paths, as `just lint` does. Statix flagged the key
assigned three times, not the two `options.…` that `nix/module.nix` had
before; group repeated keys into one set (`options = { … };`) either way.
Checked on 2026-10-19 with statix 0.5.8 and deadnix 1.3.2.
