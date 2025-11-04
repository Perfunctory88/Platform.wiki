# Фазы прогонов: зачем, где задаются, как исполняются и как визуализируются

## Зачем это нужно

* **Warmup (прогрев):** вывести сервис/кэш/пулы на рабочий режим, исключить холодные замеры.
* **Main (основная нагрузка):** окно для сравнения прогонов (SLO/SLA, регрессии).
* **Cooldown (охлаждение/drain):** мягкий финиш — прекращаем новые запросы, ждём слив хвоста и фиксируем «послевкусие» ошибок/латентности.

---

## Где и как задаются фазы

### UI (TestParamsPanel)

* Флаги:

  * `duration_enabled`
  * `phases_enabled.warmup`
  * `phases_enabled.cooldown`
* Значения (секунды):

  * `duration_s`, `phases.warmup_s`, `phases.cooldown_s`
* Валидация (если `duration_enabled`):
  **`warmup_s + cooldown_s < duration_s`**
* Авто-таймеры (поведение UI):

  * `duration_enabled && cooldown_s > 0` → в момент `t0 + (duration_s - cooldown_s)` → `stop(drain, cooldown_s)`
  * `duration_enabled && cooldown_s = 0` → в момент `t0 + duration_s` → `stop(immediate)`
  * Ручной **End** всегда может отправить `stop(immediate|drain, cooldown_s?)`

### API: `/api/test-runs/start`

Бэкенд принимает толерантный формат (флаги + секунды) и нормализует:

```json
{
  "config": {
    "duration_enabled": true,
    "phases_enabled": { "warmup": true, "cooldown": true },
    "phases": { "warmup_s": 10, "cooldown_s": 5, "duration_s": 40 },
    "traffic": { "rps_target": 120 },
    "time": { "step": "1s" }
  }
}
```

При старте бэкенд кладёт план в конфиг в миллисекундах:

```json
"config": {
  "...": "...",
  "__meta": {
    "phase_plan": {
      "warmupMs": 10000,
      "mainMs": 25000,     // duration - warmup - cooldown, либо null
      "cooldownMs": 5000
    }
  }
}
```

И фиксирует единственный источник трафика: `config.traffic.rps_target` (старые `arrivals.*` игнорируются/чистятся).

---

## Как это исполняется

### Backend

* На апдейтах раннера (`/api/test-runs/update`) по наступлении границ:

  * Конец `main` (или истёк `cooldown_until`) → отдаёт в ответе:

    ```json
    { "control": { "stop": true } }
    ```
  * Раннер обязан завершить и отправить финальный `status: "stopped"` (или `failed/aborted` по контексту).
* `/api/test-runs/stop` (ручной/авто):

  * **immediate:** ближайший апдейт получает `control.stop=true`.
  * **drain:** проставляет `config.__meta.draining_started_at` и
    `config.__meta.cooldown_until = now + cooldown_s`; до `cooldown_until` апдейты принимаются, после — `control.stop:true`.
* Глобальная защита: **один активный прогон** на архитектуру/владельца.

### Runner (`/api/ai/simulate`)

* Шаг тиков берётся из `config.time.step` (фолбэк `1s`) — все точки **grid-aligned** под UI.
* На каждом тике постит KPI и хвосты `timeseries_append` (`throughput`, `p50/p95/p99`, `error_rate`, `target_rps`).
* Останавливается, если:

  * HTTP `204/410` от `/update`, или
  * `json.control.stop === true`, или
  * наступило `__meta.cooldown_until` (переодически перечитывает из БД).
* Может (необязательно) постить фазу:

  ```json
  "timeseries_append": {
    "phase": [[ts, "warmup" | "main" | "cooldown"]]
  }
  ```

---

## Визуализация на графиках (Recharts)

### Источники зон (приоритет)

1. **План** из `run.config.__meta.phase_plan` (+ `run.started_at`).
   Поддерживаем совместимые поля: `meta.phasePlan`, `run.plan.phases`.
2. Фолбэк — потоковая серия `timeseries.phase`.
3. Финальный фолбэк — одна зона **Main** от первой до последней точки данных.

### Как красим

* Компонент: `PhaseBands` (`<ReferenceArea/>`).
* Цвета по умолчанию:

  * **Warmup** — красный,
  * **Main** — зелёный,
  * **Cooldown** — синий.
* Прозрачность `~0.12–0.18`, зоны рендерятся **за** линиями.
* Последнюю границу расширяем на `+1ms`, чтобы заливка не «обрывалась».

### Синхронизация чартов

* Все мини-чарты одного прогона получают общий `syncId` (обычно `runId` или `'results-sync'`), курсор и зум синхронны.
* Контейнеры графиков всегда с фиксированной высотой (например, `h-[220px]`) — иначе Recharts вернёт пустой SVG.

### Domain и скелет

* В терминале используем фиксированный X-домен по фазам/плану; в live — правая граница может расширяться.
* Если данных 0 → строим «скелет» из двух точек `{t:x1},{t:x2}` по фазам/домену/текущему времени.
* Если данных 1 → добавляем «техническую» вторую точку `t+1`.
* Безопасные домены: при NaN → `['dataMin','dataMax']` (и Y: `[0,1]` фолбэк).

### Нормализация рядов

* Перед рендером: `expandMetricSeries → dedupeKeys → normalizeAndCap(series, 1200, true)`; cap ≤ **1200** точек/ключ.
* Алиасы в чарте:

  * `throughput ↔ throughput_rps|rps`
  * `target_rps ↔ rps_target|target`
  * `p50_ms ↔ p50`, `p95_ms ↔ p95`, `p99_ms ↔ p99`
  * `error_rate ↔ err_rate|errors_rate`

---

## Сценарии

Обозначения:
`t0` — фактическое `run.started_at`; `duration_s`, `warmup_s`, `cooldown_s` — из UI;
**immediate** — мгновенный стоп; **drain** — мягкий стоп на `cooldown_s`.

### 0) Валидация на старте (для Duration ON)

* Если `duration_s ≤ warmup_s + cooldown_s` → **400** на `/start`.
* Выключенные warmup/cooldown трактуем как `0`.
* Бэкенд кладёт `config.__meta.phase_plan = { warmupMs, mainMs, cooldownMs }`.

### 1) Duration=40, warmup=0, cooldown=0

* UI: авто-таймер на `t0+40` → `stop(immediate)`.
* Backend: ближайший апдейт вернёт `control.stop:true`.
* Runner: завершает, шлёт финальный `stopped`.
* Графики: одна зелёная зона **Main** 40s.

### 2) Duration=40, warmup=10, cooldown=0

* Авто-таймер на `t0+40` → `immediate`.
* Графики: **Warmup** 10s (красн.), **Main** 30s (зел.).

### 3) Duration=40, warmup=0, cooldown=5

* Авто-таймер на `t0+35` → `stop(drain, 5)`.
* Backend: `__meta.draining_started_at`, `__meta.cooldown_until=t0+40`; после — `control.stop:true`.
* Графики: **Main** 35s, затем **Cooldown** 5s (син.).

### 4) Duration=40, warmup=10, cooldown=5

* Авто-таймер на `t0+35` → `drain(5)`. Три зоны.

### 5) Duration OFF, End → immediate

* Мгновенное завершение, только **Main** до клика.

### 6) Duration OFF, End → drain(K)

* Ставим `cooldown_until = now+K`; постим до него и завершаем.
* Зоны: **Main** до клика, затем **Cooldown** K s.

### 7) Ранний стоп во время Warmup

* `immediate` — прогон завершается без **Main**.
* `drain(K)` — Warmup → Cooldown (без **Main**).

### 8) Ранний стоп во время Main

* `immediate` — обрыв **Main**, предупреждаем «укорочен».
* `drain(K)` — корректный хвост **Cooldown**.

### 9) Авто-drain при Duration ON + Cooldown ON

* UI сам вызовет `stop(drain, cooldown_s)` в точке `t0 + duration - cooldown`.

### 10) Отмена в очереди

* Статус `queued` + End → `aborted` (графиков нет).

### 11) Недопустимая конфигурация

* Любая попытка `duration_s ≤ warmup_s + cooldown_s` → **400**.
  UI подсветит поля: «Warmup + Cooldown не должны превышать Duration».

---

## Что именно видим на графиках

* Зоны строятся **по плану** из `config.__meta.phase_plan` + `run.started_at`.
  Нет плана — пробуем `timeseries.phase`. Нет и этого — одна зона **Main** по данным.
* Цвета: Warmup (красн.), Main (зел.), Cooldown (син.).
  Легенда по наличию хотя бы одного span; тултип показывает фазу под курсором.
* Все виджеты синхронизированы (`syncId` общий).
* Ровная сетка: runner берёт `config.time.step` → точки кратны шагу UI.

---

## Мини-шпаргалка по вызовам

* **Авто-таймеры (Duration ON):**

  * `cd > 0` → в `t0 + (duration - cd)`:

    ```http
    POST /api/test-runs/stop { mode: "drain", cooldown_s: cd, reason: "auto_cooldown" }
    ```
  * `cd = 0` → в `t0 + duration`:

    ```http
    POST /api/test-runs/stop { mode: "immediate", reason: "auto_duration" }
    ```
* **Ручной End:**

  * Immediate:

    ```http
    POST /stop { runId, mode: "immediate", reason: "manual" }
    ```
  * Drain(K):

    ```http
    POST /stop { runId, mode: "drain", cooldown_s: K, reason: "manual_graceful" }
    ```
* **Runner** завершает, когда:

  * получил `control.stop:true`, или
  * наступил `__meta.cooldown_until`, или
  * `/update` отвечает `204/410`.

---

## Полезные детали интеграции

* **Единственный источник трафика:** `config.traffic.rps_target` (hot-patch обновления допускаются).
* **Выравнивание по шагу:** `config.time.step` → runner `stepMs` → коммутируемость линий и фазовых зон.
* **`progress_pct` (опц.):** при `duration_enabled` = `(elapsed / (warmup+main+cooldown)) * 100`, иначе `null`.
* **204 на `/results`:** «нового payload нет» (либо активного прогона нет, либо ещё не настало).

---

## Примеры payload’ов

### Старт

```json
POST /api/test-runs/start
{
  "architectureId": "…",
  "mode": "AI",
  "layer": "Technical",
  "scope": { "selected_architecture_ids": ["…"] },
  "config": {
    "duration_enabled": true,
    "phases_enabled": { "warmup": true, "cooldown": true },
    "phases": { "warmup_s": 10, "cooldown_s": 5, "duration_s": 40 },
    "traffic": { "rps_target": 120 },
    "time": { "step": "1s" }
  }
}
```

Бэкенд положит:

```json
"config": {
  "__meta": {
    "phase_plan": { "warmupMs": 10000, "mainMs": 25000, "cooldownMs": 5000 }
  }
}
```

### Стоп

```json
POST /api/test-runs/stop
{ "runId": "…", "mode": "drain", "cooldown_s": 20, "reason": "manual_graceful" }
```

Бэкенд выставит `__meta.draining_started_at` и `__meta.cooldown_until`.

---

## Ошибки/защита конфигов

* `duration_enabled` + `duration_s < warmup_s + cooldown_s` → **400** на `/start`.
* Дубликаты/«мусор» чистятся (старые `arrivals.*`, лишние поля).
* Гарантия: **один активный прогон** на архитектуру (частичный уникальный индекс).

---

## Контрольный лист при отладке

* `Network → /start`: уезжают `duration_s`, `warmup_s`, `cooldown_s`, флаги `*_enabled`.
* В БД у `run.config.__meta` есть **`phase_plan`**.
* Логи раннера: апдейты с шагом `time.step`; после границы или `cooldown_until` приходит `control.stop:true`.
* На графиках есть цветные зоны; тултип показывает фазу; мини-линии синхронны.
* При пустых/единичных данных график всё равно показывает оси/сетку (скелет/«техточка»).

---

## FAQ

**Почему не видно отдельного `/stop` при автозавершении?**
Потому что бэкенд отдаёт `control.stop:true` в ответ на `/update`, и раннер сразу завершает прогон финальным статусом.

**Обязателен ли `timeseries.phase`?**
Нет — фазы строятся по `__meta.phase_plan`. Потоковая фаза — полезный фолбэк/диагностика.

**Как считаем `progress_pct`?**
По доле от `warmup+main+cooldown`, если Duration ON. В ручных прогонах — `null`.

---

### Примечания по фронту (актуально на сегодня)

* Рендер — **Recharts** (`LineChart`, `XAxis`, `YAxis`, `Tooltip`, `Brush`, `ReferenceArea`).
* Общий `syncId` для всех графиков одного прогона (обычно `'results-sync'`).
* В терминале фиксируем X-домен по плану; в live правая граница двигается.
* Никогда не оставляем контейнер без высоты — иначе «белый график».
* Перед рендером — обязательный `normalizeAndCap(series, 1200, true)`.


