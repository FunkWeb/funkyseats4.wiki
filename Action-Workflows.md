# CI and publishing

The project has two GitHub Actions workflows:

| Workflow | File | Runs when |
| --- | --- | --- |
| CI | `.github/workflows/ci.yml` | A pull request targets `dev` or `main`, or another workflow calls it |
| Build then publish | `.github/workflows/build-then-publish.yml` | Something is pushed to `main`, or someone starts it manually |

## Flow

```mermaid
flowchart LR
    A[Feature branch] -->|PR| B[dev]
    B -.->|CI runs on the PR| B
    B -->|Release PR| C[main]
    C -.->|CI runs on the PR| C
    C --> D[CI job]
    D -->|passes| E[Build backend + frontend]
    E -->|both build| F[Push to GHCR]
    D -->|fails| X[Nothing published]
    E -->|a build fails| X
```

1. **Feature work goes into `dev`.** Every pull request into `dev` runs CI. If CI fails, the PR should not be merged.
2. **Releases go from `dev` into `main`.** The release PR also runs CI, so problems are caught before the merge. Once merged, CI runs again as part of publishing, against the commit that actually landed on `main`.
3. **A push to `main` starts the publish workflow.** It runs in this order:
   1. **CI.** The publish workflow calls `ci.yml`. If any check fails, the workflow stops and nothing is published.
   2. **Build.** The backend and frontend images are built without being pushed. If either build fails, nothing is published, so the registry never ends up with a new backend next to an old frontend.
   3. **Push.** The workflow logs in to GHCR and pushes both images. The builds from the previous step are reused from cache.

## What CI checks

CI runs in a `node:24` container with a MySQL 8.4 service for the integration tests:

- `npm ci`
- `npm run format:check`
- `npm run lint`
- `npm run typecheck`
- `npm run build`
- `npm run build:frontend`
- `npm test`
- `npm run test:integration`

Pull requests that only change Markdown files or issue templates skip CI.

## Published images

| Image | Dockerfile |
| --- | --- |
| `ghcr.io/funkweb/funkyseats4-backend` | `backend/Dockerfile` |
| `ghcr.io/funkweb/funkyseats4-frontend` | `frontend/Dockerfile` |

Each image gets two tags:

- `latest`: the most recent successful publish from `main`
- `sha-<short-sha>`: the commit the image was built from, for pinning a specific version or rolling back

## Permissions

- The workflow as a whole has only `contents: read`.
- Only the `publish` job has `packages: write`, so the CI job can't write to the registry.
- The workflow logs in to GHCR with the built-in `GITHUB_TOKEN`. No extra secrets are needed.

## Concurrency

- Publish runs on the same branch never run in parallel and are never cancelled. If two merges land close together, they publish one after the other, so `latest` always matches the newest commit.
- On pull requests, a new push to the PR cancels the CI run that's still going for that PR.

## Things to know

- **CI runs twice per release.** It runs once on the release PR and once in the publish workflow after the merge. If the second run fails even though the PR passed, `main` is ahead of the registry and GHCR keeps serving the last good images. Fix the problem on `dev` and make a new release PR.
- **Every push to `main` publishes, including docs-only changes.** The CI workflow's docs filter doesn't apply when the publish workflow calls it.
- **Manual runs from other branches only get a `sha-` tag.** `latest` is only set on `main`.