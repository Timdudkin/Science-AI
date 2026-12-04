# ADR-019 v0.2 — targeted coverage supplement
Candidate e1a28e28df3bf831f92d54aa5ba505d3663df1f0; original packet 8e5d773675759d18bbd9b502dd892f6e68f3c287 (blob 822b395decf598e760d3f338884d40e7946507a8). This supplement is exact excerpts of the frozen packet, no new requirements. Previous DeepSeek PASS remains scoped. Confirm actual final delta and C01/C02/GPT-01. Original raw physical lines 539–665 below; historical ledger-only tail not repeated.

### Commit e1a28e28df3bf831f92d54aa5ba505d3663df1f0
Changed paths (10): audits/ADR-019/v0.1-claude.md, audits/ADR-019/v0.1-to-v0.2-disposition.md, decisions/ADR-019.md, decisions/INDEX.md, docs/CURRENT_STATE.md, docs/MULTI_MODEL_REVIEW.md, docs/TASK_PROTOCOL.md, handoff/LATEST.md, handoff/STREAMS.md, tasks/ADR-019/REVIEW_LEDGER.md.

#### audits/ADR-019/v0.1-claude.md
```diff
@@ -0,0 +1,18 @@
+# ADR-019 v0.1 — Claude final review attempt, owner relay
+2026-12-04. Self-reported Claude; original response.
+
+**Вердикт: INSUFFICIENT_EVIDENCE**
+
+**SHA:** 326ad4b75f5863c8d139245041d3137da0338f98 (parent 48156da).
+
+**Проверено:** ADR-019.md целиком и дифф коммита по AGENTS.md, INDEX.md, CURRENT_STATE.md и audits/ADR-019.
+
+**Не проверено:** дифф показан не полностью. Не видны изменения в MULTI_MODEL_REVIEW, REQUIREMENTS, ROADMAP, TASK_PROTOCOL, WORKFLOW, LATEST, STREAMS и COLLECTIVE. Нет текста S01 §0/§4/§9, поэтому нельзя подтвердить, что заменяется только организационный WIP=1. Отчёты ChatGPT и DeepSeek тоже не видел.
+
+**Замечания по видимому тексту:**
+
+1. Условия остановки без порогов: «повторные конфликты» и «превышение бюджета» не определены числом.
+2. Формулировка про сохранение PASS при смене base («согласно действующим правилам») расплывчата.
+3. Нагрузка на общих аудиторов (ChatGPT, Claude) не ограничена, хотя она главное узкое место.
+
+Независимость слотов, T1–T6 и приоритет научных требований заявлены корректно. FINAL_PASS возможен после полного диффа и текста S01.
```

#### audits/ADR-019/v0.1-to-v0.2-disposition.md
```diff
@@ -0,0 +1,10 @@
+# ADR-019 v0.1 → v0.2 — critical disposition
+Base 48156dacea643f62c48fc13f565f54069ed03d2a, previous reviewed candidate 326ad4b75f5863c8d139245041d3137da0338f98. Claude INSUFFICIENT_EVIDENCE is not FINAL_PASS. No evidence of missing S01 science, but actual materials incomplete. Provide one self-contained review packet with exact full diff, S01 §0/4/9 and previous reviews; no browser required.
+| ID | Decision | Reason and test |
+|---|---|---|
+| C01 | MODIFY | Accept operational stop ambiguity; reject arbitrary universal GPU-hours or token cap absent owner budget. Proposal: 2 distinct confirmed incidents triggers stop expansion; first blocks affected action, any rights/security/budget violation stops affected scope immediately. Numeric compute/cost/relay budget set before activation, paid default zero. Fixture two incidents, retries not double counted; overrun stops even on first. |
+| C02 | MODIFY | Accept ambiguous base carryover; existing §4.1 requires unchanged base for metadata-only, so specify an explicit narrow reviewed exception (not silent override). Complete dependency manifest + exact diff/integrated hashes + unchanged relevant inputs and actual applicable tests; otherwise short delta-review with all mandatory roles, Claude last. No sealed reopening. Fixture shared lockfile changed => re-review; unrelated path and complete unchanged dependencies => preserved prior scoped PASS only. |
+| C03 | ACCEPT/MODIFY | One pending packet per shared auditor and one queued per slot/gate, FIFO, owner-agreed relay budget and WAITING_FOR_REVIEW on limit. No arbitrary cap on depth of scientific audit; no repeat while Claude unavailable. Fixture two ready packets: one SENT, next QUEUED, separate verdicts. |
+| GPT-01 | ACCEPT own defect | Gate 0 feasibility cannot require measured hardware/roles/data that are its objects of inquiry. Register scope, rights and feasibility budget first; UNKNOWN blocks only dependent action, not permissible investigation. Fixture unknown VRAM permits inventory, blocks training. |
+| GPT-02 | ACCEPT own clarification | Explicitly include historical S01 preamble in organizational precedence; preserve actual SPEC blob. No R/SR, scientific, access/exposure or review requirement change. |
+First substantive correction 1/3 after earlier independent PASS and incomplete final. All prior v0.1 PASS historical only; request delta audit on v0.2, then Claude final, owner acceptance. No implementation or T1–T6 execution; main/S01/RC2 untouched. Gemini optional and not requested again. 
```

#### decisions/ADR-019.md
```diff
@@ -1,13 +1,13 @@
-# ADR-019 v0.1 — ограниченный пилот параллельной разработки
+# ADR-019 v0.2 — ограниченный пилот параллельной разработки
 Статус PROPOSED. Владелец 2026-12-04: «да, можно попробовать разрабатывать параллельно». Согласие на принцип и подготовку поправки, не PASS её точной версии. База 48156dacea643f62c48fc13f565f54069ed03d2a, S01 v0.4 ACCEPTED, PR #2 merged. Предложение второго потока: planning/S08/PARALLEL_DEVELOPMENT.md на 95f2ac3c7215013df5ac3e65822add9816708079. До принятия ADR действует WIP=1.
 ## Решение
 WIP≤2, ≤1 task на слот: Reviewer (S02→S03→S04→S05→S06) и Learning (S08 A0). Независимые DESIGN, реализация, тестирование и ревью параллельны при своих входах/гейтах; зависимые задачи последовательны. A0 не ждёт Reviewer/Lab/полного SIB, но требует собственного oracle/benchmark, frozen M0, независимых ролей, прав, measured hardware, бюджета и принятого плана. S07, A1/B/C, S09–S11 не получают автоматического допуска пилотом. RC2 заморожен. Первая контрольная точка — завершение S02 или A0 (что раньше), либо stop; до нового task согласовать продолжение режима. Не аннулировать научные результаты другого слота.
 ## Приоритет
-После принятия только организационный WIP=1 и требование переноса при BLOCKED для независимого A0 в S01 §0, §4, §9 (включая readiness/status) заменяются ограниченным исключением. Внутренние фазы S02 последовательны. Все R/SR, логические зависимости, научные критерии, права, экспозиция/sealed и гейты неизменны. Исторический принятый SPEC сохраняется побайтно. Канонический указатель явно ссылается на это исключение. ADR-018 сохраняется; два чата ChatGPT не независимые внешние аудиторы.
+После принятия только организационный WIP=1 (включая историческую преамбулу SPEC) и требование переноса при BLOCKED для независимого A0 в S01 §0, §4, §9 (включая readiness/status) заменяются ограниченным исключением. Внутренние фазы S02 последовательны. Все R/SR, логические зависимости, научные критерии, права, экспозиция/sealed и гейты неизменны. Исторический принятый SPEC сохраняется побайтно. Канонический указатель явно ссылается на это исключение. ADR-018 сохраняется; два чата ChatGPT не независимые внешние аудиторы.
 ## Координация
-Основной чат — единственный координатор и редактор общих CURRENT_STATE/LATEST/INDEX/контрактов. В handoff/STREAMS.md до активации каждого task записать slot, task ID, ответственного, branch, base/contract SHA, разрешённые write paths и read-only зависимости, ресурс/очередь, права и exposure scope, статус/next gate. Изменения реестра сериализовать через expected SHA; конфликт — перечитать. WAITING_FOR_REVIEW/BLOCKED занимают слот до явного defer/stop. При отсутствии координатора — только уже допущенный scope, не новые task/контракты/merge. Каждый поток имеет TASK/RESULT/REVIEW_LEDGER и отдельный handoff. Второй чат сообщает изменения через GitHub/владельца; прямой связи не предполагать.
+Основной чат — единственный координатор и редактор общих CURRENT_STATE/LATEST/INDEX/контрактов. В handoff/STREAMS.md до активации каждого task записать slot, task ID, ответственного, branch, base/contract SHA, разрешённые write paths и read-only зависимости, ресурс/очередь, права и exposure scope, статус/next gate. Для feasibility допускаются явно UNKNOWN входы/ресурсы/роли как предмет проверки; до регистрации scope, прав на саму проверку, разрешённых путей и лимита feasibility работа не начинается. UNKNOWN не разрешает scored-dev, training, protected или иной этап, требующий подтверждённого входа. Изменения реестра сериализовать через expected SHA; конфликт — перечитать. WAITING_FOR_REVIEW/BLOCKED занимают слот до явного defer/stop. При отсутствии координатора — только уже допущенный scope, не новые task/контракты/merge. Каждый поток имеет TASK/RESULT/REVIEW_LEDGER и отдельный handoff. Второй чат сообщает изменения через GitHub/владельца; прямой связи не предполагать.
 ## Допуски и интеграция
-До запуска и merge проверять реальные зависимости, непересечение write scopes, права, независимость данных/экспозиции и ресурсы. Новый чат не очищает утечку. Один GPU — согласованная очередь, никаких двойных резервов/платных ресурсов без разрешения. Общие эксперты/custodian только при доказанной независимости, правах и ёмкости. Конфликт — приостановить затронутую работу. DESIGN и отдельно IMPLEMENTATION (для кода) проходят ChatGPT + активный Grok/DeepSeek + Claude последним + владелец; отдельные SHA и вердикты, один общий запрос на фазу, можно объединять scope без задержки готового потока. Интегратор проверяет фактический diff, совместимость, актуальный base и применимые тесты, merge последовательно и с разрешением владельца. Изменение существенных входов/контрактов/артефактов требует повторного аудита затронутого scope. Независимые изменения base допускают сохранение PASS только при проверенной идентичности существенных входов и содержательных файлов согласно действующим правилам; при сомнении повторный обзор.
+До запуска и merge проверять реальные зависимости, непересечение write scopes, права, независимость данных/экспозиции и ресурсы. Новый чат не очищает утечку. Один GPU — согласованная очередь, никаких двойных резервов/платных ресурсов без разрешения. Общие эксперты/custodian только при доказанной независимости, правах и ёмкости. Конфликт — приостановить затронутую работу. DESIGN и отдельно IMPLEMENTATION (для кода) проходят ChatGPT + активный Grok/DeepSeek + Claude последним + владелец; отдельные SHA и вердикты, один общий запрос на фазу. Координатор ведёт FIFO по готовым frozen пакетам на каждого общего аудитора (включая Claude): не более одного отправленного незавершённого пакета на аудитора и не более одного ожидающего пакета на слот/гейт; объединять два scope в один пакет только если оба готовы, с отдельными SHA и вердиктами. При лимите действуют ADR-018 и WAITING_FOR_REVIEW, без переноса PASS/пропуска Claude. Следующий пакет после ответа либо явной записи недоступности/закрытия текущего; при недоступности Claude не отправлять повторно до восстановления доступа. Владелец до активации согласует предельную нагрузку (число переносимых запросов за выбранный период) и денежный/compute бюджет; при неизвестной квоте не обещать доступ, работать только в разрешённом объёме. Краткость не сокращает глубину обязательного аудита. Интегратор проверяет фактический diff, совместимость, актуальный base и применимые тесты, merge последовательно и с разрешением владельца. Изменение существенных входов/контрактов/артефактов требует повторного аудита затронутого scope. При смене base по умолчанию короткий delta-review обязательных аудиторов (Claude последний). Узкое исключение только для независимой интеграции в пилоте: до первого ревью фиксировать полный список существенных входов/зависимостей (включая транзитивные, общие контракты, env/lockfiles, данные/manifest, тесты, права и exposure scope) и их версии/хэши. Перед merge сравнить старую/новую base и итоговое дерево, проверить, что весь diff base вне этих путей/зависимостей и write scope, все существенные входы и содержательные файлы кандидата идентичны, конфликтов нет, повторить применимые интеграционные/acceptance checks и сохранить evidence в ledger. Только при выполнении всех условий прежний PASS сохраняется в прежнем scope (не PASS всей новой base); иначе, включая неполный manifest, неизвестные зависимости или изменение общих правил, новый delta-review. Не подменять проверку заявлением координатора. Повторная проверка не раскрывает sealed повторно; если нельзя провести безопасно, BLOCKED либо новый независимый план по S01.
 ## Проверки и stop
-T1 два независимых слота допускаются, третий отклонён; T2 конфликт write paths/GPU/stale ref блокируется; T3 A0 без oracle/ролей/ресурса/своего DESIGN не допускается; T4 PASS одного слота не разблокирует чужой гейт, shared sealed/exposure блокирует подтверждение; T5 общий контракт и несовместимый merge требуют согласования/повторной проверки; T6 возврат WIP=1 без утраты результатов. На контрольной точке записать реальные принятые артефакты, конфликты, ожидание ресурсов/аудита и нагрузку владельца; не заявлять причинное ускорение из одного наблюдения. Повторные конфликты, отсутствие возможности аудита или превышение бюджета — остановить расширение и согласовать возврат WIP=1.
+T1 два независимых слота допускаются, третий отклонён; T2 конфликт write paths/GPU/stale ref блокируется; T3 A0 без oracle/ролей/ресурса/своего DESIGN не допускается; T4 PASS одного слота не разблокирует чужой гейт, shared sealed/exposure блокирует подтверждение; T5 общий контракт и несовместимый merge требуют согласования/повторной проверки; T6 возврат WIP=1 без утраты результатов. На контрольной точке записать реальные принятые артефакты, конфликты, ожидание ресурсов/аудита и нагрузку владельца; не заявлять причинное ускорение из одного наблюдения. До активации зафиксировать в STREAMS.md численные лимиты владельца для compute/расходов и передачи запросов аудиторам (единица, период, расход и остаток); платный бюджет по умолчанию 0, неизвестный ресурс не даёт допуска к затратному действию. При первом конфликте немедленно блокировать затронутое действие до разрешения и записать incident ID/причину; два отдельных подтверждённых организационных инцидента за пилот (не повтор одного сбоя/повтор запроса) — stop расширения, контрольная точка и согласование возврата WIP=1. Нарушение/угроза безопасности, превышение согласованного бюджета или отсутствие допуска — немедленно остановить затронутый scope, при неизвестной области шире по S01. Лимит аудитора — WAITING_FOR_REVIEW, при невозможности продолжить в согласованном бюджете передач — stop/решение владельца, без ослабления гейтов. На stop не активировать новые задачи; зафиксировать судьбу обоих слотов с владельцем, не продолжать небезопасный эксперимент.
 DS-A2: обязательный перенос в S08 DESIGN и ledger «A0 oracle-key ≠ B3 oracle evidence», ключ только оценщику, не модели; contaminated key BLOCKED перед scored A0. 
```

#### decisions/INDEX.md
```diff
@@ -36,3 +36,5 @@ Integrated SPEC v0.1 UNDER_REVIEW (not accepted ADR); old R01–R10 registry rem
 Owner explicit decision: «что же, я  даю добро на s01 v0.4». Acceptance of unchanged documentary candidate 4941c32f82d481f71ba4411bc1db91c672532162, SPEC blob 9a0c7b99c0e8b523e5349a074a86da977a1b9110; ChatGPT PASS, active independent DeepSeek PASS (Grok previously reported rate-limited), Gemini targeted PASS, Claude FINAL_PASS last, recorded in audits/S01/v0.4-*.md and preceding ledger entries. Scope and limitations as in actual reports; not independent full-file audits by every model, not empirical or implementation validation. Corrections 3/3 closed. DS-A2 mandatory carryover to S08 DESIGN and ledger remains OPEN for that stage, nonblocking for S01. 165/165 frozen pinned files checked before acceptance. Canonical requirements pointer replaced by the exact text authorized in SPEC §9 lines 199–202; this is the sole permitted planned content-file transition on acceptance, all other pins must remain identical. Frozen SPEC text (including its historical candidate header) is preserved byte-for-byte; acceptance status is recorded here, in RESULT and handoff, not by changing the audited blob. Status ACCEPTED (document requirements), pending actual Git integration result; merge authorized in context of owner approval. No S02 empirical readiness, no code/training/RC2 changes. Next: S02 feasibility under WIP=1, or separately accepted WIP<=2 amendment before simultaneous official S08. Parallel proposal is not part of this acceptance; no new official implementation yet.
 
 | ADR-019 | PROPOSED (owner direction; review pending) | [Ограниченный пилот параллельной разработки](ADR-019.md) |
+
+2026-12-04 — Claude INSUFFICIENT_EVIDENCE on ADR-019 v0.1, incomplete source access; original audits/ADR-019/v0.1-claude.md, critical disposition audits/ADR-019/v0.1-to-v0.2-disposition.md. First substantive correction 1/3: explicit stop and numeric owner budget, bounded review queue, strict base-change evidence/delta-review, feasibility UNKNOWN handling, preamble precedence. New v0.2 requires current-version independent and ChatGPT PASS, Claude last. No official activation or merge; main remains S01 accepted, WIP=1. Full offline review packet to be prepared after freeze. No actual pilot tests.
```

#### docs/CURRENT_STATE.md
```diff
@@ -71,3 +71,5 @@ Owner explicit decision: «что же, я  даю добро на s01 v0.4». A
 
 
 2026-12-04: S01 v0.4 merged PR #2 at 48156dacea643f62c48fc13f565f54069ed03d2a. Owner approved trying parallel development. ADR-019 v0.1 proposed for separate document review; WIP=1 until actual PASS/FINAL_PASS and owner acceptance. S08 preparation at 95f2ac3c7215013df5ac3e65822add9816708079 separate; DS-A2 carryover mandatory. No official second slot or training/RC2 changes. Next: shared short review of organizational exception.
+
+2026-12-04 — Claude INSUFFICIENT_EVIDENCE on ADR-019 v0.1, incomplete source access; original audits/ADR-019/v0.1-claude.md, critical disposition audits/ADR-019/v0.1-to-v0.2-disposition.md. First substantive correction 1/3: explicit stop and numeric owner budget, bounded review queue, strict base-change evidence/delta-review, feasibility UNKNOWN handling, preamble precedence. New v0.2 requires current-version independent and ChatGPT PASS, Claude last. No official activation or merge; main remains S01 accepted, WIP=1. Full offline review packet to be prepared after freeze. No actual pilot tests.
```

#### docs/MULTI_MODEL_REVIEW.md
```diff
@@ -35,3 +35,5 @@ PASS (одобрено в указанном scope), CHANGES_REQUIRED, INSUFFICI
 tasks/<id>/REVIEW_LEDGER.md по [шаблону](../tasks/REVIEW_LEDGER_TEMPLATE.md); prompts/ или discussions/<id>/ — обращения и реальные ответы; audits/<id>/ — замечания, вердикты, подтверждения; tasks/<id>/RESULT.md — результаты и остаточные риски. Обновлять после каждого ответа/исправления/перехода чата. WAITING_FOR_REVIEW при ожидании; BLOCKED при непреодолённой проблеме.
 ## 6. Ограничения
 Это обязательный процесс, а не установленный CI-барьер. Прямые подключения ChatGPT к Gemini, Grok и Claude не подтверждены. Grok продемонстрировал точные ответы по закреплённым GitHub-файлам через владельца, но полный доступ к дереву не доказан. Использовать точные ссылки и проверять фактически прочитанные файлы; конечный маркер сам по себе недостаточен. Claude экономит токены: краткий контекст, изменённые места, существенные риски, результаты тестов, без полного пересказа, но достаточные материалы для вердикта. Не ограничивать проверку настолько, чтобы она стала формальностью.
+
+ADR-019 v0.2 (только после принятия): при смене base действует правило §4 по умолчанию с обязательным delta-review; единственное ограниченное исключение — проверенная независимая интеграция по ADR-019 §«Допуски и интеграция» с полным pinned dependency manifest, diff, неизменностью содержательных файлов/входов и повтором применимых проверок. При неполном доказательстве — повторный аудит; sealed не переоткрывать. Очередь общих аудиторов и лимиты владельца по ADR-019; обязательные вердикты и научные условия не меняются.
```

#### docs/TASK_PROTOCOL.md
```diff
@@ -19,3 +19,5 @@ RESULT.md: фактические файлы и SHA, команды/резуль
 ADR-018: один общий запрос на коллективную фазу; DeepSeek заменяет Grok при недоступности с самостоятельным аудитом и ledger. Claude по умолчанию только последний; лимит Claude не снимает FINAL_PASS. Смена аудитора не сбрасывает циклы и не закрывает открытые замечания.
 
 ADR-019: до Gate 0 координатор регистрирует slot/task, base/contracts, write scope, права/экспозицию и ресурс. Конфликт, третий task или неразрешённая зависимость блокируют допуск. Все гейты без изменений.
+
+Для ограниченной feasibility в принятом ADR-019 отсутствие пока неизмеренного входа/ресурса отмечается UNKNOWN и проверяется в согласованном scope/лимите. Это не допуск к scored-dev, обучению, protected доступу или реализации без своих гейтов. 
```

#### handoff/LATEST.md
```diff
@@ -68,3 +68,5 @@ Owner explicit decision: «что же, я  даю добро на s01 v0.4». A
 
 
 2026-12-04: S01 v0.4 merged PR #2 at 48156dacea643f62c48fc13f565f54069ed03d2a. Owner approved trying parallel development. ADR-019 v0.1 proposed for separate document review; WIP=1 until actual PASS/FINAL_PASS and owner acceptance. S08 preparation at 95f2ac3c7215013df5ac3e65822add9816708079 separate; DS-A2 carryover mandatory. No official second slot or training/RC2 changes. Next: shared short review of organizational exception.
+
+2026-12-04 — Claude INSUFFICIENT_EVIDENCE on ADR-019 v0.1, incomplete source access; original audits/ADR-019/v0.1-claude.md, critical disposition audits/ADR-019/v0.1-to-v0.2-disposition.md. First substantive correction 1/3: explicit stop and numeric owner budget, bounded review queue, strict base-change evidence/delta-review, feasibility UNKNOWN handling, preamble precedence. New v0.2 requires current-version independent and ChatGPT PASS, Claude last. No official activation or merge; main remains S01 accepted, WIP=1. Full offline review packet to be prepared after freeze. No actual pilot tests.
```

#### handoff/STREAMS.md
```diff
@@ -4,4 +4,6 @@ Coordinator main chat; base 48156dacea643f62c48fc13f565f54069ed03d2a; SPEC 9a0c7
 |---|---|---|---|---|---|
 | Reviewer | S02 feasibility | NOT ACTIVATED | TBD | TBD | ADR-019, own Gate 0 |
 | Learning | S08 A0 | NOT ACTIVATED | TBD | TBD | ADR-019, own Gate 0, DS-A2 |
-Fill actual fields before activation, one writer expected SHA; no protected data in public Git.
\ No newline at end of file
+Fill actual fields before activation, one writer expected SHA; no protected data in public Git.
+## Activation / resource and review queue (template)
+Before activation: agreed feasibility scope, rights, allowed paths, owner-approved numeric limits (compute/time/cost, relay count per chosen period), consumption/remaining; missing prerequisites UNKNOWN until verified, never authorize scored/protected/training. Paid budget default 0. Record incident ID/scope/cause/resolution (distinct incidents count); 2 confirmed organizational incidents => stop expansion. Per reviewer queue: model/role, slot, gate, candidate SHA, state QUEUED/SENT/RESOLVED/UNAVAILABLE, dispatch order, cost/relay count; max 1 SENT per shared reviewer, max 1 queued packet per slot/gate; no repeated Claude request while unavailable. At base change record old/new SHA, complete dependency manifest, diff, candidate/integration checks, applicable test evidence, carryover or delta-review.
```

