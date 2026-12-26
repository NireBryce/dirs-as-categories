# guards-without-hooks in dirs-as-categories

- **Step 2:** ask about each git command that changes something. The hook `git-guard` is the
  only one here that can deny a command or ask about it.
- `nix-untracked` only warns. If a command uses the flake while git does not track a `.nix`
  file, the script prints the warning as a note, with exit status 0. Run `git add`
  before you run the command.
