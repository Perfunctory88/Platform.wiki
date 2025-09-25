Этот документ описывает, **зачем** нужны фазы, **как** они реализованы в нашем стеке (frontend → backend → runner), **какие сценарии** поддерживаются, и **как** они визуализируются на графиках.

---

## Зачем это нужно

* **Warmup** (прогрев): вывести систему и кэш/ДБ-пулы на рабочий режим, не смешивая холодные значения с метриками.
* **Main** (основная нагрузка): фазa, метрики которой сравниваются между прогонами (SLO/SLA, регрессии).
* **Cooldown** (охлаждение / drain): мягкое завершение — прекращаем подачу новых запросов, даём **N** секунд системе «додышать» и слить очереди, фиксируем хвост ошибок/латентности.

---

## Где и как задаются фазы

### UI (TestParamsPanel)

* Флажки:

  * `duration_enabled` (включение общей длительности),
  * `phases_enabled.warmup`,
  * `phases_enabled.cooldown`.
* Числа:

  * `duration_s`, `phases.warmup_s`, `phases.cooldown_s`.
* Валидация: если `duration_enabled` — **`warmup_s + cooldown_s < duration_s`**.
* Авто-таймеры:

  * Если `duration_enabled && cooldown_s > 0`: автозапуск **drain** в момент `t0 + (duration_s - cooldown_s)`.
  * Если `duration_enabled && cooldown_s = 0`: авто-стоп **immediate** в момент `t0 + duration_s`.
  * Ручной **End** всегда может отправить `stop(immediate|drain, cooldown_s?)`.

### API: `/api/test-runs/start`

* Бэкенд принимает фазы **толерантно** (флаги + секунды) и нормализует:

  * `phases.enable_duration: boolean`
  * `phases.{warmup_s, cooldown_s, duration_s|null}`
* Строит план в **миллисекундах** и кладёт в конфиг:

  ```json
  config.__meta.phase_plan = {
    warmupMs,        // warmup_s * 1000
    mainMs,          // (duration_s - warmup_s - cooldown_s) * 1000 (или null)
    cooldownMs       // cooldown_s * 1000
  }
  ```
* Чистит «летучую» мету прошлых прогонов и фиксирует единственный источник трафика:

  * `config.traffic.rps_target` (любые `arrivals.rps` игнорируются).

---

## Как это исполняется

### Backend

* При апдейтах от раннера `/api/test-runs/update`:

  * Если наступил конец `main` (или истёк `cooldown_until`) — в ответе возвращает

    ```json
    { "control": { "stop": true } }
    ```

    Раннер обязан прекратить «running» и отправить финальный `status:'stopped'`.
* При `stop(mode)` (ручной/авто):

  * **immediate**: сразу отдаст `control.stop=true` на ближайшем апдейте.
  * **drain**: проставит `config.__meta.draining_started_at` и `config.__meta.cooldown_until = now + cooldown_s`, пока время не истечёт — апдейты принимаются, затем вернёт `stop:true`.

> Глобально запрещены параллельные активные прогоны для проекта/владельца.

### Runner (`/api/ai/simulate`)

* Шаг тиков берётся из **`config.time.step`** (если есть) — это выравнивает все точки **по сетке UI**. Фолбэк — `1s`.
* На каждом тике постит KPI и хвосты `timeseries_append` (p50/p95/p99/error_rate/throughput/target_rps).
* Уважает стопы:

  * **HTTP 204/410** на `/update`,
  * `json.control.stop === true`,
  * наступление `cooldown_until` (читает из БД каждые несколько итераций).
* На выходе шлёт финальный `{status:'stopped'}`.
* (Опционально) может постить фазу в поток:

  ```json
  "timeseries_append": {
    "phase": [[ts, "warmup" | "main" | "cooldown"]]
  }
  ```

  Это **не обязательно**, потому что фронт умеет красить зоны по плану из `__meta.phase_plan`.

---

## Визуализация на графиках

### Откуда берутся зоны

Фронт строит **PhaseSpans** в таком порядке приоритета:

1. **План** из `run.config.__meta.phase_plan` (или совместимых полей `meta.phase_plan`, `run.plan.phases`) + `run.started_at`.
2. Фолбэк — из `timeseries.phase` (если раннер постит).
3. Финальный фолбэк — одна зона **Main** от первой до последней точки.

### Как красим

* Компонент: `PhaseBands` (Recharts `ReferenceArea`).
* Цвета (темы по умолчанию):

  * **Warmup** — бордово-красный,
  * **Main** — зелёный,
  * **Cooldown** — синий.
* Легенда и тултип:

  * Легенда показывается автоматически, если есть хотя бы один span.
  * Тултип дополняется подписью фазы (если курсор в зоне).

### Синхронизация чартов

* Все мини-линии получают `syncId = runId`. Курсор/масштаб синхронны между виджетами.

---

### Сценарии

## Обозначения

* `t0` — фактическое `run.started_at`.
* `duration_s`, `warmup_s`, `cooldown_s` — значения из UI.
* **immediate** — мгновенный стоп (без drain).
* **drain** — мягкое завершение: новых запросов нет, ждём `cooldown_s`.
* Backend отдаёт «команду к остановке» как `{"control":{"stop":true}}` в ответ на **следующий** `/api/test-runs/update`.

---

0. Валидация на старте (общая для сценариев с Duration ON)

* Если `duration_enabled` и `duration_s < warmup_s + cooldown_s` → **400** на `/start`.
* Принимаем флаги: выключенный warmup/cooldown приравнивается к `0`.
* Backend кладёт план в `config.__meta.phase_plan = { warmupMs, mainMs, cooldownMs }`.

---

1. Фиксированная длительность **без warmup и cooldown**

```
duration=40, warmup=0, cooldown=0
[ Main (40s) ]
t0 --------------------------- t0+40
```

* UI: авто-таймер ставится на `t0 + 40` → вызывает `stop(mode:'immediate')`.
* Backend: на следующем апдейте вернёт `control.stop:true`.
* Runner: получает `stop`, шлёт финальный `status:'stopped'`.
* Графики: одна зелёная зона **Main** на всём окне.

---

2. Фиксированная длительность **с warmup, без cooldown**

```
duration=40, warmup=10, cooldown=0
[ Warmup (10s) ][ Main (30s) ]
t0 ----------- t0+10 ------------------- t0+40
```

* UI: авто-таймер ставится на `t0 + 40` → `stop(immediate)`.
* Backend: `control.stop:true` на ближайшем апдейте.
* Runner: завершает сразу после команды.
* Графики: бордовый **Warmup** 10s, зелёный **Main** 30s.

---

3. Фиксированная длительность **без warmup, с cooldown**

```
duration=40, warmup=0, cooldown=5
[ Main (35s) ][ Cooldown (5s) ]
t0 ------------------- t0+35 ------- t0+40
```

* UI: авто-таймер ставится на **границу Main**: `t0 + (40 - 5)` → `stop(drain, cooldown_s:5)`.
* Backend: проставит `__meta.draining_started_at` и `__meta.cooldown_until = t0+40`. До `cooldown_until` апдейты принимаются, после — вернёт `control.stop:true`.
* Runner: продолжает постить метрики до `cooldown_until`, затем завершает.
* Графики: зелёный **Main** до `t0+35`, синий **Cooldown** 5s.

---

4. Фиксированная длительность **с warmup и с cooldown**

```
duration=40, warmup=10, cooldown=5
[ Warmup (10s) ][ Main (25s) ][ Cooldown (5s) ]
t0 ----------- t0+10 ---------- t0+35 ------- t0+40
```

* UI: авто-таймер на `t0 + (40 - 5)` → `stop(drain, cooldown_s:5)`.
* Backend/Runner: как в п.3.
* Графики: три зоны — **Warmup** 10s, **Main** 25s, **Cooldown** 5s.

---

5. **Duration OFF**, ручной стоп **immediate**

```
duration: OFF, cooldown может быть задан, но игнорируется для immediate
[ Main … until manual stop ]
t0 --------------------- (End) → stop(immediate)
```

* UI: кнопка **End** шлёт `stop(immediate)`.
* Backend: на ближайшем апдейте вернёт `control.stop:true`.
* Runner: завершает сразу.
* Графики: одна зона **Main** от первой точки до конца.

---

6. **Duration OFF**, ручной стоп **drain** с заданным `cooldown_s`

```
duration: OFF, cooldown_s=K
[ ... Main ... ][ Cooldown (K s) ]
               (End) → stop(drain,K)
```

* UI: **End** вызывает `stop(drain, cooldown_s:K)` (можно спрашивать подтверждение).
* Backend: ставит `draining_started_at` и `cooldown_until = now + K`.
* Runner: постит до `cooldown_until`, затем финальный `stopped`.
* Графики: зелёный **Main** до клика, затем синяя зона **Cooldown** ровно `K` секунд.

---

7. **Ранний ручной стоп во время Warmup**

* **immediate**:

  ```
  [ Warmup ... ] (End) → stop(immediate)
  ```

  Прогон мгновенно завершится, **Main** не наступит.
* **drain(K)**:

  ```
  [ Warmup ... ][ Cooldown (K s) ]
               (End) → stop(drain,K)
  ```

  Backend/Runner отработают стандартно; на графике Warmup → Cooldown, без Main.

---

8. **Ранний ручной стоп во время Main**

* **immediate**:

  ```
  [ Warmup ][ Main ... ] (End) → stop(immediate)
  ```

  Завершение сразу, зелёная зона обрывается; предупредить, что **Main укорочен**.
* **drain(K)**:

  ```
  [ Warmup ][ Main … ][ Cooldown (K s) ]
                      (End) → stop(drain,K)
  ```

  Корректный хвост Cooldown, метрики стабильнее; показать «досрочно завершён».

---

9. **Авто-drain** при Duration ON + Cooldown ON (без ручного вмешательства)

* UI сам вызовет `stop(drain, cooldown_s)` в точке `t0 + duration - cooldown`.
* Дальше — как в п.3/4: дорисуем синюю зону и автоматический `stopped` после `cooldown_until`.

---

10. **Отмена в очереди** (ещё не стартовал)

* Если статус `queued`, клик **End** приводит к `aborted` (отдельный путь), графиков нет.

---

11. **Недопустимая конфигурация**

* Любой старт, где `duration_enabled` и `duration_s ≤ warmup_s + cooldown_s` → **400**.
* UI показывает подсказку: «Warmup + Cooldown не должны превышать Duration».

---

## Что видим на графиках

* Зоны строятся **по плану** из `config.__meta.phase_plan` + `run.started_at`.
  Если плана нет — используем `timeseries.phase` от раннера. Если нет и этого — рисуем одну зону **Main** по данным.
* Цвета: **Warmup** (красный), **Main** (зелёный), **Cooldown** (синий). Легенда и подписи фаз есть, тултип показывает текущую фазу под курсором.
* Все виджеты синхронизированы по оси времени (`syncId = runId`).
* Ровная сетка точек достигается, если раннер берёт шаг из `config.time.step` (фолбэк `1s`).

---

## Мини-шпаргалка по вызовам

* **Авто-таймеры (Duration ON)**:

  * `cd > 0` → в `t0 + (duration - cd)`: `POST /api/test-runs/stop { mode:'drain', cooldown_s:cd, reason:'auto_cooldown' }`
  * `cd = 0` → в `t0 + duration`: `POST /api/test-runs/stop { mode:'immediate', reason:'auto_duration' }`
* **Ручной End**:

  * Immediate: `POST /stop { runId, mode:'immediate', reason:'manual' }`
  * Drain(K): `POST /stop { runId, mode:'drain', cooldown_s:K, reason:'manual_graceful' }`
* **Runner** завершает, когда:

  * получил `control.stop:true`, или
  * наступило `__meta.cooldown_until`, или
  * `/update` отвечает `204/410`.

Эти сценарии покрывают все комбинации Warmup/Main/Cooldown в текущей реализации.


---

## Полезные детали интеграции

* **Единственный источник трафика:** `config.traffic.rps_target` (меняется hot-patch’ами во время прогона).
* **Выравнивание по шагу:** `config.time.step` → runner `stepMs` → точки на сетке UI.
* **`progress_pct`:** (опционально) заполняется раннером как доля `(elapsed / (warmup+main+cooldown)) * 100` при `duration_enabled`; иначе `null`. Нужен для компактных индикаторов прогресса и статусов.
* **204 на `/results`:** означает «активного/нового payload нет» (run завершён или данных ещё нет).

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
  "...": "...",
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

## Ошибки и защита от конфигов

* Если `duration_enabled` и `duration_s < warmup_s + cooldown_s` → **400** на старте.
* Дубликаты или «мусор» в конфиге стираются/нормализуются (например, старые `arrivals`).
* Защита: один активный прогон на проект/пользователя.

---

## Контрольный лист при отладке

* В DevTools → Network на `/start`: проверь, что уходят **`duration_s`, `warmup_s`, `cooldown_s`** и `duration_enabled/phases_enabled`.
* В БД у run.config.__meta должен появиться **`phase_plan`**.
* Логи раннера: апдейты идут с шагом `time.step`; на апдейте после границы (или после `cooldown_until`) приходит `control.stop:true`.
* На графиках видны цветные зоны; тултип показывает фазу; мини-линии синхронны.

---

## FAQ

**Почему нет отдельного вызова `/stop` в логах при автозавершении?**
Потому что бэкенд отдаёт `control.stop:true` прямо в ответе на `/update` — раннер немедленно завершает прогон и шлёт финальный `stopped`.

**Нужно ли постить `timeseries.phase`?**
Не обязательно. Зоны строятся по `__meta.phase_plan`. Потоковая фаза — лишь полезный фолбэк/диагностика.

**Как считаем `progress_pct`?**
Как долю от общего запланированного окна (warmup+main+cooldown), если оно задано. При ручных прогонах — `null`.

---

Если захочешь — добавлю схемку данных (plantuml/mermaid) и короткий «sequence diagram» для старт→апдейты→drain→stop.
