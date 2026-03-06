# Test Runtime / Runs Data Model — Canon

Этот документ — **единый канонический источник** по данным и контрактам контура прогонов.  
Он заменяет разрозненные описания таблиц/вьюх/RPC и фиксирует, что является **source of truth** для UI, API и фоновых процессов.

---

## 1. Назначение контура

Контур прогонов хранит и отдаёт:

- карточку прогона (`test_runs`)
- таймсерии и KPI (`test_metrics`, при необходимости `test_points`)
- **единый event/log feed прогона (`test_events`)**
- результаты правил/целей (`test_results`, `test_targets`, `test_entities_summary`)
- артефакты (`test_artifacts`)
- AI-инсайты (`test_ai_insights`)
- persisted snapshot рядов (`test_run_series`)

---

## 2. Canon / Source of truth

### 2.1 Канонические источники

- **`test_runs`** — SSOT по состоянию прогона  
  Статус, тайминги, progress, stop-поля, config/meta.

- **`test_metrics`** — SSOT по timeseries/telemetry  
  Нормализованные ряды по `entity_type/entity_id/metric/ts`.

- **`test_events`** — SSOT по event/log feed  
  Это **единая** лента событий прогона, которую читают UI, REST `/events`, realtime, seek-pagination и related dashboards.  
  В ней живут:
  - lifecycle/UI events
  - stop/drain/phase events
  - metrics tick summaries (если нужны как feed-элементы)
  - structured tech/debug logs

- **`test_run_series`** — SSOT по persisted final snapshot рядов  
  Используется как быстрый финальный snapshot для `/results`.

### 2.2 Чего нельзя делать в новом коде

Новый код **не должен**:

- писать event feed в одну таблицу, а читать из другой;
- использовать `test_run_events` как активный источник данных;
- держать два параллельных event-store для одного и того же run feed;
- молча переключать `/events` между разными таблицами;
- смешивать legacy log-формат и новый feed-формат без явного адаптера.

### 2.3 Итоговый канон

- run state → `test_runs`
- timeseries → `test_metrics`
- event/log feed → `test_events`
- final snapshot → `test_run_series`

---

## 3. Таблицы

## `test_runs`

**Назначение:** карточка одного прогона тестов.

**Ключевые поля:**
- `id uuid` — PK
- `architecture_id uuid` — FK → `architectures.id`
- `profile_id uuid null` — FK → `test_profiles.id`
- `mode public.test_mode`
- `layer public.test_layer`
- `scope jsonb`
- `config jsonb`
- `metrics jsonb null`
- `status public.test_status`
- `started_at timestamptz null`
- `ended_at timestamptz null`
- `progress_pct numeric null`

**Использование:**
- current/history/results headers
- статус/тайминги прогона
- привязка к архитектуре/профилю
- KPI snapshot / elapsed / stop-state

---

## `test_profiles`

**Назначение:** шаблон/профиль запуска.

**Основное:**
- `mode`, `layer`
- `scope`, `targets`, `stop_conditions`
- `load_profile`, `data_profile`
- `is_default`

**Использование:**
- дефолты и шаблоны прогонов
- аудит конфигурации запуска

---

## `test_metrics`

**Назначение:** нормализованные telemetry/timeseries прогона.

**Ключи:**
- PK `(run_id, ts, entity_type, entity_id, metric)`

**Основное:**
- `entity_type text` (`system|node|link|segment|service`)
- `entity_id`
- `metric`
- `value`
- `tags jsonb`

**Использование:**
- `/results`
- графики и KPI
- агрегаты/корреляции
- snapshots в `test_run_series`

---

## `test_points`

**Назначение:** сырые точки метрик по ссылочным сущностям.

**Основное:**
- `run_id`
- `ref_id`
- `kind`
- `metric`
- `ts`
- `value`
- `tags`

**Использование:**
- расчёты правил/целей
- drill-down и диагностика

> `test_points` может сосуществовать с `test_metrics`, но для UI/telemetry-контуров канон — `test_metrics`.

---

## `test_events`

**Назначение:** **канонический единый feed событий и логов прогона**.

**Основное:**
- `id bigint`
- `run_id uuid`
- `kind text`
- `payload jsonb`
- `external_id text null`
- `created_at timestamptz`

**Особенности:**
- seek-pagination
- realtime publication
- индексы под `run_id + created_at desc + id desc`
- может быть partitioned by `created_at`, если это уже внедрено/нужно

**Использование:**
- `/api/test-runs/[runId]/events`
- realtime/stream/feed UI
- таймлайн прогона
- event watchdog / incremental polling
- structured diagnostics / debug logs

### 3.1 Как хранить разные типы записей в `test_events`

Вместо отдельной tech-log таблицы используем единый формат:

- lifecycle/UI events:
  - `kind = 'run.started' | 'run.completed' | 'stop.requested' | ...`
  - `payload = {...}`

- structured logs:
  - `kind = 'log.debug' | 'log.info' | 'log.warn' | 'log.error'`
  - `payload = { message, source?, code?, data? }`

- synthetic metrics/event summaries:
  - `kind = 'metrics_tick'`
  - `payload = { rps, p50_ms, p95_ms, p99_ms, err_rate }`

### 3.2 Требование к event feed

UI, REST `/events`, polling, realtime и timeline **всегда** читают один и тот же feed: `test_events`.

---

## `test_results`

**Назначение:** результат проверки цели/правила.

**Основное:**
- `run_id`
- `ref_id`
- `kind`
- `metric`
- `agg`
- `op`
- `rule jsonb`
- `observed jsonb`
- `pass boolean`
- `period tstzrange`

**Использование:**
- pass/fail/no_data
- таблицы результатов и summary views

---

## `test_targets`

**Назначение:** цели/правила для расчёта.

**Основное:**
- `run_id`
- `ref_id`
- `kind`
- `metric`
- `agg`
- `op`
- `goal`
- `time_window`

---

## `test_entities_summary`

**Назначение:** агрегированная карточка по сущности прогона.

**Основное:**
- `(run_id, entity_type, entity_id)`
- `status`
- `summary jsonb`
- `slo jsonb`
- `service_name`, `region`, `zone`

---

## `test_artifacts`

**Назначение:** артефакты прогона.

**Основное:**
- `run_id`
- `kind`
- `storage_path`
- `content_type`
- `size_bytes`
- `title`
- `created_at`

---

## `test_ai_insights`

**Назначение:** AI-подсказки/инсайты по прогону.

**Основное:**
- `run_id`
- `severity`
- `title`
- `insight`
- `actions jsonb`
- `ts`

---

## `test_run_series`

**Назначение:** persisted snapshot итоговых рядов прогона.

**Основное:**
- `run_id`
- `kind` (`final`, если схема поддерживает)
- `series jsonb`

**Использование:**
- быстрый final snapshot в `/results`
- fallback вместо живого чтения хвоста

---

## 4. Views / Materialized views

## Основные views

- `v_test_run_overview`
- `v_test_run_summary`
- `v_test_target_overview`
- `v_test_targets_detailed`
- `v_test_targets_eval`
- `v_test_target_eval`
- `v_allowed_connection_types`
- `v_connections_policy_violations`
- `view_component_template`

## Materialized view

### `mv_test_run_summary`

**Назначение:**
- быстрый срез по run
- duration/status/events_total/last_event_at

**Источник:**
- `test_runs`
- `test_events`

---

## 5. API / UI contracts

## 5.1 Current run

### `/api/test-runs/current`
Читает:
- `test_runs`

Назначение:
- вернуть active run (`running`, затем свежий `queued`)
- fallback на недавний последний run

Требование:
- stale queued не должен перебивать более релевантный свежий last run

---

## 5.2 History

### `/api/test-runs/history`
Читает:
- `test_runs`

Назначение:
- пагинированная история запусков
- ETag по стабильной шапке

---

## 5.3 Results

### `/api/test-runs/[runId]/results`
Читает:
- `test_runs`
- `test_run_series` (snapshot)
- `test_metrics` / rollups (fallback/read path)

Канон:
- run status/timings/meta — из `test_runs`
- series — из `test_run_series` snapshot или `test_metrics`
- terminal snapshot доступен по HTTP даже после окончания live-updates

---

## 5.4 Events

### `/api/test-runs/[runId]/events`
Читает:
- **`test_events`**

Канон:
- сортировка `ORDER BY created_at DESC, id DESC`
- keyset/seek semantics через `(created_at, id)`
- polling/realtime UI опираются именно на этот feed

### `useRunEvents(runId)`
Читает:
- `/api/test-runs/[runId]/events`

Ожидает:
- элементы event/log feed
- стабильный incremental polling / loadMore
- один и тот же источник для EventsTab / LogsTab / timeline UI

---

## 5.5 Metrics ingest

### `/api/test-runs/metrics`
Пишет:
- `test_metrics`

Требование:
- только для существующего и не terminal run
- bad/unknown data не должна ломать run state

---

## 5.6 Events ingest

### `/api/test-runs/events`
Пишет:
- **`test_events`**

Назначение:
- ingest lifecycle/UI events
- ingest stop/drain/phase events
- ingest structured logs, если они относятся к run feed
- ingest debug/info/warn/error сообщений через unified feed model

---

## 6. RPC / functions

## `test_events_page(...)`
Каноническая RPC seek-pagination для `test_events`.

Использование:
- первая страница — последние N
- следующая — по курсору последней строки

Параметры:
- `p_run_id`
- `p_after_created_at`
- `p_after_id`
- `p_limit`

> Если в переходный период сохранится старое имя RPC, допустим compatibility alias, но каноническое имя для нового кода — `test_events_page(...)`.

---

## 7. RLS / Realtime

## `test_events`
- RLS enabled
- select: только если можно читать run
- insert: только валидный владелец/доверенный writer path
- publication: `supabase_realtime`
- `publish_via_partition_root = true`, если используется партиционирование

## `test_runs`
- user-bound ownership/read policies

---

## 8. Поток данных

1. Создаётся запись в `test_runs`.
2. Метрики пишутся в `test_metrics` (и/или `test_points`, если нужно).
3. События и логи прогона пишутся в `test_events`.
4. Results/summary пишутся в `test_results` / `test_entities_summary`.
5. Final series snapshot сохраняется в `test_run_series`.
6. UI читает:
   - current/history → `test_runs`
   - results → `test_runs` + `test_run_series`/`test_metrics`
   - events/logs/timeline → `test_events`

---

## 9. Legacy / removed notes

### Removed / legacy
- `test_run_events` — **удалена из канона**
- новый код **не пишет** в `test_run_events`
- новый код **не читает** `test_run_events`
- route `/events` не должен молча переключаться между `test_events` и `test_run_events`

### Naming note
Если repo/helper работает с каноническим feed, имя должно это отражать.

Рекомендуемо:
- `testEventsRepo` → для `test_events`
- `listTestEvents` / `insertTestEvents`
- избегать имён, которые создают иллюзию второго event-store

---

## 10. Короткие правила для нового кода

- UI timeline / realtime / pagination → только `test_events`
- structured logs → тоже `test_events`
- run state → `test_runs`
- timeseries → `test_metrics`
- final snapshot → `test_run_series`
- не держать второй параллельный event-store
- не смешивать write-path и read-path между разными event-таблицами
- если нужен bridge из legacy-формата — он должен быть явным и временным
```


