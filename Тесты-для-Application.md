## 1) Финансово-материальные (9)

| Тест | KPI/метрики | Что считаем в $ | Режимы | MVP |
|---|---|---|---|---|
| Checkout / API Golden Path E2E | % успешных сквозных проходов; regression count | Lost sales = Δуспеха × трафик × AOV × GM% | Cloud / AI / Hybrid | Да |
| Load / Soak / Spike | p50/p95/p99, error-rate, деградации на soak | Revenue uplift/loss (эластичность конверсии от p95/ошибок) | Cloud / AI / Hybrid | Да |
| Backpressure & DLQ (очереди/стримы) | DLQ-rate, backlog, catch-up-time | Lost sales + SLA-штрафы (если есть) | Cloud / AI / Hybrid | Да |
| Retry/Timeout/Circuit-Breaker | ретраи/сек, timeouts, breaker trips | Cost saving (облако) − Lost sales от неверных таймаутов | Cloud / AI / Hybrid | Да |
| Idempotency & Exactly-Once | дубли, повторная обработка, побочные эффекты | −chargeback/refund fees − $support + удержание (NPS→$) | Cloud / Hybrid | Да |
| Consistency Window & Read-Your-Writes | лаг витрин/проекций, RYW % | Lost sales/штрафы (овербукинг/стейл-данные) | Cloud / AI / Hybrid | Да |
| DB Migrations Under Load | блокировки, p95 деградации, откаты | Downtime cost (мин × заказы/мин × AOV × GM%) | Cloud | Да |
| Webhooks Delivery & Signature | delivery %, задержка, валидация подписи | Потери/задержки выплат и статусов: Lost sales/churn | Cloud | Да |
| Graceful Degradation & Fallbacks | доля деградированных, core SLO при отказе партнёра | Сохранённая выручка во время инцидентов (Lost sales↓) | Cloud / AI / Hybrid | Да |

## 2) Нефинансовые, но критичные (12)

| Тест | Цель / почему критично | KPI/метрики | Режимы | MVP |
|---|---|---|---|---|
| Chaos: Latency/Loss Injection | Устойчивость к сетевым сбоям | p95 при инъекциях, error-rate, время восстановления | Cloud / Hybrid | Да |
| Rate-Limit & Throttling Correctness | Защита от абьюза без «ложных» блокировок | соблюдение лимитов, 429 для легитимных (≤0.1%) | Cloud / AI / Hybrid | Да |
| AuthN/AuthZ Matrix (RBAC/ABAC) | Нет лишних доступов/эскалаций | матрица «роль×операция», 401/403 кейсы | Cloud | Да |
| OWASP Baseline (динамика) | Базовая безопасность приложений | критические уязвимости = 0 | Cloud | Да |
| File Upload & Attachment Safety | Безопасная работа с файлами | блок вредоносных = 100%, утечек метаданных = 0 | Cloud | Next |
| PII Redaction & Logging Hygiene | Приватность, отсутствие утечек | утечки PII/секретов = 0; корректная маскировка | Cloud / Hybrid | Да |
| API Versioning & Backward Compatibility (CDCT) | Совместимость клиентов при апгрейдах | breaking changes = 0; pass % по контрактам | Cloud / AI | Да |
| Pagination / Filtering / Sorting | Корректность «читалок» на объёмах | пропуски/дубли = 0; стабильность курсоров | Cloud | Да |
| Observability Propagation (Trace/Log Correlation) | Корреляция для расследований | покрытие трассировки ≥90–95% ключевых путей | Cloud / Hybrid | Да |
| SLO Budget Decomposition (вклады) | Понимание, кто «ест» SLO | вклад сервиса в p95/error-budget, burn-rate | Cloud / AI | Да |
| Feature Flags Rollout Guardrails | Безопасные включения фич | Δ ключевых метрик ≤ 5–10%, авт. откат | Cloud | Next |
| Canary / Blue-Green Release Safety | Безопасность релизов | Δ(p95), error-rate канарейки vs базы, триггеры отката | Cloud | Next |
