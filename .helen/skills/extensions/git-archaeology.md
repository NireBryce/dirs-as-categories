# git-archaeology in dirs-as-categories

- After reading the commit message, look for the pull request, which often
  says more. This prints its number and link, also in a cloud session, where
  `gh pr` is refused:

  ```sh
  gh api "repos/{owner}/{repo}/commits/<sha>/pulls" --jq '.[] | "\(.number) \(.html_url)"'
  ```

- A date in a comment is the date of an event, so it cannot go stale. Say what
  it is the date of.
