# security-release in dirs-as-categories

- A release is a version tag. Follow skill `release` for step 4: a pull request that names the
  version in `CHANGELOG.md`, which CI tags and publishes when it merges.
- The number is a patch release, such as `v0.4.0` -> `v0.4.1`. If `CHANGELOG.md` has anything
  under **Breaks** in `Unreleased`, skill `release` asks for a minor one. Say so in the question.
- For step 2, `<released>` is the newest tag, and `<base>` is `main`. The newest tag is
  the first line of `git tag --sort=-v:refname`.
- A flake gets the fix when somebody moves its pin to the new tag. `nixos-configs` is one.
