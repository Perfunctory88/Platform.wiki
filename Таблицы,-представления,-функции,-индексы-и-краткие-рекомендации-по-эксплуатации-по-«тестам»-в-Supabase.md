## Таблицы

### `test_runs`

**Назначение:** карточка прогона.

**Поля (ключевые):**

* `id uuid` — PK
* `architecture_id uuid` → `architectures.id`
* `profile_id uuid null` → `test_profiles.id`
* `mode public.test_mode` — `"AI" | "Cloud" | "Hybrid"`
* `layer public.test_layer` — `"Technical" | "Application" | "Business"`
* `scope jsonb`, `config jsonb`, `metrics jsonb null`
* `status public.test_status` — `"queued" | "running" | "stopped" | "failed" | "completed" | "aborted"`
* `started_at timestamptz null`, `ended_at timestamptz null`
* `progress_pct numeric null`
* бюджет/стоимость: `cost_budget_usd`, `cost_actual_usd`, `delta_revenue_usd`

**Индексы:** PK по `id` (стандарт).

---

### `test_run_events`  *(партиционирована по месяцу по `created_at`)*

**Назначение:** журнал событий прогона (источник для UI + Realtime).

**Родитель:** `public.test_run_events` (range partition by month on `created_at`).
**Дети (примеры):**
`test_run_events_v2_2025_08`, `…_2025_09`, `…_2025_10`, `…_2025_11`, `…_2025_12`, `…_2026_01`, `…_2026_02`, и `test_run_events_default` (DEFAULT-партиция).

**Поля:**

* `id bigint` — PK
* `run_id uuid`
* `kind text`
* `payload jsonb`
* `created_at timestamptz`
* `external_id text null` *(для идемпотентности)*

**Индексы (на КАЖДОЙ партиции):**

* **рабочий:**
  `CREATE INDEX ON <child> (run_id, created_at DESC) INCLUDE (id, kind);`
* **идемпотентность:**
  `CREATE UNIQUE INDEX ON <child> (run_id, external_id) WHERE external_id IS NOT NULL;`
* *(опционально)* GIN по `payload` (jsonb\_path\_ops) — по необходимости.

> Примечание: «родительского» partitioned-индекса нет (PG-совместимость); план строится по детским индексам.

**Легаси:** `test_run_events_old` — больше не используется (из Realtime исключена).

---

### Прочие таблицы (как было)

* `test_results` — результаты правил/целей (pass/fail, агрегаты).
* `test_targets` — цели/правила для расчёта.
* `test_run_samples` — лёгкие сэмплы (ts, key, value).
* `test_metrics` — таймсерис по сущностям.
* `test_points` — «сырые» точки метрик.
* `test_events` — структурированные текстовые события.
* `test_ai_insights` — авто-инсайты.
* `test_artifacts` — артефакты прогона.
* `test_costs` — стоимость по сервисам.
* `test_entities_summary` — агрегаты по сущностям.
* `test_profiles` — профили запусков.

(Схемы этих таблиц без изменений vs прошлой версии справки.)

---

## Представления (views) — кратко

* `v_test_runs_current_or_last` — активный или последний run по архитектуре.
* `v_test_runs_enriched` — `test_runs` + имена архитектуры/профиля.
* `v_test_runs_summary_by_arch_layer` — агрегаты статусов.
* `v_test_run_overview` — длительность + число целей (узлы/связи) + конфликт архитектуры.
* `v_test_run_summary` — `targets/passed/failed/no_data`.
* `v_test_target_overview` — число целей по типу.
* `v_test_targets_eval` — нормализует `rule/observed`, считает `points`.
* `v_test_target_eval` — реальная оценка `value/pass` по окну.
* `v_test_targets_detailed` — цели с «человеческими» именами.

---

## Материализованная вьюха

### `mv_test_run_summary`

**Назначение:** быстрое саммари по прогону для UI/графиков.
**Ключи:** `run_id` (уникален).

**Индекс:**
`CREATE UNIQUE INDEX ux_mv_test_run_summary_run ON public.mv_test_run_summary(run_id);`

**Обновление:**

* Функция:

  ```sql
  create or replace function public.refresh_mv_test_run_summary()
  returns void
  language plpgsql
  security definer
  set search_path = public
  as $$
  begin
    if exists (select 1 from pg_indexes where schemaname='public' and indexname='ux_mv_test_run_summary_run') then
      execute 'refresh materialized view concurrently public.mv_test_run_summary';
    else
      execute 'refresh materialized view public.mv_test_run_summary';
    end if;
  end $$;
  ```
* Вызывается после перевода run в терминальный статус (см. API), либо вручную.

---

## RPC / функции

### Пагинация событий (стабильная сигнатура)

```sql
create or replace function public.test_run_events_page(
  p_run_id   uuid,
  p_since    timestamptz default null,
  p_from_id  bigint      default null,  -- seek-курсор по id
  p_limit    int         default 200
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
    and (p_since is null or e.created_at >= p_since)
    and (p_from_id is null or e.id < p_from_id)
  order by e.created_at desc, e.id desc
  limit case when p_limit is null or p_limit < 1 then 200 else p_limit end
$$;
```

**RLS/EXECUTE:**

```sql
revoke all on function public.test_run_events_page(uuid,timestamptz,bigint,integer) from public;
grant execute on function public.test_run_events_page(uuid,timestamptz,bigint,integer)
  to authenticated, service_role;
```

### Остальные функции (как было)

* `test_run_start(...) → test_runs`
* `test_run_update(...) → test_runs`
* `test_run_dequeue() → test_runs` (SECURITY DEFINER)
* `test_run_abort_if_running(arch_id uuid) → test_runs` (SECURITY DEFINER)
* `test_run_finish(p_run_id uuid) → void`
* `test_run_sample_add(...) → void` (SECURITY DEFINER)
* `test_result_put(...) → uuid`
* `test_seed_slo_run(arch_id uuid, project_id uuid default null) → uuid`
* `test_status_can_transition(old,new) → boolean` (IMMUTABLE)

---

## Realtime (Logical Replication)

* Публикация: `supabase_realtime`
* Включён режим публикации **через родителя**: `pubviaroot = true`
* В публикации — `public.test_run_events` (родитель). Дети наследуют публикацию через `pubviaroot`.
* `test_run_events_old` удалён/исключён из публикации.

---

## RLS (актуально)

На **родителе** и **на всех партициях** `test_run_events`:

```sql
alter table public.test_run_events enable row level security;

-- читать событие только если пользователь может читать соответствующий run
create policy if not exists "tre.select_if_can_read"
on public.test_run_events
for select
using ( public.can_read_run(run_id) );

-- вставлять события — только владелец run (через связь на создателя)
create policy if not exists "tre.insert_if_owner"
on public.test_run_events
for insert
with check ( exists (
  select 1
  from public.test_runs tr
  where tr.id = test_run_events.run_id
    and tr.created_by = auth.uid()
));
```

> Политики продублированы на детей; названия могут быть `tre_v2.*` — по факту эквивалентны.

---

## Эксплуатационные заметки

* **Чтение ленты:** используем RPC `test_run_events_page()` с keyset-курсорoм `p_from_id` и фильтром по `p_since`. Запрос бьёт в детские индексы `(run_id, created_at DESC) INCLUDE (id, kind)`.
* **Матвьюха:** `mv_test_run_summary` имеет уникальный индекс и зафрешена; `behind_seconds = 0` (по последним чекам).
* **Realtime:** в публикации присутствует **родитель**, `pubviaroot=true` — новые детские партиции не требуют ручного добавления в публикацию.
* **Легаси:** `test_run_events_old` — оставить до полной уверенности (или дропнуть), в Realtime не участвует.

---

## Быстрые SQL-чекеры

**Индексы на детях:**

```sql
select
  c.relname as child,
  bool_or(i.indexdef ilike '%(run_id, created_at desc)%include (id, kind)%') as has_run_created,
  bool_or(i.indexdef ilike '%unique% (run_id, external_id)%where (external_id is not null)%') as has_unique_ext
from pg_inherits inh
join pg_class p on p.oid = inh.inhparent and p.relname = 'test_run_events'
join pg_class c on c.oid = inh.inhrelid
join pg_namespace n on n.oid = c.relnamespace and n.nspname = 'public'
left join pg_indexes i on i.schemaname='public' and i.tablename=c.relname
group by c.relname
order by c.relname;
```

**План «последние 3 события по run»:**

```sql
explain analyze
select id, kind, payload, created_at
from public.test_run_events
where run_id = '<run-uuid>'::uuid
order by created_at desc, id desc
limit 3;
```

**Свежесть саммари:**

```sql
select
  (select max(created_at) from public.test_run_events where run_id = $1)  as events_last,
  (select last_event_at from public.mv_test_run_summary where run_id = $1) as mv_last,
  extract(epoch from (coalesce(events_last, now()) - coalesce(mv_last, timestamptz 'epoch')))::int as behind_sec;
```

---

## Enums (напоминание)

* `public.test_mode` — `"AI" | "Cloud" | "Hybrid"`
* `public.test_layer` — `"Technical" | "Application" | "Business"`
* `public.test_status` — `"queued" | "running" | "paused" | "stopped" | "failed" | "completed" | "aborted"`
* `public.compare_op` — `<=, >=, =, <, >`
* `public.agg_kind` — `p50, p90, p95, p99, avg, sum, count`
* `public.artifact_kind` — `report, trace, log, screenshot, csv, json, har`

---

### Чейнджлог vs предыдущей версии справки (кратко)

* `test_run_events` переведена на **месячные партиции** + `DEFAULT`-партиция.
* На **каждом ребёнке** созданы индексы `(run_id, created_at DESC) INCLUDE (id, kind)` и уникальный `(run_id, external_id) WHERE external_id IS NOT NULL`.
* **RPC** для ленты событий унифицирован до сигнатуры `(uuid, timestamptz, bigint, int)`.
* `mv_test_run_summary` — добавлен **уникальный индекс** и функция `refresh_mv_test_run_summary()`.
* Realtime: в публикации — **родитель**, `pubviaroot=true`.
