# Science AI — вход в новый чат
Срез 2026-12-04, документация v1.0 draft. Репозиторий Timdudkin/Science-AI.
1. Прочитай AGENTS.md, docs/PROJECT_VISION.md, docs/CURRENT_STATE.md, docs/ROADMAP.md, decisions/INDEX.md. Для любой задачи — docs/WORKFLOW.md и docs/TASK_PROTOCOL.md.
2. Миссия: собственный обучаемый научный ИИ для медицины: ответы с доказательствами, критика, новые знания, гипотезы и воспроизводимые статьи. Гибридная память и CPT/SFT — гипотезы, не доказанные решения.
3. Фактическое состояние: Workbench 0.7.2, Classifier 1.0.0, Silver v0.1; RC2 разрешён только P1, реальные GPU результаты не подтверждены. Не трогать sealed/refit без гейтов.
4. Текущая стратегическая задача D00 — принять документацию и правила (tasks/D00/RESULT.md, audits/D00/SELF_REVIEW.md). Следующая S01: **tasks/S01/TASK.md** — ограниченная спецификация фундаментальных требований с feasibility и последовательным аудитом. Не начинать параллельную разработку S02–S11. RC2 продолжается по собственному замороженному протоколу.
5. Дискуссии R1/R2 в discussions; прежнее параллельное распределение задач отменено. ChatGPT обязан инициировать независимые обращения к Grok (Gemini — точечные проверки по необходимости), затем организовать последовательные проверки и исправления; Claude всегда финальный аудитор. Отдельные гейты общего одобрения для спецификаций и фактического кода ChatGPT/Codex. Codex — реализация только после согласования. Прочитай docs/MULTI_MODEL_REVIEW.md и восстанови незакрытые ревью. Если нет прямого канала к коллегам, подготовь запросы для передачи владельцем; не имитируй ответы.
6. Не хватает первичных архивов/логов; см. docs/SOURCE_REGISTER.md. Не считать досье дословным архивом всех чатов.
7. Перед уходом из чата сохранить результаты, обновить LATEST и CURRENT_STATE. Ветка/PR, без автоматического merge. Если нет записи — patch и пути. Проверить base SHA и статус PR перед работой.

8. D00 тоже ожидает настоящих внешних аудитов. Самопроверка ChatGPT не является общим PASS. См. tasks/D00/REVIEW_LEDGER.md. Не объединять PR #1 до прохождения гейта и решения владельца.

9. D00: прежние Gemini/DeepSeek и пробные Grok вердикты сохранены в ledger. DeepSeek получил targeted PASS, полный аудит остался INSUFFICIENT_EVIDENCE. Владелец явно утвердил постоянную замену DeepSeek на Grok (ADR-016). Новый кандидат объединяет обновление регламента и уточнение MVP S01; все обязательные аудиторы должны явно подтвердить одну новую версию, Claude последний. D00 WAITING_FOR_REVIEW; S01 и merge запрещены. Точный SHA, манифест и следующий шаг — только в ledger.

10. Уточнение владельца: ChatGPT обязан критически оценивать каждое предложение до правок и просить коллег о коротких предметных ответах; см. MULTI_MODEL_REVIEW §4.2–4.3, prompts/REVIEW_REQUESTS.md и ADR-015. Не менять научную архитектуру автоматически вслед за аудиторами. Результаты переоценки Gemini в audits/D00/Gemini-critique.md. Новый кандидат включает это уточнение; pinned SHA и актуальный пакет в ledger.

11. ADR-017: владелец ограничил Gemini точечными проверками результатов, статистики, экспериментов и алгоритмов из-за недоступности больших GitHub-пакетов. Обязательные PASS ChatGPT/Grok и FINAL_PASS Claude последним; не считать прежние Gemini INSUFFICIENT_EVIDENCE одобрением. Существенные прежние замечания перепроверить по фактическим документам. Актуальный кандидат в ledger.


## Актуализация после D00 — 2026-12-04
D00 ACCEPTED, PR #1 merged, main at acceptance 1afed89033b3fd421910cb81f607b4cbc0580f46; closing approval and audited SHA in tasks/D00/REVIEW_LEDGER.md. Earlier WAITING_FOR_REVIEW above is historical. S01 IN_PROGRESS on docs/s01-requirements, initial independent discussion; current next action and version in tasks/S01/REVIEW_LEDGER.md. No accepted SPEC yet. RC2 unchanged.

## S01 — завершение тематических обсуждений
R1/R2 v1.3, R3 v1.2, R4 v1.3 supported; проверенные версии не изменять. Собрать единый SPEC, затем formal ChatGPT/Grok PASS и Claude FINAL_PASS последним, owner acceptance. Gemini точечно. Ledger содержит текущий кандидат/следующий шаг. Не начинать S02, не изменять RC2.

S01 integrated candidate v0.1 exists at specifications/S01/SPEC.md. Read ledger for pinned SHA and audit order. First formal Grok, ChatGPT/Grok approval and Claude last; Gemini targeted. Do not implement or merge before owner acceptance.

S01 v0.2, first formal correction. Read ledger and disposition; Grok xAI delta-review first, Claude preliminary not final. No implementation before accepted SPEC.

## Latest resume checkpoint — S01 v0.2
Main remains 1afed89033b3fd421910cb81f607b4cbc0580f46; D00 accepted/merged. Active branch docs/s01-requirements, frozen candidate 35f62678ec861436dc3ecb9f2d364e5d8232dec6, SPEC unchanged. 156 frozen manifest entries and 151 pinned blobs verified. WAITING_FOR_REVIEW; 1/3 formal corrections used. Next: relay prompts/S01/SPEC_V0_2_GROK.md with pinned SPEC, disposition and CANDIDATE_V0_2.md (links in tasks/S01/REVIEW_LEDGER.md). Actual Grok xAI reply required; then ChatGPT/Grok approval and Claude final, owner approval. Do not start S02 or modify RC2. On next chat inspect active branch rather than relying on stale main handoff.

Grok (xAI, owner relay, self-reported) CHANGES_REQUIRED on 35f62678ec861436dc3ecb9f2d364e5d8232dec6. A01–A08 recorded; 7 substantive clarifications/fixes prepared, A08 preserved. Second formal correction (2/3); v0.3 not yet approved. Static checks: unchanged 10 R and 12 SR rows, 44 reciprocal edges, exact edit anchors; no empirical tests. Next: freeze v0.3, Grok delta-review, ChatGPT same-version approval, Claude final, owner. See audits/S01/v0.2-grok.md and v0.2-disposition.md.

Frozen S01 v0.3 candidate af537b8f4ac8e4876ffd76c93d3655cbc959923e, tree ee7955c66a48d094043528dbad863173a3ba991e, SPEC 9e1fb0301b55cead1b8fc50501aada2f09f45d4c; disposition 83c19267557e863ae7fdcc1390afdcb075d5d733. 160 manifest entries (155 pinned). Exact diff from 238b950d6fcea8b4c00ce3b79743f9605f64f29a: eight intended paths only. Main unchanged. Formal corrections 2/3; WAITING_FOR_REVIEW, actual Grok xAI delta-review next using prompts/S01/SPEC_V0_3_GROK.md and CANDIDATE_V0_3.md. No acceptance, no S02.

Claude preliminary owner-relayed CHANGES_REQUIRED on v0.3 af537b8f4ac8e4876ffd76c93d3655cbc959923e; A01–A07 INSUFFICIENT_EVIDENCE due rate limits/truncation, no FINAL_PASS. Original audits/S01/v0.3-claude-preliminary.md and ChatGPT critical assessment audits/S01/v0.3-claude-disposition.md (individually recorded audit-response metadata, proposals only). F01–F07 assessed: F01/F02/F03 MODIFY; F04/F05 existing gates, reject redundant/weakening changes; F06 reject incorrect path claim, supply manifest; F07 clarification. No conclusions accepted or findings closed. Wait for Grok v0.3 delta-review and batch any necessary substantive fixes; correction count remains 2/3. Candidate unchanged, WAITING_FOR_REVIEW. Claude final only after same-version ChatGPT/Grok PASS. No S02, implementation or RC2 change.

ChatGPT independent author-critical review on unchanged v0.3 af537b8f4ac8e4876ffd76c93d3655cbc959923e: CHANGES_REQUIRED (not external audit/PASS). Expanded objections to Claude F01–F07 and own GPT-V03-01 readiness phase ambiguity, GPT-V03-02 A0 target value vs exam artifact, GPT-V03-03 retrieval recall denominator, GPT-V03-04 future baseline/cost suggestion. See audits/S01/v0.3-chatgpt-independent-critique.md. Proposals unaccepted, pending Grok challenge and batch decision. Formal correction count 2/3 unchanged; no S02, implementation, empirical test or RC2 change.
