# North Star: «AWS-уровень» по ядру + вертикальные преимущества для медицины

**Паритет по ядру (IaaS/PaaS):**

* **Compute:** ВМ + управляемый Kubernetes; автоскейл, спот/преэмптибл, GPU/CPU пулы.
* **Storage:** Object (S3-совместимый), Block (EBS-класс), File (EFS-класс).
* **Network:** VPC, субсети/AZ, NAT, LB (L7/L4), приватные endpoints (аналог PrivateLink), межсети, WAF/Shield-класс.
* **Data & Queue:** Managed PostgreSQL/ClickHouse, Kafka/SQS/SNS-класс.
* **Serverless:** функции/краткоживущие задачи (cron/flows).
* **Security:** IAM (RBAC/ABAC), KMS/HSM (BYOK), Secrets, Audit Trails.
* **Obs/FinOps:** логинг/трейсинг/метрики (OTel), бюджеты, прогноз, юнит-экономика.

**Наши дифференциаторы для медицины:**

* **HIPAA-by-design:** BAA out-of-the-box, список «HIPAA-eligible» сервисов, строгие логи/audit-evidence.
* **Egress-fair:** прозрачные скидки/пулы для медицинских обменов; приватные маршруты к HIE/clearinghouses.
* **Healthcare data plane:** DICOM-оптимизированная объектка, FHIR/HL7 коннекторы, де-идентификация/PII-фильтры.
* **Confidential/sovereign:** конфиденциальные ВМ (SEV-SNP/TDX), BYOK/HSM (FIPS 140-2), изоляция тенантов на уровне узлов/сетей.
* **Вшитая платформа архитектуры/ИИ-тестов:** «one-click» perf/стоимость → патчи; это то, чего нет у гиперскейлеров в коробке.

---

# Фазы вывода (реалистично) — до паритета по ядру

## Phase 0 (0–6 мес): «ядро для пилотов» в США

* **Регионы/AZ:** 1 регион (US-East), 2 AZ уровня Tier III, независимые фиды/сетевые домены.
* **Сервисы v1:** Compute-VM, K8s-Managed, Object Storage (S3 API), VPC/NAT/LB, IAM/KMS/Secrets, Managed Postgres, Observability (OTel), Audit Trails.
* **Комплаенс:** BAA, SOC 2 Type I подготовка, HIPAA controls мэппинг, шифрование в покое/транзите, журналирование доступа.
* **Медицина-фокус:** BAA-процедуры, DICOM-friendly пресеты, FHIR шлюз (ingress/egress), evidence-locker.
* **Интеграция:** Private endpoints к нашему контрол-плейну и «туннели» в контуры клиентов.
* **Цель:** первые провайдеры/пэйеры на пилотных нагрузках (PACS offload, FHIR API, claims batch, аналитика).

## Phase 1 (6–12 мес): расширение и «больницы-готово»

* **Регионы:** + US-Central или US-West; multi-region snapshot/backup.
* **Сервисы v2:** Block/File, Serverless, Managed Kafka, очереди/уведомления, CDN/Origin Shield, Lake (S3+Parquet+SQL), ClickHouse-класс аналитики.
* **Безопасность:** SOC 2 Type II, ISO 27001, HITRUST старт; BYOK/HSM, сетевые политики Zero-Trust.
* **Healthcare-линки:** приватные пиры к крупным HIE/QHIN/clearinghouses (TEFCA-совместимая топология).
* **Цель:** регулярные прод-нагрузки non-patient-facing + вспомогательные высокие SLO API.

## Phase 2 (12–24 мес): «AWS-класс ядра» + AI/HPC для медицины

* **Регионы:** East/Central/West (3 региона), ≥2 AZ каждый; кросс-регионные RPO/RTO.
* **Сервисы v3:** GPU-кластер (HPC/имиджинг/LLM), Event-mesh, data-warehouse-класс, WAF/Shield-класс DDoS, Data Loss Prevention.
* **Комплаенс:** HITRUST, SOC2 II в динамике, HIPAA-eligible сервис-лист расширен; 21 CFR Part 11 (для фармы) — по очереди.
* **Цель:** высоконагруженные клинические интеграции (FHIR/HL7), имиджинг-архивы, ИИ-инференс рядом с данными.

---

# Каталог «паритет → когда»

| AWS-аналог                 | Наш сервис (код-нейм)                    | Фаза |
| -------------------------- | ---------------------------------------- | ---- |
| EC2                        | **Nova VM**                              | P0   |
| EKS                        | **Astra K8s**                            | P0   |
| S3                         | **Aqua Object**                          | P0   |
| VPC/PrivateLink/NAT/LB     | **Atlas Net**                            | P0   |
| IAM/KMS/Secrets/CloudTrail | **Aegis IAM/KMS/Trail**                  | P0   |
| RDS Postgres               | **Helios PG**                            | P0   |
| CloudWatch/OTel            | **Spectra Obs**                          | P0   |
| EBS/EFS                    | **Orion Block/File**                     | P1   |
| Lambda                     | **Flux Functions**                       | P1   |
| MSK/SQS/SNS                | **Kafka (managed)/Queues/Topics**        | P1   |
| CloudFront                 | **Edge CDN**                             | P1   |
| Lake/Athena                | **Aqua Lake + SQL**                      | P1   |
| WAF/Shield                 | **Sentinel WAF/DDoS**                    | P2   |
| EMR/Glue/Redshift-класс    | **Forge/Stream/Warehouse**               | P2   |
| Bedrock-класс              | **MedicAI (LLM PaaS, on-prem-friendly)** | P2   |

*(Названия — рабочие, для питча.)*

---

# Комплаенс и безопасность (для госпиталей/пэйеров США)

* **HIPAA**: BAA, список HIPAA-eligible сервисов, PHI segregation, шифрование (AES-256, TLS 1.3), **полные audit-трейсы** и удержание.
* **SOC 2**: Type I (P0), **Type II** (P1) — встроенные контроли, автоматизированный evidence locker.
* **HITRUST CSF**: старт в P1 (risk-based scope).
* **Ключи/секреты**: **BYOK/HSM**, FIPS 140-2 validated мод.
* **Изоляция**: тенант-изолированные VPC/AZ, опции **Confidential Compute** (SEV-SNP/TDX).
* **BCR/DR**: много-AZ by default, параметризуемые RPO/RTO, регулярные DR-дрили.
* **DLP/PII**: маскирование логов/трасс, запрет egress по политикам, импорт GRC/SIEM событий.

---

# Почему мы выиграем у гиперскейлеров в здравоохранении

* **Регулируемые-first**: BAA, картины потоков PHI, отчётность для CAB, «кнопка Apply» → меньше проектного трения.
* **Справедливая сеть**: healthcare-peerинг и egress-политики → **ниже счета там, где AWS «щиплет»**.
* **Архитектура→SLA→$**: наша платформа «сверху» облака: моделируй → прогони → получи $/route → применяй патчи — **actionable**, не просто ресурсы.
* **Конфиденциальность и on-prem-ИИ**: инференс рядом с данными, без выноса PHI; «суверенные» раскладки (colo/edge) под сеть провайдера.

---

# Go-to-Market (US healthcare)

* **Workloads-клинья:** FHIR API/PA, claims batch, PACS offload/архив, аналитика Parquet/ClickHouse, secure messaging, интеграции HL7.
* **Кому продаём:** IDN/госпитальные сети, пэйеры, ISV-вендоры (adjunct к EHR).
* **Модели:** BAA-включено, плоские прайсы region-локально, **egress-friendly**; миграция «одной кнопкой» с AWS/YC (импорт IaC, эквиваленты сервисов).
* **Партнёры:** colo/optic (для приватных пирингов), интеграторы healthcare IT, HIE/QHIN операторы.

---

# Ценообразование (набросок)

* **Compute (VM/K8s):** vCPU-час/GB-час ниже/сопоставимо AWS, **дешевле egress внутри healthcare-пиров**.
* **Storage:** объектка с «DICOM-интенсивными» классами; block/file — по дискретным тирациям IOPS/throughput.
* **Serverless/Queues:** $/invocation/$-ms и $/млн сообщений — прозрачно, без скрытых «сюрпризов» по NAT.
* **Комплаенс:** BAA включён в тариф; HITRUST/SOC evidence — без доплаты.
* **Платформа-надстройка:** входит в Pro-тариф облака или как ад-он (Advisor/FinOps/Docs).

---

# Реализм и план ресурсов

* **Мы не «копируем весь AWS за год»**. Мы **выбираем ядро** (таблица выше) и **вертикальные плюсы**, которые решают боль больниц **сегодня**, и расширяемся по дорожной карте.
* **Снижаем CAPEX** через партнёрский метал/colo + собственный контрол-плейн; по мере выручки — наращиваем собственный дата-плейн.
* **Параллельно**: продаём как облако **и** как платформа-надстройка в чужих облаках (чтобы монетизировать сразу и не ждать полной сети регионов).

---

хочешь — вставлю это в слайды: **Vision (Cloud parity)**, **Phased rollout**, **Healthcare-differentiators**, **Compliance & Security**, **Parity Map vs AWS**, **Pricing & GTM**. и перепишу монетизацию так, чтобы **наше облако** стало главным пакетом, а «BYO-Cloud» — совместимым fallback’ом.
