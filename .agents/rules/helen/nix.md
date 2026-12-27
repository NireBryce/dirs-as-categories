---
paths:
  - "**/*.nix"
---
<!-- Written by `helen.py rules sync` from helen, by [rules] in helen's
config.toml. Change it there: `helen.py check` fails on an edit here. -->

# Writing Nix

- **`git add` a new file before you evaluate.** A flake in a git repository ignores
  files that git does not track. An `import` of a new file fails, but code that lists the
  modules of a folder leaves it out without a message.
- **`${...}` inside a `''` string is interpolation, also on a line of the string that is a
  comment to the shell.** Write `''${...}` for text that a shell should see.
- **An option that renders into a generated file can take a wrong key.** Options with a
  `freeformType`, such as most `settings`, write each key as it is. A misspelled key
  evaluates, and the program that reads the file ignores it. Read the rendered file.
- **Read the source of a module before you guess an option.** Its
  `mkRenamedOptionModule` lines say what a name is called today, and the same read shows
  the defaults. Leave out a setting that only repeats a default.
- **Read a trace to its end.** Nix prints the innermost cause at the end.
- **Evaluating a small attribute proves little**, because Nix is lazy. Force the whole
  system or package that the change is for.
