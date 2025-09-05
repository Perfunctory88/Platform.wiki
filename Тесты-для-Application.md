<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Application — разделение тестов</h1>
<p>Два набора:</p>
<ol>
<li>
<p><strong>Финансово-материальные</strong> — дают прямой и измеримый $-эффект.</p>
</li>
<li>
<p><strong>Нефинансовые, но критичные</strong> — формируют целостную картину состояния приложений/интеграций и управляемость.</p>
</li>
</ol>
<hr>
<h2>1) Финансово-материальные (9)</h2>

Тест | KPI/метрики | Что считаем в $ | Режимы | MVP
-- | -- | -- | -- | --
Checkout / API Golden Path E2E | % успешных сквозных проходов, Regression count | Lost sales = Δуспеха × трафик × AOV × GM% | Cloud / AI / Hybrid | Да
Load / Soak / Spike | p50/95/99, error-rate, деградации на soak | Revenue uplift/loss через эластичность конверсии от p95/ошибок | Cloud / AI / Hybrid | Да
Backpressure & DLQ (очереди/стримы) | DLQ-rate, backlog, catch-up-time | Lost sales (от задержек/отказов) + штрафы SLA (если есть) | Cloud / AI / Hybrid | Да
Retry/Timeout/Circuit-Breaker | ретраи/сек, timeouts, breaker trips | Cost saving (облако) на лишних ретраях − Lost sales от неверных таймаутов | Cloud / AI / Hybrid | Да
Idempotency & Exactly-Once | дубли, повторная обработка, побочные эффекты | −chargeback/refund fees − $support + удержание (NPS→доход) | Cloud / Hybrid | Да
Consistency Window & Read-Your-Writes | лаг витрин/проекций, RYW % | Lost sales/штрафы (овербукинг/стейл-данные) | Cloud / AI / Hybrid | Да
DB Migrations Under Load | блокировки, p95 деградации, откаты | Downtime cost во время миграций (минуты × заказы/мин × AOV × GM%) | Cloud | Да
Webhooks Delivery & Signature | delivery %, задержка, валидация подписи | Потери/задержки выплат, статусов: Lost sales/churn | Cloud | Да
Graceful Degradation & Fallbacks | доля деградированных, core SLO при отказе партнёра | Сохранённая выручка во время инцидентов (Lost sales↓) | Cloud / AI / Hybrid | Да


<html>
<body>
<!--StartFragment--><html><head></head><body>
Тест | Цель / почему критично | KPI/метрики | Режимы | MVP
-- | -- | -- | -- | --
Chaos: Latency/Loss Injection | Проверка устойчивости к сетевым сбоям | p95 при инъекциях, error-rate, время восстановления | Cloud / Hybrid | Да
Rate-Limit & Throttling Correctness | Защита от абьюза без «ложных» блокировок | соблюдение лимитов, 429-ошибки легитимных запросов | Cloud / AI / Hybrid | Да
AuthN/AuthZ Matrix (RBAC/ABAC) | Нет лишних доступов/эскалаций | матрица «роль×операция», 401/403 кейсы | Cloud | Да
OWASP Baseline (динамика) | Базовая безопасность приложений | список критичных уязвимостей = 0 | Cloud | Да
File Upload & Attachment Safety | Безопасная работа с файлами | блок вредоносного контента = 100%, утечек метаданных = 0 | Cloud | Next
PII Redaction & Logging Hygiene | Приватность, отсутствие утечек | утечки PII/секретов = 0; корректная маскировка | Cloud / Hybrid | Да
API Versioning & Backward Compatibility (CDCT) | Совместимость клиентов при апгрейдах | breaking changes = 0; pass % по контрактам | Cloud / AI | Да
Pagination / Filtering / Sorting | Корректность «читалок» на объёмах | пропуски/дубли = 0; стабильность курсоров | Cloud | Да
Observability Propagation (Trace/Log Correlation) | Корреляция трасс/логов для расследований | покрытие трассировки ≥90–95% ключевых путей | Cloud / Hybrid | Да
SLO Budget Decomposition (вклады) | Понимание, кто «ест» SLO | вклад сервиса в p95/error-budget, burn-rate | Cloud / AI | Да
Feature Flags Rollout Guardrails | Безопасные включения фич | Δ ключевых метрик ≤ 5–10%, автоматический откат | Cloud | Next
Canary / Blue-Green Release Safety | Безопасность релизов | Δ(p95), error-rate канарейки vs базы, триггеры отката | Cloud | Next

</body></html><!--EndFragment-->
</body>
</html>

<hr>
<p>Если хочешь, сделаю из этого два JSON-каталога (<code inline="">application_financial_tests.json</code> и <code inline="">application_critical_tests.json</code>) с дефолтными полями, чтобы сразу поднимать формы и расчёты в правой нижней панели.</p></body></html><!--EndFragment-->
</body>
</html>