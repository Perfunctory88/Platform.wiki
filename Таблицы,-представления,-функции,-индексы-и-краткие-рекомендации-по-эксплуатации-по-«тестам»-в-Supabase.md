# Test Runtime / Runs Data Model — Canon

Этот документ — **единый канонический источник** по данным и контрактам контура прогонов.  
Он заменяет разрозненные описания таблиц/вьюх/RPC и фиксирует, что является **source of truth** для UI, API и фоновых процессов.

---

## 1. Назначение контура

Контур прогонов хранит и отдаёт:

- карточку прогона (`test_runs`)
- таймсерии и KPI (`test_metrics`, при необходимости `test_points`)
- UI/event feed прогона (`test_run_events`)
- диагностические текстовые логи (`test_events`)
- результаты правил/целей (`test_results`, `test_targets`, `test_entities_summary`)
- артефакты (`test_artifacts`)
- AI-инсайты (`test_ai_insights`)

---

## 2. Canon / Source of truth

### 2.1 Канонические источники

- **`test_runs`** — SSOT по состоянию прогона  
  Статус, тайминги, progress, stop-поля, config/meta.

- **`test_metrics`** — SSOT по timeseries/telemetry  
  Нормализованные ряды по `entity_type/entity_id/metric/ts`.

- **`test_run_events`** — SSOT по UI event feed  
  Это лента событий, которую читает UI, REST `/events`, realtime, seek-pagination и related dashboards.

- **`test_events`** — structured tech/debug log only  
  Это не канон для UI feed. Используется для текстовых debug/info/warn/error логов, диагностики и корреляции.

### 2.2 Чего нельзя делать в новом коде

Новый код **не должен**:
- писать UI-события в `test_events`, если UI читает `/events`;
- читать `test_events` как основной event feed для UI;
- смешивать `test_run_events` и `test_events` без явного адаптера/моста.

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
- `entity_type text` (`system|node|link`)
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

## `test_run_events`

**Назначение:** **канонический UI event feed прогона**.

**Основное:**
- `id bigint`
- `run_id uuid`
- `kind text`
- `payload jsonb`
- `external_id text null`
- `created_at timestamptz`

**Особенности:**
- partitioned by `created_at`
- realtime publication
- seek-pagination
- индексы под `run_id + created_at desc + id desc`

**Использование:**
- `/api/test-runs/[runId]/events`
- realtime/stream/feed UI
- таймлайн прогона
- event watchdog / incremental polling

---

## `test_events`

**Назначение:** structured tech/debug log.

**Основное:**
- `id bigserial`
- `run_id uuid`
- `ts timestamptz`
- `level text` (`debug|info|warn|error`)
- `source jsonb`
- `code text null`
- `message text`
- `data jsonb null`

**Использование:**
- текстовые diagnostic logs
- debugging / correlation
- техподробности, которые не обязаны быть частью UI feed

> `test_events` не является каноном для пользовательской ленты `/events`, если не введён явный bridge.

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

Назначение:
- быстрый срез по run
- duration/status/events_total/last_event_at

Источник:
- `test_runs`
- `test_run_events`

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
- stale queued не должен перебивать более релевантный свежий last run.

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
- **`test_run_events`**

Канон:
- сортировка `ORDER BY created_at DESC, id DESC`
- keyset/seek semantics через `(created_at, id)`
- polling/realtime UI опираются именно на этот feed

### `useRunEvents(runId)`
Читает:
- `/api/test-runs/[runId]/events`

Ожидает:
- элементы UI feed
- стабильный incremental polling / loadMore

---

## 5.5 Metrics ingest

### `/api/test-runs/metrics`
Пишет:
- `test_metrics`

Требование:
- только для существующего и не terminal run
- bad/unknown data не должна ломать run state

---

## 6. RPC / functions

## `test_run_events_page(...)`
Каноническая RPC seek-pagination для `test_run_events`.

Использование:
- первая страница — последние N
- следующая — по курсору последней строки

Параметры:
- `p_run_id`
- `p_after_created_at`
- `p_after_id`
- `p_limit`

---

## 7. RLS / Realtime

## `test_run_events`
- RLS enabled
- select: только если можно читать run
- insert: только валидный владелец/доверенный writer path
- publication: `supabase_realtime`
- `publish_via_partition_root = true`

## `test_runs`
- user-bound ownership/read policies

---

## 8. Поток данных

1. Создаётся запись в `test_runs`.
2. Метрики пишутся в `test_metrics` (и/или `test_points`, если нужно).
3. UI-события пишутся в `test_run_events`.
4. Техлоги при необходимости пишутся в `test_events`.
5. Results/summary пишутся в `test_results` / `test_entities_summary`.
6. Final series snapshot сохраняется в `test_run_series`.
7. UI читает:
   - current/history → `test_runs`
   - results → `test_runs` + `test_run_series`/`test_metrics`
   - events → `test_run_events`

---

## 9. Legacy / deprecated notes

### Legacy/secondary
- `test_events` не использовать как основной UI feed
- route `/events` не должен молча переключаться между `test_events` и `test_run_events`
- новые client hooks и repos должны явно указывать, работают ли они с:
  - UI feed (`test_run_events`)
  - tech logs (`test_events`)

### Naming note
Если repo/helper работает с `test_run_events`, его имя должно это отражать.
`testEventsRepo` допустимо только для `test_events`-логов, иначе имя вводит в заблуждение.

---

## 10. Короткие правила для нового кода

- UI timeline/realtime/pagination → только `test_run_events`
- text/debug log → `test_events`
- run state → `test_runs`
- timeseries → `test_metrics`
- final snapshot → `test_run_series`
- не смешивать write-path и read-path между `test_events` и `test_run_events` без явного адаптера