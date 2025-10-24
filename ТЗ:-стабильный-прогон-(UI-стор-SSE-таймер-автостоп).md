## Цель

Обеспечить предсказуемую работу прогона от старта до завершения: корректные статусы, таймер, автозавершение по длительности, управление кнопками Run/End, отсутствие «оживаний» после перезагрузки и гонок между источниками данных.

---

## Область работ (что правим)

* Backend API: `/api/test-runs/start`, `/dispatch/tick`, `/ai/simulate`, `/test-runs/update`, `/test-runs/metrics`, `/test-runs/{id}/stream`, `/test-runs/current`, `/test-runs/history`, `/test-runs/{id}/results`, `/test-runs/events`.
* БД: таблицы `test_runs`, `test_metrics`, `test_run_events`, индексы.
* Frontend:

  * Хуки: `useRunStream`, `useRunResults`, `useAutoStop`, `useTestRunsBinding`, `useDebouncedRunPatch`.
  * Стор (Zustand): `testRunSlice`, `GlobalStore` (флаги/селектора/типизация).
  * Компоненты: `ResultsPanel`, `ResultsHeader`, `Elapsed`, `TestParamsPanel`, `HydrateCurrentRun`, `AutoStopController`, `HistorySidebar`, вкладки результатов.
* Типы: единый набор терминальных статусов, интерфейсы стора.

---

## Единый источник истины (SSOT)

* `test_runs` — статусы, времена (`created_at`, `started_at`, `ended_at`), **`metrics.kpis` (числа)**, **`metrics.elapsed_ms`** (истина для UI-таймера), флаги стопа/причины.
* `test_metrics` — **все** тайм-серии (fact-table).
* `test_run_events` — журнал событий.
* SSE `/stream` читает статус/KPI/elapsed из `test_runs`, а ряды — только из `test_metrics` (boot-snapshot + дельты).

---

## Обязательные инварианты

1. `/update` **в каждом тике** присылает актуальный `elapsed_ms` (включая финальный).
2. Таймер в UI приоритетно использует серверный `elapsed_ms`; если его нет — считает `now - started_at`; в терминале — «замерзает».
3. **Нет регресса статуса**: из терминала нельзя вернуться в non-terminal на фронте.
4. Один активный (queued|running) прогон на архитектуру (guard на бэке).
5. Единый конвейер нормализации рядов на фронте: `merge → normalizeAndCap(1200) → aliases`.

---

## Backend — поведение и устойчивость

### `/start`

* Нормализует конфиг: независимые флаги/числа (при необходимости включает duration).
* Создаёт запись в `queued`. Не запускает симулятор.

### `/dispatch/tick`

* Переводит `queued → running` атомарно и вызывает симулятор (fire-and-forget).
* Учет слотов, защита секретом.

### `/ai/simulate` цикл

* Периодически:

  * `/update`: статус, KPI, **elapsed_ms**, флаги стопа/причины.
  * `/metrics`: батчи рядов (выравнивание по гриду per row).
  * `/events`: журнал (опционально).

### `/update`

* Принимает **только** статус/KPI/elapsed/флаги/времена.
* Возвращает `control.stop/mode` раннеру.
* Ставит `ended_at` и финальный `elapsed_ms` при финализации.

### `/metrics`

* Принимает точки/ряды; канонизация ключей; grid-align; upsert чанками.
* Требует `RUNNER_SECRET` (если задан).

### SSE `/stream`

* Boot-snapshot (хвост ≤1200) по каждому ключу → обновляет `lastSentTs[key]`.
* Дельты `t > lastSentTs[key]`.
* События: `run.status`, `kpi.updated`, `metrics.delta` (+ heartbeat).
* **Устойчивость:** один `controller.close()` (флаг), heartbeat с `clearTimeout`, проверка `alive/desiredSize` перед `enqueue/close`.

### `/current`, `/history`, `/results`, `/events`

* `/current`: 204 не затирает локальный `currentRun`, если есть свежий SSE (<5с).
* `/results`: агрегированная выборка (series/kpis/elapsed/meta.cursorTs) для off-SSE поллинга.

### БД индексы

* `test_metrics`: комбинированный BTREE `(run_id, entity_type, entity_id, metric, ts)` + BRIN по `ts`.
* Частичный уникальный индекс «один активный на архитектуру» в `test_runs`.

---

## Frontend — функциональные требования

### Логика выбора статуса/живости

* Агрегация статуса: **`results` → `stream` → `store` → fallback**; терминальность по множеству `stopped|aborted|failed|completed`.
* `isActiveRun` = (статус `running|queued`) **и** не терминальный.
* «Не понижать»: если локально зафиксирован терминал — игнорировать «запаздывающие» `running` из SSE.

### Включение/отключение стрима и поллинга

* `streamEnabled = false`, если ран уже терминальный (по `ended_at`/истории/`/results`).
* Поллинг `/results`: включён до терминала; при терминале — выключить.

### `ResultsPanel`

* Не терять выбранный прогон:

  * Хранить `lastRunSnapshotRef` и обновлять, как только появляется `streamTargetRun`.
  * `selectedRun` = `bindingCurrentRun → streamTargetRun → lastRunSnapshotRef` (для истории — поиск по `activeId`).
  * На холодной загрузке, если `activeId='current'` и `currentRun` пуст, выбрать последний из истории и заполнить `lastRunIdRef`.
* Передавать в Header:

  * Пока активен: `startedAt = run.started_at`, `elapsedMs` **не** передавать.
  * В терминале: `startedAt = null`, `elapsedMs = финальный` (из `/results` либо стора).
  * `derivedStatus = finalStatus` (приоритет как выше).

### `Elapsed` (API компонента)

* Пропы только: `{ startedAt?: string|null; msOverride?: number; className?: string }`.
* Если `msOverride` валиден ⇒ «заморозка» (никаких `setInterval`).
* Иначе, если валидный `startedAt` ⇒ 1с интервал от `Date.now()`.

### Кнопки `Run` / `End` (в TestParamsPanel)

* Состояния определяются **без** доверия пустым объектам:

  * `currentRun === {}` трактуется как `null`.
* `likelyActive` = статус `running|queued` **или** `storeIsRunning` **или** (`hasCurrentOnServer && lastStartedRunId`).
* `canRun = !likelyActive`; `canEnd = (runId && likelyActive)`.
* Тултипы: объясняют причину блокировки (идёт запуск/есть активный/нет runId).
* При `beginRun`: мгновенно блокировать запуск (`isStarting=true`, **`isRunning=true`**).
* При `stopRun`: **не** обнулять `currentRun`; отмечать `requested_stop`/`isStopping=true`; ждать серверный апдейт, но UI блокируется сразу.

### Автостоп (клиентский)

* Навешивается **на текущий** прогон (не на историю).
* Активировать только при:

  * `duration_ms > 0` (из `duration_s | time.duration_s | warmup+steady+cooldown`),
  * наличие `started_at`,
  * **не терминальный** и есть живой SSE.
* Источник времени: `run.metrics.elapsed_ms` → иначе `now - started_at`.
* При смене `run.id` — сбрасывать внутренний флаг «стрелял».
* Режим стопа: `drain`, если `cooldown_s>0`, иначе `immediate`.
* Не стрелять «в ноль» (`remaining <= ~50ms`).
* После вызова `stopRun`: оптимистично синхронизировать стор (`status='stopped'`, `finished_at=now()` где уместно), запустить `loadCurrent(force)` и `loadHistory`.

### Типы/TS

* Селекторы `useGlobalStore` типизировать через `GlobalStore` (никаких implicit `any`).
* `currentRun` либо валидный объект, либо `null` — **не** `{}`.
* Единые названия временных полей: `started_at/ended_at` (не `finished_at`).

---

## Нефункциональные требования

* Отсутствие утечек таймеров/стримов: один heartbeat-таймер, один close(), очистка на реконнекте.
* UI стабилен при reload: таймер не «оживает» на старых прогнах; кнопки в корректном состоянии.
* Производительность: нормализация рядов — кап 1200/ключ, без лишних мерджей с `test_runs`.

---

## Acceptance-критерии (проверяем руками/тестами)

1. **Старт**

   * Нажали Run → Run заблокировался мгновенно; End активен; статус отображается `queued → running`; таймер пошёл.

2. **Автостоп по длительности**

   * При `duration=10s` без `cooldown`: через ~10s UI показывает терминал, таймер «замёрз», БД имеет `ended_at` и финальный `elapsed_ms`.
   * При `cooldown>0`: режим `drain`, финал после cooldown, UI и БД консистентны.

3. **Ручной стоп**

   * Нажали End → статус переходит в `stopped|aborted` (зависит от очереди/бегущего), Run снова активен; таймер заморожен (финальный `elapsed`).

4. **Reload**

   * Перезагрузили страницу на терминальном прогоне — таймер не тикает; стрим не подключается; статус терминальный; Run активен, End неактивен.

5. **Нет «понижения» статуса**

   * После терминала возможные запоздалые `running` из SSE не меняют UI/стор.

6. **Ряды**

   * SSE boot-snapshot отдаёт хвост ≤1200, дельты не дублируются, `id` событий монотонный.

7. **Кнопки**

   * При активном прогоне Run неактивен, End активен; при отсутствии — наоборот; понятные подсказки.

8. **Ошибки TS**

   * Нет `implicit any` в селекторах/компонентах; Elapsed — согласованный API.

---

## Логи/диагностика

* Логируем переходы статусов на бэке и фронте (до/после агрегатора).
* Логируем включение/выключение поллинга и стрима, причины (terminal, ended_at).
* Диагностика автостопа: когда активирован, какие расчёты (duration, elapsed, remaining), факт вызова `stopRun`.

---

## Миграция и флаги

* Проверить отсутствия сохранения тайм-серий в `test_runs`.
* Убедиться, что `/update` шлёт `elapsed_ms` всегда.
* Env:

  * Диспетчер: `DISPATCH_ENABLED`, `DISPATCH_MAX_PARALLEL`, `CRON_SECRET`
  * Симулятор: `SIM_STEP_MS`, `SIM_TICK_MS`, `SIM_POINTS_PER_TICK`
  * Метрики: `RUNNER_SECRET`, `METRICS_GRID_MS`
  * SSE/логи: `DEBUG_SSE`, `LOG_LEVEL`

---

## Риски и как снимаем

* **Гонки источников** → строгий приоритет статусов и запрет «понижения».
* **Залипание SSE** → close-once, очистка heartbeat.
* **Автостоп «стреляет один раз»** → сброс флага на смену run.id.
* **Пустой `currentRun`** → запрет `{}`: только `null` или валидный объект.

---

## Готовность к приёмке

Задача считается выполненной, если:

* Все acceptance-критерии выполняются стабильно (включая перезагрузки).
* В логах нет повторных `close()` и лишних таймеров.
* UI не теряет выбранный прогон, кнопки и таймер ведут себя согласно описанию.
* Автостоп срабатывает на каждом прогоне при валидной длительности без перезапуска приложения.
