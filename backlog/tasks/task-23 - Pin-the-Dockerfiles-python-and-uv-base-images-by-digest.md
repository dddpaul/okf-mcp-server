---
id: TASK-23
title: Pin the Dockerfile's python and uv base images by digest
status: In Progress
assignee: []
created_date: '2026-11-24T18:05:00Z'
updated_date: '2026-11-24T18:12:00Z'
labels: []
dependencies: []
priority: medium
ordinal: 23000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Why

The Dockerfile builds from two floating references, `FROM python:3.14-slim` and `COPY --from=ghcr.io/astral-sh/uv:latest`. BuildKit asks the registries what both tags point at on every build. Whenever either one has moved upstream since the last build, the whole image misses the cache and gets a new id, and `docker compose up -d` then recreates the gateway container. A deployment that runs `docker build` + `docker compose up -d` from configuration management on every pass (the source repo does) therefore restarts the gateway at unpredictable times, cutting off connected MCP clients, even though nothing in this repo changed.

The source repo measured it on 2026-11-24: two back-to-back `docker build --progress=plain` runs were fully cached and gave the same image id, with every Dockerfile step `CACHED`; the only work was BuildKit's "load metadata for docker.io/library/python:3.14-slim" and "load metadata for ghcr.io/astral-sh/uv:latest". The two rebuilds it saw line up with upstream moves: python:3.14-slim was republished 2026-11-24T14:09Z, and uv 0.13.9 was released 2026-11-17. The user chose to pin both images by digest, so the image changes only on a deliberate bump, like the deployment's other pinned versions.

## Scope

In scope:
- Pin `python:3.14-slim` by digest: `FROM python:3.14-slim@sha256:<digest>`, keeping the tag for readability.
- Pin uv to a version tag plus digest: `COPY --from=ghcr.io/astral-sh/uv:<version>@sha256:<digest> /uv /usr/local/bin/uv`.
- Pin the multi-arch index digest (the manifest list), not one platform's manifest, so the image still builds on amd64 and arm64. One way to read it:

  ```sh
  docker buildx imagetools inspect python:3.14-slim
  docker buildx imagetools inspect ghcr.io/astral-sh/uv:0.13.9
  ```

  The `Digest:` at the top (the index) is the one to pin. On 2026-11-24 they were `python:3.14-slim@sha256:22eafb370920ad8b429e0aec3fff433e0669968519f5d60469d83729c138b28b` and `uv:latest` = 0.13.9 `@sha256:d3b601f0c7b118bc1753febf7c41cc80981df678445e0254284eecf84db79a7d`. Re-read them when you pin; take whatever is current then and record it.
- An offline test in `tests/test_docker_packaging.py` that fails when any `FROM` or `COPY --from=` image reference in the Dockerfile lacks `@sha256:<64 hex>`, and when one uses `:latest`. Update `test_dockerfile_slim_base_with_git_and_uv` if the pinned line breaks its matching.
- The README "Gateway" Docker section: the base images are pinned, the image changes only when a pin is bumped, and the commands to look up new digests.

Out of scope:
- Upgrading Python's minor version or changing anything else in the Dockerfile (apt packages, CA handling, user, layers).
- Automated digest bumping (Renovate, Dependabot, CI).
- The deploying repo's configuration management; it picks the change up from this repo's master.

## Files

- `Dockerfile` (exists): the `FROM` and `COPY --from=` lines
- `tests/test_docker_packaging.py` (exists): the pin test
- `README.md` (exists): the Docker section, around "Run it with Docker"

## Source

Source: <deploying repo>@b3196b4 (its TASK-138)
Source context (read-only, not in this repo): the deploying repo's notes on that task hold the two back-to-back build logs.

## Before starting (destination Claude validation checklist)

Before running this task, verify:
1. All `(exists)` file paths in the Files section still exist in this repo.
2. Each AC is objectively pass/fail (a grep, test invocation, build command, or visible behavior - not "works correctly").
3. All dependencies in the task's frontmatter are status=Done.
4. Out-of-scope items are not accidentally pulled in by ambiguous AC.

If anything is unclear or any check fails: STOP and ask the user. Do NOT start work blindly.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 grep -nE '^FROM python:3\.14-slim@sha256:[0-9a-f]{64}$' Dockerfile matches
- [ ] #2 grep -nE '^COPY --from=ghcr\.io/astral-sh/uv:[0-9]+\.[0-9]+\.[0-9]+@sha256:[0-9a-f]{64} /uv /usr/local/bin/uv$' Dockerfile matches, and grep -n ':latest' Dockerfile finds nothing
- [ ] #3 The task notes record, for each pinned image, the lookup command and the index digest it printed when the pin was made
- [ ] #4 tests/test_docker_packaging.py has a test that fails on a FROM or COPY --from= image reference without @sha256:<64 hex> or with :latest, shown by running it once against an unpinned copy of the Dockerfile (recorded in the notes)
- [ ] #5 The README Docker section states the base images are pinned by digest, that the image changes only when a pin is bumped, and gives the digest lookup commands (grep for 'imagetools inspect')
- [ ] #6 Two docker build runs in a row from a clean checkout produce the same image id, recorded in the notes with both ids (manual step, needs Docker and the network)
- [ ] #7 uv run pytest, uv run mypy . and uv run ruff check . pass
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Plan: pin FROM python:3.14-slim and COPY --from=ghcr.io/astral-sh/uv to version+index digest; add an offline test in tests/test_docker_packaging.py that scans every FROM / COPY --from= image reference via a pure helper (so it can be run against an unpinned copy); update README 'Run it with Docker' with a pinned-base-images subsection and the imagetools lookup commands; verify with two back-to-back docker builds.

Digest lookups (2026-11-24, host docker buildx v0.39.0):
- `docker buildx imagetools inspect python:3.14-slim` -> index Digest: sha256:22eafb370920ad8b429e0aec3fff433e0669968519f5d60469d83729c138b28b (OCI image index; linux/amd64, linux/arm64/v8 and others)
- `docker buildx imagetools inspect ghcr.io/astral-sh/uv:latest` -> index Digest: sha256:d3b601f0c7b118bc1753febf7c41cc80981df678445e0254284eecf84db79a7d
- `docker buildx imagetools inspect ghcr.io/astral-sh/uv:0.13.9` -> index Digest: sha256:d3b601f0c7b118bc1753febf7c41cc80981df678445e0254284eecf84db79a7d (same as latest, so latest = 0.13.9; linux/amd64, linux/arm64)
<!-- SECTION:NOTES:END -->
