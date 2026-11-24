---
id: TASK-23
title: Pin the Dockerfile's python and uv base images by digest
status: Done
assignee: []
created_date: '2026-11-24T18:05:00Z'
updated_date: '2026-11-24T18:43:00Z'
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
- [x] #1 grep -nE '^FROM python:3\.14-slim@sha256:[0-9a-f]{64}$' Dockerfile matches
- [x] #2 grep -nE '^COPY --from=ghcr\.io/astral-sh/uv:[0-9]+\.[0-9]+\.[0-9]+@sha256:[0-9a-f]{64} /uv /usr/local/bin/uv$' Dockerfile matches, and grep -n ':latest' Dockerfile finds nothing
- [x] #3 The task notes record, for each pinned image, the lookup command and the index digest it printed when the pin was made
- [x] #4 tests/test_docker_packaging.py has a test that fails on a FROM or COPY --from= image reference without @sha256:<64 hex> or with :latest, shown by running it once against an unpinned copy of the Dockerfile (recorded in the notes)
- [x] #5 The README Docker section states the base images are pinned by digest, that the image changes only when a pin is bumped, and gives the digest lookup commands (grep for 'imagetools inspect')
- [x] #6 Two docker build runs in a row from a clean checkout produce the same image id, recorded in the notes with both ids (manual step, needs Docker and the network)
- [x] #7 uv run pytest, uv run mypy . and uv run ruff check . pass
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Plan: pin FROM python:3.14-slim and COPY --from=ghcr.io/astral-sh/uv to version+index digest; add an offline test in tests/test_docker_packaging.py that scans every FROM / COPY --from= image reference via a pure helper (so it can be run against an unpinned copy); update README 'Run it with Docker' with a pinned-base-images subsection and the imagetools lookup commands; verify with two back-to-back docker builds.

Digest lookups (2026-11-24, host docker buildx v0.39.0):
- `docker buildx imagetools inspect python:3.14-slim` -> index Digest: sha256:22eafb370920ad8b429e0aec3fff433e0669968519f5d60469d83729c138b28b (OCI image index; linux/amd64, linux/arm64/v8 and others)
- `docker buildx imagetools inspect ghcr.io/astral-sh/uv:latest` -> index Digest: sha256:d3b601f0c7b118bc1753febf7c41cc80981df678445e0254284eecf84db79a7d
- `docker buildx imagetools inspect ghcr.io/astral-sh/uv:0.13.9` -> index Digest: sha256:d3b601f0c7b118bc1753febf7c41cc80981df678445e0254284eecf84db79a7d (same as latest, so latest = 0.13.9; linux/amd64, linux/arm64)

Commit: `423c8e8` - task-23: pin the Dockerfile's python and uv base images by digest

AC #1/#2 greps match (Dockerfile:11 FROM python:3.14-slim@sha256:22eafb37..., Dockerfile:19 COPY --from=ghcr.io/astral-sh/uv:0.13.9@sha256:d3b601f0...); grep -c ':latest' Dockerfile = 0.

AC #4 unpinned-copy run: wrote master's Dockerfile (FROM python:3.14-slim, COPY --from=ghcr.io/astral-sh/uv:latest) over the pinned one, ran `uv run pytest tests/test_docker_packaging.py::test_dockerfile_image_references_pinned_by_digest` -> 1 failed: AssertionError: pin these by @sha256 index digest: ['python:3.14-slim', 'ghcr.io/astral-sh/uv:latest']. Restored the pinned Dockerfile. The helper is also covered permanently by test_unpinned_image_reference_detection (8 cases: pinned, tagless-unpinned, short digest, :latest with digest, COPY --from :latest/pinned, --platform flag + AS alias, numeric/alias stage refs).

AC #7: uv run mypy . (no issues, 29 files), uv run ruff check . (all passed). uv run pytest: 204 passed when the docker CLI can find compose. On this host the plain run has 1 failure, test_docker_compose_config_validates ("unknown shorthand flag: 'f'"), which fails identically on master: ~/.docker/cli-plugins/docker-compose is a stale symlink into a removed /Applications/Docker.app. Run with DOCKER_CONFIG=<tmp dir whose config.json sets cliPluginsExtraDirs=[/opt/homebrew/lib/docker/cli-plugins]> -> 204 passed. Host env issue, not touched (outside the repo). CI has no docker, so the test is skipped there.

Host venv: .venv was broken by a devcontainer run; uv picked Homebrew CPython 3.15.2 (no pydantic-core wheel, sdist build blocked by sandbox). Rebuilt locally with `uv sync --python 3.14` (matches the image); no project file changed.

AC #6 build evidence (clean `git clone --branch task-23` at 423c8e8, Colima, Docker 29.2.1, containerd image store, buildx v0.39.0):
- Default `docker build --progress=plain --iidfile` x2: build 1 sha256:56b04624aa4102e747f173f29dc9bcb5e993de29fb3d8ae3aa4a37f860023dd5, build 2 sha256:56626718695554d9e34df6bf9e6b5c0344cde57b216069a85798d30e60f0b4d2 -> DIFFERENT. Build 2 had every step CACHED (10/10), and BuildKit only loaded metadata for the pinned @sha256 refs. Both builds exported the same image manifest sha256:c3a32527ef2a5df953f3c2788b79d0cea9dd13aa1fd80302d6fc1492880fe7f8 and the same config sha256:6d115323f1ffd9195a714e91e6697da7bd2263744e3ba66bfa0d287e2e6b3aa4. Only the provenance attestation manifest differed (ba53bb0f... vs 75c971a3...), and with the containerd image store the image id is the manifest-list digest that wraps it.
- `docker build --provenance=false` x2: build 3 and build 4 both sha256:b5c06d8f6d7fc7d91419a3951d32b5a9084b05a32434794137ab250224fb0527 -> SAME, 10/10 CACHED.
Conclusion: the pins make the image content deterministic. On a containerd-image-store daemon, BuildKit's default provenance attestation still gives each build a new image id.

Commit: `b70a6c7` - task-23: note the containerd image store provenance caveat for stable image ids

AC #6 closed (user decision): pins verified by two --provenance=false builds giving the same id (sha256:b5c06d8f..., above); BUILDX_NO_DEFAULT_ATTESTATIONS=1 build 5 gave the same sha256:b5c06d8f6d7fc7d91419a3951d32b5a9084b05a32434794137ab250224fb0527. Default-flag ids on this containerd-store host differ only by the provenance attestation; README Docker section now carries that caveat and the two ways to turn it off. The deploying repo saw stable ids with plain docker build (classic image store, presumably), so pins alone cover it there.

Commit: `da901ce` - task-23: handle continuations, stage-name case and scratch in the pin guard

Commit: `dc4aa34` - task-23: drop comment and blank lines before joining continuations in the pin guard

Review: APPROVED by task-reviewer at dc4aa34 (SCORE 10, 0 findings). Earlier passes: APPROVED 7 at cd6d929 (4 minor: README 'driver-type:' colon, Dockerfile comment overclaimed a stable id, parser ignored backslash continuations, stage aliases matched case-sensitively and scratch was flagged), fixed in da901ce; APPROVED 9 there (1 minor regression: a comment ending in a backslash swallowed the next line), fixed in dc4aa34 by dropping comment and blank lines before joining continuations, as Docker does.

Final gate at dc4aa34: uv run mypy . clean, uv run ruff check . clean, DOCKER_CONFIG=<tmp, cliPluginsExtraDirs=/opt/homebrew/lib/docker/cli-plugins> uv run pytest -> 210 passed.

Follow-ups, not done here (out of scope): (1) a deploying host on the containerd image store also needs --provenance=false or BUILDX_NO_DEFAULT_ATTESTATIONS=1 for a stable image id (README caveat added); (2) .devcontainer/Dockerfile still uses ghcr.io/astral-sh/uv:latest (Ralph infra).
<!-- SECTION:NOTES:END -->
