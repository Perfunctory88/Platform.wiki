Окей, обновил документ с учётом изменений из этого чата (перешли на Recharts, уточнили приоритет источников статуса, фазовый план/отрисовку, server-elapsed, автостоп, фиксы по «белому графику», cap и т. д.).

# Цель

Обеспечить стабильную и предсказуемую работу прогона от старта до завершения: корректная агрегация статусов, «честный» таймер, авто-завершение по длительности, логичное поведение кнопок Run/End, отсутствие «оживаний» после перезагрузки и устранение гонок между источниками данных.

---

# Область работ

**Backend**
`/api/test-runs/start`, `/api/dispatch/tick`, `/api/ai/simulate`, `/api/test-runs/update`, `/api/test-runs/metrics`, `/api/test-runs/{id}/stream`, `/api/test-runs/current`, `/api/test-runs/history`, `/api/test-runs/{id}/results`, `/api/test-runs/events`, `/api/test-runs/stop`.

**БД**
Таблицы `test_runs`, `test_metrics`, `test_run_events` + индексы/ограничения.

**Frontend**
Хуки: `useRunStream`, `useRunResults`, `useAutoStop`, `useTestRunsBinding`, `useDebouncedRunPatch`.
Стор (Zustand): `testRunSlice`, `GlobalStore` (флаги/селекторы/типизация).
Компоненты: `ResultsPanel`, `ResultsHeader`, `Elapsed`, `TestParamsPanel`, `HydrateCurrentRun`, `AutoStopController`, `HistorySidebar`, **Recharts**-чарты (`GenericLineChart`, `PhaseBands`, `ChartsTab`).
Типы: единый набор терминальных статусов и интерфейсы стора.

---

# Единый источник истины (SSOT)

* `test_runs` — статусы, времена (`created_at`, `started_at`, `ended_at`), **`metrics.kpis` (числа)**, **`metrics.elapsed_ms`** (истина для UI-таймера), флаги стопа/причины.
* `test_metrics` — **все** тайм-серии (fact-table, без KPI/elapsed).
* `test_run_events` — журнал событий.
* SSE `/stream` читает статус/KPI/`elapsed_ms` из `test_runs`, а ряды — **только** из `test_metrics` (boot-snapshot + дельты).

---

# Обязательные инварианты

1. `/update` **в каждом тике** присылает актуальный `elapsed_ms` (включая финальный в терминале).
2. UI-таймер приоритетно использует серверный `elapsed_ms`; fallback — `now - started_at`. В терминале таймер «замораживается».
3. **Запрет регресса статуса**: из терминала нельзя вернуться в non-terminal на фронте.
4. Один активный (queued|running) прогон **на архитектуру** (guard на бэке + частичный уникальный индекс).
5. Нормализация рядов на фронте: `expandMetricSeries → dedupeKeys → normalizeAndCap(1200, true)`; cap ≤ 1200 точек/ключ.
6. Визуализация на **Recharts**; контейнеру графика всегда задана высота (иначе «белое полотно»).

---

# Backend — поведение и устойчивость

## `/api/test-runs/start` (идемпотентный)

* Валидирует/нормализует конфиг. Если пользователь отключил duration — ставит безопасный дефолт `duration_s = 60`.
* Устанавливает `budget.include_cooldown` на основе флага из UI.
* Создаёт запись в `queued`. **Не** запускает симулятор (только постановка в очередь).
* Возвращает `{ run_id }` и снимок `test_runs`.

## `/api/dispatch/tick`

* Атомарно переводит `queued → running` (учёт слотов, `CRON_SECRET`), вызывает симулятор (fire-and-forget).
* Гарантирует «один активный на архитектуру».

## `/api/ai/simulate` (цикл раннера)

* Периодически:

  * `/update`: статус (`running|…|stopped|aborted|failed|completed`), KPI, **`elapsed_ms`**, stop/mode/причины; на финале проставляет `ended_at` и финальный `elapsed_ms`.
  * `/metrics`: батчи рядов (idempotent-upsert), **grid-align** (`METRICS_GRID_MS`), канонизация ключей; **без** KPI/elapsed.
  * `/events`: необязательный журнал.

## `/api/test-runs/update`

* Принимает **только** статус/KPI/`elapsed_ms`/флаги/времена.
* На финал: выставляет `ended_at`, фиксирует **финальный** `elapsed_ms`.
* Возвращает `control: { stop?: boolean, mode?: 'drain'|'immediate' }` для корректного завершения раннера.

## `/api/test-runs/metrics`

* Принимает точки/ряды; требует `RUNNER_SECRET`; применяет **grid-align** (по `METRICS_GRID_MS`).

## `/api/test-runs/{id}/stream` (SSE)

* Boot-snapshot: по ключу отдаёт хвост ≤ 1200 точек; запоминает `lastSentTs[key]`.
* Дельты: только `t > lastSentTs[key]`.
* События: `run.status`, `kpi.updated`, `metrics.delta`, heartbeat.
* Устойчивость: один `controller.close()` (флаг), heartbeat-таймер (+ очистка), проверка `desiredSize` перед `enqueue/close`.

## `/api/test-runs/current`, `/history`, `/results`, `/events`

* `/current`: 204 **не** затирает локальный `currentRun`, если SSE свежий (< 5 s).
* `/results`: агрегированная выборка (series/kpis/elapsed/meta.cursorTs + **meta.phasePlan/fixedDomain** при наличии).
* `/history`: список последних прогонов с финальными полями.
* `/events`: постранично, по `run_id`.

## `/api/test-runs/stop`

* Режимы:

  * `immediate`: `running → stopped`, `queued → aborted`.
  * `drain`: учитывает `cooldown_s`, опционально `include_cooldown_for_budget`.
* Возвращает новый снимок `test_runs` и/или `control` для раннера.

## Индексы/ограничения БД

* `test_metrics`: BTREE `(run_id, entity_type, entity_id, metric, ts)` + BRIN по `ts`.
* Частичный уникальный индекс «один активный на архитектуру» в `test_runs`
  (`WHERE status IN ('queued','running')`).

---

# Frontend — функциональные требования

## Аггрегация статуса и «живости»

**Новый приоритет источников (как в коде):**
`stream → results → store → fallback`.

```ts
const TERMINALS = new Set(['stopped','aborted','failed','completed']);

finalStatus = coalesce(stream.status, results.status, store.currentRun?.status);
isTerminal = TERMINALS.has(finalStatus);
isActiveRun = !isTerminal && (finalStatus === 'running' || finalStatus === 'queued');

// надёжные признаки «живости» для блокировок UI
likelyActive = isActiveRun
  || store.isRunning
  || (store.hasCurrentOnServer && !!store._lastStartedRunId);

// Запрет регресса: если уже терминал локально — игнорим запоздалый 'running' из SSE.
```

**Нормализация финального статуса для авто-дюрации:**
если сервер прислал `stopped` с `stop_reason.kind in {'auto_duration','timeout','duration'}` — в UI показываем `completed`.

## Стрим/поллинг

* `streamEnabled = false`, если ран терминальный (по `ended_at`/истории/`/results`/флагу `terminal`).
* Поллинг `/results` включён до терминала; при терминале — выключается.

## Выбор «текущего» прогона в `ResultsPanel`

* Держим `lastRunSnapshotRef` и `lastRunIdRef`.
* `selectedRun = bindingCurrentRun → streamTargetRun → lastRunSnapshotRef → (если выбран конкретный id — поиск в истории)`.
* На холодном старте при `activeId='current'` и пустом `currentRun` — берём последний из истории, обновляем `lastRunIdRef`.

## `ResultsHeader` / `Elapsed`

* Унифицированный API `Elapsed`: `{ startedAt?: string|null; msOverride?: number; className?: string }`.
* Пока ран активен — передаём `startedAt` (без `msOverride`).
* В терминале — `msOverride = финальный elapsed_ms`, `startedAt = null` → таймер «заморожен».

## `TestParamsPanel` — кнопки Run/End и параметры

* `currentRun` — либо валидный объект, либо `null` (никаких `{}`).
* Доступность:

  * `canRun = !likelyActive`
  * `canEnd = (resolvedRunId != null) && likelyActive && !isStopping`
* При `beginRun`: мгновенно ставим `isStarting=true` и **`isRunning=true`**, чтобы заблокировать повторный запуск.
* При `stopRun`: **не** обнулять `currentRun`; ставим `requested_stop`, `isStopping=true`; оптимистично применяем статус, потом `loadCurrent(force)`/`loadHistory`.

**Правило порядка деклараций (исправление ошибки):**
переменные из стора (напр. `isStarting`) объявляются **до** их использования в вычислениях.

## Автостоп (`AutoStopController`)

* Активен, если:

  * `duration_ms > 0` (из `duration_s | time.duration_s | warmup+steady+cooldown`);
  * есть `started_at`;
  * ран **не терминальный**; SSE жив.
* Источник времени: `run.metrics.elapsed_ms ?? (now - started_at)`.
* Стреляет один раз; сброс флага по смене `run.id`/статуса.
* Режим: `drain` при `cooldown_s>0`, иначе `immediate`.
* Порог: не стрелять в «0 ms» (`remaining <= ~50 ms`).

## Горячие патчи параметров

* Дебаунс 200 мс; RPS шлём **в серию**:

```ts
schedulePatch({ append: { timeseries: { target_rps: [[Date.now(), rps]] } } }, 200);
```

## Длительность / Warmup / Cooldown (UX и данные)

* Валидация: `warmup + cooldown < duration` (если duration включён).
* В конфиг запуска `budget.include_cooldown` идёт из UI. В Stop-modal для `drain` можно указать `include_cooldown_for_budget`.
* **Фазовый план на фронте строится из любого из источников (достаточно одного):**

  1. **План/мета:** `meta.phasePlan` или `run.plan.phases` с длительностями (`warmupMs|mainMs|cooldownMs`) + старт (`run.started_at`), либо `run.config.phases` (`warmup_s`,`steady_s|main_s`,`cooldown_s`) + `run.started_at`.
  2. **Стримовая метрика:** `timeseries.phase` / `phase`: точки `{ t, v: 'warmup'|'main'|'cooldown' }`.

---

# Визуализация (Recharts)

## Почему Recharts (на сейчас)

* Быстрый стабильный шиппинг: `LineChart/XAxis/Brush/ReferenceArea` закрывают RPS/latency/error + фазовые зоны.
* Синхронизация нескольких графиков через `syncId`.
* SVG пригоден до суммарно ~6–10k точек/чарт (у нас cap 1200/ключ × 3–5 линий).

## Технические детали реализации

* Компоненты: `GenericLineChart`, `PhaseBands`, `ChartsTab`.
* **Безопасные домены:**

  * Если `useChartDomain` вернул NaN → `['dataMin','dataMax']`.
  * При пустых данных строим «скелет» по `phases`/`fixedDomain`/текущему времени.
  * При единственной точке — добавляем «техническую» вторую точку (+1 ms), чтобы оси и сетка появились.
* **Фазы:** `PhaseBands` использует `PHASE_FILL` и принимает `label` **или** `phase` (`warmup|main|cooldown`); последний сегмент расширяем на `+1ms`, чтобы заливка не обрывалась.
* **Синхронизация:** общий `syncId='results-sync'`; Brush включён обычно только на верхнем графике.
* **Cap:** `normalizeAndCap(series, 1200, true)` перед рендером.
* **KEY-ALIASES:** в `GenericLineChart` учитываем привязки (`throughput↔throughput_rps|rps`, `p50_ms↔p50`, …).
* **Контейнер:** каждой секции графика задана высота (`h-[220px]`), иначе Recharts отдаст пустой SVG.

---

# Типы/TS и код-стайл

* Все селекторы `useGlobalStore` типизированы `(s: GlobalStore) => ...` (никаких `implicit any`).
* `currentRun` — строго `null` или валидный объект (без пустых `{}`).
* Единые имена полей времени: `started_at`, `ended_at`.
* Текст/комменты — UTF-8 (без «�»).

---

# Нефункциональные требования

* Нет утечек таймеров/стримов: один heartbeat-таймер, один `close()`, очистки на реконнекте.
* UI стабилен при reload: таймер не «оживает» на старых прогонах, кнопки в корректном состоянии.
* Производительность: кап рядов ≤ 1200 на ключ, без лишних мерджей/аллокаций.
* Чарты без «белых» экранов: задана высота, безопасные домены, фолбэк-ряды.

---

# Acceptance-критерии

1. **Старт**
   Нажали Run → кнопка мгновенно заблокирована, End активна; статус идёт `queued → running`; таймер пошёл.

2. **Автостоп по длительности**

   * `duration=10s`, без cooldown: через ~10 s UI в терминале, таймер «замёрз», в БД `ended_at` и финальный `elapsed_ms`.
   * С cooldown: режим `drain`, финал после cooldown; UI/БД консистентны; при `stop_reason=auto_duration|timeout|duration` UI показывает `completed`.

3. **Ручной стоп**
   Нажали End → статус `stopped|aborted` (по контексту), Run снова активен, таймер заморожен (финальный `elapsed_ms`).

4. **Reload**
   Перезагрузили страницу на терминальном прогоне — таймер не тикает; стрим не подключается; статус терминальный; Run активен, End — нет.

5. **Нет «понижения» статуса**
   После фиксированного терминала запоздалые `running` из SSE не меняют UI/стор.

6. **Ряды**
   SSE boot-snapshot ≤ 1200, дельты без дублей, `ts` монотонен; Recharts отображает оси/сетку/подсветку фаз.

7. **Кнопки/подсказки**
   При активном прогоне Run неактивен, End активен; при отсутствии — наоборот; подсказки объясняют причины.

8. **Ошибки TS**
   Нет `implicit any`; `Elapsed` — унифицированный API; нет «`Block-scoped variable 'isStarting' used before its declaration`».

---

# Логи/диагностика

* Бэк: переходы статусов (до/после), фиксация `ended_at`/`elapsed_ms`, решения `control.stop`.
* SSE: включение/выключение, причины (`terminal`, `ended_at`), один `close()`.
* Клиент: активация автостопа (duration, elapsed, remaining), факт вызова `stopRun`, причины блокировок Run/End.
* Визуализация: логируем крайние случаи (пустые серии, один-единственный пункт → добавлен «технический»).

---

# Миграции и конфигурация

* Проверить, что тайм-серии **не** сохраняются в `test_runs`.
* Убедиться, что `/update` всегда шлёт `elapsed_ms`.
* Переменные окружения:

  * Диспетчер: `DISPATCH_ENABLED`, `DISPATCH_MAX_PARALLEL`, `CRON_SECRET`
  * Симулятор: `SIM_STEP_MS`, `SIM_TICK_MS`, `SIM_POINTS_PER_TICK`
  * Метрики: `RUNNER_SECRET`, `METRICS_GRID_MS`
  * SSE/логи: `DEBUG_SSE`, `LOG_LEVEL`

---

# Риски и меры

* **Гонки источников** → приоритет `stream → results → store` и запрет «понижения».
* **Залипание SSE** → `close-once`, heartbeat-очистки.
* **Автостоп «стреляет один раз»** → сброс по смене `run.id`.
* **Пустой `currentRun`** → строго `null`/валидный объект.
* **Повторный старт** → мгновенная блокировка через `isRunning=true`.
* **Белый график** → фикс высоты контейнера, безопасные домены, скелетные ряды, «техническая» 2-я точка.

---

# Приложение А — Псевдокод ключевых мест

**Агрегатор статуса и активности**

```ts
const TERMINALS = new Set(['stopped','aborted','failed','completed']);

function deriveFinalStatus(s: {stream?: string; results?: string; store?: string}) {
  return s.stream ?? s.results ?? s.store ?? null;
}
function isTerminal(x?: string | null) { return !!x && TERMINALS.has(x); }

function computeLikelyActive(ctx: {
  finalStatus?: string | null;
  storeIsRunning: boolean;
  hasCurrentOnServer: boolean;
  lastStartedRunId?: string | null;
}) {
  const activeByStatus = !!ctx.finalStatus && !isTerminal(ctx.finalStatus)
    && (ctx.finalStatus === 'running' || ctx.finalStatus === 'queued');
  const aux = ctx.storeIsRunning || (ctx.hasCurrentOnServer && !!ctx.lastStartedRunId);
  return activeByStatus || aux;
}
```

**Нормализация финального статуса (auto-duration → completed)**

```ts
function reasonKind(r?: string | { kind?: string }) {
  if (!r) return ''; if (typeof r === 'string') return r.toLowerCase();
  return (r.kind || '').toLowerCase();
}
function normalizeFinalStatus(run?: { status?: string; stop_reason?: any } | null) {
  const st = (run?.status || '').toLowerCase();
  if (st && st !== 'stopped') return st;
  const k = reasonKind(run?.stop_reason);
  if (st === 'stopped' && (k === 'auto_duration' || k === 'timeout' || k === 'duration')) return 'completed';
  return st || null;
}
```

**Логика таймера**

```ts
const serverElapsed = results.elapsed_ms ?? run?.metrics?.elapsed_ms;
const startedAt = run?.started_at;

const propsForElapsed = isTerminal(finalStatus)
  ? { startedAt: null, msOverride: serverElapsed ?? 0 }
  : { startedAt, msOverride: undefined };
```

**Горячие патчи RPS**

```ts
debounce(200, (rps: number) => {
  schedulePatch({ append: { timeseries: { target_rps: [[Date.now(), rps]] } } }, 200);
});
```

**Порядок деклараций**

```ts
const isStarting = useGS<boolean>(s => !!(s as GlobalStore).isStarting);
const runDisabled = !architectureId || isLoading || isStarting || durationInvalid || likelyActive;
```

---

# Приложение B — Визуализация фаз (Recharts)

* Источники фаз: `meta.phasePlan | run.plan.phases | run.config.phases + started_at | timeseries.phase`.
* Рендер: `PhaseBands` через `ReferenceArea`, цвета из `PHASE_FILL[warmup|main|cooldown]`, `fillOpacity≈0.12–0.18`.
* Фикс домена:

  * Если получили `fixedDomain` (из фаз/меты) — применяем его в не-live режиме.
  * В live — правая граница может расширяться.
* Фолбэк-ряды:

  * 0 точек → строим «скелет» `{t:x1},{t:x2}` по фазам/домену/времени.
  * 1 точка → добавляем вторую точку `t+1`.
* Aliases для ключей метрик:

  * `throughput ↔ throughput_rps|rps`
  * `target_rps ↔ rps_target|target`
  * `p50_ms ↔ p50`, `p95_ms ↔ p95`, `p99_ms ↔ p99`
  * `error_rate ↔ err_rate|errors_rate`

---
