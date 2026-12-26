# 1. Evaluating without GitHub tarballs
_Last modified: 2026-12-26_

In a cloud session, `nix eval .#…` fails before evaluating anything:

```
error: unable to download 'https://github.com/hercules-ci/flake-parts/archive/<rev>.tar.gz': HTTP error 403
```

Nix fetches a `github:` input as a tarball, which the session's proxy
refuses; the same proxy serves anonymous `git` reads of public repositories.
Fetch each locked revision with git, and point the inputs at the clones --
including flake-parts' own `nixpkgs-lib`, which is a nested input:

```sh
deps=<scratch>/deps
for spec in "hercules-ci/flake-parts <rev>" "denful/import-tree <rev>" "nix-community/nixpkgs.lib <rev>"; do
    set -- $spec; dir=$deps/$(basename $1)
    git init -q $dir && git -C $dir fetch -q --depth 1 https://github.com/$1 $2 && git -C $dir checkout -q FETCH_HEAD
done
nix eval .#checks.x86_64-linux --apply builtins.attrNames \
    --override-input flake-parts path:$deps/flake-parts \
    --override-input flake-parts/nixpkgs-lib path:$deps/nixpkgs.lib \
    --override-input import-tree path:$deps/import-tree
```

The revisions are the `rev` fields in `flake.lock`. Nix reports a
different `narHash` for each override, because a `path:` input includes the
clone's `.git`; the evaluation is the same. `nix eval` with overrides left
`flake.lock` unchanged. Checked on 2026-10-19 with Nix 2.34.6.
