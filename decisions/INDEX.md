# Журнал решений
Статусы PROPOSED, UNDER_REVIEW, ACCEPTED, IMPLEMENTED, VALIDATED (с условиями), REJECTED, SUPERSEDED, OPEN. Принятая цель ≠ подтверждённая реализация.

| ID | Статус | Решение |
|---|---|---|
| ADR-001 | ACCEPTED (цель) | Обучаемый научный интеллект с приоритетом медицины, не только поисковик |
| ADR-002 | PROPOSED | Гибридная память и экспериментальное сравнение CPT/SFT/retrieval |
| ADR-003 | ACCEPTED (процесс) | Последовательный перекрёстный аудит; см. уточнение ADR-014 |
| ADR-004 | ACCEPTED (сохранение протокола) | RC2 не менять, P1 по принятому стенду |
| ADR-005 | PROPOSED | Снизить приоритет классификатора после P1, не hard exclusion |
| ADR-006 | PROPOSED | SIB и baseline до масштабного обучения |
| ADR-007 | PROPOSED | Scientific Reviewer первым полезным продуктом |
| ADR-008 | PROPOSED | Exploration/confirmation, эскроу, пререгистрация, журнал |
| ADR-009 | PROPOSED | Независимые статусы публикации/проверки/воспроизведения/доказательности/происхождения |
| ADR-010 | REJECTED как универсальные правила | Запрет CPT свежих фактов; фиксированная иерархия дизайнов; 1–5B обязательный минимум; формальная схема гарантирует истинность |
| ADR-011 | OPEN | Размер LLM, стоимость и режим обучения |
| ADR-012 | ACCEPTED (организация) | Постоянная память в GitHub; отдельные ветки/PR (исходно приватный, фактически public на 2026-12-04; не публиковать закрытые данные) |
| ADR-013 | SUPERSEDED | Параллельное распределение модулей между моделями заменено перекрёстным аудитом |
| ADR-014 | ACCEPTED (правило владельца) | [Общее одобрение спецификации и кода; Claude финальный аудитор](ADR-014.md) |

| ADR-015 | ACCEPTED (правило владельца) | [Критическая оценка идей и краткие ответы](ADR-015.md) |

| ADR-016 | ACCEPTED (основной аудитор; исключительность уточнена ADR-018) | [Grok вместо DeepSeek, остальные гейты сохранены](ADR-016.md) |

| ADR-017 | ACCEPTED (правило владельца) | [Gemini — точечный консультант; три обязательных аудитора](ADR-017.md) |

Для новых ADR: контекст, варианты, аргументы/источники, риски, принятое решение/кто утвердил, последствия, тесты, условие пересмотра. Не переписывать историю.

S01 thematic proposals: R1/R2 v1.3, R3 v1.2, R4 v1.3 SUPPORT in limited conceptual scope, see closure files in discussions/S01. Existing ADR statuses unchanged until formal integrated SPEC acceptance. Not a new accepted ADR.

Integrated SPEC v0.1 UNDER_REVIEW (not accepted ADR); old R01–R10 registry remains until formal gate and owner acceptance.

| ADR-018 | ACCEPTED (правило владельца; документальная интеграция под ревью) | [Один общий запрос, коллективный синтез, DeepSeek резерв, Claude финальный](ADR-018.md) |

## 2026-12-04 — S01 v0.4 ACCEPTED by owner
Owner explicit decision: «что же, я  даю добро на s01 v0.4». Acceptance of unchanged documentary candidate 4941c32f82d481f71ba4411bc1db91c672532162, SPEC blob 9a0c7b99c0e8b523e5349a074a86da977a1b9110; ChatGPT PASS, active independent DeepSeek PASS (Grok previously reported rate-limited), Gemini targeted PASS, Claude FINAL_PASS last, recorded in audits/S01/v0.4-*.md and preceding ledger entries. Scope and limitations as in actual reports; not independent full-file audits by every model, not empirical or implementation validation. Corrections 3/3 closed. DS-A2 mandatory carryover to S08 DESIGN and ledger remains OPEN for that stage, nonblocking for S01. 165/165 frozen pinned files checked before acceptance. Canonical requirements pointer replaced by the exact text authorized in SPEC §9 lines 199–202; this is the sole permitted planned content-file transition on acceptance, all other pins must remain identical. Frozen SPEC text (including its historical candidate header) is preserved byte-for-byte; acceptance status is recorded here, in RESULT and handoff, not by changing the audited blob. Status ACCEPTED (document requirements), pending actual Git integration result; merge authorized in context of owner approval. No S02 empirical readiness, no code/training/RC2 changes. Next: S02 feasibility under WIP=1, or separately accepted WIP<=2 amendment before simultaneous official S08. Parallel proposal is not part of this acceptance; no new official implementation yet.

| ADR-019 | ACCEPTED (v0.2; limited pilot, activation gates pending) | [Ограниченный пилот параллельной разработки](ADR-019.md) |

2026-12-04 — Claude INSUFFICIENT_EVIDENCE on ADR-019 v0.1, incomplete source access; original audits/ADR-019/v0.1-claude.md, critical disposition audits/ADR-019/v0.1-to-v0.2-disposition.md. First substantive correction 1/3: explicit stop and numeric owner budget, bounded review queue, strict base-change evidence/delta-review, feasibility UNKNOWN handling, preamble precedence. New v0.2 requires current-version independent and ChatGPT PASS, Claude last. No official activation or merge; main remains S01 accepted, WIP=1. Full offline review packet to be prepared after freeze. No actual pilot tests.

2026-12-04 — Claude FINAL_PASS for e1a28e28df3bf831f92d54aa5ba505d3663df1f0 (documentary scope), reports complete package incl 28 patches; hashes taken from package, not recomputed independently by Claude. Actual response and disposition audits/ADR-019/v0.2-claude-final.md. ChatGPT PASS, active reserve DeepSeek PASS (version-label/line-coordinate caveats retained), Claude final; Gemini optional INSUFFICIENT_EVIDENCE recorded for v0.1. 188 manifest entries checked at pre-recording head, only permitted ledger append differs, S01 unchanged. Nonblocking NB1 addressed via current ledger navigation and historical label; NB2 mandatory operational carryover before activation: existing coordinator confirms distinct incidents with recorded evidence, owner resolves disputes; immediate blocking remains while disputed; record designated role in actual STREAMS.md with owner approval. Frozen ADR/STREAMS unchanged. Numeric compute/cost/relay budgets, actual independent roles, activation scopes and task readiness not yet confirmed. Corrections 1/3. Status WAITING_FOR_REVIEW (owner exact-version acceptance). No merge or activation until approval; WIP=1 still effective, RC2 unchanged.

## 2026-12-04 — ADR-019 v0.2 ACCEPTED by owner
Owner explicit approval «да, даю добро» following concise explanation of the limited two-stream pilot and explicit request to accept/merge ADR-019 v0.2. Frozen candidate e1a28e28df3bf831f92d54aa5ba505d3663df1f0, ADR blob 3767cd3bd6ea702b2295c99694fe175f260887cb, base 48156dacea643f62c48fc13f565f54069ed03d2a; ChatGPT PASS, DeepSeek active reserve PASS (prior reported Grok limit and SHA-label caveats preserved), Claude FINAL_PASS last; actual reports in audits/ADR-019/. Gemini optional consultation lacked source access. Documentary acceptance only. Corrections 1/3 closed. 188 frozen entries checked: 184 exact, 4 explicitly permitted metadata paths differ, no substantive changes. Historical ADR header PROPOSED retained byte-for-byte; authoritative current acceptance recorded here and INDEX/RESULT, not a new candidate. NB1 ledger navigation complete; NB2 incident confirmer assignment pending actual STREAMS registration before activation (coordinator evidence, owner resolves disputes, immediate block remains); DS-A2 mandatory S08 DESIGN carryover. WIP≤2 becomes available after merge, not automatic task or experiment admission. Actual scopes, rights, numeric resource and relay budgets still need owner agreement; no paid spending, training, protected or scored-dev admission. No runtime T1–T6 tests; main/S01/RC2 unchanged until authorized merge; next verify merge, agree feasibility scope/budgets and register two slots.
