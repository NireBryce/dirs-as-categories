# 8. A probe tree follows the convention too
_Last modified: 2026-12-26_

A scratch tree written to test two trees together stopped with an error
that had nothing to do with two trees:

```
error: dirs-as-categories: hosts/laptop.nix: includes.nixos: unknown name `desktop` (general/desktop is a plain folder, which has no name; make the folder a category with folderIsCategory = true)
```

The tree held `general/desktop/plasma.nix`. A folder is a category only
when a module sits in a subfolder below it
([convention](../../doc/convention.md)), so `general/desktop` was a plain
folder. Lay a probe tree out as the example flakes do, one folder per
module (`general/desktop/plasma/plasma.nix`), and read the error before
blaming the change you are testing. Checked on 2026-10-19.
