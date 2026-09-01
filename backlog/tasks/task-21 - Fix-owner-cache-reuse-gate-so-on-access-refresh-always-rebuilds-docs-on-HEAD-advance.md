---
id: TASK-21
title: >-
  Fix owner-cache reuse gate so on-access refresh always rebuilds docs on HEAD
  advance
status: Done
assignee: []
created_date: '2026-09-01 15:44'
updated_date: '2026-09-01 16:37'
labels: []
dependencies: []
priority: high
ordinal: 21000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Why

Шлюз OKF-MCP отдаёт потребителям (core, channels, equation/services читают канон stacks через `stacks-mcp-server`) **устаревшее тело документа под свежим указателем коммита**. Наблюдалось на stacks `doc-9`: после TASK-255 (переименование кросс-продуктового сервиса-классификатора в «Классификатор операции», версия v48, commit e6597bf) шлюз показывал HEAD=e6597bf и чистое дерево (`git hash-object` файла = верный v48-блоб), но `resources/read` через MCP продолжал возвращать тело v47 — «Классификатор операции» отсутствовал, «разрешение перевода» присутствовал. Потребитель на основании этого сделал ложный вывод «сервиса-классификатора в каноне нет».

Корень (локализован владельцем-потребителем и подтверждён чтением кода шлюза): пер-owner кэш `owner_cache.py`. Модель «pull-on-demand с TTL» верна и остаётся, но её gate переиспользования разобранных доков рассинхронизируется. В `_pull_blocking` после `fetch_and_reset` сравнивается `after == before` (текущий HEAD против запомненного `self.commit`); при равенстве отдаётся кэш `self.docs`/`self.server` без пересборки. Но `self.commit` используется как прокси «доки актуальны». Когда указатель уходит вперёд ОТДЕЛЬНО от разобранных доков (self.commit продвинут, а self.docs — из предыдущего снимка), gate `after == before` навсегда закрепляет устаревшие доки: пересборка не запускается, потому что «дерево не менялось» относительно уже-сдвинутого указателя. Ручной `POST /{owner}/refresh` (force_refresh) чинит на лету (`{docs_loaded: 35}`), но это operator-ручка, не устранение бага.

## Scope

In scope (ТОЛЬКО корректность + тесты):
- Исправить gate переиспользования в `owner_cache.py` так, чтобы решение «пересобирать доки или переиспользовать» опиралось на фактическое соответствие разобранных доков дереву checkout, а не на рассинхронизируемый `self.commit`. Инвариант: если HEAD checkout продвинулся относительно коммита, ПО КОТОРОМУ реально построены текущие `self.docs`, — доки пересобираются. On-access обновление по истечении TTL всегда отдаёт тело, соответствующее актуальному HEAD.
- Хранить «коммит, по которому построены docs» как отдельное поле, обновляемое АТОМАРНО вместе с `self.docs` в `_apply` (а не полагаться на то, что `self.commit` и `self.docs` двигаются синхронно). Gate переиспользования сравнивает `head_commit(checkout)` именно с этим полем.
- Регрессионные тесты в `tests/test_owner_cache.py`, воспроизводящие дефект и фиксирующие инвариант.

Out of scope (НЕ делать — осознанное решение владельца):
- Никаких вебхуков от репозиториев-продюсеров (per-producer связывание, N интеграций).
- Никакого периодического probe свежести (`git ls-remote`, фоновый poll) — не дёргать bitbucket по расписанию.
- НЕ уменьшать TTL и НЕ менять модель доступа: on-access pull-through с TTL-gate — правильная модель, её трогать нельзя. Чиним только багованный gate переиспользования.
- Не менять `git_source.py` (`fetch_and_reset`/`head_commit`) — они верны; правка локализована в owner-cache.
- Не трогать канон stacks (он уже верен, v48) и доки потребителей.

## Diagnostic procedure (опознавательные отпечатки — для написания и проверки регресс-тестов)

Блоб файла `backlog/docs/doc-9 - Кросс-продуктовые-процессы.md` в stacks:

| Версия | blob-SHA (`git hash-object`) | «Классификатор операции» | «разрешение перевода» |
|---|---|---|---|
| v48 `e6597bf` (верная) | `c18387c0b77042e0c30223494d8c656ad5eef035` | 8 | 0 |
| v47 `7598abb` (устаревшая) | `741431537c23cbb4950251de12a7c8ff5e440041` | 1 | 6 |

Регресс-тесту НЕ нужен stacks и реальные блобы — воспроизвести дефект на синтетическом локальном репозитории: owner-репо с файлом версии A, первый `get_or_refresh` строит docs=A; затем репо продвигается на версию B (новый commit) так, чтобы возник рассинхрон «HEAD впереди docs»; on-access `get_or_refresh` после истечения TTL обязан отдать тело B с изменившимся `content_hash`/строковым содержимым, а не переиспользовать A.

## Files

- `src/okf_mcp_server/gateway/owner_cache.py` (exists) — корневой файл. `_pull_blocking` (~строки 317-339) — gate `after == before` reuse; `get_or_refresh` (~214) — TTL-вход; `_is_fresh` (~292); `_apply` (~386) — атомарный своп outcome. Правка: добавить поле «коммит-построения-docs», обновлять его в `_apply`, сравнивать с `head_commit(checkout)` в gate.
- `src/okf_mcp_server/gateway/git_source.py` (exists) — READ-ONLY: `fetch_and_reset` (169), `head_commit` (210). Не менять; использовать `head_commit` как источник истины по HEAD.
- `tests/test_owner_cache.py` (exists) — добавить регресс-тесты (см. AC). Соседние тесты `tests/test_gateway*.py`, `tests/test_gateway_offline.py` — шаблон для создания временных git-репо в тестах.

## Source

Source: /Users/paul/Private/Alfa/Projects/standard/stacks@e6597bfbfa5e
Контекст: дефект найден при кросс-проектном чтении stacks doc-9 (v48) через шлюз; equation/services TASK-44 локализовал корень и указал на этот репозиторий. Ничего в stacks менять не нужно.

## Before starting (destination Claude validation checklist)

Before running this task, verify:
1. `src/okf_mcp_server/gateway/owner_cache.py` и `tests/test_owner_cache.py` присутствуют; функции `get_or_refresh` / `_pull_blocking` / `_apply` / `_is_fresh` и поле `self.commit` — на месте (структура могла измениться — тогда перепривязать инвариант к актуальным именам, сохранив суть).
2. Каждый AC объективно pass/fail (запуск теста, `uv run pytest`, `uv run mypy . && uv run ruff check .`) — не «работает корректно».
3. Существующие тесты owner-cache зелёные ДО правки (базовая линия), и остаются зелёными после (модель доступа/TTL не сломана).
4. Out-of-scope не затянут: в диффе нет вебхуков, периодического probe, изменения TTL-констант, правок `git_source.py`.

Если что-то неясно или проверка №1 не проходит: СТОП, спросить пользователя. Не начинать вслепую.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Регресс-тест: owner-репо продвигается с версии A на версию B; on-access get_or_refresh после истечения TTL возвращает тело/докам версии B (изменившийся content_hash или содержимое), НЕ переиспользует A — тест падает на текущем коде, проходит после фикса
- [ ] #2 Регресс-тест на рассинхрон: искусственно смоделирована ситуация «HEAD checkout == commit B, а разобранные docs построены по commit A» — gate переиспользования НЕ срабатывает, docs пересобираются по B
- [ ] #3 Тест инвариантности модели доступа: доступ в пределах TTL при неизменном HEAD НЕ инициирует git fetch и переиспользует уже построенный server/docs (on-access TTL-pull-through сохранён)
- [ ] #4 Поле «коммит-построения-docs» обновляется атомарно вместе с docs в _apply; gate переиспользования в _pull_blocking сравнивает head_commit(checkout) именно с этим полем, а не с потенциально рассинхронным self.commit
- [ ] #5 git_source.py не изменён; в диффе нет вебхуков, периодического probe свежести и правок TTL-констант (grep диффа пуст по webhook/ls-remote/poll/TTL-значениям)
- [ ] #6 uv run pytest зелёный (включая существующие тесты owner-cache и новые регресс-тесты)
- [ ] #7 uv run mypy . && uv run ruff check . зелёные
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
RESCINDED at destination — root-cause premise is stale against current okf-mcp-server HEAD (7a18161).

Destination validation finding:
- self.commit, self.docs, self.server each have EXACTLY ONE assignment, all three together in owner_cache.py _apply() (lines 409-411) from one _PullOutcome. There is no code path that advances self.commit apart from self.docs, so the diagnosed desync ('HEAD ahead of parsed docs') is structurally unreachable here.
- The reuse gate 'after == before' (_pull_blocking:335) compares head_commit(checkout) against self.commit, which IS the commit the current docs were built from. AC#4's proposed separate 'commit-docs-built-from' field would hold a value identical to self.commit — a no-op.
- Reproduction probe of AC#1 (organic A->B advance, past-TTL on-access get_or_refresh) run against current HEAD: on-access returns body B, content_hash changes (8665a75e -> 722ce24e), served_commit advances to B. AC#1 PASSES on current code — it does NOT fail-first as the task asserts. The existing test test_owner_cache.py::test_within_ttl_no_repull_after_ttl_reflects_change already covers this and is green.

Conclusion: the stacks symptom (stale v47 body under fresh e6597bf) is real but was diagnosed against an OLDER okf-mcp-server, before TASK-17's offline-fallback rework centralized all state mutation into the atomic _apply (which eliminated this desync class). Fix at destination is a redeploy/upgrade of the gateway running the stacks canon, not a code change in this repo. Relay this back to the equation/stacks source (Source: /Users/paul/Private/Alfa/Projects/standard/stacks). A permanent regression guard locking the A->B invariant is being landed separately.
<!-- SECTION:NOTES:END -->
