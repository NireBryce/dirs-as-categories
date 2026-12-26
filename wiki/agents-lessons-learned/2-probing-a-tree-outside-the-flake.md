# 2. Probing a tree outside the flake
_Last modified: 2026-12-26_

`builtins.getFlake` takes no `--override-input`, so a scratch expression
can't reach the inputs through it in a
[cloud session](1-evaluating-without-github-tarballs.md). Import each input
by hand instead. flake-parts' `lib.nix` needs arguments only its
`flake.nix` supplies, so call the outputs function:

```nix
let
    repo = /home/user/dirs-as-categories;   # this checkout
    deps = /tmp/deps;                       # where the clones of §1 live
    lib  = import (deps + "/nixpkgs.lib/lib");
    fp   = (import (deps + "/flake-parts/flake.nix")).outputs {
        self        = fp;
        nixpkgs-lib = { inherit lib; outPath = deps + "/nixpkgs.lib"; };
    };
    tree = import (repo + "/nix") { importTree = import (deps + "/import-tree"); };
in
fp.lib.mkFlake { inputs = { self = { outPath = repo; }; flake-parts = fp; }; } {
    systems = [ "x86_64-linux" ];
    imports = [ fp.flakeModules.modules (tree (repo + "/tests/fixtures/main/modules")) ];
}
```

Files read this way by path are not part of a flake, so a probe tree in the
scratch directory needs no `git add`; the rule in `AGENTS.md` applies to
fixtures under `tests/`. Run the file with
`nix eval --impure --file <file> <attribute>`. Checked on 2026-10-19 with
flake-parts `024633c`.

A user's flake usually has inputs the session can't fetch (nixpkgs,
nix-darwin), and its `flake.nix` may import their flake modules, so
`mkFlake` on it fails before any tree is read. To see what the scan makes
of the user's tree, skip flake-parts: call `nix/scan.nix` and
`nix/publish.nix` directly, with `inputs = { }` and every `.nix` file
under the root whose path has no `_` component as `files`. The scan only
reads keys, so a file's `inputs.home-manager…` inside a class part is never
evaluated. Comparing that JSON before and after a change to `nix/` showed
on 2026-10-23 that the change left a 227-module tree's graph unchanged.
