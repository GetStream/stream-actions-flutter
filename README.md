# stream-actions-flutter

Shared GitHub Actions workflows and composite actions for Stream's Flutter repositories.

## Usage

Call a reusable workflow from another repository, pinned to a commit SHA:

```yaml
jobs:
  example:
    uses: GetStream/stream-actions-flutter/.github/workflows/<workflow>.yml@<sha>
```

Each workflow documents its inputs, required permissions and an example call at the top of its file.

## Workflows

| Workflow | Purpose |
| --- | --- |
| [`commit_artifact.yml`](.github/workflows/commit_artifact.yml) | Commits files from an uploaded artifact to a branch as the CI bot. |
| [`detect_changes.yml`](.github/workflows/detect_changes.yml) | Reports whether a pull request or push changes any of the given paths. |
| [`pr_review_labels.yml`](.github/workflows/pr_review_labels.yml) | Keeps `ready` / `pending` / `approved` review labels in sync. |
| [`pr_version_labels.yml`](.github/workflows/pr_version_labels.yml) | Labels a pull request with the major version it targets, such as `v10`. |

## Actions

| Action | Purpose |
| --- | --- |
| [`bot-commit`](.github/actions/bot-commit/action.yml) | Commits files through the GitHub API so the commit is signed and attributed to a GitHub App. |
