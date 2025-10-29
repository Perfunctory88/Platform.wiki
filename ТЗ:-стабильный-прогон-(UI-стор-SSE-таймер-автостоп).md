## Цель

Обеспечить стабильную и предсказуемую работу прогона от старта до завершения: корректная агрегация статусов, «честный» таймер, авто-завершение по длительности, логичное поведение кнопок Run/End, отсутствие «оживаний» после перезагрузки и устранение гонок между источниками данных.

---

## Область работ

**Backend**
`/api/test-runs/start`, `/api/dispatch/tick`, `/api/ai/simulate`, `/api/test-runs/update`, `/api/test-runs/metrics`, `/api/test-runs/{id}/stream`, `/api/test-runs/current`, `/api/test-runs/history`, `/api/test-runs/{id}/results`, `/api/test-runs/events`, `/api/test-runs/stop`.

**БД**
Таблицы `test_runs`, `test_metrics`, `test_run_events` + индексы.

**Frontend**
Хуки: `useRunStream`, `useRunResults`, `useAutoStop`, `useTestRunsBinding`, `useDebouncedRunPatch`.
Стор (Zustand): `testRunSlice`, `GlobalStore` (флаги/селекторы/типизация).
Компоненты: `ResultsPanel`, `ResultsHeader`, `Elapsed`, `TestParamsPanel`, `HydrateCurrentRun`, `AutoStopController`, `HistorySidebar`.
Типы: единый набор терминальных статусов и интерфейсы стора.

---

## Единый источник истины (SSOT)

* `test_runs` — статусы, времена (`created_at`, `started_at`, `ended_at`), **`metrics.kpis` (числа)**, **`metrics.elapsed_ms`** (истина для UI-таймера), флаги стопа и причины.
* `test_metrics` — **все** тайм-серии (fact-table, без KPI/elapsed).
* `test_run_events` — журнал событий.
* SSE `/stream` читает статус/KPI/`elapsed_ms` из `test_runs`, а ряды — только из `test_metrics` (boot-snapshot + дельты).

---

## Обязательные инварианты

1. `/update` **в каждом тике** присылает актуальный `elapsed_ms` (включая финальный при терминале).
2. UI-таймер использует серверный `elapsed_ms` приоритетно; fallback — `now - started_at`. В терминале таймер «замерзает».
3. **Запрет регресса статуса**: из терминала нельзя вернуться в non-terminal на фронте.
4. Один активный (queued|running) прогон **на архитектуру** (guard на бэке).
5. Нормализация рядов на фронте: `merge → normalizeAndCap(1200) → aliases` (cap ≤ 1200 точек на ключ).

---

## Backend — поведение и устойчивость

### `/api/test-runs/start` (идемпотентный)

* Валидирует/нормализует конфиг. Если пользователь отключил duration — проставляет безопасный дефолт `duration_s = 60`.
* Устанавливает `budget.include_cooldown` на основе UI (флаг cooldown).
* Создаёт запись в `queued`. **Не** запускает симулятор (только постановка в очередь).
* Возвращает `{ run_id }` и снимок `test_runs`.

### `/api/dispatch/tick`

* Атомарно переводит `queued → running` (учёт слотов, защита `CRON_SECRET`), вызывает симулятор (fire-and-forget).
* Гарантирует «один активный на архитектуру».

### `/api/ai/simulate` (цикл раннера)

Периодически:

* `/update`: статус (`running|…|stopped|aborted|failed|completed`), KPI, **`elapsed_ms`**, флаги stop/mode/причины. На финал ставит `ended_at` и финальный `elapsed_ms`.
* `/metrics`: батчи рядов, **grid-align**, канонизация ключей; **без** KPI/elapsed.
* `/events`: журнал (опционально).

### `/api/test-runs/update`

* Принимает **только** статус/KPI/`elapsed_ms`/флаги/времена.
* На финал: выставляет `ended_at`, фиксирует **финальный** `elapsed_ms`.
* Возвращает `control: { stop?: boolean, mode?: 'drain'|'immediate' }` раннеру (чтобы он корректно завершился).

### `/api/test-runs/metrics`

* Принимает точки/ряды (idempotent-upsert чанками).
* Требует `RUNNER_SECRET`, применяет **grid-align** (настройка `METRICS_GRID_MS`).

### `/api/test-runs/{id}/stream` (SSE)

* Boot-snapshot: по каждому ключу отдаёт хвост ≤ 1200 точек и запоминает `lastSentTs[key]`.
* Дельты: только `t > lastSentTs[key]`.
* События: `run.status`, `kpi.updated`, `metrics.delta`, heartbeat.
* Устойчивость: один `controller.close()` (флаг), heartbeat через `setTimeout` (+ очистка), проверка `desiredSize` перед `enqueue/close`.

### `/api/test-runs/current`, `/history`, `/results`, `/events`

* `/current`: 204 **не** затирает локальный `currentRun`, если SSE свежий (< 5s).
* `/results`: агрегированная выборка (series/kpis/elapsed/meta.cursorTs) для off-SSE поллинга.
* `/history`: список последних прогонов с финальными полями.
* `/events`: постранично, по run_id.

### `/api/test-runs/stop`

* Режимы:
  `immediate`: `running → stopped`, `queued → aborted`.
  `drain`: учесть `cooldown_s`, опционально `include_cooldown_for_budget`.
* Возвращает новый снимок `test_runs`/`control` для раннера.

### Индексы/ограничения БД

* `test_metrics`: BTREE `(run_id, entity_type, entity_id, metric, ts)` + BRIN по `ts`.
* Частичный уникальный индекс «один активный на архитектуру» в `test_runs` (WHERE `status IN ('queued','running')`).

---

## Frontend — функциональные требования

### Аггрегация статуса и «живости»

```ts
const TERMINALS = new Set(['stopped','aborted','failed','completed']);

finalStatus = coalesce(results.status, stream.status, store.currentRun?.status);
isTerminal = TERMINALS.has(finalStatus);
isActiveRun = !isTerminal && (finalStatus === 'running' || finalStatus === 'queued');

// надёжные признаки «живости» для блокировок UI
likelyActive = isActiveRun
  || store.isRunning
  || (store.hasCurrentOnServer && store._lastStartedRunId);
```

**Не понижать:** если локально уже терминал — игнорировать запоздалые `running` из SSE.

### Стрим/поллинг

* `streamEnabled = false`, если ран терминальный (по `ended_at`/истории/`/results`).
* Поллинг `/results` включён до терминала; при терминале выключается.

### `ResultsPanel` / выбор «текущего» прогона

* Держать `lastRunSnapshotRef` (обновлять при появлении `streamTargetRun`).
* `selectedRun = bindingCurrentRun → streamTargetRun → lastRunSnapshotRef → поиск в истории (если выбран конкретный id)`.
* На холодном старте при `activeId='current'` и пустом `currentRun` — выбрать последний из истории и заполнить `lastRunIdRef`.

### `ResultsHeader` / `Elapsed`

* API `Elapsed`: `{ startedAt?: string|null; msOverride?: number; className?: string }`.
* Пока ран активен — в Header/Elapsed передаётся `startedAt` (без `msOverride`).
* В терминале — передаём `msOverride = финальный elapsed_ms`, `startedAt = null` → таймер «замораживается» (компонент без `setInterval` при наличии override).
* Все вызовы Elapsed унифицированы: никаких `run/start/active/preferStarted`.

### `TestParamsPanel` — кнопки Run/End и параметры

* `currentRun === {}` трактуется как `null` (никаких пустых объектов в сторе).
* Логика доступности:

  * `canRun = !likelyActive`
  * `canEnd = (resolvedRunId != null) && likelyActive && !isStopping`
* Тултипы на кнопках объясняют причину блокировки.
* При `beginRun`: **мгновенно** ставить `isStarting=true` и **`isRunning=true`**, чтобы заблокировать повторный запуск.
* При `stopRun`: **не** обнулять `currentRun`; помечать `requested_stop`, `isStopping=true`; обновлять UI оптимистично, затем `loadCurrent(force)` и `loadHistory`.

**Правило порядка деклараций (исправление ошибки):**

* Переменные из стора, используемые в вычислениях (например, `isStarting`), **должны быть объявлены до первого упоминания**.
  *Пример:* `const isStarting = useGS(...)` — выше, чем `const runDisabled = ... isStarting ...`.

### Автостоп (`AutoStopController`)

* Навешивается **на текущий** прогон; активен только если:

  * `duration_ms > 0` (из `duration_s | time.duration_s | warmup+steady+cooldown`);
  * есть `started_at`;
  * ран **не терминальный**; SSE жив.
* Источник времени: `run.metrics.elapsed_ms ?? (now - started_at)`.
* Сброс внутреннего флага «стрелял» при смене `run.id`/статуса.
* Режим: `drain` если есть `cooldown_s>0`, иначе `immediate`.
* Не стрелять «в ноль» (`remaining <= ~50ms`).
* После вызова `stopRun`: оптимистичный `applyRunStatus`, затем `loadCurrent(force)` и `loadHistory`.

### Горячие патчи параметров во время прогона

* `hotPatch` — мгновенные патчи (например, `run.concurrency`, `run.timeMinutes`, `run.failFast`, `arrivals.*`).
* Целевая нагрузка (RPS) — дебаунс-апдейт 200 мс, **в серию**:

```ts
schedulePatch({
  append: { timeseries: { target_rps: [[Date.now(), rps]] } }
}, 200);
```

* Слайдер/инпуты в UI обновляют стор и (если `likelyActive`) отправляют hot-patch.

### Длительность / Warmup / Cooldown

* Валидация: `warmup + cooldown < duration`. Сообщение указывается рядом с контролом.
* В конфиг запуска `budget.include_cooldown` ставится из UI.
  В Stop-modal при `drain` можно указать `include_cooldown_for_budget` (пробрасывается в `/stop`).

### Типы/TS и код-стайл

* Все селекторы `useGlobalStore` типизированы `(s: GlobalStore) => ...` (никаких `implicit any`).
* `currentRun` — либо валидный объект, либо `null`. Пустых `{}` не допускаем.
* Единые названия временных полей: `started_at` / `ended_at`.
* Текст/комментарии — **UTF-8** (без mojibake «�»).

---

## Нефункциональные требования

* Нет утечек таймеров и стримов: один heartbeat-таймер, один `close()`, очистки на реконнекте.
* UI стабилен при reload: таймер не «оживает» на старых прогонах, кнопки в корректном состоянии.
* Производительность: нормализация рядов с cap ≤ 1200 точек/ключ, без лишних зоопарков мерджей.

---

## Acceptance-критерии

1. **Старт**
   Нажали Run → кнопка мгновенно заблокирована, End активна; статус идёт `queued → running`; таймер пошёл.

2. **Автостоп по длительности**

   * `duration=10s`, без cooldown: через ~10 s UI в терминале, таймер «замёрз», в БД `ended_at` и финальный `elapsed_ms`.
   * С cooldown: режим `drain`, финал после cooldown, UI/БД консистентны.

3. **Ручной стоп**
   Нажали End → статус `stopped|aborted` (по контексту), Run снова активен, таймер заморожен (финальный `elapsed`).

4. **Reload**
   Перезагрузили страницу на терминальном прогоне — таймер не тикает; стрим не подключается; статус терминальный; Run активен, End — нет.

5. **Нет «понижения» статуса**
   После фиксированного терминала запоздалые `running` из SSE не меняют UI/стор.

6. **Ряды**
   SSE boot-snapshot ≤ 1200, дельты без дублей, `ts` монотонен.

7. **Кнопки/подсказки**
   При активном прогоне Run неактивен, End активен; при отсутствии — наоборот; подсказки объясняют причины.

8. **Ошибки TS**
   Нет `implicit any`; `Elapsed` — унифицированный API; отсутствие ошибки «Block-scoped variable 'isStarting' used before its declaration».

---

## Логи/диагностика

* Бэк: переходы статусов (до/после), фиксация `ended_at`/`elapsed_ms`, решения `control.stop`.
* SSE: включение/выключение, причины (`terminal`, `ended_at`), один `close()`.
* Клиент: активация автостопа (duration, elapsed, remaining), факт вызова `stopRun`, причины блокировок Run/End.

---

## Миграции и конфигурация

* Проверить, что тайм-серии не сохраняются в `test_runs`.
* Убедиться, что `/update` всегда шлёт `elapsed_ms`.
* Переменные окружения:

  * Диспетчер: `DISPATCH_ENABLED`, `DISPATCH_MAX_PARALLEL`, `CRON_SECRET`
  * Симулятор: `SIM_STEP_MS`, `SIM_TICK_MS`, `SIM_POINTS_PER_TICK`
  * Метрики: `RUNNER_SECRET`, `METRICS_GRID_MS`
  * SSE/логи: `DEBUG_SSE`, `LOG_LEVEL`

---

## Риски и меры

* **Гонки источников** → приоритет статусов (`results → stream → store`) и запрет «понижения».
* **Залипание SSE** → `close-once`, heartbeat-очистки.
* **Автостоп «стреляет один раз»** → сброс флага по смене `run.id`.
* **Пустой `currentRun`** → строго `null` или валидный объект (никаких `{}`).
* **Повторный старт** → мгновенная блокировка через `isRunning=true` при `beginRun`.

---

## Приложение А — Псевдокод ключевых мест

**Агрегатор статуса и активности**

```ts
const TERMINALS = new Set(['stopped','aborted','failed','completed']);

function deriveFinalStatus(sources: {results?: string; stream?: string; store?: string}) {
  return sources.results ?? sources.stream ?? sources.store ?? null;
}

function isTerminal(status?: string | null) {
  return !!status && TERMINALS.has(status);
}

function computeLikelyActive(ctx: {
  finalStatus?: string | null;
  storeIsRunning: boolean;
  hasCurrentOnServer: boolean;
  lastStartedRunId?: string | null;
}) {
  const activeByStatus = !!ctx.finalStatus && !isTerminal(ctx.finalStatus) &&
    (ctx.finalStatus === 'running' || ctx.finalStatus === 'queued');
  const aux = ctx.storeIsRunning || (ctx.hasCurrentOnServer && !!ctx.lastStartedRunId);
  return activeByStatus || aux;
}
```

**Логика таймера**

```ts
const ms = results.elapsed_ms ?? (
  started_at ? (Date.now() - new Date(started_at).getTime()) : null
);

const propsForElapsed = isTerminal(finalStatus)
  ? { startedAt: null, msOverride: results.elapsed_ms ?? store.metrics?.elapsed_ms ?? 0 }
  : { startedAt, msOverride: undefined };
```

**Горячие патчи**

```ts
// РPS во время прогона
debounce(200, (rps: number) => {
  schedulePatch({ append: { timeseries: { target_rps: [[Date.now(), rps]] } } }, 200);
});
```

**Защита от ошибки порядка деклараций**

```ts
// ОБЯЗАТЕЛЬНО: объявить isStarting ДО его использования
const isStarting = useGS<boolean>(s => !!(s as GlobalStore).isStarting);
const runDisabled = !architectureId || isLoading || isStarting || durationInvalid || likelyActive;
```

---

## Definition of Done

* Все acceptance-критерии стабильно выполняются (включая перезагрузки).
* В логах нет повторных `close()`/утечек таймеров.
* UI не теряет выбранный прогон; кнопки и таймер ведут себя согласно ТЗ.
* Автостоп срабатывает на каждом прогоне при валидной длительности.
* Нет TS-ошибок, включая «`Block-scoped variable 'isStarting' used before its declaration`».
