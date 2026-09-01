---
id: TASK-22
title: Add regression guard for on-access refresh reflecting a HEAD advance
status: Done
assignee: []
created_date: '2026-09-01 16:39'
updated_date: '2026-09-01 17:31'
labels: []
dependencies: []
priority: medium
ordinal: 22000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Why

Locks the invariant that a TTL-expired on-access `get_or_refresh` always serves the content of the current checkout HEAD — never a stale prior snapshot.

This is the durable guard left behind after **TASK-21 was rescinded**. TASK-21 (an inbound stacks handoff) alleged `owner_cache.py` serves a stale document body under a freshly-advanced `served_commit` via a `self.commit`-vs-`self.docs` desync. Destination validation proved that desync **structurally unreachable** on current HEAD: `self.commit` / `self.docs` / `self.server` are assigned only together in `_apply()` (owner_cache.py:409-411) from one `_PullOutcome`, and a reproduction of the organic A→B advance PASSES on current code (body flips to B, `content_hash` changes, `served_commit` advances). Rather than the no-op fix the handoff proposed, we keep a permanent regression test so any FUTURE refactor that reintroduces a HEAD-ahead-of-docs desync fails CI.

The existing `test_within_ttl_no_repull_after_ttl_reflects_change` already covers the body flip; this guard adds the explicit `content_hash` + `served_commit` assertions the handoff's AC#1 specified.

## Scope

Test-only. Do NOT modify `owner_cache.py` or any `src/` file — the invariant already holds; this only guards it. Add the test to `tests/test_owner_cache.py` reusing the existing offline fixtures (`make_bare_repo`, `push_commit`, `FakeClock`) and constants (`FIXTURE_FILES`, `CHANGED_REFERENCE_DOC`) already in that file — no new fixture machinery.

## Exact test to add (validated to pass on current HEAD)

Append this to `tests/test_owner_cache.py`:

```python
def test_on_access_refresh_reflects_head_advance_hash_and_commit(
    make_bare_repo: Callable[..., GitRepoFixture],
    tmp_path: Path,
) -> None:
    # Guard (ex-TASK-21): an organic A->B source advance served on-access past the
    # TTL must return body B with a changed content_hash and an advanced
    # served_commit -- never reuse the A snapshot under a moved HEAD.
    source = make_bare_repo(FIXTURE_FILES, ref="main")
    clock = FakeClock()
    cache = _cache_for(source, tmp_path / "acme", clock, ttl=60)

    def _hash(cache: OwnerCache) -> str:
        for doc in cache.docs:
            if doc.id == "gw-ref-1":
                return doc.content_hash
        raise AssertionError("reference doc gw-ref-1 not loaded")

    async def scenario() -> tuple[str, str, str, str, str | None]:
        await cache.load()
        hash_a, body_a = _hash(cache), _reference_body(cache)
        new_head = push_commit(source, {"docs/reference.md": CHANGED_REFERENCE_DOC})
        clock.advance(70)  # 70s > ttl=60 -> on-access pull must fire
        await cache.get_or_refresh(60)
        return hash_a, body_a, new_head, _hash(cache), cache.commit

    hash_a, body_a, new_head, hash_b, commit = asyncio.run(scenario())

    assert "Body of the gateway reference doc." in body_a
    assert "UPDATED gateway reference body." in _reference_body(cache)
    assert hash_b != hash_a  # content identity advanced with HEAD
    assert commit == new_head  # served_commit advanced to B
```
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A new test in tests/test_owner_cache.py performs an A->B source advance then a past-TTL on-access get_or_refresh
- [x] #2 The test asserts the served reference body becomes B (contains 'UPDATED gateway reference body.')
- [x] #3 The test asserts the reference doc content_hash after the advance differs from before
- [x] #4 The test asserts cache.commit equals the new HEAD after the advance
- [x] #5 The test reuses existing fixtures/constants (make_bare_repo, push_commit, FakeClock, FIXTURE_FILES, CHANGED_REFERENCE_DOC) with no new fixture machinery
- [x] #6 No file under src/ is modified; git diff is limited to tests/test_owner_cache.py
- [x] #7 uv run pytest is green including the new test and all existing owner-cache tests
- [x] #8 uv run mypy . && uv run ruff check . are clean
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Plan: test-only guard. Append test_on_access_refresh_reflects_head_advance_hash_and_commit to tests/test_owner_cache.py, reusing make_bare_repo/push_commit/FakeClock/FIXTURE_FILES/CHANGED_REFERENCE_DOC and the module-local _cache_for/_reference_body helpers. A->B push, clock.advance(70) past ttl=60, on-access get_or_refresh, then assert body B + content_hash changed + cache.commit == new HEAD. No src/ change; validate by mutation that the test actually fails if the invariant breaks.

Plan: append the task-specified regression test `test_on_access_refresh_reflects_head_advance_hash_and_commit` verbatim to the end of tests/test_owner_cache.py. It reuses make_bare_repo/push_commit/FakeClock plus FIXTURE_FILES/CHANGED_REFERENCE_DOC and the module-level _cache_for/_reference_body helpers already in that file; the only new code is a test-local _hash() closure that reads ParsedDoc.content_hash (src/okf_mcp_server/server.py:80) for doc id gw-ref-1. Sequence: load() -> push B -> clock.advance(70) past ttl=60 -> get_or_refresh(60), then assert body flips to B, content_hash differs from A, and cache.commit == the new HEAD. No src/ change: owner_cache._apply() (owner_cache.py:409-411) already assigns docs/server/commit together from one _PullOutcome, so the guard pins that coupling against future refactors. Verify with uv run pytest + uv run mypy . && uv run ruff check ., and confirm git diff master..HEAD touches only tests/test_owner_cache.py.

Commit: `edb7e9c` - task-22: guard on-access refresh reflecting a HEAD advance

Commit: `97ceda7` - task-22: list the head-advance guard in the module scenario inventory

Done. Test-only guard appended to tests/test_owner_cache.py verbatim from the task's 'Exact test to add' block (byte-identical; reviewer confirmed by programmatic compare), plus one clause added to the module docstring's scenario inventory so the new case is listed like the other six. No src/ file touched: git diff master -- src/ is empty. Gates: uv run pytest 194 passed / 1 skipped (master baseline 193/1), uv run mypy . clean (29 files), uv run ruff check . clean; max added line length 84 (this project has no [tool.ruff], so E501 is unenforced and was checked by hand).

Guard is live, not vacuous -- verified by mutation, not by reasoning. Pinning self.docs to the first snapshot inside _apply() makes the new test fail; keying Document.content_hash on self.id instead of the body also makes it fail. Both mutants reverted.

Coverage framing (corrected after review): the test adds NO unique repo-wide mutation coverage -- every mutant it catches was already caught by pre-existing tests. Within tests/test_owner_cache.py it is the only catcher of the content_hash mutant, but test_server.py and test_gateway_status.py already cover that repo-wide. Its actual delta is narrower: it is the only test asserting body-B AND hash-changed AND commit-advanced as a conjunction on a single cache snapshot reached through the TTL on-access get_or_refresh path (the existing hash+commit pairing goes through POST /refresh -> force_refresh instead). It is an intent-pinning / documentation guard for the ex-TASK-21 invariant, not new fault detection.

TASK-21's no-fix premise re-checked against code by the reviewer and confirmed: _apply() (owner_cache.py:404-411) is the sole writer of checkout/docs/server/commit and assigns all four together from one _PullOutcome; the only branch that could pair a moved HEAD with stale docs (_pull_blocking's reuse path) is guarded by 'after == before', so reused docs are only ever returned alongside an unchanged commit.

Reviewer nits accepted but deliberately NOT applied, to keep the commissioned test byte-identical to the task body: (1) the test-local _hash(cache) closure shadows the enclosing cache name and duplicates _reference_body's loop -- a module-level _reference_doc(cache) -> ParsedDoc would let both share one lookup; (2) the body-B assertion re-reads _reference_body(cache) after asyncio.run rather than returning it from the scenario tuple like the file's other tests. Both are harmless today; worth folding in if this test is ever edited for another reason.

task-reviewer agent verdict: APPROVED (all 8 ACs satisfied, gates independently reproduced).
<!-- SECTION:NOTES:END -->
