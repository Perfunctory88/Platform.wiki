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
