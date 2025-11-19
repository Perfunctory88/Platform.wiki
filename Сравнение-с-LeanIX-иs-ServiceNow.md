Окей, давай в лоб, табличкой: **“Ваш проект **.

| Измерение                            | **Ваш проект**                                                                                                                                      | **SAP LeanIX**                                                                                                                                          | **ServiceNow**                                                                                                                                                   |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Главная доменная область**         | Архитектура + нагрузочные тесты + cost/perf-симуляции + будущий command-center                                                                      | Управление корпоративной архитектурой (EAM), портфель приложений, риски, ERP-трансформация ([leanix.net][1])                                            | ITSM/ITOM/HR/CSM — автоматизация сервисных процессов и тикетов (Now Platform) ([ServiceNow][2])                                                                  |
| **Уровень “что это делает”**         | “Лаборатория архитектуры”: описать → прогнать под нагрузкой → померить → посчитать стоимость → сравнить варианты                                    | “Голова архитектора”: инвентаризация приложений, связей, технологий, рисков, дорожных карт трансформации ([SAP][3])                                     | “Операционный OS”: все заявки/инциденты/HR-кейсы/согласования гоняются через workflow-движок ([FROX][4])                                                         |
| **Модель данных (ядро)**             | Компоненты/сервисы на canvas (Business/App/Tech слои), соединения, профили стоимости, сценарии прогонов, метрики, события                           | Fact Sheets: Application, Business Capability, IT Component, Interface, Project и связи между ними (EA-метамодель) ([leanix.net][5])                    | Таблицы заявок/кейсов, CMDB (configuration items), пользователи, группы, каталоги услуг, задачи, workflow-записи ([ServiceNow][2])                               |
| **Runtime / выполнение**             | Есть реальный runtime: TestRuns (queued/running/...), фазы warmup/main/cooldown, SSE-стрим метрик, auto-stop по времени/бюджету                     | Runtime почти нет: LeanIX не запускает нагрузку, а описывает состояние и планы изменений; максимум — опросы/интеграции и отчёты ([devopsdigest.com][6]) | Есть runtime **процессов**: оркестрация workflow (тикет → approvals → tasks), но не нагрузочного тестирования архитектуры ([ServiceNow][7])                      |
| **Метрики и аналитика**              | Время, throughput, p95/p99, error rate, cost per run / per scenario, сравнение архитектур по SLA+деньгам                                            | Портфельные метрики: количество приложений, риски, зрелость, дубли, coverage бизнес-возможностей, EoL-риски технологий ([SAP][3])                       | SLA по тикетам, время реакции/решения, загрузка команд, HR-SLAs, CSAT/NPS и т.п. ([ServiceNow][2])                                                               |
| **Типичный пользователь/покупатель** | Head of Architecture / CTO / SRE / FinOps, R&D-команды, которые хотят “пощупать” архитектуру под нагрузкой                                          | Enterprise Architect, CIO, команда трансформации, особенно в SAP-клиентах (S/4HANA, Signavio и т.д.) ([leanix.net][5])                                  | CIO, Head of IT Operations, HR Director, Customer Service Director — все, кто отвечает за сервис-процессы и “тикетные фабрики” ([techtarget.com][8])             |
| **Интеграции (фокус)**               | Cloud-провайдеры, CI/CD, observability, billing; в перспективе — CMDB/ITSM как источники факта                                                      | Системы учёта/CMDB, SAP Signavio, DevOps/CMDB, источники каталогов приложений и технологий; есть коннектор к ServiceNow ([devopsdigest.com][6])         | IT-мониторинг, CMDB, AD/IdP, почта, HR-системы, телефония/чат, прочие бизнес-системы как источники заявок и событий ([itsmgroup.com][9])                         |
| **Money-модель**                     | (План) подписка за рабочие места/проекты/объём прогонов; сильный упор на value “минус X% к счёту и рискам”                                          | Подписка SaaS с учётом **количества приложений** (users часто не лимитируются) ([leanix.net][5])                                                        | Подписка SaaS, лицензии по пользователям и модулям (ITSM, ITOM, HRSD, CSM и т.д.), энтерпрайз-чеки ([TechRadar][10])                                             |
| **Где вы пересекаетесь**             | —                                                                                                                                                   | Общий язык архитектуры: приложения, capabilities, техкомпоненты, дорожные карты                                                                         | Общий язык сервисов и инцидентов: вы в будущем можете читать их CMDB/тикеты как сигнал “что реально болит”                                                       |
| **Как стоять рядом, а не вместо**    | Базовый сценарий: импорт EA-карты из LeanIX/CMDB/ServiceNow → запуск нагрузочных/стоимостных прогонов → выдача рекомендаций и сценариев оптимизации | Использовать LeanIX как “source of truth” по архитектуре, ваш продукт — как **лаборатория и симулятор** поверх этих данных                              | Использовать ServiceNow как “процессный хаб”: тикеты, изменения, инциденты → у вас показывать “как предложенные изменения скажутся на SLA/стоимости при прогоне” |

---

### Что из этого вытекает по позиционированию

* **Вы не конкурируете лоб в лоб** ни с LeanIX, ни с ServiceNow.
* В нормальной крупной компании вполне может жить связка:

  > ServiceNow — “все процессы и заявки”
  > LeanIX — “карта архитектуры и портфель приложений”
  > **Ваш продукт** — “арх-лаборатория и command center: тесты, симуляции, деньги, риск-сценарии”

Если хочешь, дальше могу:

* набросать **слайд для питча** “Как мы дополняем LeanIX и ServiceNow в ландшафте корпорации”,
* или **конкретные интеграционные сценарии**: какие данные тянуть из LeanIX, что забирать из ServiceNow и как это выглядит в вашей UI.

[1]: https://www.leanix.net/en/?utm_source=chatgpt.com "SAP LeanIX | Enterprise Architecture Transformation"
[2]: https://www.servicenow.com/products/itsm.html?utm_source=chatgpt.com "IT Service Management (ITSM)"
[3]: https://www.sap.com/latinamerica/products/business-transformation-management/leanix-solutions.html?utm_source=chatgpt.com "SAP LeanIX solutions"
[4]: https://www.frox.ch/en/newsroom/blog-articles/what-is-servicenow/?utm_source=chatgpt.com "An introduction to ServiceNow: The platform at a glance"
[5]: https://www.leanix.net/en/enterprise-architecture?utm_source=chatgpt.com "Transform Your Business with LeanIX Enterprise Architecture"
[6]: https://www.devopsdigest.com/leanix-enterprise-architecture-management-now-available-on-sap-store?utm_source=chatgpt.com "LeanIX Enterprise Architecture Management Now ..."
[7]: https://www.servicenow.com/docs/?utm_source=chatgpt.com "Product Documentation"
[8]: https://www.techtarget.com/searchitoperations/definition/ServiceNow?utm_source=chatgpt.com "What is ServiceNow and what does it do?"
[9]: https://www.itsmgroup.com/en/servicenow/now-platform?srsltid=AfmBOopFZ38n_1r9u6Qg6KvAB4g4cu1-8ZZNFyNSV3XC3VzOysEWYUp8&utm_source=chatgpt.com "ServiceNow® Now Platform"
[10]: https://www.techradar.com/best/best-itsm-tools?utm_source=chatgpt.com "Best ITSM tool of 2025"
