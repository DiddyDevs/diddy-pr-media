# diddy-pr-media

Screenshots and recordings for pull requests in [DiddyDevs/diddy](https://github.com/DiddyDevs/diddy).
They live here so that `diddy` itself never carries PR-only images in its history.

- One folder per pull request: `<pr-number>/<name>.png` (or `.mp4`, `.webm`, …).
- Embed in the PR with `https://raw.githubusercontent.com/DiddyDevs/diddy-pr-media/main/<pr-number>/<name>.png`.
  Videos do not play inline from there: link them.
- Never upload secrets or personal data: no tokens, recovery keys, real accounts, rooms or messages.
  Use a local test homeserver with made-up users.

Contributors can simply drag images into the PR description on GitHub instead; this repo is
for uploads from the command line (coding agents), since the GitHub API has no attachment upload.
