# 11. A cloud session cannot push a tag or delete a branch
_Last modified: 2026-12-26_

On 2026-10-23, after the `v0.3.0` pull request merged, `git push origin
v0.3.0` and `git push origin --delete <the session's branch>` from the
cloud session both printed `Everything up-to-date` and exited 0, yet
neither reached GitHub. Pushing the tag by its full name,
`git push origin refs/tags/v0.3.0`, showed the real answer:

```
error: RPC failed; HTTP 403 curl 22 The requested URL returned error: 403
```

The session's git proxy "rejects branch deletions and pushes of anything
other than a branch, such as a tag", as [Claude Code's
documentation](https://code.claude.com/docs/en/cloud-environments) says. It
accepts a push to any branch, unless GitHub protects it. `gh` had no valid
login there, and the GitHub tools can't make a tag. So
`.github/workflows/release.yml` tags each release when its pull request
merges (skill `release`). After such a push, confirm it with
`git ls-remote origin <ref>` before saying it happened.
