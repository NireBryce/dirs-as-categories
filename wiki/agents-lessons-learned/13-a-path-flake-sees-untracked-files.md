# 13. A flake read by `path:` sees untracked files
_Last modified: 2026-12-26_

Nix leaves out a file that git does not track only when it reads the flake
through git, as in `nix flake check` or `nix eval .#…`. With `path:`, it reads
the whole folder. In a flake with a tracked `flake.nix` and a new `new.nix`:

```
$ nix eval --json .#files
["flake.nix"]
$ nix eval --json "path:$PWD#files"
[".git","flake.nix","new.nix"]
```

Here `files` is `builtins.attrNames (builtins.readDir ./.)`.

So `just errors`, `just bench` and `just examples` see a new fixture before
`git add`, and `just check`, `just schema` and `just expected-diff` do not. On
2026-12-26 the list of recipes for the hook `nix-untracked` came from a search
of the scripts for `nix eval`. The search missed `schema`, `expected-diff`,
`expected-accept` and `update-inputs`, because `tests/schema.py` and
`tests/expected.py` build the flake reference from a variable.

To find out how a recipe reads the tree, create an untracked `.nix` file and
run the recipe, or read the flake reference in the script that it calls. When
you add a recipe that evaluates the tree through git, add it to `recipes` in
`.helen/config.toml`, and check that the hook warns:

```sh
python3 .helen/skills/remote/guards-without-hooks/scripts/guard_check.py -- 'just <recipe>'
```

Checked on 2026-12-26 with Nix 2.35.4.
