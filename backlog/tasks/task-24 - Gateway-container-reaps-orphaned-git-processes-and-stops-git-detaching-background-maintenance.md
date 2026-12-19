---
id: TASK-24
title: >-
  Gateway container reaps orphaned git processes and stops git detaching
  background maintenance
status: Done
assignee: []
created_date: '2026-12-19T11:30:34Z'
updated_date: '2026-12-19T17:46:49Z'
labels: []
dependencies: []
priority: medium
ordinal: 24000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Why

On 2026-12-19, around 14:24–14:26 MSK, a read-only diagnosis of agentbox (by the mycloud session, during an unrelated out-of-memory investigation) found 249 zombie (`<defunct>`) `git` processes. Their parent is the python process of the okf-mcp-gateway container. Zombies hold PIDs and process-table entries, and their number grows for as long as the gateway runs, so a long-lived gateway will keep leaking them.

The likely cause, to be confirmed:
- The image starts the gateway as PID 1 (`CMD ["okf-mcp-gateway"]`, exec form), and the compose service sets no `init`.
- `git_source.py` runs git through `subprocess.run(...)`, which waits for and reaps its own direct child.
- But git detaches background work after a fetch (`gc --auto` / `maintenance --auto`, with `gc.autoDetach` true by default). Those detached git processes are re-parented to PID 1, the python gateway.
- Python never calls `wait()` for them, so they stay as zombies.

## Scope

In scope:
- Confirm the cause first. Reproduce it in the gateway container (repeated refreshes, then `ps -eo pid,ppid,stat,comm` inside the container), or explain from evidence if it differs. Record the finding in the task notes.
- Make PID 1 reap orphans: `init: true` on the gateway service in `docker-compose.yml` (Docker's bundled tini), or an equivalent init as the image's entrypoint.
- Stop the gateway's git calls from detaching background maintenance in the cache checkouts. Pass `-c gc.autoDetach=false -c maintenance.autoDetach=false` on every `git` invocation, or `-c gc.auto=0` if maintenance is not wanted in a throwaway shallow cache. Pick one and say why in the README.
- Tests and README updates.

Out of scope:
- Redeploying the gateway on agentbox. That is an operator step on the box, done by the mycloud session with Paul's OK.
- Changing clone/fetch semantics, refresh TTLs or auth.
- The agentbox out-of-memory issue (agterm-server), which is unrelated.

## Files

- `docker-compose.yml` (exists): the gateway service gets `init: true`.
- `Dockerfile` (exists): only if an in-image init is chosen instead of compose `init`.
- `src/okf_mcp_server/gateway/git_source.py` (exists): the `git` argument vectors and the `subprocess.run` wrapper (around line 110).
- `tests/test_git_source_auth.py` (exists) and `tests/test_docker_packaging.py` (exists): assertions for the git `-c` flags and the compose `init` setting.
- `README.md` (exists): the Gateway section explains the init and the maintenance setting.

## Source

Source: /Users/paul/Private/Projects/ai/bosun@bd32daa47a82-dirty
Source evidence: the mycloud session's read-only agentbox diagnosis, 2026-12-19 (249 zombie git children of the okf-mcp-gateway container's python). There is no source design doc.

## Before starting (destination Claude validation checklist)

Before running this task, verify:
1. All `(exists)` file paths in the Files section still exist in this repo.
2. Each AC is objectively pass/fail (a grep, test invocation, build command, or visible behavior, not "works correctly").
3. All dependencies in the task's frontmatter are status=Done.
4. Out-of-scope items are not accidentally pulled in by ambiguous AC.

If anything is unclear or any check fails: STOP and ask the user. Do NOT start work blindly.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The task notes record the confirmed cause of the zombie git processes, from a reproduction in the gateway container or from code evidence
- [x] #2 docker-compose.yml's gateway service sets init: true (or the image runs an init as PID 1), and a test in tests/test_docker_packaging.py asserts it
- [x] #3 Every git invocation in src/okf_mcp_server/gateway/git_source.py disables detached background maintenance (gc.autoDetach/maintenance.autoDetach false, or gc.auto=0), and a test asserts the flags on clone and fetch
- [x] #4 README.md's Gateway section explains the init and the git maintenance setting
- [x] #5 uv run mypy . && uv run ruff check . && uv run pytest pass
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Plan: (1) reproduce in the gateway container; (2) compose init: true + packaging test; (3) _run_git prefixes every git call with -c gc.autoDetach=false -c maintenance.autoDetach=false, tests assert the prefix on clone and fetch (and all other calls); (4) README Gateway section; (5) rebuild and re-run the reproduction with the fix.

Confirmed cause (AC #1), reproduced 2026-12-19 on host Docker (Colima, Docker 29.2.1) with the gateway image built from master f37e3d9 (git 2.47.3 from Debian, PID 1 = /app/.venv/bin/python /app/.venv/bin/okf-mcp-gateway). Setup: a bare file:///src/acme.git owner in a volume, 20x POST /acme/refresh issued from inside the container, zombies counted from /proc/*/status (the slim image has no ps). Script: scratchpad repro24.sh.
- baseline: 20 zombies, all 'git ppid=1': exactly one per refresh; the startup clone leaves none.
- --init (what compose init: true does; PID 1 = /sbin/docker-init -- okf-mcp-gateway): 0 zombies.
- GIT_CONFIG gc.auto=0: still 20 zombies.
- GIT_CONFIG gc.autoDetach=false + maintenance.autoDetach=false: 0 zombies.
Mechanism (matches git 2.47 source, run-command.c prepare_auto_maintenance + builtin/gc.c maintenance_run_tasks): every git fetch ends by running 'git maintenance run --auto --quiet --detach' (detach taken from maintenance.autoDetach, falling back to gc.autoDetach, default true). With --detach, maintenance takes its lock and daemonize()s BEFORE checking whether any task's auto condition is met, so each fetch forks one background git that exits almost at once. Its parent has already exited, so it is re-parented to PID 1. The Python gateway never wait()s for it, so it stays <defunct>. subprocess.run reaps only its direct child, git fetch. gc.auto=0 only switches off the gc task's condition, which is checked after the fork, so it does not help. The task description's guess is right except for the gc.auto=0 option.

Decision: keep both fixes. The flags stop the leak at its source: auto-maintenance still runs, in the foreground, so the cache checkouts stay packed. The init reaps any other orphan.

Implemented: _run_git runs [*GIT_COMMAND, *args] with GIT_COMMAND = (git, -c, gc.autoDetach=false, -c, maintenance.autoDetach=false); call sites pass args without 'git', so no call can skip the flags. docker-compose.yml gateway: init: true. Tests: test_every_git_call_keeps_auto_maintenance_in_the_foreground (clone, remote set-url, fetch, reset, rev-parse all start with the flags), the existing clone/fetch argv assertions updated to the prefix, test_compose_gateway_runs_an_init_as_pid_1. README 'Run it with Docker' gained an 'Init and git maintenance' block.

Verification after the fix (image okf-mcp-gateway:t24-after built from the working tree, same repro):
- no init, code flags only: 20 refreshes -> 0 zombies (PID 1 is still the python gateway).
- compose: `docker compose -p okf24check -f docker-compose.yml -f <override image=t24-after> run --rm --no-deps gateway` -> PID 1: /sbin/docker-init -- sh -c ... ; project volume/network removed afterwards. `docker compose config` renders init: true.
- uv run mypy . clean; uv run ruff check . clean; DOCKER_CONFIG=<tmp with cliPluginsExtraDirs> uv run pytest -> 212 passed (the real-git gateway integration tests exercise the -c flags end to end). Two lines at 89 chars (git_source.py docstring, test fake_run signature) were already 89 on master; untouched.
- Out of scope, not done: redeploying the gateway on agentbox.

Commit: `9a6bbac` - task-24: reap orphaned git processes and keep git auto-maintenance in the foreground

Review pass 1: APPROVED 8 at 9a6bbac with 2 minor findings, both fixed in the next commit.
(1) The gc.auto=0 claim was too broad. The reviewer's trace on host git 2.56.1 shows that -c gc.auto=0 makes fetch skip the maintenance child entirely. The README, the GIT_COMMAND comment and the test docstring now limit the fork-before-check / gc.auto=0-doesn't-help statements to git 2.47, the image's Debian git. The autoDetach flags give --no-detach on both versions.
(2) The 89-char _run_git docstring line is rewrapped.
Clarification of the earlier notes: the 'GIT_CONFIG gc.auto=0' and 'GIT_CONFIG ...autoDetach' runs set GIT_CONFIG_COUNT / GIT_CONFIG_KEY_n / GIT_CONFIG_VALUE_n env vars, which every git command reads. The reviewer confirmed the gc.auto=0 result separately with a -c run and GIT_TRACE2_EVENT, which showed one --detach region per fetch.

Commit: `54fc96d` - task-24: scope the gc.auto=0 note to git 2.47 and rewrap a long docstring line

Commit: `b81842d` - task-24: rewrap the README maintenance bullet

Review: APPROVED b81842df43314e25505d5ca30d438b2ecd7328ae (task-reviewer, SCORE 9, 0 blocking). Earlier passes: APPROVED 8 at 9a6bbac (gc.auto=0 claim too broad; 89-char docstring line), fixed in 54fc96d; APPROVED 8 there (one 107-char README line left by an edit), rewrapped in b81842d. Remaining minor, deliberately left: tests/test_git_source_auth.py:89 fake_run signature is 89 chars, predates this branch.

Final gate at b81842d: mypy clean, ruff check clean, pytest 212 passed (with the DOCKER_CONFIG compose-plugin workaround on this host).

Operator follow-up (out of scope, not done): redeploy the gateway on agentbox so it picks up init: true and the git flags; existing zombies go away when the old container is replaced.
<!-- SECTION:NOTES:END -->
