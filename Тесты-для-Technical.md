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


<hr>
<h2>Замечания по интеграции в модуль</h2>
<ul>
<li>
<p>Для <strong>финансовых</strong> тестов добавьте секцию <code inline="">finance_inputs</code> в конфиг запуска (AOV, GM%, тарифы, эластичности, штрафы).</p>
</li>
<li>
<p>Для <strong>критичных</strong> держим чек-листы норм и «красные» пороги; результаты идут в панель «Состояние» и в <strong>SLO-дерево</strong> как обязательные гейты перед релизами.</p>
</li>
<li>
<p>В <strong>Hybrid</strong> сценариях: технические KPI снимаем фактом (Cloud), а денежные коэффициенты (эластичность конверсии от p95, стоимость минуты простоя) — калибруем в AI по истории + подтверждаем точечными A/B/теневыми прогонами.</p>
</li>
</ul>
<p>Хочешь — упакую это в два JSON-каталога (<code inline="">technical_financial_tests.json</code> и <code inline="">technical_critical_tests.json</code>) с дефолтными полями для вашей правой нижней панели.</p></body></html><!--EndFragment-->
</body>
</html>