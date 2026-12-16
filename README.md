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
