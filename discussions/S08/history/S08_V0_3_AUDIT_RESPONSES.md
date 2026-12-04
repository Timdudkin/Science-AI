# S08 v0.3 — owner-relayed independent documentary responses (2026-12-04)
Candidate 4980f8eb95fa34b61d0a2bddc00933db432cfcf0; metadata head 95c4a45ec840562bbc06012e08e277cb905b5f9d. Model identity and scope self-reported. Markdown inline code delimiters normalized; actual substantive text preserved. No confirmed current Grok unavailability/appointment, no complete mandatory independent PASS. Gemini targeted consultant access failure, Qwen advisory, DeepSeek reported PASS limited to read scope.

## Gemini
**Модель:** Gemini

**Кандидат (SHA):** 4980f8eb95fa34b61d0a2bddc00933db432cfcf0

**Манифест (SHA):** 95c4a45ec840562bbc06012e08e277cb905b5f9d (tasks/S08/CANDIDATE_V0_3.md)

### Фактически прочитанные материалы

1. prompts/S08/A0_INDEPENDENT_AUDIT.md (88d4cb308585678bdafb822894f893d32c8fd162) — успешно прочитано.
2. tasks/S08/CANDIDATE_V0_3.md (95c4a45ec840562bbc06012e08e277cb905b5f9d) — успешно прочитано.

### Непрочитанные обязательные материалы (заблокированы)

Прямой доступ к остальным файлам репозитория на коммите 4980f8eb95fa34b61d0a2bddc00933db432cfcf0 технически заблокирован (PERMISSION_DENIED со стороны внешнего шлюза доступа к GitHub):

* specifications/S08/DESIGN.md (8a60c381ade0eb5b0b2a65d623433bfc53754a80)
* specifications/S08/PARAMETERS.md (1de44f8c24c639cc989b3a9d6b08659cbd97ae18)
* tasks/S08/FEASIBILITY.md (806a414840271d098ee758f3ca89340698cd1cba)
* audits/S08/R1_R2_DISPOSITION.md (607fa9936f1c43558873ba674759a91bcd2911f6)
* tasks/S08/REVIEW_LEDGER.md (3d9baf5d51b3690ec444e5e597afe645150ea133)
* tasks/S08/SOURCE_REGISTER.md (76d5af340edadaff905fd7954052bb16def8036e)
* Нормативные пины: specifications/S01/SPEC.md, decisions/ADR-018.md, decisions/ADR-019.md, а также архивы discussions/S08/history/ и audits/S08/history/.

### Вердикт

**INSUFFICIENT_EVIDENCE**

### Обоснование и дефекты доступа

* **Дефект:** AUD-SCOPE-01
* **Серьёзность:** Critical (Блокер аудита)
* **Расположение:** Окружение доступа к репозиторию (commit 4980f8eb95fa34b61d0a2bddc00933db432cfcf0)
* **Аргументация:** Согласно инструкции в prompts/S08/A0_INDEPENDENT_AUDIT.md, вынесение вердикта PASS или CHANGES_REQUIRED требует полной проверки specifications/S08/DESIGN.md, PARAMETERS.md, FEASIBILITY.md, R1_R2_DISPOSITION.md, реестров и применимых разделов S01/ADR-018/ADR-019. При попытке чтения указанных артефактов инструмент получения страниц вернул ошибку PERMISSION_DENIED. В соответствии с правилом инструкции («No access -> INSUFFICIENT_EVIDENCE, state exact scope»), вынесение содержательного вердикта без чтения этих текстов недопустимо.
* **Минимальное исправление:** Передать содержимое ключевых файлов (DESIGN.md, PARAMETERS.md, FEASIBILITY.md, R1_R2_DISPOSITION.md) напрямую в контекст запроса (единым текстовым бандлом, по аналогии с R1_COMBINED.md / R2_COMBINED.md) либо снять ограничения доступа на уровне репозитория/ссылок.
* **Способ проверки:** Подтверждение чтения всех обязательных blob-объектов из манифеста CANDIDATE_V0_3.md с последующим проведением полного аудита по пунктам (1)–(5) задания.

## Qwen3.6
# Независимый документальный аудит S08 A0 v0.3

**Модель:** Qwen3.6. **Роль по ADR-018/пакету: advisory only** — этот ответ не заменяет обязательного независимого аудитора Grok (или DeepSeek при документированной недоступности) и не является FINAL_PASS Claude.
**Кандидат:** 4980f8eb95fa34b61d0a2bddc00933db432cfcf0; манифест прочитан @ 95c4a45ec840562bbc06012e08e277cb905b5f9d.
**Вердикт (в прочитанном documentary scope): CHANGES_REQUIRED.** Исполняемые гейты не оценивались и не могли быть PASS; фактических результатов обучения не требовал.

## Фактически прочитано

При кандидате: prompts/S08/A0_INDEPENDENT_AUDIT.md, specifications/S08/DESIGN.md (полностью, §§1–9), specifications/S08/PARAMETERS.md (полностью), tasks/S08/FEASIBILITY.md, audits/S08/R1_R2_DISPOSITION.md, tasks/S08/REVIEW_LEDGER.md, SOURCE_REGISTER.md, TASK.md, RESULT.md, discussions/S08/history/R1_RESPONSES.md (blob 70e78a11…), R2_RESPONSES.md, audits/S08/history/S08_R1_COMMENTS.md, S08_R2_COMMENTS.md, decisions/ADR-018.md, ADR-019.md, specifications/S01/SPEC.md — **частично**.

**Ограничения scope (честно):** (1) S01 SPEC — 166 КБ; инструмент извлечения устойчиво обрезает середину файла: §§0–3 (частично), 6–10 прочитаны, **§§4–5 дословно не получены** (4 попытки, разные URL). Применимые требования §4 сверены косвенно: строка SR04, строка S08 A0 в §9, чек-лист аудит-промпта, carryover-контракт. (2) Пины — метаданные GitHub, не криптографический пересчёт (как и заявлено автором). (3) Не читаны: handoff/S08.md, R1_RESPONSE_01.md (прежний анонимный), R1_DISPOSITION_01.md, pre-r2-архивы, history/A0_PROTOCOL.md; статьи ACL — только как заявленная мотивация, содержание не верифицировано. Полный PASS невозможен без дословной проверки §4 аудитором с полным доступом.

## Оценка по пяти направлениям задания

1. **Случайность/изоляция/DS-A2 — удовлетворительно.** Post-freeze назначение, sampling with replacement против квотной выводимости, disjoint namespaces, независимые RNG, аудит генератора на позиционные/частотные/морфологические подсказки, unknown≠false, роли custodian/evaluator/developer разведены, BLOCKED при недоступности (§4). Ключ ≠ B3, evaluator-only, независимый пересчёт «не тем же генератором», полный список positive/negative фикстур, OPEN без фиктивной готовности (§5) — соответствует DS-A2 ADR-019.
2. **Матрица/контроли — удовлетворительно, с замечаниями A08-02/04.** Полная M0/C1/C2/K1/K2×S1/S2, trained decoys отдельно от no-info/structure пробов, оба K отдельно, без авто-вычитания, primary — open canonical completion на held-out paraphrase, MCQ только диагностика, stateless, old/unknown/false раздельно (§6). Корректно отклонены инверсии (A1) и «paraphrase=leakage».
3. **CPT/SFT/бюджет — удовлетворительно.** Primary nonpadding processed tokens, лог supervised/padded/exposures/steps/FLOPs/wall/energy, запрет искажения масок, fallback «resource-matched bundles» или block, детерминированное правило выбора с cost-tie, one-recipe scope без сравнительного claim (§3). Арифметика FEASIBILITY проверена пересчётом: 122 880/плечо, 491 520/пара, 1 474 560 на 3 пары; 2.73/1.37/0.68 ч и 8.19/4.10/2.05 ч при 50/100/200 tok/s; GB-оценки и AdamW 7.2–10.8 ГБ — **все совпадают**. Заявок «4/6 ГБ достаточно» нет — соответствует R09.
4. **Статистика — сильная сторона, с замечаниями A08-01/03.** D/G/E/U раздельно, positive D недостаточен, некомпенсирующие гейты, SESOI≠MDE, единица — независимая пара миров/прогонов, одна пара описательно, 2–3 не гарантия, запрет fact-bootstrap как независимости, BLOCKED/INCONCLUSIVE при недостаточной точности (§7). Псевдорепликация исключена.
5. **Ресурсы/SR12/rollback — удовлетворительно.** 0 руб./0 ч, staged F0→pre-dev→pre-sealed, train-ineligible canaries/derivatives + lineage-проверка до обучения, adapter-off rollback с numerical tolerance, отдельный implementation-аудит, узкое merge-исключение ADR-019 **не заявлено** (манифест честно фиксирует отсутствие env/data-манифестов). G0-HW/ROLE/BUDGET UNKNOWN — корректно staged blockers, не дефекты; при единственном владельце независимые custodian/evaluator — доминирующий практический блокер.

## Дефекты

**A08-01 | MAJOR | DESIGN §7; PARAMETERS «Pair count»**
Аргумент: источник дисперсии назван («dev/pilot variance»), но не операционализирован: не заданы минимальное число независимых пар для оценки межпарной дисперсии (одна доступная пара даёт ≤1 df) и fallback при нехватке бюджета. Без этого precision/coverage-симуляция для confirm-N не обоснуема, а pre-sealed гейт рискует произвольным N или вечным откладыванием. Это пробел правила, не требование чисел сейчас.
Минимальное исправление: предрегистрировать протокол оценки дисперсии (минимум независимых dev/pilot пар либо консервативная верхняя граница + sensitivity-диапазон) и обязать статистика использовать его в симуляции.
Проверка: документально — в DESIGN/PARAMETERS указан источник, df/допущения и sensitivity; протокол симуляции ссылается на них; числовое N по-прежнему не фиксируется.

**A08-02 | MAJOR | DESIGN §8 (stop/status), §6; PARAMETERS «Exam», «Harm/validity»**
Аргумент: primary — открытая каноническая completion у base-модели 0.6B; format/elicitation floor предсказуем. Таксономия «valid evidence missing effect → FAIL» позволяет квалифицировать измерительный floor (все плечи ≈0, высокая доля invalid) как научный null — ложный FAIL основного estimand. Критерий интерпретируемости экзамена и маршрутизация floor не заданы.
Минимальное исправление: добавить предрегистрируемый минимальный порог format-validity/positive-control в том же формате и явное правило: floor/invalid-dominant → INCONCLUSIVE или repair до нового независимого экзамена, не FAIL-null; зафиксировать в PARAMETERS до scored-dev.
Проверка: документальные фикстуры-сценарии (all-invalid; валидный формат при нулевых эффектах; shortcut) маршрутизируются в различные корректные статусы; критерий заморожен pre-dev.

**A08-03 | MINOR | DESIGN §7, правило решения**
Аргумент: пересечение необходимых гейтов — по сути intersection–union test; текст не объясняет, что для конъюнктивной альтернативы уровень α сохраняется без поправки, а множественность нужна только для отдельных/дополнительных claims. Риск ошибочной Bonferroni-коррекции или ложного family-wise заявления будущим статистиком.
Исправление: одно предложение с обоснованием IUT. Проверка: подпись статистика, без числовых изменений.

**A08-04 | MINOR | DESIGN §6 таблица vs §3**
Аргумент: §3 требует K-плечи для каждой рецептуры и полную матрицу per recipe, но таблица §6 показывает одни K1/K2 — рецептурное измерение неявно; проверка «missing cell fails» может быть применена к неполному тензору.
Исправление: пометить матрицу как per-recipe и определить приёмочный тензор recipe×model×world×probe. Проверка: схема матрицы + completeness-фикстура.

## Трассировка R1/R2 и исправление записи

Все ID архивных комментариев и ответов прослежены: R1-01…11 + GPT-R1-12/13 → G08-01…05, D08-01, Q08-01…03, COORD-01…03, SELF-01…03, DS-A2; R2-пункты Gemini/DeepSeek/Qwen → G08-R2-budget/claims, D08-R2-novelty/size/method, Q08-R2-editing/source. Пропусков не обнаружено; dispositions не выдают предложения за approvals.
**Верифицировано:** blob 70e78a11… действительно содержит исходные Gemini N≥300, κ≥0.8, 7–8B r16, 16–24 ГБ. Коррекция Q08-R2-source обоснована; моя оговорка в R2 была артефактом усечения извлечения, а не отсутствием текста — снимаю её. Исходный текст Qwen не переписан — корректно.

## Вердикт

**CHANGES_REQUIRED** (documentary scope): A08-01/02 — существенные пробелы правил, исправимые документально без изобретения чисел; A08-03/04 — уточнения. UNKNOWN-входы (hardware, роли, права, бюджет, N, margins) — намеренно staged, дефектами не считаются и результатов обучения не требуют. Для PASS необходимы: исправления, дословная проверка S01 §4, полный scope обязательного аудитора Grok/DeepSeek на той же версии, затем ChatGPT PASS и Claude FINAL_PASS; данный ответ Qwen — advisory и голосом не является.

## DeepSeek
**Модель:** DeepSeek (независимый аудитор).
**SHA кандидата:** 4980f8eb95fa34b61d0a2bddc00933db432cfcf0.
**Фактически прочитанные материалы:** prompts/S08/A0_INDEPENDENT_AUDIT.md (L0–32), tasks/S08/CANDIDATE_V0_3.md (L0–35), specifications/S08/DESIGN.md (L0–256), specifications/S08/PARAMETERS.md (L0–73), tasks/S08/FEASIBILITY.md (L0–57), audits/S08/R1_R2_DISPOSITION.md (L0–126).

## Вердикт: **PASS (documentary scope only)**

Дизайн S08 A0 v0.3 научно состоятелен в рамках документального пред-проекта, содержит полную матрицу плеч, изолированный оракул, контроль запоминания формата и план статистической оценки. Материальных дефектов дизайна не выявлено; отсутствие эмпирических результатов и точных числовых порогов является намеренно поэтапным, а не пробелом.

### Незначительные замечания (не блокируют PASS)

| ID | Серьёзность | Расположение | Аргументация | Минимальное исправление | Способ проверки |
|---|---|---|---|---|---|
| A0-01 | MINOR | DESIGN.md L155–L156 | K1/K2 названы «required in THIS proposed recipe», но не универсальным правилом S01. Это допустимо, но формулировка может быть прочитана как ослабление контроля. | Явно указать, что K1/K2 обязательны для любого сравнения CPT/SFT в A0, а не только для текущего черновика. | Сверка с R1_R2_DISPOSITION.md D08-01. |
| A0-02 | MINOR | PARAMETERS.md L48–L49 | Точное N для подтверждения не зафиксировано; для документального этапа это приемлемо, но создаёт риск неопределённости при переходе к pre-sealed. | Добавить в план предварительной регистрации требование симуляций мощности **до** любого защищённого запуска. | Проверка наличия симуляций в будущем pre-dev пакете. |
| A0-03 | MINOR | FEASIBILITY.md L25–L40 | Оценки памяти/времени иллюстративны и не измерены; бюджет 0 RUB/0 GPU-часов означает, что инженерная осуществимость пока не подтверждена. | Зафиксировать в PARAMETERS.md явный триггер: любой переход к pre-dev требует измеренного профиля оборудования. | Аудит pre-dev admission-документа. |

### Полнота учёта R1/R2

Все 13 ID из R1_R2_DISPOSITION.md прослежены:
- **G08-01** (7–8B) → отклонено, DESIGN.md L25–L32;
- **G08-02** (реальный корпус) → отклонено, DESIGN.md L83–L84;
- **G08-03** (формат) → принято с модификацией, DESIGN.md L155–L160;
- **G08-04** (парафразы) → принято, DESIGN.md L169–L170;
- **G08-05** (3% перплексии) → отклонено, DESIGN.md L177–L180;
- **D08-01** (контракт/оракул) → принято, DESIGN.md L134–L150;
- **D08-R2-size** (135M/128/3 seeds) → модифицировано, PARAMETERS.md L10–L11;
- **Q08-02** (processed vs supervised) → принято, DESIGN.md L52–L60;
- **Q08-03** (два мира) → модифицировано, DESIGN.md L204–L205;
- **COORD-01/02/03** → интегрированы, PARAMETERS.md L56–L60, DESIGN.md L162–L166.

Голосование большинством не применялось; все замечания разрешены автором с обоснованием.

**Итог:** дизайн готов к следующему этапу (pre-dev admission) без пересмотра документального проекта.
