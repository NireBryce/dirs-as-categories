# use-a-worktree in dirs-as-categories

- Branch from `origin/main`, where work lands (skill `ship`).
  `.helen/config.toml` sets it, so leave `<base>` out. Name the branch as
  skill `ship`, step 3, says.
- Pass `--root <scratch>` with the session's scratch directory. Without it the
  worktree goes to `/tmp`. Git does not ignore `.claude/worktrees/` here, so do
  not put one there.
- `just`, `nix flake check` and skill `ship`'s script work in the worktree as usual.
  Running `nix flake check` on what is already checked out needs no worktree.
- Run `git add` on a new file, such as a fixture, before `nix eval` or `nix
  flake check`.
- Once skill `ship` has merged the branch, run `git worktree remove <path>`,
  then `git worktree prune`.
