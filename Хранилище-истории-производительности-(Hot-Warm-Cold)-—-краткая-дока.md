## Зачем всё это

* **Быстрый анализ текущего прогона** без дорогих агрегаций на лету.
* **Сравнение прогонов** за последние дни/недели (регрессии, улучшения).
* **Дёшево хранить «тёплую» историю (90 дней)** для трендов и отчётов.
* **Готовность к «холодной» бесконечной истории** без взрыва стоимости.

---

## Что уже сделано (v0)

### 0) База (чистый PostgreSQL)

* Решение без TimescaleDB (рассчитано на ванильный PG).
* Предпочтение обычным таблицам (вместо материализованных вью), чтобы:

  * считать агрегаты один раз на запись,
  * иметь контроль за индексами/удалением/`UPSERT`-логикой.

### 1) **Манифесты прогонов** (`perf.run_manifest`, `perf.run_summary`)

* Одна строка на прогон: `run_id`, `project_id`, `started_at`, `finished_at`, теги, таргет-профиль, итоговые метрики (avg RPS, p95/p99, error_rate…).
* Нужны для каталога прогонов, быстрых списков и ссылок в UI.

### 2) **Сырые ряды (Hot)** (`perf.run_raw_ts`)

* Пишем точки времени (RPS/latency/errors…) **во время прогона**.
* **Retention Hot**: держим **только для последних 10 прогонов на проект** (экономим место, но UI «текущего» всегда быстрый).

### 3) **Ошибки/дижесты и роллапы (Warm, 90 дней)**

* Храним:

  * `perf.run_agg_5s` — роллапы в 5-сек. бакетах (или 1–5s по профилю прогона).
  * `perf.latency_digest` — t-digest по бакету (для p-квантилей).
  * `perf.error_digest` — агрегаты ошибок/кодов за бакет/прогон.
  * `perf.run_manifest` — остаётся как «оглавление».
* **Retention Warm**: 90 дней. Всё старше — чистим **или** оставляем выборочно как **baseline** (см. «ТО-DO»).

> Итог: текущие графики питаются из «Hot», тренды/сводки за 90 дней — из «Warm». Хранилище уже готово к «Cold», но оно **пока не включено**.

---

## Структуры данных (минимальный ориентир)

> Названия схем/таблиц — ориентировочные. Если у вас уже заведены другие — оставьте, логика не меняется.

```sql
-- 1) Манифест прогона
CREATE TABLE IF NOT EXISTS perf.run_manifest (
  run_id        BIGINT PRIMARY KEY,
  project_id    BIGINT NOT NULL,
  started_at    TIMESTAMPTZ NOT NULL,
  finished_at   TIMESTAMPTZ,
  tags          JSONB,
  target_spec   JSONB,
  notes         TEXT
);

-- Быстрая сводка (в ту же строку или отдельную таблицу)
CREATE TABLE IF NOT EXISTS perf.run_summary (
  run_id      BIGINT PRIMARY KEY REFERENCES perf.run_manifest(run_id) ON DELETE CASCADE,
  avg_rps     DOUBLE PRECISION,
  p95_ms      DOUBLE PRECISION,
  p99_ms      DOUBLE PRECISION,
  error_rate  DOUBLE PRECISION,
  extras      JSONB
);

-- 2) Сырые точки (Hot)
CREATE TABLE IF NOT EXISTS perf.run_raw_ts (
  run_id     BIGINT NOT NULL REFERENCES perf.run_manifest(run_id) ON DELETE CASCADE,
  metric     TEXT   NOT NULL,              -- 'throughput', 'p95_ms', ...
  ts         TIMESTAMPTZ NOT NULL,
  value      DOUBLE PRECISION NOT NULL,
  PRIMARY KEY (run_id, metric, ts)
);
CREATE INDEX IF NOT EXISTS run_raw_ts_idx ON perf.run_raw_ts (run_id, metric, ts);

-- 3) Роллапы 5s (Warm)
CREATE TABLE IF NOT EXISTS perf.run_agg_5s (
  run_id     BIGINT NOT NULL REFERENCES perf.run_manifest(run_id) ON DELETE CASCADE,
  metric     TEXT   NOT NULL,
  bucket_ts  TIMESTAMPTZ NOT NULL,         -- начало 5-сек. окна
  count      INTEGER NOT NULL,
  min        DOUBLE PRECISION,
  max        DOUBLE PRECISION,
  sum        DOUBLE PRECISION,
  avg        DOUBLE PRECISION,
  -- при желании: поля под t-digest сериализованный бинарь/JSON
  tdigest    BYTEA,
  PRIMARY KEY (run_id, metric, bucket_ts)
);
CREATE INDEX IF NOT EXISTS run_agg_5s_idx ON perf.run_agg_5s (run_id, metric, bucket_ts);

-- 3) Ошибки/дижесты
CREATE TABLE IF NOT EXISTS perf.error_digest (
  run_id     BIGINT NOT NULL REFERENCES perf.run_manifest(run_id) ON DELETE CASCADE,
  bucket_ts  TIMESTAMPTZ NOT NULL,
  code       TEXT NOT NULL,                -- '500', 'timeout', '5xx', ...
  count      INTEGER NOT NULL,
  PRIMARY KEY (run_id, bucket_ts, code)
);
CREATE INDEX IF NOT EXISTS error_digest_idx ON perf.error_digest (run_id, bucket_ts);
```

> t-digest можно хранить в `BYTEA` (бинарь) или `JSONB` (если есть компактный сериализатор). В расчётах — собирать TD из точек или из мини-TD по бакетам.

---

## Поток данных (как это работает)

1. **Во время прогона**

   * Пишем сырые точки в `run_raw_ts`.
   * UI «Графики» читает **последние** точки по `run_id`.

2. **Завершение прогона** (можно отложить на фон)

   * Считаем роллапы `run_agg_5s` + `latency_digest`/`error_digest` для этого `run_id` (идемпотентно, через `UPSERT`).
   * Заполняем `run_summary` для быстрых списков.
   * **Опционально**: включаем авто-чистку Hot (оставить только последние 10 прогонов на проект).

3. **Периодически (pg_cron/sidekiq/worker)**

   * Чистим `run_raw_ts` старше N прогонов/порог по датам (Hot policy).
   * Чистим Warm-данные старше 90 дней (кроме baseline).

---

## Типовые запросы

* **Текущий график прогона (Hot)**
  `SELECT ts, value FROM perf.run_raw_ts WHERE run_id=$1 AND metric='throughput' ORDER BY ts;`

* **Сводка за 24 часа по роллапам (Warm)**
  `SELECT date_trunc('minute', bucket_ts) AS t, avg(avg) FROM perf.run_agg_5s WHERE run_id IN (...) AND metric='throughput' GROUP BY 1 ORDER BY 1;`

* **Квантили из t-digest**
  Собираем TD на лету из бакетов за интервал и запрашиваем q (p95/p99).

---

## Retention-политики

* **Hot**: «последние 10 прогонов на проект» — удаляем старые сырые точки:

  ```sql
  -- примерная идея: оставить 10 самых новых run_id на проект, остальное удалить
  DELETE FROM perf.run_raw_ts r
  USING (
    SELECT project_id, run_id,
           ROW_NUMBER() OVER (PARTITION BY project_id ORDER BY started_at DESC) AS rn
    FROM perf.run_manifest
  ) m
  WHERE r.run_id = m.run_id
    AND m.rn > 10;
  ```

* **Warm (90 дней)**:
  `DELETE FROM perf.run_agg_5s WHERE bucket_ts < now() - interval '90 days' AND run_id NOT IN (SELECT run_id FROM perf.run_manifest WHERE tags ? 'baseline');`
  (аналогично для `error_digest`, `latency_digest`; манифесты оставляем дольше — по бизнес-логике).

---

## Почему это полезно (для кого)

* **Инженеры производительности**: честные графики текущего прогона + тренды без тяжелых запросов.
* **Команды фич**: быстрые сравнения прогонов (регрессии, стабильность).
* **Менеджеры**: консолидированные показатели (avg RPS, p95/p99, error_rate) за день/неделю/месяц.

---

## Что ещё нужно сделать (ближайший бэклог)

1. **Агрегатор по завершению**

   * Вынести в **фонового воркера** (`pg_cron`/очередь) функцию «finalize_run(run_id)»:

     * заполнить `run_summary`, посчитать `run_agg_5s`, `error_digest`, `latency_digest`;
     * идемпотентный `UPSERT`.
2. **API/UI для Warm-просмотров**

   * Эндпоинты: `/projects/:id/runs?range=7d|30d`, `/stats/daily|weekly`.
   * На фронте: вкладки Day/Week/Month; переключение гранулярности (5s/1m).
3. **Baseline-механика**

   * Тег/флаг на манифесте (например, `tags->'baseline'=true`).
   * Исключать baseline из авто-чистки; удобные сравнения «с текущим».
4. **Backfill-скрипт**

   * Пройти по существующим прогнам (Hot) и посчитать Warm-агрегаты задним числом.
5. **Индексы и партиционирование**

   * По объёму включить партиции по `project_id`/`month` для `run_raw_ts` и `run_agg_5s`.
6. **Мониторинг и алёрты**

   * Длительность агрегации, задержка воркера, объём таблиц, время ответа типовых запросов.
7. **Тесты/валидаторы**

   * Сверка, что `avg` в `run_agg_5s` даёт те же значения, что агрегаты поверх сырых данных за тот же интервал.
   * Проверка стабильности квантилей из t-digest.

---

## Примечания по реализации агрегатов

* **RPS**: агрегировать как `sum(value)` и `count` на 5-сек. бакет; `avg = sum/count`.
* **Latency**: хранить TD-дижест на бакет, чтобы на чтении быстро получать p95/p99 по интервалу (суммировать TD).
* **Error rate**: по бакету — `errors/requests` (нужны оба счётчика).
* **Идемпотентность**: на каждую запись — `INSERT ... ON CONFLICT DO UPDATE` по `(run_id, metric, bucket_ts)`.

---

### Резюме

* У нас уже есть прочный «скелет»: **Hot** для текущих графиков и **Warm** для 90-дневных трендов.
* Всё построено на чистом PostgreSQL, без внешних расширений.
* Следующие шаги — включить **фонового агрегатора**, добавить **UI/эндпоинты** для «день/неделя/месяц», решить политику **baseline** и **ретеншена**.
* Когда понадобится «Cold» (∞), просто добавим дневные/недельные агрегаты и отдельное хранение baseline-манифестов.
