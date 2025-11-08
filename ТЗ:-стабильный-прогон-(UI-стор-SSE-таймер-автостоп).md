# Цель

Надёжный и предсказуемый прогон от старта до терминала: единые источники истины, «честный» таймер из сервера, корректная агрегация статусов без регрессов, автозавершение по длительности, устойчивый стрим, Recharts-графики без «белых полотен» и исчезающих фаз, понятные кнопки Run/End.

---

# SSOT (единый источник)

* `test_runs`: статусы, времена (`created_at`, `started_at`, `ended_at`), **`metrics.kpis` (числа)**, **`metrics.elapsed_ms`** (UI-таймер), флаги стопа/причины/источники.
* `test_metrics`: **все** тайм-серии (fact-table, без KPI/elapsed).
* `test_run_events`: журнал.
* SSE `/stream`: статус/KPI/`elapsed_ms` читает из `test_runs`, ряды (boot+дельты) — **только** из `test_metrics`.

---

# Непересекаемые инварианты

1. `/api/test-runs/update` **в каждом тике** присылает актуальный `elapsed_ms` (на финале — финальный).
2. UI-таймер: приоритетно `elapsed_ms` с сервера; fallback `now - started_at`. В терминале таймер «заморожен».
3. **Запрет регресса статуса**: терминал нельзя «понизить» приходом позднего `running` из SSE.
4. Один активный (`queued|running`) прогон **на архитектуру** (частичный уникальный индекс + guard).
5. Клиентская нормализация рядов: `expandMetricSeries → dedupeKeys → normalizeAndCap(1200, true)`; **cap ≤ 1200/ключ**.
6. Recharts: у каждого графика фиксирована высота контейнера; график всегда рисует оси/сетка даже при 0–1 точке.

---

# Backend

## `/api/test-runs/start` (идемпотентно)

* Нормализация фаз: `duration_s`, `warmup_s`, `steady_s|main_s`, `cooldown_s`.
* Если duration выключен — **дефолт** `duration_s = 60`.
* `budget.include_cooldown` задаётся из UI.
* Пишет `queued`. **Не запускает** раннер.

## `/api/dispatch/tick`

* Атомарный перевод `queued → running` (слоты, `CRON_SECRET`) + fire-and-forget раннер.
* Гарантия «один активный на архитектуру».

## `/api/ai/simulate` (цикл)

* `/update`: статус, KPI, **`elapsed_ms`**, `started_at/ended_at?`, флаги/причины.
* На финале — обязательно `ended_at` и финальный `elapsed_ms`.
* `/metrics`: батчи, **grid-align** по `METRICS_GRID_MS`, **только** тайм-серии.
* `/events`: опциональный журнал.

## `/api/test-runs/update`

* Принимает **только**: статус/KPI/`elapsed_ms`/флаги/времена.
* Возвращает `control: { stop?: boolean, mode?: 'drain'|'immediate' }`.

## `/api/test-runs/metrics`

* Требует `RUNNER_SECRET`.
* Канонизация ключей (`throughput_rps`, `p50_ms`, `p95_ms`, `p99_ms`, `error_rate`, `target_rps`).
* **Grid-align** per-row (учёт `bucket_ms` и `grid_origin_ms` для каждой строки).

## `/api/test-runs/{id}/stream` (SSE)

* Boot-snapshot ≤ 1200/ключ; фиксирует `lastSentTs[key]`.
* Дельты: только `t > lastSentTs[key]`.
* События: `run.status`, `kpi.updated`, `metrics.delta`, heartbeat.
* Устойчивость: **однократный** `close()` (флаг), `clearTimeout` heartbeat, проверка `desiredSize` перед `enqueue/close`, монотонный `id`.

## `/current`, `/history`, `/results`, `/events`

* `/current`: ранний `204` **не** чистит `currentRun`, если SSE свежий < 5s.
* `/results`: series/kpis/**elapsed_ms**/meta.cursorTs + **meta.phasePlan**/**fixedDomain** (если есть).
* `/history`: последние прогоны с финальными полями.
* `/events`: курсорная пагинация.

## `/api/test-runs/stop`

* `immediate`: `running → stopped`, `queued → aborted`.
* `drain`: учитывает `cooldown_s`; `include_cooldown_for_budget` — из UI.

## Индексы

* `test_metrics`: BTREE `(run_id, entity_type, entity_id, metric, ts)` + BRIN по `ts`.
* Частичный уникальный индекс «один активный на архитектуру» в `test_runs` (`WHERE status IN ('queued','running')`).

---

# Frontend

## Агрегация статуса/живости (приоритет источников)

```
stream → results → store → fallback
```

* `TERMINALS = {'stopped','aborted','failed','completed'}`.
* `finalStatus` берём по приоритету; терминальность считаем из него.
* `likelyActive = !terminal && (finalStatus in {'running','queued'}) || store.isRunning || (store.hasCurrentOnServer && !!store._lastStartedRunId)`
* **Запрет регресса**: если локально уже терминал — игнорировать поздний `running`.

### Нормализация «auto-duration → completed»

Если пришёл `stopped` с `stop_reason.kind ∈ {'auto_duration','timeout','duration'}`, в UI показывать `completed`.

## Стрим/поллинг

* `streamEnabled = false` для терминальных; поллинг `/results` останавливается в терминале.
* `stableRunId` держим по цепочке: `bindingCurrentRun.id || lastRunIdRef || runResultsRunId || _lastStartedRunId`.

## Выбор «текущего» прогона

* Снапшоты: `lastRunSnapshotRef`, `lastRunIdRef`.
* `selectedRun = bindingCurrentRun → streamTargetRun → lastRunSnapshotRef → (поиск в истории для конкретного id)`.
* При холодном старте в табе «current» и пустом `currentRun` — берём последний из истории.

## `ResultsHeader` / `Elapsed` (унифицированный API)

* `Elapsed` принимает `{ startedAt?: string|null; msOverride?: number; className?: string }`.
* Активный ран: передаём `startedAt` (без `msOverride`).
* Терминал: `startedAt = null`, `msOverride = serverElapsedMs`.

## `TestParamsPanel` (Run/End)

* `currentRun` — либо валидный объект, либо `null` (никаких `{}`).
* `canRun = !likelyActive`, `canEnd = (resolvedRunId!=null) && likelyActive && !isStopping`.
* При `beginRun`: **сразу** `isStarting=true` и **`isRunning=true`** (мгновенная блокировка повторного старта).
* При `stopRun`: **не** обнулять `currentRun`; ставить `requested_stop`, `isStopping=true`; оптимистично применять статус, затем `loadCurrent(force)/loadHistory`.

> Порядок хуков: все селекторы стора (например, `isStarting`) объявляются **до** использования в вычислениях.

## Автостоп

* Активируется, если `duration_ms > 0`, есть `started_at`, ран не терминальный, SSE жив.
* Время: `elapsed_ms (server) ?? now - started_at`.
* Единственный выстрел; reset при смене `run.id`/статуса.
* Режим: `drain` при `cooldown_s>0`, иначе `immediate`.
* Не стрелять при `remaining <= 50ms`.

## Горячие патчи (пример RPS)

* Дебаунс ≥ 200 мс.
* Точка цели в серию:

```ts
schedulePatch({ append: { timeseries: { target_rps: [[Date.now(), rps]] } } }, 200);
```

## Длительность / Warmup / Cooldown

* Валидация UI: `warmup + cooldown < duration` (если duration ON).
* В запуск кладём `budget.include_cooldown` (из UI).
* В Stop-modal (режим `drain`) пробрасываем `include_cooldown_for_budget`.

---

# Визуализация (Recharts)

## Базовые правила

* У каждого графика контейнер с фиксированной высотой (например, `h-[220px]`).
* При 0 точек — рисуем «скелет» (оси/сетка видны); при 1 точке — добавляем «техническую» вторую `t+1`.
* Домены безопасные: если расчёт дал NaN — используем `['dataMin','dataMax']` и/или фикс-домен.
* Cap применён заранее (≤1200/ключ).

## Источники фаз (любой один достаточен)

1. `results.meta.phasePlan` **или** `run.plan.phases` + `started_at`.
2. `run.config.phases` (`warmup_s`, `steady_s|main_s`, `cooldown_s`) + `started_at`.
3. Стримовая серия `timeseries.phase` (`{t, v:'warmup'|'main'|'cooldown'}`).

## Плановый домен (X)

* `plannedDomain = [startTs, startTs + (warmup+main+cooldown)]`.
* **Live:** не фиксируем домен фазой; график расширяется вправо по данным.
* **Terminal:** **фиксируем** домен на `plannedDomain` (если валиден) — X-разметка и фазы остаются видимыми.

## Кэш «последнего снимка» (чтобы линия/фазы не исчезали после Stop)

* В `GenericLineChart` держим:

  * `lastRowsRef`: последний **непустой** набор рядов (по числовым значениям), обновляется **сразу после** построения `withEdge`.
  * `lastNumericRef`: уникальные `{t,v}` из последнего непустого снимка.
* **В терминале рендерим строго кэш** (если он есть). Baseline (две null-точки) **не используем**, когда есть кэш.
* `numeric = from(baseRows) || lastNumericRef.current`.

## Не «подрезать» фазы по окну данных в терминале

* После Stop фазы **не** пересекаем с «узким» окном.
* `spansClamped` в терминале строим по `plannedDomain`/кэшу, чтобы main/warmup/cooldown не исчезали.

## Тултип и синхронизация

* **Только локальный тултип:** `shared={false}`, `cursor={false}`; показываем подсказку **только** на наведённом графике (локальный `hovered`-state).
* `syncId='results-sync'` используем **только** для совместного pan/zoom/brush, не для тултипов.

## Легенда фаз

* Рендерим **только** на верхнем графике (Throughput).
* Размещение: **справа**, вертикально; маркеры — **маленькие прямоугольники**.
* Текст — только названия фаз на английском: `Warmup`, `Main`, `Cooldown`.
* Цвета — **из одного источника** `phaseColors.PHASE_FILL` (`warmup|main|cooldown`) — те же, что в `PhaseBands`.
* Рендер легенды — **после** вычисления `spansClamped` (чтобы не было «used before declaration»).

## Тики X

* Строим по текущему **контролируемому** домену (учитывает pan/zoom/fixedDomain).
* «Красивые» шаги: 1–2–5–10–15–30 s …; всегда видны края окна.

## Алиасы метрик (встроено в `GenericLineChart`)

* `throughput ↔ throughput_rps|rps`
* `target_rps ↔ rps_target|target`
* `p50_ms ↔ p50`, `p95_ms ↔ p95`, `p99_ms ↔ p99`
* `error_rate ↔ err_rate|errors_rate`
* Поддерживаем форматы точек `[t,v]` и `{t|time, v|y|value}`; `toMs` приводит время к миллисекундам.

---

# Типы/контракты/код-стайл

## Обязательные типы (клиент)

* `PhaseSpan = { phase?: 'warmup'|'main'|'cooldown'|string; label?: string; from: number; to: number }`
* `SeriesDict = Record<string, Array<[number, number] | {t|time: number|string, v|y|value: number}>>`
* `TestRun` (из вашего `types/testRun.ts`) + `TestRunConfig` (с `phases`).

## Пропсы `ChartsTab`

```ts
type FixedDomain = { x1: number; x2: number };

type ChartsResultsLike = {
  series?: SeriesDict;
  meta?: {
    phases_effective?: PhaseSpan[];
    startTs?: number | string | null;
    config?: TestRunConfig | null;
  };
};

type Props = {
  results: ChartsResultsLike | null | undefined;
  run: TestRun | null;
  alive: boolean;
  fixedDomain?: FixedDomain;
};
```

* `phases` берём как `results?.meta?.phases_effective ?? (run as any)?.phases_effective` с нормализацией `toMs`.
* `plannedDomain` строим из `results?.meta?.startTs ?? run?.started_at` и `phases/config.phases`.
* В **терминале** пробрасываем в графики `fixedDomain = plannedDomain ?? fixedDomain` (если валиден).
* `showPhaseLegend` — **только** для Throughput.

## Порядок объявлений

* Никаких «A 'return' only inside function» — файл экспортирует `export default function …`.
* Любые переменные/селекторы (`isStarting` и пр.) объявляются до первого использования.
* Все импорты (`toMs`, типы, компоненты) присутствуют **в явном виде**.

## Код-стайл

* Стор типизирован `(s: GlobalStore) => …`; нет `implicit any`.
* `currentRun` — строго `null`/валидный объект (не `{}`).
* Строки/комментарии — UTF-8 (никаких «�»).

---

# Нефункциональные требования

* Стрим/таймеры: нет утечек — один heartbeat-таймер, один `closeOnce()`.
* Производительность: ≤1200 точек/ключ; мерджи/аллокации минимальны.
* Reload-устойчивость: на терминале таймер не тикает, стрим не поднимается, кнопки корректны.
* Графики: не «белеют» (высота, скелетные ряды, безопасные домены).

---

# Acceptance

1. **Старт:** Run мгновенно блокируется, End активна; статус меняется `queued → running`; таймер пошёл.
2. **Auto-duration:** без cooldown — терминал ≈ через duration; с cooldown — после drain; `ended_at`/`elapsed_ms` совпадают с UI.
3. **Ручной Stop:** статус терминальный; Run снова активен; таймер заморожен финальным `elapsed_ms`.
4. **Reload на терминале:** стрим не запускается; таймер «замёрз»; статус терминальный; кнопки корректны.
5. **Без регрессов:** поздний `running` из SSE не меняет терминал.
6. **Ряды/дельты:** boot ≤1200, без дублей; X-тики стабильны; оси/сетка всегда видны.
7. **Графики после Stop:** линия и фазы **не исчезают** (кэш/фикс-домен работают).
8. **Тултип:** показывается **только на наведённом** графике; не шарится.
9. **Легенда фаз:** только на Throughput; справа; прямоугольники; надписи `Warmup | Main | Cooldown`; цвета = `PHASE_FILL`.
10. **TS-чистота:** нет `implicit any`, `isStarting used before declaration`, «not a module», «cannot find name …».

---

# Диагностика/логи

* Бэк: переходы статусов, `ended_at/elapsed_ms`, вывод `control.stop`.
* SSE: причины включения/закрытия, один `close()`.
* Клиент: включение автостопа и причины; вызов `stopRun`; блокировки Run/End.
* Чарты: фиксация случаев 0–1 точка (включая добавление «техточки»), использование кэша в терминале.

---

# Миграции/ENV

* Убедиться, что тайм-серии **не** пишутся в `test_runs`.
* `/update` **всегда** шлёт `elapsed_ms`.
* ENV:

  * Диспетчер: `DISPATCH_ENABLED`, `DISPATCH_MAX_PARALLEL`, `CRON_SECRET`
  * Раннер: `SIM_STEP_MS`, `SIM_TICK_MS`, `SIM_POINTS_PER_TICK`
  * Метрики: `RUNNER_SECRET`, `METRICS_GRID_MS`
  * SSE/логи: `DEBUG_SSE`, `LOG_LEVEL`

---

# Мини-псевдокод ключевых мест

**Финальный статус/живость**

```ts
const TERMINALS = new Set(['stopped','aborted','failed','completed']);

function deriveFinalStatus(src:{stream?:string;results?:string;store?:string}) {
  return src.stream ?? src.results ?? src.store ?? null;
}
function isTerminal(x?:string|null){ return !!x && TERMINALS.has(x); }

function computeLikelyActive(finalStatus?:string|null, storeIsRunning=false, hasCurrentOnServer=false, lastStartedRunId?:string|null){
  const activeByStatus = !!finalStatus && !isTerminal(finalStatus) && (finalStatus==='running'||finalStatus==='queued');
  return activeByStatus || storeIsRunning || (hasCurrentOnServer && !!lastStartedRunId);
}
```

**Нормализация авто-дюрации**

```ts
function reasonKind(r?:string|{kind?:string}){ return typeof r==='string' ? r.toLowerCase() : (r?.kind||'').toLowerCase(); }
function normalizeFinalStatus(run?:{status?:string;stop_reason?:any}|null){
  const st = (run?.status||'').toLowerCase();
  if (st && st!=='stopped') return st;
  const k = reasonKind(run?.stop_reason);
  return (st==='stopped' && (k==='auto_duration'||k==='timeout'||k==='duration')) ? 'completed' : (st||null);
}
```

**Elapsed-пропсы**

```ts
const serverElapsed = results.elapsed_ms ?? run?.metrics?.elapsed_ms;
const propsForElapsed = isTerminal(finalStatus)
  ? { startedAt: null, msOverride: serverElapsed ?? 0 }
  : { startedAt: run?.started_at ?? null, msOverride: undefined };
```

**RPS-патч**

```ts
debounce(200, (rps:number) => {
  schedulePatch({ append:{ timeseries:{ target_rps: [[Date.now(), rps]] } } }, 200);
});
```

---

Эта версия ТЗ уже включает:

* кэш последнего «живого» снапшота рядов (линия/фазы не исчезают),
* фикс-домен по плану в терминале,
* локальный тултип без «шеринга»,
* единую палитру/легенду фаз (справа, прямоугольники, EN-названия),
* защиту от всех замеченных TS-ошибок и регрессов статуса,
* стабильные X-тики и «скелетные» ряды для пустых/одиночных наборов.

Готов двигаться дальше — если хочешь, дам точечные патчи под конкретные файлы (`GenericLineChart.tsx`, `ChartsTab.tsx`, `PhaseBands.tsx/phaseColors.ts`, `ResultsPanel.tsx`).
