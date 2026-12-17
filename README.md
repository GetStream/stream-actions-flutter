# stream-actions-flutter

Shared GitHub Actions workflows and composite actions for Stream's Flutter repositories.

## Usage

Call a reusable workflow from another repository, pinned to a commit SHA:

```yaml
jobs:
  example:
    uses: GetStream/stream-actions-flutter/.github/workflows/<workflow>.yml@<sha>
```

Each workflow's header says which events to call it on, which permissions to grant, and its inputs.

Call a composite action as a step, pinned the same way:

```yaml
steps:
  - uses: GetStream/stream-actions-flutter/.github/actions/<action>@<sha> # main
```

Each action's `description` and header comment say what the job needs, and its inputs and outputs.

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
| [`flutter-web-target`](.github/actions/flutter-web-target/action.yml) | Works out where a Flutter web build deploys on flutter.getstream.io, and the `flutter build web` arguments for it. |
| [`flutter-web-deploy`](.github/actions/flutter-web-deploy/action.yml) | Uploads a Flutter web build to flutter.getstream.io. |
| [`flutter-web-remove`](.github/actions/flutter-web-remove/action.yml) | Removes a pull request's web build from flutter.getstream.io. |
| [`flutter-web-pr-comment`](.github/actions/flutter-web-pr-comment/action.yml) | Comments the link to a pull request's web build on the pull request. |
| [`sbom`](.github/actions/sbom/action.yml) | Writes a CycloneDX SBOM for each given pub package: its dependencies and the native libraries its plugins pull in. |

## Web deploys

The Flutter web demos are hosted at `https://flutter.getstream.io/<app>/`: prod at `/<app>/`, beta at `/<app>/beta/`, and pull requests labeled `build` at `/<app>/pr/<number>/`. The four `flutter-web-*` actions hold what every repository must do the same way:

- `flutter-web-target` turns an app and flavor (`prod`, `beta`, `pr`) into the bucket path, the URL, the account to deploy as, and the `flutter build web` arguments: the base href, the `WEB_FLAVOR` and `WEB_STORAGE_PREFIX` dart-defines, and on pull request builds `WEB_HASH_URLS` and `WEB_PR_NUMBER`.
- `flutter-web-deploy` signs in, uploads the build, and on prod and beta removes the app's pull request builds last deployed over 30 days ago.
- `flutter-web-remove` removes a pull request build, and `flutter-web-pr-comment` keeps the link comment on the pull request.

Each repository writes its own jobs around them: checkout, its own Flutter setup and build, and the job settings (environment, permissions, concurrency and, for pull request builds, the label conditions; stream-core-flutter's [`pr_web_build.yml`](https://github.com/GetStream/stream-core-flutter/blob/main/.github/workflows/pr_web_build.yml) is the example to copy). Prod and beta jobs run in the GitHub environment `flutter-web`, limited to the branches and tags that publish; pull request jobs run in `flutter-web-pr`, without branch rules, as an account that can only write under `/<app>/pr/`.

They are composite actions, not reusable workflows, so the Google Cloud sign-in uses the calling job's own OIDC token, with its repository and environment. Callers pin them by commit, so keep their inputs and outputs backward compatible.
