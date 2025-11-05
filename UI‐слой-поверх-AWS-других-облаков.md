# Почему это нужно (факты рынка)

* **Затраты в топ-проблемах.** В 2025 году **84%** компаний называют «управление облачными расходами» главной проблемой; прогнозы часто мимо — перерасходы в среднем **~17%**. ([flexera.com][1])
* **Сложность = 200+ сервисов AWS** и разные прайсы по регионам/сервисам — нормальная навигация и «сквозная» модель стоимости затруднены. ([Amazon Web Services, Inc.][2])
* **Передача данных/egress и NAT** — нетривиальные и часто «невидимые» статьи счёта: NAT Gateway берёт **$0.045/час + $0.045/ГБ**, причём ещё накладываются тарифы передачи данных; разные сервисы/регионы дают разные цены. ([Amazon Web Services, Inc.][3])
* **Kubernetes = хронический перепровиз.** По данным Datadog, **>65%** ворклоадов используют <50% запрошенных CPU/RAM; отчёты CAST AI показывают среднюю утилизацию CPU **~10–17%** и значимый «idle-cost» контейнеров. ([Datadog][4])
* **Тегирование/атрибуция.** Без дисциплины по Cost Allocation Tags и категорий часть затрат остаётся «без хозяина», что ломает chargeback/showback — именно поэтому FinOps-сообщество ставит cost allocation в фундамент практики. ([AWS Documentation][5])

---

# Чем помогает наш UI-слой (поверх AWS/YC/GCP)

1. **Канвас-топология = единая правда.**
   Визуально собираем все аккаунты/регионы/сервисы в граф: видны критические зависимости, «дорогие» цепочки, где складываются latency и $/route. Это снимает «слепые зоны» стандартной консоли AWS, которая дробит картину по сервисам. (Факт сложности — 200+ сервисов). ([Amazon Web Services, Inc.][2])

2. **Egress/NAT-карта с ценой.**
   Автоматически находим трафик через NAT/меж-AZ/в интернет, считаем его в **$/ГБ** и подсвечиваем альтернативу (VPC Endpoints/PrivateLink, колокация по AZ). Это прямо бьёт по «скрытой» строке счёта. (Фактура по NAT/egress из AWS docs). ([Amazon Web Services, Inc.][3])

3. **Cost per Route ($/req, $/RPS) — язык CFO.**
   Сшиваем счёт AWS с фактическими маршрутами (эндпоинты, очереди, БД). Появляется «сквозная» себестоимость фичи/процесса, а не только «счёт за сервис». Это то, чего обычно нет «из коробки» у провайдера — именно это и просит FinOps. ([FinOps Foundation][6])

4. **K8s-rightsizing «в один клик».**
   Детект «жира» (requests/limits ≫ usage), подсказки HPA/KEDA по **правильной метрике** (backlog/latency vs CPU), автоматические патчи манифестов. Это бьёт по самой крупной статье перерасходов — idle в кластере и завышенные запросы. (Факты Datadog/CAST AI). ([Datadog][7])

5. **Tagging-гвард и разметка ответственности.**
   Проверяем покрытие **Cost Allocation Tags**, активируем их в биллинге, выстраиваем Cost Categories/Showback/Chargeback. Ровно то, что AWS рекомендует в whitepaper’ах, но редко доведено «до зелёного». ([AWS Documentation][8])

6. **Drift-guard (конфиги ≠ рандом).**
   Политики на timeouts/retries/лимиты/LB-health/IAM/секреты; дифф IaC↔live; авто-reconcile. Снижает частоту инцидентов и «ручных ночей».

7. **CAB-пакет: цифры → решение.**
   Из прогона собираем один документ: p95/p99, пропускная, **план-факт бюджета**, egress/NAT, патчи и окна внедрения. Быстрее согласовывать изменения (ITIL/ITSM).

8. **Multi-cloud без боли.**
   Эквиваленты сервисов и «что-если» по ценам/региону; одинаковые guardrails и отчётность — меньше vendor-lock для бизнес-команд.

---

# Какой эффект ожидать (ориентиры)

* **–5…–20%** к счёту за счёт egress/NAT-фиксов, PrivateLink/VPCe, правильного скейла и прав размера инстансов/PIOPS. (Контекст: проблема затрат — #1 по Flexera’25). ([flexera.com][1])
* **$/req ↓ 10–30%** на «дорогих» маршрутах (кэш/батчинг/агрегация/колокация).
* **Снижение idle-cost в K8s.** Datadog/CAST AI показывают масштаб перерасхода; наш rightsizing бьёт именно туда (idle контейнеров, завышенные requests/limits, кластерный idle). ([Datadog][7])
* **Предсказуемость бюджета.** Flexera отмечает рост перерасходов/сложность планирования; мы даём «коридор» и стоп-условия по бюджету. ([info.flexera.com][9])

---

# Какие именно боли облака мы закрываем (и чем), по категориям

| Боль                    | Что не так в «голом» облаке                                    | Что даёт наш UI                                                                                                                  |
| ----------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Egress/NAT**          | Разные прайсы/пути, NAT $/час + $/ГБ, легко «вылететь» в счёте | Авто-карта потоков, цена per-edge, рекомендации VPCE/PrivateLink/колокации, «кнопка применить». ([Amazon Web Services, Inc.][3]) |
| **K8s-перепровиз**      | Requests/limits «на глаз», CPU/RAM недоиспользуются            | Детект «жира», HPA по lag/latency, авто-патчи и план миграции. (Datadog/CAST AI). ([Datadog][4])                                 |
| **Разорванный биллинг** | Трудно понять $ по фиче/маршруту                               | **Cost per Route** + Cost Categories/Tags, chargeback/showback. ([AWS Documentation][8])                                         |
| **Много сервисов**      | 200+ сервисов → «лес вместо деревьев»                          | Канвас: архитектура как карта; «дорогие» пути видны и кликабельны. ([Amazon Web Services, Inc.][2])                              |
| **Дрейф конфигов**      | Ручные правки, несогласованные лимиты/таймауты                 | Drift-guard + reconcile; CAB-пакет с рисками/патчами.                                                                            |
| **План-факт «гуляет»**  | Много переменных (трафик/регион/метрики скейла)                | Прогоны + стоп-порог бюджета, доверительный интервал; «cloud what-if». ([info.flexera.com][9])                                   |

---

## А если «AWS уже даёт инструменты — зачем ещё один UI»?

* **Да, даёт — но кусочно.** У AWS есть Cost Explorer/Compute Optimizer/Kubecost-интеграции и Whitepapers. Однако компании всё равно ставят «управление расходами» на 1-е место проблем **9-й год подряд** (по Flexera). Нужен **сквозной** слой: «архитектура → метрики → деньги → патч», а не набор разрозненных экранов. ([SoftwareOne][10])
* **Мы не дублируем, а склеиваем.** Тянем данные из AWS (CUR/CE/CloudWatch/OTel/K8s), смыкаем с топологией и делаем **actionable** (PR/Terraform/Helm/политики) — вместе с финансовой метрикой **$/route** и контрольными «стоп по бюджету».

---


Ниже — что именно мы собираем, где у облаков есть «слепые зоны» и как мы их гасим.


## Источники данных (официальные выгрузки)

* **AWS:** Cost & Usage Report (CUR) в S3: почасовые/подневные строки с ресурсными ID, тегами, RI/SP, ретрай ката/кредитов. Включаем опции *Include resource IDs* и *Split cost allocation data*, и берём **амортизированный** вид для RI/Savings Plans. ([[docs.aws.amazon.com](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html?utm_source=chatgpt.com)][1])
* **Azure:** Cost Management **Exports** в Azure Storage по расписанию (daily/monthly). ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports?utm_source=chatgpt.com)][2])
* **Google Cloud:** Cloud Billing **export to BigQuery** (standard/detailed), дальше SQL по детальным таблицам. ([[Google Cloud](https://cloud.google.com/billing/docs/how-to/export-data-bigquery?utm_source=chatgpt.com)][3])
* **Yandex Cloud:** периодические **экспорты детализации расходов** в Object Storage (CSV), есть готовые рецепты обработки. ([[yandex.cloud](https://yandex.cloud/en/docs/billing/operations/get-folder-report?utm_source=chatgpt.com)][4])

> Для **egress/NAT** берём прайс-логику из доков провайдеров (например, AWS NAT: $/час + $/ГБ), а фактические байты — из биллинга + сетевых метрик. ([[Amazon Web Services, Inc.](https://aws.amazon.com/vpc/pricing/?utm_source=chatgpt.com)][5])

---

## Покрытие: что именно видим «на 100%»

* **Compute/Storage/Network/Managed**: все построчные SKU из выгрузок (VM/K8s/Functions, S3/Blob/Bucket, RDS/PG, MSK/Kafka и т.п.). **RI/SP** учитываем в **амортизированном** виде, как рекомендует AWS Cost Explorer. ([[docs.aws.amazon.com](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-exploring-data.html?utm_source=chatgpt.com)][6])
* **Data transfer / NAT / PrivateLink / VPCe:** строки биллинга + карта потоков; у AWS отдельно считаются NAT-часы и GB через NAT. ([[Amazon Web Services, Inc.](https://aws.amazon.com/vpc/pricing/?utm_source=chatgpt.com)][5])
* **Теги/категории:** активируем **Cost Allocation Tags** и, где возможно, **Cost Categories** — это фундамент точной атрибуции. ([[docs.aws.amazon.com](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/cost-allocation-tags.html?utm_source=chatgpt.com)][7])

---

## Где у облаков встречаются «слепые зоны» (и как мы их закрываем)

1. **Подписка на поддержку, налоги/сборы, кредиты/рефанды.**
   Не всегда размечены на уровне ресурсов. Мы **подтягиваем их из выгрузок как отдельные line items** и раскладываем по правилам (про-рата на теги/проекты) — а остаток честно показываем как **Overhead/Unattributed**. (CUR содержит кредиты/коммиты, CE даёт амортизацию). ([[docs.aws.amazon.com](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-exploring-data.html?utm_source=chatgpt.com)][6])

2. **AWS Marketplace / внешние SaaS вне маркетплейса.**
   Marketplace — виден в выгрузках; **внешние счета** (например, сторонний мониторинг вне маркетплейса) — **импортируем отдельно** (CSV/API) и также атрибутируем правилами.

3. **BYOL/лицензии on-prem, каналы связи вне облака (MPLS/ISP).**
   Эти косты **не сидят** в отчётах провайдера — храним как **внешние расходы** и распределяем по маршрутам/проектам по матрице клав (driver-based allocation).

4. **Неполное покрытие тегами.**
   По FinOps это типовая проблема; наш **Tagging Guard** подсветит долю нетегированных строк и предложит авто-правила (по аккаунту/сервису/неймингу). ([[finops.org](https://www.finops.org/wg/cloud-cost-allocation/?utm_source=chatgpt.com)][8])

---

## Атрибуция «до маршрута» ($/route) и точность

* **Граф → деньги.** Соотносим строки биллинга с узлами/рёбрами на канвасе: сервис → эндпоинт/очередь → маршрут. Общие ресурсы (ALB/NAT/шины) делим *Split cost allocation data* (AWS) + нашими драйверами (байты/запросы/время). ([[docs.aws.amazon.com](https://docs.aws.amazon.com/cur/latest/userguide/cur-create.html?utm_source=chatgpt.com)][9])
* **Egress/NAT к рёбрам.** Сшиваем **строки DataTransfer/NAT** из биллинга с метриками байтов (Flow Logs/OTel), получаем **$/ГБ per edge** и показываем альтернативу (VPCe/PrivateLink/колокация). ([[Amazon Web Services, Inc.](https://aws.amazon.com/vpc/pricing/?utm_source=chatgpt.com)][5])
* **K8s.** Узлы/ноды → pod/workload: матчим usage (Prom/OTel) с node-костом из выгрузок; rightsizing сокращает «idle-cost» и делает $/route стабильнее.
* **RI/SP.** По умолчанию — **амортизированный** вид, чтобы $/route не «скакал» в дни покупки/ренью. ([[docs.aws.amazon.com](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-exploring-data.html?utm_source=chatgpt.com)][6])

**Контроль качества:** каждый отчёт **сверяем с инвойсом/итогом биллинга**; при расхождении >**0.5–1.0%** кладём **“Reconciliation needed”** и не даём вам «зелёную галочку» (CAB-пакет пометится пониженными доверительными интервалами).

---

## Про on-prem (RU-модель)

Мы считаем **RU_compute / RU_logs / RU_egress** и переводим в $ по вашим тарифам. Тут нет «магии провайдера», поэтому сразу показываем **допущения** (энергия/стойко-место/амортизация/ЗП). Для честности рядом — **Cloud what-if** по региональным прайсам облаков. (Методики мы уже описывали в презентации.)

---

## Ответ по сути вопроса

* **Да,** при включённых экспортах (AWS CUR, Azure Exports, GCP→BigQuery, YC→Object Storage) и активированных **Cost Allocation Tags** мы **закрываем 98–100% “облачного” чека** в разрезе сервисов/проектов/маршрутов. Остаток (support/tax/внешние счета/сырой overhead) **мы никогда не скрываем** — он виден отдельной строкой, с процентом и шагами, как его добить (теги/правила/импорт CSV). ([[docs.aws.amazon.com](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html?utm_source=chatgpt.com)][1])
* Мы считаем **$/route** и **Egress/NAT** «по факту», с ссылкой на тарифы провайдера и реальный трафик — и предлагаем “one-click” фиксы (PrivateLink/VPCe, колокация по AZ, убираем NAT-петли). ([[Amazon Web Services, Inc.](https://aws.amazon.com/vpc/pricing/?utm_source=chatgpt.com)][5])
* Перед выдачей отчёта — **обязательная сверка** с инвойсом и **доверительный интервал** (±%). Если что-то не подтянули — вы это увидите в UI и в CAB-пакете, а не «между строк».

Если хочешь, я наброшу **чек-лист включения экспорта/тегов по каждому облаку** (5 шагов на аккаунт) и **шаблоны правил** для распределения overhead, чтобы с первого месяца у нас было 99%+ покрытие.

[1]: https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html?utm_source=chatgpt.com "What are AWS Cost and Usage Reports? - AWS Data Exports"
[2]: https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports?utm_source=chatgpt.com "Tutorial - Create and manage Cost Management exports"
[3]: https://cloud.google.com/billing/docs/how-to/export-data-bigquery?utm_source=chatgpt.com "Export Cloud Billing data to BigQuery"
[4]: https://yandex.cloud/en/docs/billing/operations/get-folder-report?utm_source=chatgpt.com "Getting expense details by folder"
[5]: https://aws.amazon.com/vpc/pricing/?utm_source=chatgpt.com "Amazon VPC Pricing"
[6]: https://docs.aws.amazon.com/cost-management/latest/userguide/ce-exploring-data.html?utm_source=chatgpt.com "Exploring your data using Cost Explorer - AWS Documentation"
[7]: https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/cost-allocation-tags.html?utm_source=chatgpt.com "Cost allocation tags - Best Practices for ..."
[8]: https://www.finops.org/wg/cloud-cost-allocation/?utm_source=chatgpt.com "Cloud Cost Allocation Guide"
[9]: https://docs.aws.amazon.com/cur/latest/userguide/cur-create.html?utm_source=chatgpt.com "Creating Cost and Usage Reports - AWS Documentation"

---

## Вывод

Быть «UI для AWS/других облаков» — не про «ещё один дашборд», а про слой принятия решений: **наглядно увидеть, где рождаются хвосты и доллары; автоматически предложить исправление; и тут же применить его**. Рынок подтверждает боль (Flexera/FinOps), а метрики K8s-перепровиза (Datadog/CAST AI) показывают, где лежит быстрая экономия. Это ровно та зона, где наш UI даёт максимальную пользу.

Если хочешь, переведу это в 2–3 слайда: «Почему нужно (рынок + цифры)», «Что даём поверх AWS (карта цен/egress, $/route, rightsizing)», «Кейсы/ROI».

[1]: https://www.flexera.com/about-us/press-center/new-flexera-report-finds-84-percent-of-organizations-struggle-to-manage-cloud-spend?utm_source=chatgpt.com "New Flexera Report Finds that 84% of Organizations ..."
[2]: https://aws.amazon.com/what-is-aws/?utm_source=chatgpt.com "What is AWS? - Cloud Computing with AWS"
[3]: https://aws.amazon.com/vpc/pricing/?utm_source=chatgpt.com "Amazon VPC Pricing"
[4]: https://www.datadoghq.com/about/latest-news/press-releases/datadog-announces-2023-report-on-real-world-container-use-reveals-rise-in-serverless-containers/?utm_source=chatgpt.com "Datadog Announces 2023 Report on Real-World ..."
[5]: https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/cost-allocation-tags.html?utm_source=chatgpt.com "Cost allocation tags - Best Practices for ..."
[6]: https://www.finops.org/wg/cloud-cost-allocation/?utm_source=chatgpt.com "Cloud Cost Allocation Guide"
[7]: https://www.datadoghq.com/about/latest-news/press-releases/datadogs-state-of-cloud-costs-2024-report-finds-spending-on-gpu-instances-growing-40-as-organizations-experiment-with-ai/?utm_source=chatgpt.com "Datadog's State of Cloud Costs 2024 Report Finds ..."
[8]: https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/building-a-cost-allocation-strategy.html?utm_source=chatgpt.com "Building a cost allocation strategy"
[9]: https://info.flexera.com/CM-REPORT-State-of-the-Cloud?lead_source=Organic+Search&utm_source=chatgpt.com "2025 State of the Cloud Report"
[10]: https://www.softwareone.com/en-us/blog/articles/2025/05/14/flexera-2025-state-of-the-cloud-recap?utm_source=chatgpt.com "Making sense of multi-cloud: Flexera 2025 State of the ..."
