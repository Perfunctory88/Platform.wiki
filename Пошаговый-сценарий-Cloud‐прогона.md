# 0) Выбор архитектуры и пред-чек

1. На Canvas выбираем архитектуру (Technical / Application / Business).
2. Платформа поднимает из БД актуальные ноды и связи, валидирует схему: допустимые типы соединений, базовые правила, отсутствие «дыр» (валидатор по `connection_rules`).
3. Запускается быстрый **пред-аудит**:
   - права / сети / теги
   - наличие limits/requests в K8s
   - наличие приватных эндпойнтов (S3 / Dynamo / STS / аналоги)
   - дрифты IaC vs live
4. В инспекторе узлов подсвечиваются риски:
   - перепровиз (низкая утилизация, «жирные» пулы)
   - cold-start факторы (тяжёлые образы / serverless)
   - потенциальные egress / NAT пути
   - неправильные метрики автоскейла
5. Dev-режим максимально **зеркалит prod-ограничения** API (CORS / лимиты payload / таймауты), чтобы не ловить проблемы “только в проде”.

---

# 1) Сборка плана прогона (тест + бюджет + SLO)

6. В TestParamsPanel выбираем цель: «проверить, **потянет ли** и сколько стоит».
7. Задаём фазы (warmup / main / cooldown), целевые SLO (latency p95 / p99, error-rate) и бюджетные ограждения (total cap / hourly cap / stop on exceed).
8. Канон длительности и авто-стопа:
   - если **Duration ON**: `warmup_s + cooldown_s < duration_s`
   - авто-стоп планируется так, чтобы успеть выполнить cooldown:
     - `t = started_at + (duration - cooldown)` → `stop(drain, cooldown)`
     - если `cooldown = 0` → `stop(immediate)` в `t = started_at + duration`
   - при ручном End доступны `immediate` или `drain(cooldown_s)`
9. Платформа строит **стоимостную проекцию** (compute / DB / egress / logging) и показывает ожидаемую цену за час и $/RPS ещё до старта прогона.

---

# 2) Подготовка облачного окружения

10. Платформа готовит или проверяет рабочую среду в выбранном облаке: кластер воркеров нагрузки (например, EKS / managed K8s), приватные маршруты, VPC endpoints / PrivateLink.
11. Проверяется **co-location** «болтливых» узлов и БД (в одной AZ), при необходимости предлагается read-replica или перенос, чтобы не платить за меж-AZ.
12. Включается или проверяется экспорт телеметрии: OTEL collector, метрики и логи «внутри периметра», без лишнего egress.

---

# 3) Прогрев и предотвращение хвостов

13. Перед стартом выполняется **прогрев**:
   - CDN: прогрев популярных путей, настройка cache keys / TTL / Origin Shield
   - сеть: keep-alive / HTTP2 / TLS1.3 на gateway, прогрев connection pools
   - контейнеры: pre-pull / image cache / уменьшение размера образов
   - serverless: при необходимости краткосрочные provisioned capacity / минимальные инстансы только на окно теста

---

# 4) Старт прогона

14. По нажатию **Start** платформа создаёт прогон и запускает оркестрацию:
   - claim `queued → running`
   - enqueue job в очередь исполнения
   - запуск генераторов нагрузки
   - фазы `warmup → main → cooldown` по плану
15. Защита от “зомби”-прогонов:
   - если можем доказать, что job в очереди есть (dedupe / probe), продолжаем
   - если Redis доступен и подтверждает, что job **нет**, а ошибка enqueue была неопределённой, переводим прогон в **канонический terminal failure outcome** по серверной логике, не ждём reaper
16. Live-метрики и события идут по **SSE v1**: throughput, error-rate, p50 / p95 / p99, CPU / Mem, лаг очередей, init / pull, GC pauses и т.д.
17. SSOT-правило:
   - `test_runs` — **SSOT по run state**: статус, stop-поля, тайминги, `elapsed_ms`, progress, компактные KPI snapshot values
   - `test_metrics` — **SSOT по timeseries**
   - `test_run_events` — **SSOT по UI event feed / timeline**
   - `test_events` — structured tech/debug logs only, не канон для UI timeline
18. Источник фаз (приоритет):
   - `results.meta.phases_effective`
   - `run.config.__meta.phase_plan`
   - `stream phase series`, when available
19. ResultsPanel:
   - Live: X-domain строится по фактическим данным, фазы не должны «сжимать» домен
   - Finished: X-domain фиксируется по `plannedDomain`
   - таймер: server `elapsed_ms` имеет приоритет; в terminal fallback — `ended_at - started_at`
   - легенда фаз показывается только на Throughput; `ReferenceArea` располагается за линиями
20. Advisor в реальном времени подсвечивает проблемы и рекомендации из блоков 0–7.

---

# 5) Онлайн-коррекции во время прогона (безопасные)

21. Если видим «залипание» очереди, предлагаем переключить HPA / KEDA на **lag / backlog per worker**, уменьшить шаг апскейла и cooldown.
22. Если всплывают cold-starts, включаем точечные меры: SnapStart / прогрев, уменьшение образа, ускорение pull.
23. Если фиксируем избыточные connection pools, ограничиваем concurrency, предлагаем proxy (RDS Proxy / pgbouncer).
24. Если появляется неожиданный egress / NAT, рекомендуем мгновенно подключить VPCE / PrivateLink и показываем «дорогие» рёбра на Canvas.

---

# 6) Контроль бюджета и стоп-условий

25. Параллельно работает **стоимостной телеметр**: фактический $/hour, $/RPS, доля egress / NAT.
26. При достижении бюджетного порога (hourly cap / total cap) выполняется мягкий **auto-drain** и остановка прогона с сохранением результатов.
27. **Budget guard** и **Duration auto-stop** работают независимо, но обе линии остановки используют каноническую stop-модель: `immediate` или `drain(cooldown)`.

---

# 7) Пост-анализ и «одно-кликовые» фиксы

28. После завершения показывается **сводка**:
   - где переплата (compute / DB / egress)
   - где нарушены SLO
   - где хвосты p99 и почему
29. Advisor формирует **набор действий** по каждому блоку:
   - **(1 Перепровиз)**: уменьшить requests / limits / размер нод; снизить PIOPS / throughput; перестроить provisioned capacity по расписанию; консолидировать ALB / CDN
   - **(2 Хвосты p95/p99, cold-starts)**: оптимизация образов, прогрев, keep-alive / TLS1.3, GC tuning, hedged requests, лимиты concurrency к БД
   - **(3 Автоскейл / очереди)**: переключить метрику на backlog, настроить шаги и окна; rebalance partitions; включить batching / compression; retries с backoff + jitter
   - **(4 Egress / NAT)**: добавить VPCE / PrivateLink; co-locate «болтливые» сервисы и БД; поднять CDN hit ratio; локализовать логи и трейсы
   - **(5 Дрейф конфигураций)**: вернуть SG / ACL / LB / DB параметры в desired state; включить GitOps / OPA / Kyverno
   - **(6 Финпредсказуемость)**: завести $/endpoint, довести tags coverage до 90%+, предложить RI / SP / CUD, выставить бюджеты и forecast
   - **(7 Док-след)**: синхронизировать BPMN / UML с фактическими ресурсами, проставить PII-метки, привязать runbooks к SLO
30. Напротив каждого пункта доступна кнопка **Apply**:
   - платформа готовит PR / change-set / patch (IaC / Helm / YAML / `component.settings` / `connection.params`)
   - никаких “тихих изменений”: только reviewable и audit-friendly изменения
   - Apply никогда не пишет prod-конфиг напрямую

---

# 8) Верификация (контрольный прогон)

31. По кнопке **Rerun** выполняется короткий контрольный Cloud-прогон с предложенными исправлениями.
32. Сравниваются значения **до / после**:
   - утилизация ↑
   - p95 / p99 ↓
   - $/hour и egress ↓
   - очередь разгребается быстрее
   - дрифтов и нарушений политик — 0

---

# 9) Документация и фиксация знаний

33. Платформа обновляет артефакты знаний:
   - диаграмма ↔ ресурсы 1:1
   - SLO и runbooks привязаны к компонентам
   - cost drivers и `$ / endpoint` сохранены
   - результаты контрольных прогонов зафиксированы
34. Включаются **Drift Guard** и периодический rightsizing cycle, чтобы изменения не «расползались», а достигнутая экономия не откатывалась.