# 7. Comparing two `tryEval` results
_Last modified: 2026-12-26_

`(builtins.tryEval e).value` is `false` whenever `e` throws, so a test
written `evaluates a == evaluates b` passes when both `a` and `b` fail. On
2026-10-19 the first draft of the `two-trees-checks` test in
`tests/default.nix` compared the graph of a tree imported twice with the
graph of the tree imported once, and both failed. Check that one side
succeeds before comparing:

```nix
let
    evaluates = value: (builtins.tryEval (builtins.deepSeq value value)).value;
    once      = evaluates (throw "both fail");
in
once != false && evaluates (throw "both fail") == once   # false, as it should be
```

Checked on 2026-10-19 with Nix 2.34.6.
