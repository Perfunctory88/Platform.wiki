### Таблицы

#### `test_runs`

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

**Связи (FK):** `fk_test_runs_arch` → `architectures(id)`, `test_runs_profile_id_fkey` → `test_profiles(id)`
**Индексы:** PK по `id` + частичные/доп. индексы под реальные запросы (см. представления ниже).

---

#### `test_run_events` (партиционированная)

**Назначение:** журнал событий прогона (то, что стримится в UI).
**Схема:** родитель `public.test_run_events` с RANGE-партиционированием по `created_at`.
**Дети (актуальный набор):**

* `test_run_events_v2_2025_08`
* `test_run_events_v2_2025_09`
* `test_run_events_v2_2025_10`
* `test_run_events_v2_2025_11`
* `test_run_events_v2_2025_12`
* `test_run_events_v2_2026_01`
* `test_run_events_v2_2026_02`
* `test_run_events_default` (DEFAULT-партиция)

**Поля (единообразно у всех партиций):**

* `id bigint` — PK
* `run_id uuid` — логический FK на `test_runs.id`
* `kind text`
* `payload jsonb`
* `created_at timestamptz`
* `external_id text null` — для идемпотентного ingestion

**Ключевые индексы (на каждом ребёнке):**

* Рабочий индекс под seek-пагинацию и сортировку:

  ```sql
  CREATE INDEX ON public.<child> (run_id, created_at DESC) INCLUDE (id, kind);
  ```
* Идемпотентность:

  ```sql
  CREATE UNIQUE INDEX ON public.<child> (run_id, external_id)
  WHERE external_id IS NOT NULL;
  ```
* (опционально) уникальность по `payload->>'event_id'`:

  ```sql
  CREATE UNIQUE INDEX ON public.<child> (run_id, (payload->>'event_id'))
  WHERE payload ? 'event_id';
  ```

> **Использование:** запрос `WHERE run_id = $1 ORDER BY created_at DESC, id DESC LIMIT N` режется до нужных партиций по констрейнтам и бьёт по индексу.

---

#### `test_results`

**Назначение:** результаты правил/целей (pass/fail, агрегаты).
**Поля (основные):**
`id uuid` (PK), `run_id uuid` (FK → `test_runs`), `ref_id uuid`, `kind text` (`node|link|...`),
`metric text`, `observed jsonb`, `rule jsonb`, `pass boolean`, `period tstzrange null`.

---

#### `test_targets`

**Назначение:** цели/правила для расчёта.
**Поля:**
`run_id uuid`, `ref_id uuid`, `kind text`, `metric text`,
`op public.compare_op`, `agg public.agg_kind`, `goal numeric`, `time_window interval`.

---

#### `test_run_samples`

**Назначение:** лёгкие сэмплы (ts, key, value) для гистограмм/мини-метрик UI.
**Поля:** `run_id uuid`, `ts timestamptz`, `key text`, `value numeric`.

---

#### `test_metrics`

**Назначение:** таймсерис по сущностям (компонент/связь).
**Поля:** `run_id uuid`, `entity_id uuid`, `entity_type text`, `metric text`, `tags jsonb`, `ts timestamptz`, `value numeric`.

---

#### `test_points`

**Назначение:** «сырые» точки метрик (источник для агрегатов/целей).
**Поля:** `run_id uuid`, `ref_id uuid`, `kind text`, `metric text`, `tags jsonb`, `ts timestamptz`, `value numeric`.

---

#### `test_events`

**Назначение:** структурированные текстовые события.
**Поля:** `id bigserial`, `run_id uuid`, `level text`, `message text`, `code text null`, `data jsonb`, `source jsonb`, `ts timestamptz`.

---

#### `test_ai_insights`

**Назначение:** авто-инсайты.
**Поля:** `id bigserial`, `run_id uuid`, `title text`, `insight text`, `severity text null`, `actions jsonb null`, `ts timestamptz`.

---

#### `test_artifacts`

**Назначение:** артефакты прогона.
**Поля:**
`id uuid` (PK), `run_id uuid`, `kind public.artifact_kind` (`report|trace|log|screenshot|csv|json|har`),
`storage_path text`, `content_type text`, `size_bytes int8`, `title text`, `created_at timestamptz`.

---

#### `test_costs`

**Назначение:** стоимость по сервисам.
**Поля:** `run_id uuid`, `provider text`, `region text`, `service text`, `amount_usd numeric`, `usage jsonb`.

---

#### `test_entities_summary`

**Назначение:** агрегаты по сущностям (компонент/связь), статусы/SLO.
**Поля:** `run_id uuid`, `entity_id uuid`, `entity_type text`, `status text`, `summary jsonb`, `slo jsonb`, `service_name text`, `region`, `zone`.

---

#### `test_profiles`

**Назначение:** профили запусков.
**Поля (основные):**
`id uuid` (PK), `project_id uuid`, `name text`, `is_default bool`,
`layer public.test_layer null`, `mode public.test_mode`,
параметры в `scope/load_profile/data_profile/... jsonb`,
`created_by`, `created_at`, `updated_at`.

---

### Представления (views)

* `v_test_runs_current_or_last` — один ряд на архитектуру: активный (`running|queued`) либо последний, поля `rn=1`.
* `v_test_runs_enriched` — `test_runs` + `architectures.name/type` + `test_profiles.name`.
* `v_test_runs_summary_by_arch_layer` — агрегации по статусам/слою/архитектуре.
* `v_test_run_overview` — длительность прогона, кол-во целей (узлы/связи), флаг конфликтов архитектуры.
* `v_test_run_summary` — `targets / passed / failed / no_data` из `v_test_targets_eval`.
* `v_test_targets_eval` — нормализация `rule/observed` → `agg/op/goal/value/points/pass`.
* `v_test_target_eval` — фактический расчёт `value` по `test_points` в окне `time_window`.
* `v_test_target_overview` — число целей на `run_id` по видам.
* `v_test_targets_detailed` — детализированное представление целей (имена компонентов/связей и т.д.).

> Полные DDL вьюх уже выгружены, мы на них опираемся.

---

### Материализованные вьюхи

#### `mv_test_run_summary`

**Назначение:** быстрый «срез» по run: тайминги, статус, число событий, `last_event_at`.
**DDL (суть):**

```sql
CREATE MATERIALIZED VIEW IF NOT EXISTS public.mv_test_run_summary AS
SELECT
  tr.id AS run_id,
  tr.architecture_id,
  tr.mode,
  tr.layer,
  tr.status,
  tr.started_at,
  tr.ended_at,
  (EXTRACT(EPOCH FROM (COALESCE(tr.ended_at, NOW()) - tr.started_at))*1000)::bigint AS duration_ms,
  MAX(e.created_at) AS last_event_at,
  COUNT(*) AS events_total
FROM public.test_runs tr
LEFT JOIN public.test_run_events e ON e.run_id = tr.id
GROUP BY tr.id, tr.architecture_id, tr.mode, tr.layer, tr.status, tr.started_at, tr.ended_at;

CREATE UNIQUE INDEX IF NOT EXISTS ux_mv_test_run_summary_run
  ON public.mv_test_run_summary(run_id);
```

**Обновление:** `REFRESH MATERIALIZED VIEW CONCURRENTLY public.mv_test_run_summary;`

---

### RPC / функции

* `test_run_start(p_architecture_id uuid, p_profile_id uuid DEFAULT null, p_mode text DEFAULT null, p_layer text DEFAULT null, p_scope jsonb DEFAULT '{}'::jsonb, p_config jsonb DEFAULT '{}'::jsonb) RETURNS test_runs` — создать run, `started_at=now()`.
* `test_run_update(p_run_id uuid, p_status test_status DEFAULT null, p_progress numeric DEFAULT null, p_metrics jsonb DEFAULT null, p_mark_finished boolean DEFAULT false) RETURNS test_runs` — атомарные обновления статуса/прогресса/метрик, корректное завершение.
* `test_run_dequeue() RETURNS test_runs` (SECURITY DEFINER) — снять самый старый `queued` → `running` (SKIP LOCKED).
* `test_run_abort_if_running(p_architecture_id uuid) RETURNS test_runs` (SECURITY DEFINER) — отменить активный `running|queued` у архитектуры, с `ended_at`.
* `test_run_finish(p_run_id uuid) RETURNS void` — поставить `ended_at=now()`.
* `test_run_sample_add(p_run_id uuid, p_key text, p_value numeric, p_ts timestamptz default now()) RETURNS void` (SECURITY DEFINER) — добавить сэмпл в `test_run_samples`.
* `test_result_put(p_run_id uuid, p_ref_id uuid, p_kind text, p_metric text, p_rule jsonb, p_observed jsonb, p_pass boolean, p_period tstzrange default null) RETURNS uuid` — вставить результат, вернуть `id`.
* `test_seed_slo_run(p_architecture_id uuid, p_project_id uuid default null) RETURNS uuid` — автосоздание run + целей SLO из компонентов/связей.
* `test_status_can_transition(old test_status, new test_status) RETURNS boolean` (IMMUTABLE) — допустимые переходы статусов.

**RPC-пагинация событий (устойчиво, одна сигнатура):**

```sql
CREATE OR REPLACE FUNCTION public.test_run_events_page(
  p_run_id uuid,
  p_after_created_at timestamptz DEFAULT NULL,
  p_after_id bigint DEFAULT NULL,
  p_limit int DEFAULT 200
)
RETURNS TABLE (
  id bigint,
  run_id uuid,
  kind text,
  payload jsonb,
  created_at timestamptz
)
LANGUAGE sql
STABLE
AS $$
  SELECT e.id, e.run_id, e.kind, e.payload, e.created_at
  FROM public.test_run_events e
  WHERE e.run_id = p_run_id
    AND (
      p_after_created_at IS NULL
      OR (e.created_at, e.id) < (p_after_created_at, p_after_id)
    )
  ORDER BY e.created_at DESC, e.id DESC
  LIMIT CASE WHEN p_limit IS NULL OR p_limit < 1 THEN 200 ELSE p_limit END
$$;
```

**Права на RPC:**

```sql
REVOKE ALL ON FUNCTION public.test_run_events_page(uuid,timestamptz,bigint,int) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION public.test_run_events_page(uuid,timestamptz,bigint,int)
  TO authenticated, service_role;
```

**Клиентское использование (Supabase JS):**

```ts
// первая страница (последние N)
await supabase.rpc('test_run_events_page', {
  p_run_id: runId,
  p_limit: 200,
});

// следующая страница (keyset, передаём курсор последней строки)
await supabase.rpc('test_run_events_page', {
  p_run_id: runId,
  p_after_created_at: last.created_at, // ISO string от supabase
  p_after_id: last.id,
  p_limit: 200,
});
```

> Важно: PostgREST чувствителен к **имёнам и порядку параметров** в schema cache. Мы унифицировали сигнатуру и в коде всегда передаём **именованные аргументы** как выше.

---

### RLS и привилегии

**На `test_run_events` (родитель, политики наследуются детьми):**

```sql
ALTER TABLE public.test_run_events ENABLE ROW LEVEL SECURITY;

-- читать события можно, если можно читать run
DROP POLICY IF EXISTS "tre.select_if_can_read" ON public.test_run_events;
CREATE POLICY "tre.select_if_can_read"
ON public.test_run_events
FOR SELECT
USING ( public.can_read_run(run_id) );

-- вставлять может владелец run (автор архитектуры/запуска)
DROP POLICY IF EXISTS "tre.insert_if_owner" ON public.test_run_events;
CREATE POLICY "tre.insert_if_owner"
ON public.test_run_events
FOR INSERT
WITH CHECK (
  EXISTS (
    SELECT 1
    FROM public.test_runs tr
    WHERE tr.id = test_run_events.run_id
      AND tr.created_by = auth.uid()
  )
);
```

> Если дети не наследуют политики в твоём DDL — дублируем эквивалентные `tre_v2.*` на каждом ребёнке (у тебя они уже есть).

**На `test_runs`** — политики владения (select/insert/update/delete только владельцу архитектуры) — оставляем как у тебя.

---

### Realtime (логические репликации)

Публикация: `supabase_realtime`

* Родитель `test_run_events` добавлен в публикацию.
* Включено **`publish_via_partition_root = true`** — дети охватываются через родителя.
* В публикации также `test_runs` (как у тебя).

Проверка:

```sql
SELECT pubname, pubviaroot
FROM pg_publication
WHERE pubname = 'supabase_realtime';
-- pubviaroot = true
```

---

### Производительность / операции

#### Индексы (итоговые, ключевые)

* **События:** на *каждом ребёнке* `test_run_events_*`:

  ```sql
  CREATE INDEX ON public.<child> (run_id, created_at DESC) INCLUDE (id, kind);
  CREATE UNIQUE INDEX ON public.<child> (run_id, external_id) WHERE external_id IS NOT NULL;
  -- опционально:
  -- CREATE UNIQUE INDEX ON public.<child> (run_id, (payload->>'event_id')) WHERE payload ? 'event_id';
  ```
* **Матвьюха:** `ux_mv_test_run_summary_run (run_id)` — уникальный, под `REFRESH CONCURRENTLY`.

> Состояние индексов на детях сейчас — **ОК** (оба флага true на всех).

---

### Партиционирование — автосоздание и ретеншн

**Автосоздание следующего месяца (идемпотентный DO-блок):**

```sql
DO $$
DECLARE
  p_start timestamptz := date_trunc('month', now()) + interval '1 month';
  p_end   timestamptz := p_start + interval '1 month';
  p_name  text := format('test_run_events_v2_%s', to_char(p_start, 'YYYY_MM'));
BEGIN
  EXECUTE format(
    'CREATE TABLE IF NOT EXISTS public.%I
       PARTITION OF public.test_run_events
       FOR VALUES FROM (%L) TO (%L);',
    p_name, p_start, p_end
  );

  EXECUTE format(
    'CREATE INDEX IF NOT EXISTS %I ON public.%I (run_id, created_at DESC) INCLUDE (id, kind);',
    p_name||'_run_id_created_at_id_kind_idx', p_name
  );

  EXECUTE format(
    'CREATE UNIQUE INDEX IF NOT EXISTS %I ON public.%I (run_id, external_id) WHERE external_id IS NOT NULL;',
    p_name||'_run_id_external_id_created_at_idx', p_name
  );
END $$;
```

**Ретеншн: дроп партиций старше N месяцев (по имени, без парсинга bounds):**

```sql
DO $$
DECLARE
  keep_months int := 6; -- политика хранения
  cutoff date := date_trunc('month', current_date) - (keep_months || ' months')::interval;
  r record;
BEGIN
  FOR r IN
    SELECT c.relname AS child,
           make_date( (rx)[1]::int, (rx)[2]::int, 1 ) AS month_start
    FROM (
      SELECT c.relname,
             regexp_match(c.relname, '(\d{4})_(\d{2})') AS rx
      FROM pg_inherits i
      JOIN pg_class p ON p.oid = i.inhparent
      JOIN pg_class c ON c.oid = i.inhrelid
      JOIN pg_namespace n ON n.oid = c.relnamespace
      WHERE n.nspname='public'
        AND p.relname='test_run_events'
        AND c.relname LIKE 'test_run_events\_%\_%' ESCAPE '\'
    ) s
    WHERE rx IS NOT NULL
  LOOP
    IF r.month_start < cutoff::date THEN
      EXECUTE format('DROP TABLE IF EXISTS public.%I CASCADE;', r.child);
    END IF;
  END LOOP;
END $$;
```

---

### Grafana (Postgres datasource)

**1) Ingest rate (per minute):**

```sql
SELECT
  date_trunc('minute', created_at) AS time,
  count(*) AS events
FROM public.test_run_events
WHERE run_id = cast(${run_id} AS uuid)
  AND created_at BETWEEN ${__from:date} AND ${__to:date}
GROUP BY 1
ORDER BY 1;
```

**2) RT staleness (сек):**

```sql
SELECT
  extract(epoch FROM (now() - max(created_at)))::int AS staleness_sec
FROM public.test_run_events
WHERE run_id = cast(${run_id} AS uuid)
  AND created_at BETWEEN ${__from:date} AND ${__to:date};
```

**3) Перцентили latency\_ms из payload (по минутам):**

```sql
WITH pts AS (
  SELECT created_at, (payload->>'latency_ms')::numeric AS latency_ms
  FROM public.test_run_events
  WHERE run_id = cast(${run_id} AS uuid)
    AND payload ? 'latency_ms'
    AND created_at BETWEEN ${__from:date} AND ${__to:date}
)
SELECT
  date_trunc('minute', created_at) AS time,
  percentile_cont(0.50) WITHIN GROUP (ORDER BY latency_ms) AS p50,
  percentile_cont(0.95) WITHIN GROUP (ORDER BY latency_ms) AS p95,
  percentile_cont(0.99) WITHIN GROUP (ORDER BY latency_ms) AS p99
FROM pts
GROUP BY 1
ORDER BY 1;
```

**4) Max gap между событиями (сек):**

```sql
WITH seq AS (
  SELECT created_at,
         lag(created_at) OVER (ORDER BY created_at) AS prev_at
  FROM public.test_run_events
  WHERE run_id = cast(${run_id} AS uuid)
    AND created_at BETWEEN ${__from:date} AND ${__to:date}
)
SELECT max(extract(epoch FROM (created_at - prev_at)))::int AS max_gap_sec
FROM seq;
```

**5) Быстрая сводка по прогонам (матвьюха):**

```sql
SELECT *
FROM public.mv_test_run_summary
ORDER BY coalesce(ended_at, started_at) DESC
LIMIT 50;
```

---

## Быстрые health-checks

**1) Партиции и размеры:**

```sql
SELECT c.relname AS child, pg_size_pretty(pg_total_relation_size(c.oid)) AS size
FROM pg_inherits i
JOIN pg_class p ON p.oid=i.inhparent
JOIN pg_class c ON c.oid=i.inhrelid
JOIN pg_namespace n ON n.oid=c.relnamespace
WHERE n.nspname='public' AND p.relname='test_run_events'
ORDER BY 1;
```

**2) Индексы на каждом ребёнке (булевы флаги):**

```sql
WITH kids AS (
  SELECT c.oid, c.relname AS child
  FROM pg_inherits i
  JOIN pg_class p ON p.oid=i.inhparent
  JOIN pg_class c ON c.oid=i.inhrelid
  JOIN pg_namespace n ON n.oid=c.relnamespace
  WHERE n.nspname='public' AND p.relname='test_run_events'
)
SELECT
  k.child,
  EXISTS (
    SELECT 1 FROM pg_indexes
    WHERE schemaname='public' AND tablename=k.child
      AND indexdef ILIKE '%(run_id, created_at DESC)%INCLUDE (id, kind)%'
  ) AS has_run_created,
  EXISTS (
    SELECT 1 FROM pg_indexes
    WHERE schemaname='public' AND tablename=k.child
      AND indexdef ILIKE '%UNIQUE% (run_id, external_id)%WHERE (external_id IS NOT NULL)%'
  ) AS has_unique_ext
FROM kids k
ORDER BY 1;
```

**3) Матвьюха свежесть и индекс:**

```sql
SELECT
  (SELECT COUNT(*) FROM public.mv_test_run_summary) AS mv_rows,
  EXISTS (
    SELECT 1 FROM pg_indexes
    WHERE schemaname='public'
      AND tablename='mv_test_run_summary'
      AND indexname='ux_mv_test_run_summary_run'
  ) AS has_unique_idx,
  (SELECT max(created_at) FROM public.test_run_events) AS events_last_event_at,
  (SELECT max(last_event_at) FROM public.mv_test_run_summary) AS mv_last_event_at;
```

**4) «Боевой» план (должен резаться и брать индекс):**

```sql
EXPLAIN ANALYZE
SELECT id, kind, payload, created_at
FROM public.test_run_events
WHERE run_id = '<run-uuid>'::uuid
  AND created_at >= (now() - interval '7 days')
ORDER BY created_at DESC, id DESC
LIMIT 3;
```

---

## Enums (перечисления)

* `public.test_mode` — `"AI" | "Cloud" | "Hybrid"`
* `public.test_layer` — `"Technical" | "Application" | "Business"`
* `public.test_status` — `"queued" | "running" | "paused" | "stopped" | "failed" | "completed" | "aborted"`
* `public.compare_op` — `<=, >=, =, <, >`
* `public.agg_kind` — `p50, p90, p95, p99, avg, sum, count`
* `public.artifact_kind` — `report, trace, log, screenshot, csv, json, har`

---

## UI / API (что подключено в коде)

* `useRunEvents(runId)` — первая порция через `test_run_events_page`, дальше realtime + watchdog (при стагнации — догрузка по RPC).
* `normalizeRunMetrics.ts` — нормализация метрик симуляции → KPI (`latency_ms.{p50,p95,p99}`, `error_rate`, `throughput`, `status`).
* `resultsLayoutPresets.ts` — пресеты вкладок/карт/графиков по стратегии (smoke/regression/slo/perf/...).
* `/api/ai/simulate` — «длинный» фоновый прогресс (батчами), события с HMAC, финальный `completed` + метрики.
* `/api/test-runs/events` — приём батча событий (с верификацией HMAC).
* `/api/test-runs/update` — единая точка смены статуса/прогресса/метрик (`x-cron-secret` для server-side).

---

## Траблшут по RPC и Realtime

* **404 `Could not find function ... in the schema cache`** — у PostgREST кеш сигнатур. Мы привели функцию к устойчивой сигнатуре и в клиенте зовём её ИМЕНОВАННЫМИ аргументами (`p_run_id`, `p_after_created_at`, `p_after_id`, `p_limit`). После пересоздания функции ― ок.
* **500 `returned record type does not match ...`** — возникает, если `RETURNS TABLE` не совпадает с SELECT. Исправлено приведением колоночного состава/порядка.
* **Realtime по партициям** — включен `pubviaroot=true`, таблица-родитель в публикации. Проверка — см. health-чек.

---

## Чейнджлог (что добавили сверх исходного дампа)

* Партиционирование `test_run_events` по месяцам + DEFAULT-партиция.
* Индексы на каждом ребёнке: `(run_id, created_at DESC) INCLUDE (id, kind)`, `UNIQUE(run_id, external_id) WHERE external_id IS NOT NULL`, (опц.) уникальность `payload->>'event_id'`.
* Единая устойчивая RPC `test_run_events_page(...)` для seek-пагинации (без `$1` в теле) + права.
* Матвьюха `mv_test_run_summary` + уникальный индекс → `REFRESH CONCURRENTLY`.
* Realtime публикация через родителя `test_run_events` (`pubviaroot=true`).
* RLS на события: `tre.select_if_can_read`, `tre.insert_if_owner` (и `tre_v2.*` на детях при необходимости).
* DO-блоки: автосоздание партиции будущего месяца и ретеншн старше N месяцев.
* Health-чек запросы и Grafana-квери.
* Обновлённый `/api/ai/simulate`: прогресс батчами, события с HMAC, финал не «мгновенный».

---

если нужно — добавлю «миграцию одним файлом» поверх этого описания (DDL всех индексов/функций/политик/публикации).
