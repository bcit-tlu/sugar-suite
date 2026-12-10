# AGENTS.md

Tooling: run this repo's CLIs via `nix-shell --run` (or `direnv exec .` after `direnv allow`) before concluding a tool is missing. Use the repo's `shell.nix` first and provision any tools it does not provide separately.

## Setup Commands

- Install dependencies: `npm install`
- Build for production: `npm run build`
- Preview (build + serve): `npm run preview`
- Quick build + preview: `npm run quick`
- Run tests: `npm test`
- Helm lint: `helm lint charts/`
- Helm validate: `helm template test charts/ | kubeconform -strict -summary -schema-location default -ignore-missing-schemas`
- Verify CDN rewrite initContainer: `bash tests/helm-cdn-rewrite.sh`
- Verify dist/ is host-agnostic for CDN upload: handled by the reusable `bcit-tlu/.github/.github/actions/cdn-verify@main` composite action in CI (no upload-side rewrite — promotion is a server-side copy).
- Use `nix-shell -p {binary}` for ad-hoc tools not in PATH.
  - Preferred form: `nix-shell -p {binary} --run "<command>"`
  - Examples:
    - `nix-shell -p kubernetes-helm --run "helm lint charts/"`
    - `nix-shell -p nodejs --run "npm test"`

## Code Style

- CSS/JS authoring framework — SCSS variables, mixins, and partials
- jQuery for interactive features (accordion, tabs, flashcards, etc.)
- Follow conventional commit format for PR titles
- License: MPL-2.0

## Project Structure

- `/source/scss` — SCSS source (variables, mixins, partials)
- `/source/js` — JavaScript feature modules (jQuery-based)
- `/source/js/analytics` — OTel browser analytics (logs only); esbuild IIFE prepended to `lat.js`, exports to the flux-fleet public collector `https://telemetry.ltc.bcit.ca/v1/logs`; `service.name=sugar-suite` must stay in the collector's `transform/analytics-scope` allowlist
- `/source/experimental` — Experimental SCSS/JS features
- `/public` — Static assets served by nginx
- `/charts` — Helm chart for Kubernetes deployment (flat layout)
- `/conf.d` — Nginx server configuration (health endpoints, caching, logging)
- `/.github/workflows/` — CI/CD pipelines
- `/tests` — Jest test files
- `.devcontainer/` — Devcontainer config, k3d cluster scripts, Skaffold

## CI/CD

- CI uses shared `bcit-tlu/.github` reusable workflows: `oci-build.yaml` (image build), `helm-lint.yaml` (chart lint + kubeconform), and `helm-publish.yaml` (package + push + cosign-sign)
- `helm-lint` validates Helm charts on every push and PR via the shared `helm-lint.yaml` (passes `extra_command: bash tests/helm-cdn-rewrite.sh`)
- `release-please` manages versioning via conventional commits (`release-type: "simple"`)
- Version is tracked in `.release-please-manifest.json` and `Chart.yaml` (`# x-release-please-version` annotations)
- Images are published to `ghcr.io/bcit-tlu/sugar-suite/sugar-suite`
- Charts are published to `oci://ghcr.io/bcit-tlu/sugar-suite/charts`
- Dependency updates are handled by self-hosted Renovate (GitHub Actions, `GITHUB_TOKEN` — no third-party app), configured by root `renovate.json` extending the shared `bcit-tlu/.github` preset (`github>bcit-tlu/.github//.github/renovate/default` → `.github/renovate/default.json`); all minor/patch updates are batched into one long-lived PR (branch `renovate/all-minor-patch`), major updates open separate PRs, and releases younger than 7 days (`minimumReleaseAge`) are held back — security fixes bypass the delay. `packageManager` in `package.json` pins npm to the version bundled in the Dockerfile's `node:` image so Renovate regenerates `package-lock.json` with the same npm used by production builds. PRs are opened by `github-actions[bot]`; CI on those PRs requires one-time approval from a write-access user (GitHub bot-PR security gate). The thin caller `renovate.yaml` runs the shared `bcit-tlu/.github/.github/workflows/renovate.yaml` on a weekday schedule

### Workflow map

- `ci-cd.yaml` — push/PR to `main`: shared `helm-lint.yaml`, reusable OCI build, RC Helm chart publish from `main` via shared `helm-publish.yaml`; verifies dist/ is host-agnostic, uploads it verbatim to the repo container on the latest CDN account (`CDN_ACCOUNT_NAME_LATEST`, communal) under the dist content-hash prefix, writes the `.by-commit/<sha>` lookup, then prunes old latest refs
- `pr-title-lint.yaml` — thin caller of shared `bcit-tlu/.github` `pr-title-lint.yaml`; enforces Conventional Commit PR titles
- `release-please.yaml` — thin caller of shared `bcit-tlu/.github` `release-please.yaml`; runs release-please on `main`, guards stale `release-as` pins, dispatches `helm-publish.yaml`/`release-retag.yaml`
- `helm-publish.yaml` — thin caller of shared `bcit-tlu/.github` `helm-publish.yaml`; publishes signed Helm chart for release tags (`vX.Y.Z`) or manual dispatch, rejects tags whose chart predates the `cdn.contentRef` schema (`resolve-tag`), resolves the tag's commit to a content ref via `.by-commit/<sha>` and server-side copies the prefix latest→stable (`cdn-promote`, `CDN_ACCOUNT_NAME_STABLE`, dedicated `sugarsuitestable`), updates `.stable-current`/`.stable-history`, and prunes old stable refs
- `release-retag.yaml` — thin caller of shared `bcit-tlu/.github` `release-retag.yaml`; retags `sha-<commit>` image to semver + optional `latest` (highest stable only), then signs
- `renovate.yaml` — thin caller of shared `bcit-tlu/.github` `renovate.yaml`; runs self-hosted Renovate on a weekday schedule

Reusable workflows live in `bcit-tlu/.github/.github/workflows/`: `oci-build.yaml`, `cdn-build-assets.yaml`, `cdn-upload.yaml`, `helm-lint.yaml`, `helm-publish.yaml`, `pr-title-lint.yaml`, `release-please.yaml`, `release-retag.yaml`, `renovate.yaml`.

### CDN channel isolation

- Latest and stable are separate **storage accounts**, not containers — the channel boundary is at the account level so a latest-scoped credential can never address stable
- Containers are always `<repo>`; the channel is selected by `CDN_ACCOUNT_NAME_{LATEST,STABLE}` + OIDC (`AZURE_CLIENT_ID_{LATEST,STABLE}` via the `latest`/`stable` GitHub Environments, UAMI scoped to the repo's container) + `CDN_BASE_URL_{LATEST,STABLE}` (per-env Front Door endpoint hostnames)
- Public path is `/<repo>/<ref>/` on both endpoints — identical shape, different host; `<ref>` is the content hash of the uploaded file set, and release promotion is a server-side blob copy of that prefix (the `stable` UAMI has Blob Data Reader on the repo's latest container)

### Release/versioning

- Config: `release-please-config.json`; state: `.release-please-manifest.json`
- Versioned files kept in sync by release-please:
  - `package.json`, `package-lock.json` (root + `packages['']`)
  - `charts/Chart.yaml` (`version` + `appVersion`)
- Tags: `vX.Y.Z`

### OCI + signing

- Registry: `ghcr.io`
- Image: `ghcr.io/<owner>/<repo>/sugar-suite`
- Charts: `oci://ghcr.io/<owner>/<repo>/charts`
- Cosign keyless signing for both images and Helm charts

### Helm chart

- Chart root: `charts/`; templates in `charts/templates/`
- Chart/image lockstep: RC chart publish in CI uses image RC version output; release chart publish uses release tag version
- Optional zone anti-affinity via `values.yaml` (`zoneAntiAffinity.enabled`)

## Deployment

- Deployed to Kubernetes via Flux CD (see `bcit-tlu/flux-fleet`)
- Ingress: `sugar-suite.<CLUSTER_ENV>.ltc.bcit.ca`
- Runtime: nginx-unprivileged serving static assets on port 8080
- Health endpoints: `/healthz`, `/healthz/startup`, `/healthz/ready`

### Container/runtime

- Multi-stage Dockerfile: builder (`node:24-alpine`) → runtime (`nginx/nginx-unprivileged`; `nginxinc/` repo is retired)
- Runtime config: `conf.d/default.conf` (static asset caching + structured logs)
- Compose files:
  - `docker-compose.yml` — local dev (`vite preview` on port `9000`)
  - `docker-compose.prod.yml` — local prod-like nginx run (port `8080`)

### Devcontainer/k3d/skaffold

- Devcontainer config: `.devcontainer/devcontainer.json`
- Shared env source of truth: `.devcontainer/scripts/env.sh`
- Local cluster bootstrapping: `make cluster` / `.devcontainer/scripts/cluster.sh`
- Local chart pull/unpack: `.devcontainer/scripts/app-chart.sh` → `app-chart/`
- Skaffold config: `.devcontainer/skaffold/skaffold.yaml`

## Development Workflow

- Default PR loop (no need to be asked): after every push, wait for all applicable checks — including Devin Review and github-code-quality when configured — to finish. Fix valid findings (≤3 rounds), explain false positives, and resolve every thread. Report success or admin-merge only once all applicable checks pass and all threads are resolved. If checks still fail or threads stay open after three rounds, stop and summarize the blocker for the user instead of merging. An instruction to "admin-merge" never skips this wait.
- Create feature branches from `main`
- Do issue/PR work in a git worktree, not the main checkout: `git fetch origin && git worktree add .worktrees/<name> -b <type>/<issue>-<slug> origin/main` (`.worktrees/` is gitignored)
- Keep the main checkout on a clean, up-to-date `main`; after the PR merges, `git worktree remove .worktrees/<name>` (`git worktree prune` clears stale registrations)
- Use pull requests for code review
- PR titles must follow conventional commit format (enforced by `pr-title-lint.yaml`)
- Squash commits before merging

## Agent Change Guardrails

When changing operational behavior, update all coupled files in the same PR:

- Workflow logic ↔ release docs/config (`.github/workflows/*`, `release-please-config.json`)
- Chart behavior ↔ chart defaults/templates (`charts/values.yaml`, `charts/templates/*`)
- Container behavior ↔ Docker/nginx/compose (`Dockerfile`, `conf.d/default.conf`, `docker-compose*.yml`)
- Local tooling behavior ↔ devcontainer/make scripts (`Makefile`, `.devcontainer/scripts/*`, `.devcontainer/skaffold/*`)

Keep comments short and intent-focused; avoid long narrative comments unless they capture non-obvious constraints.
