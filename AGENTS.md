# Guide for coding agents and contributors

This file is read by AI coding assistants and by people. Everything here applies to both.

## Pull requests and review

- **Pull requests:** keep `WIP:` at the start of the title while the work is
  unfinished. When a PR is ready to merge, remove the `WIP:` prefix as you push,
  then wait for the external review on the PR for at most 3 minutes. If no
  review has arrived by then, say so and carry on; do not keep waiting.
- **File length:** 400 lines per file is preferred and 500 is a hard limit. The
  review gate blocks a PR that adds a file over 500 lines, or makes a file longer
  when the result is over 500 lines. Move code into helper files; there is no
  justification line. A file already over 500 that the PR does not grow is
  reported as debt and does not block. Fixtures, snapshots, vendored code, the
  SQL schema mirror and generated code are exempt.
- **Pull request size:** a pull request whose diff is over 250,000 characters
  is split into multiple pull requests.
- **Style:** plain commits and PRs written for people, saying what changed and
  why. No emojis and no em or en dashes in prose, comments or commit messages.
