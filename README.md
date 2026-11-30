# Лабораторная работа №1 — декомпозиция системы на микросервисы

**Предметная область:** краткосрочная аренда электросамокатов.  
**Вариант:** 2224. **Масштаб:** 5 млн пользователей, 5 000 RPS.

| Артефакт | Файл |
| --- | --- |
| Анализ области, bounded contexts, взаимодействия, нагрузка и риски | [Отчёт](docs/lab-01.md) |
| Каталог девяти микросервисов (сводка) | [service-catalog.md](docs/service-catalog.md) |
| Компоненты, API, данные и масштабирование девяти сервисов | [docs/services/](docs/services/) |
| HTTP-контракт Trip Service, 13 операций | [OpenAPI 3.1](docs/openapi/trip.yaml) · [описание и сценарии](docs/services/trip-service.md#3-api) |
| Событие завершения поездки для Billing | [JSON Schema TripEnded](docs/events/trip-ended.schema.json) |
| Общие соглашения API, каталог топиков Kafka и MQTT | [api-conventions.md](docs/api-conventions.md) |
| Хранение данных: почему PostgreSQL, индексы, партиционирование, шардирование, HA | [data-storage.md](docs/data-storage.md) |
| ADR-001: декомпозиция, альтернативы и последствия | [ADR-001](docs/adr/ADR-001-decomposition.md) |
| ADR-002: выбор хранилищ | [ADR-002](docs/adr/ADR-002-storage.md) |
| ADR-003: фотофиксация и хранение фото | [ADR-003](docs/adr/ADR-003-photo-evidence.md) |
| Context Map | [SVG](diagrams/rendered/context-map.svg) · [исходник](diagrams/context-map.puml) |
| C1. Контекст платформы | [SVG](diagrams/rendered/c4-context.svg) · [PlantUML](diagrams/c4-context.puml) |
| C2. Контейнеры всей платформы | [SVG](diagrams/rendered/c4-containers.svg) · [PlantUML](diagrams/c4-containers.puml) |
| C3. Компоненты 18 контейнеров | [Указатель диаграмм](docs/lab-01.md#41-архитектура-c4) · [Trip API](diagrams/rendered/services/trip/c3-trip-api.svg) · [Trip Saga Worker](diagrams/rendered/services/trip/c3-trip-saga-worker.svg) |
| C4. Устройство компонента Saga Step Executor | [SVG](diagrams/rendered/services/trip/c4-saga-step-executor.svg) · [PlantUML](diagrams/services/trip/c4-saga-step-executor.puml) |
| Контейнеры и связи по сервисам · фрагменты общей C2 | [Указатель](docs/lab-01.md#диаграммы-по-сервисам) |
| Производители, топики и потребители Kafka | [SVG](diagrams/rendered/c4-events.svg) · [PlantUML](diagrams/c4-events.puml) |
| Хранилища и Outbox CDC | [SVG](diagrams/rendered/c4-data.svg) · [PlantUML](diagrams/c4-data.puml) |
| Запуск поездки (sequence) | [SVG](diagrams/rendered/trip-start-sequence.svg) · [исходник](diagrams/trip-start-sequence.puml) |
| Завершение поездки с фото (sequence) | [SVG](diagrams/rendered/trip-finish-sequence.svg) · [исходник](diagrams/trip-finish-sequence.puml) |
| Отрендеренные SVG всех схем | [diagrams/rendered/](diagrams/rendered/) |

Основное решение — восемь bounded contexts и девять независимо развёртываемых сервисов из 18 контейнеров приложений:

- Workers каждого сервиса — отдельные контейнеры со своей C3-диаграммой.
- Разблокировка входит в сценарий поездки; команды устройству принадлежат Fleet Service.
- Телеметрия отделена от управления парком.
- Фотофиксация парковки, повреждений и фото к обжалованию штрафов выделена в Photo Service: файлы загружаются напрямую в объектное хранилище, метаданные хранятся в PostgreSQL.
- Каждый сервис владеет своими данными. Поиск строит проекцию по событиям.

«5 млн» трактуется как число зарегистрированных пользователей; 5 000 RPS — суммарный пик внешнего клиентского API. Это допущения варианта, они и остальные оценки объёмов описаны в [§1 отчёта](docs/lab-01.md#1-исходные-требования-и-допущения).
