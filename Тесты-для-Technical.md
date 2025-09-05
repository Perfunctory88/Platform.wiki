<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Technical — разделение тестов</h1>

<h2>1) Финансово-материальные (7)</h2>

Тест | KPI/метрики | Что считаем в $ | Режимы | MVP
-- | -- | -- | -- | --
AZ/Zone Outage (Chaos) | RTO, RPO, error-rate на пике | Downtime cost = (заказы/мин × AOV × GM%) × минуты простоя + SLA-штрафы | Cloud/Hybrid | Да
LB Throughput & p95 Step Load | p95/p99, 5xx при ступенях нагрузки | Revenue uplift через эластичность конверсии от p95 | Cloud/AI/Hybrid | Да
Autoscaling Stability / Rightsizing | время реакции, флаппинг, p95 под спайком | Cost saving (compute) − риск Lost sales при недопровизе | Cloud/AI/Hybrid | Да
Egress & Cross-Region Cost Guardrails | egress GB/ч, межрегион трафик | Cost saving (egress/x-region) по тарифам провайдера | Cloud/Hybrid | Да
CDN/Edge Cache Hit-Ratio & Warm-up | hit-ratio, TTFB до/после | Экономия egress + Revenue uplift от ускорения | Cloud/AI/Hybrid | Next
Quota & API Limit Exhaustion | срабатывания квот, % заблокированных | Предотвращённые Lost sales + экономия на лишних ретраях | Cloud/AI/Hybrid | Да
Observability Coverage & Alert MTTA | покрытие SLI/SLO, MTTA/MTTR | Δ$ = (MTTR₀−MTTR₁)×инцидентов/мес×(заказы/мин×AOV×GM%) | Cloud/Hybrid | Да


<h2>2) Нефинансовые, но критичные (12)</h2>
Тест | Цель / почему критично | KPI/метрики | Режимы | MVP
-- | -- | -- | -- | --
Reachability & Segmentation | Периметры и trust-границы без «дыр» | неразрешённых блоков = 0; неожиданных открытых путей = 0 | Cloud | Да
Public Exposure Scan | Нет случайно публичных бакетов/эндпоинтов | список public-ресурсов (risk=high/med/low) = 0 high | Cloud | Да
TLS/Certificates Compliance | Не истекают сертификаты, сильные шифры | до экспирации ≥30д; weak-ciphers=0; mTLS для внутренних | Cloud | Да
IAM Least-Privilege Lint | Нет лишних прав/опасных trust-политик | wildcards=0; внешние доверители — только allowlist | Cloud | Да
Encryption-at-* & KMS Hygiene | Секреты и данные шифруются, ключи ротируются | покрытие=100%; ротация ≤365д; лишних доступов=0 | Cloud | Да
Vulnerability & Patch Compliance | Критичные CVE не висят | Critical=0; High≤SLA (напр., ≤30д) | Cloud | Next
WAF/DDoS Protection Effectiveness | Периметр держит L3.5/L7 атаки | block-rate ≥99% (L7); аптайм ≥99.9% во время атаки | Cloud | Next
IaC Drift & Policy-as-Code | Факт=декларация; нет нарушений guardrails | drift=0; critical policy violations=0 | Cloud | Да
Network Health Baseline (Latency/Jitter/Loss/MTU) | Стабильная «погода» сети для всех путей | loss<0.1%; jitter/p95 в профиле; MTU-mismatch=0 | Cloud | Next
Time Sync & Clock Skew Audit | Нет дрейфа времени (кворум/подписи) | skew ≤50–100мс (по требованиям кластера) | Cloud | Да
Capacity Headroom & Saturation | Есть запас мощностей под пики | headroom ≥30–50% на критичных; длит. сатураций=0 | Cloud | Да
Backup & Restore Integrity | Бэкапы реально восстанавливаемы | 100% успешных restore; TTR ≤ целевое окно | Cloud | Да

</body></html><!--EndFragment-->
</body>
</html>