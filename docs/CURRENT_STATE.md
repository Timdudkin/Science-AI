# Состояние на 2026-12-04
Сводка доступной переписки и исторических отчётов, не повторный технический аудит. Все версии, размеры корпусов, хэши, сплиты, метрики, тестовые результаты и статусы технического допуска ниже — REPORTED (сообщено в прошлых материалах); не воспроизведены и не проверены по первичным бинарным артефактам в D00. Проверка Git blob документации не подтверждает содержимое исходных архивов.

| Компонент | Состояние | Ограничение |
|---|---|---|
| Workbench 0.7.2 | Код сборщика и библиотеки | Интеграция нового классификатора не подтверждена |
| Classifier 1.0.0 | Обученный контроль, 525 587 параметров, 19 дисциплин | Слабые метки, низкая полнота |
| Silver v0.1 | 816 XML, 481 кандидат RC2 | Эвристические метки 0/1/2, не Gold |
| Classifier 1.1 Stage2 RC2 | Стенд; ранее технический GO для P1 | 34/34 тестов сообщались; реальный GPU прогон и Gold не подтверждены |
| Новые ~1000 статей | Сбор/план | Не проверены состав, дедупликация, лицензии |
| Hypothesis Engine | Отдельный пилот A/B разметки | Итоговый аудит и объединение не подтверждены |
| Scientific LLM/Core | Концепция, ранние эксперименты в истории | Актуальной обученной генеративной Science AI нет |
| Memory/Verifier/Lab/Academy | Проектные концепции | Не считать реализованными |

Исторические метрики 1.0.0 из разных протоколов нельзя смешивать: сообщалось Macro-F1 0.617 vs 0.572 логрег на отложенной слабой выборке; на RC2 dev контроль в обсуждении Macro AP 0.738008, Macro-F1 0.5869, micro-P 0.75, micro-R 0.5226. Сверить с первичными отчётами. Пилот 30 биомедицинских статей выявил пропуски; не независимый Gold.

Локальный RC2 Windows runner ранее подготовлен; установка/GPU не подтверждены. Исторически упоминались RTX 3050 4GB и отдельно RTX 4050 6GB; полагаться на фактический gpu_check.json. Следующий операционный шаг RC2: 00_install.bat → 01_check_gpu.bat → лог; последующие только при успехе.
Уточнение: 816 XML — исходный корпус Silver, 481 — сообщённое число кандидатов после фильтрации RC2; 358 dev + 60 calibration + 63 sealed test = 481, 418 означает суммарный доступный dev/cal, не число обучающих примеров и не результат GPU запуска. 34/34 — сообщённые технические тесты, не научная приёмка. Исторический GO относится только к замороженному P1, не разрешает менять протокол, refit или sealed test. В историческом досье (§4, строки 79 и 605) сообщалось о ранних 83 статьях UGT1A1; наличие актуального лицензионно проверенного пакета для MVP не подтверждено.
Стратегическая работа: D00 WAITING_FOR_REVIEW (внешние вердикты, текущий кандидат и следующий шаг только в tasks/D00/REVIEW_LEDGER.md; приёмка D00 не означает техническую готовность); S01 только после общего PASS и решения владельца. Новый GitHub — память проекта, не миграция исходного кода/весов. См. ../experiments/classifier_rc2/STATUS.md и SOURCE_REGISTER.md.

Состав обязательных аудиторов: ChatGPT, Grok, Claude последним (ADR-016/017). Gemini — точечный консультант, без обязательного общего PASS. Предыдущие аудиты DeepSeek остаются историческими; новый состав не означает PASS D00.


## Актуализация после D00 — 2026-12-04
D00 ACCEPTED, PR #1 merged, main at acceptance 1afed89033b3fd421910cb81f607b4cbc0580f46; closing approval and audited SHA in tasks/D00/REVIEW_LEDGER.md. Earlier WAITING_FOR_REVIEW above is historical. S01 IN_PROGRESS on docs/s01-requirements, initial independent discussion; current next action and version in tasks/S01/REVIEW_LEDGER.md. No accepted SPEC yet. RC2 unchanged.

## S01 — тематический этап завершён
R1/R2 v1.3, R3 v1.2, R4 v1.3 тематически поддержаны всеми четырьмя (см. closure records). Интегрированная SPEC ещё не принята. Следующее действие и точная версия в tasks/S01/REVIEW_LEDGER.md. No S02, RC2/main unchanged.

S01 SPEC v0.1 candidate in specifications/S01/SPEC.md, WAITING_FOR_REVIEW (integrated formal gate). Current version and next step in tasks/S01/REVIEW_LEDGER.md. Preliminary self-check only; S02 blocked until acceptance.

S01 v0.2 first formal correction, UNDER_REVIEW. v0.1 CHANGES_REQUIRED, see ledger/disposition; no accepted SPEC or S02 readiness.

S01 resumption: WAITING_FOR_REVIEW on docs/s01-requirements. Frozen v0.2 candidate 35f62678ec861436dc3ecb9f2d364e5d8232dec6 verified against all 151 pinned blobs at inspected head; 1/3 formal corrections consumed. Next action: actual Grok xAI delta-review via owner, then ChatGPT/Grok same-version approval and Claude final. See tasks/S01/REVIEW_LEDGER.md. No technical or empirical advancement claimed.

Grok (xAI, owner relay, self-reported) CHANGES_REQUIRED on 35f62678ec861436dc3ecb9f2d364e5d8232dec6. A01–A08 recorded; 7 substantive clarifications/fixes prepared, A08 preserved. Second formal correction (2/3); v0.3 not yet approved. Static checks: unchanged 10 R and 12 SR rows, 44 reciprocal edges, exact edit anchors; no empirical tests. Next: freeze v0.3, Grok delta-review, ChatGPT same-version approval, Claude final, owner. See audits/S01/v0.2-grok.md and v0.2-disposition.md.

Frozen S01 v0.3 candidate af537b8f4ac8e4876ffd76c93d3655cbc959923e, tree ee7955c66a48d094043528dbad863173a3ba991e, SPEC 9e1fb0301b55cead1b8fc50501aada2f09f45d4c; disposition 83c19267557e863ae7fdcc1390afdcb075d5d733. 160 manifest entries (155 pinned). Exact diff from 238b950d6fcea8b4c00ce3b79743f9605f64f29a: eight intended paths only. Main unchanged. Formal corrections 2/3; WAITING_FOR_REVIEW, actual Grok xAI delta-review next using prompts/S01/SPEC_V0_3_GROK.md and CANDIDATE_V0_3.md. No acceptance, no S02.

Claude preliminary owner-relayed CHANGES_REQUIRED on v0.3 af537b8f4ac8e4876ffd76c93d3655cbc959923e; A01–A07 INSUFFICIENT_EVIDENCE due rate limits/truncation, no FINAL_PASS. Original audits/S01/v0.3-claude-preliminary.md and ChatGPT critical assessment audits/S01/v0.3-claude-disposition.md (individually recorded audit-response metadata, proposals only). F01–F07 assessed: F01/F02/F03 MODIFY; F04/F05 existing gates, reject redundant/weakening changes; F06 reject incorrect path claim, supply manifest; F07 clarification. No conclusions accepted or findings closed. Wait for Grok v0.3 delta-review and batch any necessary substantive fixes; correction count remains 2/3. Candidate unchanged, WAITING_FOR_REVIEW. Claude final only after same-version ChatGPT/Grok PASS. No S02, implementation or RC2 change.

ChatGPT independent author-critical review on unchanged v0.3 af537b8f4ac8e4876ffd76c93d3655cbc959923e: CHANGES_REQUIRED (not external audit/PASS). Expanded objections to Claude F01–F07 and own GPT-V03-01 readiness phase ambiguity, GPT-V03-02 A0 target value vs exam artifact, GPT-V03-03 retrieval recall denominator, GPT-V03-04 future baseline/cost suggestion. See audits/S01/v0.3-chatgpt-independent-critique.md. Proposals unaccepted, pending Grok challenge and batch decision. Formal correction count 2/3 unchanged; no S02, implementation, empirical test or RC2 change.

## 2026-12-04 — owner reiterates collective synthesis protocol
Owner reiterated the already existing discussions/S01/SYNTHESIS_REVIEW_PROTOCOL.md (blob b9bcb6d9aeac0bb933f27d236b99a28e98335ce6): independent ideas → mutual criticism including ChatGPT's own proposals → coherent synthesis → independent review of integrated version → bounded corrections. Not a new normative process or reset of completed R1–R4. Current action: obtain reciprocal criticism of ChatGPT's v0.3 proposals (audits/S01/v0.3-chatgpt-independent-critique.md) and Claude F01–F07, including an independent alternative from each available colleague. Claude: respond to specific counterarguments and propose minimal feasible architecture/stage gates; preliminary, no FINAL_PASS. Gemini: targeted advisory review of GPT-V03-01 (phase readiness), GPT-V03-02 (intentional fact exposure vs exam leakage), GPT-V03-03 (recall denominator), optionally GPT-V03-04 (baseline comparison); not mandatory repository-wide PASS. Grok: complete missing independent v0.3 delta-review A01–A08 before reciprocal critique of F/GPT findings when access resumes. Send compact self-contained text if rate-limited; record actual replies only. Then compare positions with evidence, retain rejected alternatives and integrate one bounded candidate v0.4 if substantive fixes warranted; verify cross-contract consistency and send same candidate to reviewers, Claude final only after ChatGPT/Grok same-version PASS. Owner's reminder is recorded as review progress, not change to approved workflow. Frozen v0.3 remains af537b8f4ac8e4876ffd76c93d3655cbc959923e, formal corrections 2/3, WAITING_FOR_REVIEW. No new task, no S02, no RC2 or main changes.
