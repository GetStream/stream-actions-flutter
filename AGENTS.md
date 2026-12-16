# AGENTS.md

## Repinning this repo's own actions

Workflows here call this repo's own actions by commit SHA, for example `commit_artifact.yml` calls `GetStream/stream-actions-flutter/.github/actions/bot-commit@<sha> # main`. A `./` path would point at the caller's repo, and Dependabot ignores these references.

When you change a file that another file here references as `GetStream/stream-actions-flutter/...@<sha>`:

1. Merge the change on its own.
2. In a follow-up PR, repin every reference to it to the merge commit on `main`.

For example, after a change to `bot-commit` merges, a follow-up PR repins `bot-commit` in `commit_artifact.yml`.

To find the references:

```bash
grep -rn "^ *uses: GetStream/stream-actions-flutter/" .github
```
