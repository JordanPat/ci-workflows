# ci-workflows

Reusable GitHub Actions workflows shared by my projects.

| Workflow | What it does |
|---|---|
| `node-check.yml` | Locked install, lint, test, build; saves the build |
| `python-check.yml` | Pinned install, lint, test |
| `security.yml` | npm and Python vulnerability audits, zizmor on workflows |
| `firebase-deploy.yml` | Deploys that saved build and verifies the site serves it |
| `pr-comment.yml` | Posts the preview link on the pull request |

## Rules

- This repo is public. Never put secrets, private project details or
  project-specific settings in it.
- Every action is pinned to a full commit ID. Dependabot proposes updates.
- Only the deploy job gets a credential, and it runs no project code.
- Call these workflows by commit ID, with the release in a comment, so a change
  here reaches a project only when that project merges the update.

## Example

```yaml
jobs:
  check:
    uses: JordanPat/ci-workflows/.github/workflows/node-check.yml@<commit> # v1.0.0
    with:
      working-directory: web
```

## Releasing

Merge to `main`, wait for CI, then tag the commit (`v1.2.3`). Tags are never moved.
