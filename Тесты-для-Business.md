## 1) Финансово-материальные (12)

| Тест | KPI/метрики | Что считаем в $ | Режимы | MVP |
|---|---|---|---|---|
| Speed-to-Lead | % лидов с первым контактом ≤ SLA; aging; конверсия | Revenue uplift = Δконверсия × трафик × AOV × GM% | AI/Cloud/Hybrid | Да |
| Sales Funnel Health | конверсии MQL→SQL→Won; время на стадиях | Revenue uplift (устранение bottleneck) + прогноз выручки | AI/Cloud | Да |
| Multi-Channel Support Stress (ASA/FCR) | ASA, FCR, Abandon | −churn (выручка удержания) − $/тикет, +upsell | AI/Cloud/Hybrid | Да |
| WFM Conformance & Staffing Adequacy | adherence, ρ-utilization, покрытие пиков | Cost saving (labor) без потери SLA | AI/Cloud | Да |
| Backlog Burn-Down Forecast | burn-time, SLA-breach count | −штрафы, −отмены/отток (Lost sales) | AI/Cloud | Да |
| OTIF Fulfillment | OTIF%, stage-TAT | −штрафы/рефанды + повторные покупки (retention-$) | AI/Cloud/Hybrid | Да |
| Returns/RMA TAT | TAT возврата; % автообработки; причины | −опер. издержки − refunded revenue + WC benefit | AI/Cloud | Да |
| Reconciliation E2E | mismatch%, aging «подвисших» | +recaptured revenue − штрафы + WC benefit | AI/Cloud | Да |
| KYC/KYB Manual Review Queue | SLA-доля, доля ручных, backlog | +активации/оборот (GM%) − штрафы/false-pos | AI/Cloud | Да |
| Settlement Close & Cut-off | % закрытий вовремя; переносы | Working capital benefit + −штрафы | AI/Cloud | Да |
| Retail Checkout Throughput & Wait | avg wait, throughput касс | Lost sales из-за очередей (AOV×GM%×пропущенные) | AI/Cloud | Да |
| Stockout & Replenishment Lead-Time | stockout%, lead-time пополнения | Lost sales по A-SKU − сверхзатраты на экспресс-логистику | AI/Cloud | Да |

## 2) Нефинансовые, но критичные (12)

| Тест | Цель / почему критично | KPI/метрики | Режимы | MVP |
|---|---|---|---|---|
| Process Conformance (BPMN ↔ факт) | Реальный процесс соответствует эталону; меньше «левых» веток | конформность %, вариации, rework% | Cloud/AI | Да |
| SLA Adherence Heatmap (по сегментам) | Где сыпется сервис: канал/приоритет/регион | выполнение SLA по сегментам, медианы/перцентили | Cloud/Hybrid/AI | Да |
| Escalation Loop Health | Эффективность эскалаций; нет «пинг-понга» | доля эскалаций, TAT по уровням, ping-pong% | Cloud/AI | Да |
| Workforce Adherence & Shrinkage Monitor | Реальная доступность людей vs план | adherence %, shrinkage %, «дыры» покрытия | Cloud/AI | Да |
| Business Data Quality (Completeness/Accuracy/Freshness) | Качество бизнес-событий для решений/отчётности | completeness%, accuracy%, freshness SLO | Cloud | Да |
| Approval Chain Integrity & SoD | Согласования корректны, нет конфликтов ролей | соблюдение уровней, SoD-нарушения = 0 | AI/Cloud | Да |
| Customer Sentiment & Complaint Taxonomy Health | Раннее обнаружение проблем по обратной связи | CSAT/NPS тренды, complaint rate/типология | Cloud/AI | Да |
| Forecast Accuracy (Demand/Supply MAPE) | Адекватность планов спроса/ресурсов | MAPE/MAD, bias %, стабильность | AI/Cloud | Next |
| Partner/Vendor SLA Watch | Контроль внешних провайдеров процесса | % соблюдения внешних SLA, предупреждения | Cloud | Да |
| KPI Definition Consistency & Reporting Latency | Единая семантика KPI и своевременная отчётность | расхождений версий = 0; latency отчётов ≤ цели | Cloud | Да |
| Policy/Regulatory Compliance Execution (GDPR/PHI Delete, KYC trail) | Исполнение обязательных процедур | % вовремя; покрытие систем; аудит-лог полнота | Cloud/Hybrid | Да |
| Backlog Visibility & Aging Distribution | Прозрачность очередей и «залежей» | распределение aging по очередям/типам | Cloud/AI | Да |
