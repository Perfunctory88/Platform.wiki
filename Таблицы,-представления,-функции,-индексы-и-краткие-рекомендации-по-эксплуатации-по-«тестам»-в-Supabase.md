## Таблицы

### `test_runs`

**Назначение:** карточка прогона тестов (run).

**Ключевые поля:**

* `id uuid` — PK
* `architecture_id uuid` — FK → `architectures.id`
* `profile_id uuid null` — FK → `test_profiles.id`
* `mode public.test_mode` — `"AI" | "Cloud" | "Hybrid"`
* `layer public.test_layer` — `"Technical" | "Application" | "Business"`
* `scope jsonb`, `config jsonb`, `metrics jsonb null`
* `status public.test_status` — `"queued" | "running" | "stopped" | "failed" | "completed" | "aborted"`
* `started_at timestamptz null`, `ended_at timestamptz null`
* `progress_pct numeric null`
* Бюджет/стоимость: `cost_budget_usd`, `cost_actual_usd`, `delta_revenue_usd`

**Связи (FK):**

* `fk_test_runs_arch` → `architectures(id)`
* `test_runs_profile_id_fkey` → `test_profiles(id)`

**Индексы:** PK по `id` (стандартный).

---

### `test_run_events`

**Назначение:** журнал событий прогона (то, что стримится в UI).

**Ключевые поля:**

* `id bigint` — PK
* `run_id uuid` — FK (логическая связь на `test_runs.id`)
* `kind text`, `payload jsonb`, `created_at timestamptz`

**Индексы (актуальный набор):**

* `test_run_events_pkey` — `PRIMARY KEY (id)`

* `idx_test_run_events_run_created_inc` — **основной рабочий индекс**

  ```sql
  CREATE INDEX idx_test_run_events_run_created_inc
  ON public.test_run_events (run_id, created_at DESC)
  INCLUDE (id, kind);
  ```

  Используется для пагинации по `(run_id, created_at DESC, id DESC)`.

* Уникальные (идемпотентность ingestion):

  * `uniq_test_run_events_external_id` — `UNIQUE (run_id, external_id) WHERE external_id IS NOT NULL`
  * `uniq_test_run_events_payload_event_id` —
    `UNIQUE (run_id, (payload->>'event_id')) WHERE payload ? 'event_id'`

**Примечания по эксплуатации:**

* Запросы «последние N событий для run»: ключевой селектор `WHERE run_id = $1 ORDER BY created_at DESC, id DESC LIMIT $N` использует `idx_test_run_events_run_created_inc`.
* Для больших объёмов — подумать о TTL/retention.

---

### `test_results`

**Назначение:** вычисленные результаты правил/целей (pass/fail, значения агрегатов).

**Ключевые поля:**

* `id uuid` — PK
* `run_id uuid` — FK → `test_runs(id)`
* `ref_id uuid` — целевой объект (компонент/связь)
* `kind text` — `"node" | "link" | ...`
* `metric text`
* `observed jsonb` — наблюдаемое значение (например, `{ "value": ... }`)
* `rule jsonb` — исходное правило/цель
* `pass boolean`
* `period tstzrange null` — окно, по которому считали агрегаты

**Связи (FK):**

* На `test_runs` и соответствующие представления `v_test_*` (для удобного джойна/обзора).

---

### `test_targets`

**Назначение:** цели/правила, по которым затем считаются `test_results`.

**Ключевые поля:**

* `run_id uuid` — FK → `test_runs(id)`
* `ref_id uuid`
* `kind text`
* `metric text`
* `op public.compare_op` — `<=, >=, =, <, >`
* `agg public.agg_kind` — `p50|p90|p95|p99|avg|sum|count` *(в дефиниции схемы есть расширенный набор)*
* `goal numeric`
* `time_window interval`

---

### `test_run_samples`

**Назначение:** лёгкие сэмплы по run (гистограммы, мини-метрики для UI).

**Ключевые поля:**
`run_id uuid` (FK), `ts timestamptz`, `key text`, `value numeric`.

---

### `test_metrics`

**Назначение:** таймсерис-метрики по сущностям (компонент/связь).

**Ключевые поля:**
`run_id uuid` (FK), `entity_id uuid`, `entity_type text`, `metric text`, `tags jsonb`, `ts timestamptz`, `value numeric`.

---

### `test_points`

**Назначение:** базовые точки метрик (сырой таймсерис) — используется для последующих агрегаций/оценки целей.

**Поля:**
`run_id uuid`, `ref_id uuid`, `kind text`, `metric text`, `tags jsonb`, `ts timestamptz`, `value numeric`.

---

### `test_events`

**Назначение:** структурированные сообщения уровня «событие» (лог-лента) с уровня тестов.

**Поля:**
`id bigserial`, `run_id uuid`, `level text`, `message text`, `code text null`, `data jsonb`, `source jsonb`, `ts timestamptz`.

---

### `test_ai_insights`

**Назначение:** авто-инсайты по прогону.

**Поля:**
`id bigserial`, `run_id uuid`, `title text`, `insight text`, `severity text null`, `actions jsonb null`, `ts timestamptz`.

---

### `test_artifacts`

**Назначение:** артефакты прогона.

**Поля:**
`id uuid` — PK, `run_id uuid`, `kind public.artifact_kind` (`report|trace|log|screenshot|csv|json|har`), `storage_path text`, `content_type text`, `size_bytes int8`, `title text`, `created_at timestamptz`.

---

### `test_costs`

**Назначение:** стоимость прогона по сервисам.

**Поля:**
`run_id uuid`, `provider text`, `region text`, `service text`, `amount_usd numeric`, `usage jsonb`.

---

### `test_entities_summary`

**Назначение:** агрегированная сводка по сущностям (компонент/связь) в разрезе статуса/SLO.

**Поля:**
`run_id uuid`, `entity_id uuid`, `entity_type text`, `status text`, `summary jsonb`, `slo jsonb`, `service_name text`, `region`, `zone`.

---

### `test_profiles`

**Назначение:** описания профилей прогонов и их параметров.

**Поля (основные):**
`id uuid` — PK, `project_id uuid`, `name text`, `is_default bool`, `layer public.test_layer null`,
`mode public.test_mode`, `scope/load_profile/data_profile/... jsonb`, `created_by`, `created_at`, `updated_at`.

---

## Представления (views)

> Ниже — «витрины» для быстрых UI/аналитики.

* **`v_test_runs_current_or_last`** — по каждой архитектуре одна строка: активный (`running|queued`) или последний запуск.
  Ключевые поля: `id, architecture_id, profile_id, mode, layer, scope, config, status, started_at, ended_at, ... rn=1`.

* **`v_test_runs_enriched`** — дополненный `test_runs` с названиями архитектуры/профиля:
  `architecture_name`, `architecture_type`, `profile_name`.

* **`v_test_runs_summary_by_arch_layer`** — агрегация по архитектуре/слою: `total_runs`, `ok_runs` (success), `bad_runs` (failed/timeout/canceled), `last_success_at`.

* **`v_test_run_overview`** — краткая сводка по прогону (длительность, количество целей по узлам/связям, флаг конфликтов в архитектуре):
  `run_id, architecture_id, started_at, ended_at, duration_ms, targets, conn_targets, comp_targets, has_arch_conflict`.

* **`v_test_run_summary`** — сводка pass/fail по прогону:
  `targets, passed, failed, no_data` на основе `v_test_targets_eval`.

* **`v_test_target_overview`** — число целей по типу `kind` для `run_id`.

* **`v_test_targets_eval`** — нормализованное представление результатов (`agg`, `op`, `goal`, `value`, `points`, `pass`) с парсингом `rule/observed`.

* **`v_test_target_eval`** — вычисление значения агрегатов по `test_points` в окне `time_window` относительно `started_at/ended_at`; формирует `value` и `pass` vs `goal`.

* **`v_test_targets_detailed`** — детализированная витрина целей с именами целей (джойны на `components`/`connections`), поля:
  `run_id, kind, ref_id, target_name, metric, agg, op, goal, time_window, pass, value, points`.

---

## Функции (RPC/SQL)

> Сигнатуры и назначение. DDL соответствует загруженному дампу.

* **`test_run_start(p_architecture_id uuid, p_profile_id uuid DEFAULT null, p_mode text DEFAULT null, p_layer text DEFAULT null, p_scope jsonb DEFAULT '{}'::jsonb, p_config jsonb DEFAULT '{}'::jsonb)` → `test_runs`**
  Создаёт запись прогона со статусом по DEFAULT (обычно `queued`/`running` в UI через `update`), и `started_at=now()`.

* **`test_run_update(p_run_id uuid, p_status test_status DEFAULT null, p_progress numeric DEFAULT null, p_metrics jsonb DEFAULT null, p_mark_finished boolean DEFAULT false)` → `test_runs`**
  Безопасно обновляет статус/прогресс/метрики; при `p_mark_finished=true` фиксирует `ended_at` и переводит `queued→aborted`, `running→stopped` (если не финальный статус).

* **`test_run_dequeue()` → `test_runs` (SECURITY DEFINER)**
  Помечает «самый старый queued» как `running`, атомарно (SKIP LOCKED), возвращает изменённую строку.

* **`test_run_abort_if_running(p_architecture_id uuid)` → `test_runs` (SECURITY DEFINER)**
  Если у архитектуры есть активный `running|queued` — переводит в `canceled/aborted` (учитывает тип колонки `status` в таблице) и проставляет `ended_at`.

* **`test_run_finish(p_run_id uuid)` → `void`**
  Просто проставляет `ended_at = now()`.

* **`test_run_sample_add(p_run_id uuid, p_key text, p_value numeric, p_ts timestamptz default now())` → `void` (SECURITY DEFINER)**
  Добавляет запись в `test_run_samples` (с проверкой, что автор/владелец архитектуры).

* **`test_result_put(p_run_id uuid, p_ref_id uuid, p_kind text, p_metric text, p_rule jsonb, p_observed jsonb, p_pass boolean, p_period tstzrange default null)` → `uuid`**
  Вставка итога в `test_results`, возвращает `id`.

* **`test_seed_slo_run(p_architecture_id uuid, p_project_id uuid default null)` → `uuid`**
  Стартует run и заполняет `test_targets` из SLO-параметров компонентов/связей (p95, error\_pct, availability\_pct) с дефолтными окнами `15m/1h/1d`, затем мягко завершает run.

* **`test_status_can_transition(old test_status, new test_status)` → `boolean` (IMMUTABLE)**
  Таблица допустимых переходов:
  `queued → running|aborted`, `running → completed|failed|stopped|aborted`, `old==new`.

### RPC для пагинации событий (keyset)

> Добавлялось для быстрого скролла лога в UI.

```sql
create or replace function public.test_run_events_page(
  p_run_id uuid,
  p_after_created_at timestamptz default null,
  p_after_id uuid default null,
  p_limit int default 200
)
returns table(
  id bigint,
  run_id uuid,
  kind text,
  payload jsonb,
  created_at timestamptz
)
language sql
stable
as $$
  select e.id, e.run_id, e.kind, e.payload, e.created_at
  from public.test_run_events e
  where e.run_id = p_run_id
    and (
      p_after_created_at is null
      or (e.created_at, e.id) < (p_after_created_at, p_after_id)
    )
  order by e.created_at desc, e.id desc
  limit case when p_limit is null or p_limit < 1 then 200 else p_limit end
$$;
```

**Замечания:**

* Функция **stable**, использует составной порядок `(created_at desc, id desc)` под индекс `idx_test_run_events_run_created_inc`.
* Для RLS — выполняется под правами вызывающего; обычно достаточно политики на таблицу (см. ниже).

---

## Индексы (итоговые, ключевые)

* **`test_run_events`**

  * `idx_test_run_events_run_created_inc (run_id, created_at DESC) INCLUDE (id, kind)` — основной для чтения лога.
  * Уникальные на идемпотентность ingestion:
    `uniq_test_run_events_external_id`, `uniq_test_run_events_payload_event_id`.
  * PK `test_run_events_pkey (id)`.

* Остальные таблицы используют стандартные PK/встроенные индексы; при необходимости добавляйте целевые вторичные по реальным запросам.

---

## Представления — DDL (сжатые описания)

> Полные DDL уже выгружены ранее; ключевые моменты:

* `v_test_run_overview` — объединяет `test_runs` + рассчитанные количества таргетов, длительность и флаг конфликтов архитектуры.
* `v_test_run_summary` — считает `targets/passed/failed/no_data` из `v_test_targets_eval`.
* `v_test_runs_current_or_last` — `row_number()` по архитектуре, приоритет активных запусков.
* `v_test_runs_enriched` — джойн на `architectures` / `test_profiles`.
* `v_test_runs_summary_by_arch_layer` — агрегации статусов.
* `v_test_targets_eval` — нормализует `rule/observed`, считает `points` по `test_points`.
* `v_test_target_eval` — агрегирует реальные значения (`percentile_cont`, `avg`, `min/max/sum`) по окну цели.
* `v_test_target_overview`, `v_test_targets_detailed` — обзоры по целям.

---

## Полезные перечисления (Enums)

* `public.test_mode` — `"AI" | "Cloud" | "Hybrid"`
* `public.test_layer` — `"Technical" | "Application" | "Business"`
* `public.test_status` — `"queued" | "running" | "paused" | "stopped" | "failed" | "completed" | "aborted"`
* `public.compare_op` — `<=, >=, =, <, >`
* `public.agg_kind` — `p50, p90, p95, p99, avg, sum, count`
* `public.artifact_kind` — `report, trace, log, screenshot, csv, json, har`

---

## RLS (если включён) — рекомендации

```sql
-- Включить RLS
alter table public.test_run_events enable row level security;

-- Разрешить читать события только тем, кто может читать run
drop policy if exists "select events if can read run" on public.test_run_events;
create policy "select events if can read run"
on public.test_run_events
for select
using ( public.can_read_run(run_id) );

-- (опционально) Ограничить EXECUTE на RPC-функцию пагинации
revoke all on function public.test_run_events_page(uuid,timestamptz,uuid,integer) from public;
grant execute on function public.test_run_events_page(uuid,timestamptz,uuid,integer)
  to authenticated, service_role;
```

---

## Эксплуатация и производительность

* **Паттерн чтения событий**: keyset-пагинация по `(created_at desc, id desc)` + индекс `idx_test_run_events_run_created_inc`.
  Пример:

  ```sql
  select * from public.test_run_events_page(
    p_run_id := '…',
    p_after_created_at := null,
    p_after_id := null,
    p_limit := 200
  );
  ```

  Для следующей страницы передаём курсор предыдущей последней строки.

* **Автовакуум на журнале** (если объёмы большие):

  ```sql
  alter table public.test_run_events set (
    autovacuum_vacuum_scale_factor = 0.05,
    autovacuum_analyze_scale_factor = 0.02
  );
  ```

* **TTL/ретенция** (по необходимости): хранить события, метрики и points ограниченное время (например, 30–90 дней); реализовать через фоновую задачу/cron или Supabase scheduled function.

---

## Быстрые рецепты (SQL)

* **Текущий/последний прогон по архитектуре:**

  ```sql
  select * from public.v_test_runs_current_or_last where architecture_id = $1;
  ```

* **Сводка по прогону:**

  ```sql
  select * from public.v_test_run_overview where run_id = $1;
  select * from public.v_test_run_summary  where run_id = $1;
  ```

* **Детализированные цели:**

  ```sql
  select * from public.v_test_targets_detailed where run_id = $1 order by kind, target_name;
  ```

* **Последние события (без RPC), если нужно «в лоб»:**

  ```sql
  select id, kind, payload, created_at
  from public.test_run_events
  where run_id = $1
  order by created_at desc, id desc
  limit 200;
  ```

