# 11. The sandbox pushes only its own branch
_Last modified: 2026-12-26_

On 2026-10-23, after the `v0.3.0` pull request merged, `git push origin
v0.3.0` and `git push origin --delete <the session's branch>` from the
cloud session both printed `Everything up-to-date` and exited 0, yet
neither reached GitHub. Pushing the tag by its full name,
`git push origin refs/tags/v0.3.0`, showed the real answer:

```
error: RPC failed; HTTP 403 curl 22 The requested URL returned error: 403
```

The session's git proxy accepts pushes to the session's own branch and
nothing else, `gh` has no valid login there, and the GitHub tools can't
make a tag. So `.github/workflows/release.yml` tags each release when its
pull request merges (skill `release`). After any push other than the
session's branch, confirm it with `git ls-remote origin <ref>` before
saying it happened.
