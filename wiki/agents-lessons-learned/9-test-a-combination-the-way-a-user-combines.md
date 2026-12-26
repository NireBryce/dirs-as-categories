# 9. Test a combination the way a user combines
_Last modified: 2026-12-26_

The `two-trees` test in `tests/default.nix` has passed since it was added
on 2026-10-18, while the reason anyone would import two trees -- a host in
one tree including a category from another -- stops with
``unknown name `base` ``. The test
imported two trees that never referred to each other, which checks the
mechanism (module `key`s) rather than the use.

When a test covers combining things (two trees, two classes, a tree
imported twice), write the case a user would write, and run the same files
as a single tree as a control: a difference between the two results is
either the feature or a bug. Checked on 2026-10-19 with probe trees in a
scratch directory; the results are in issue 20.
