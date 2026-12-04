# Palm Bank — Financial Asset Transfer Eligibility and Simulation System

**Sistem de verificare și simulare a transferurilor de active financiare**

Учебный проект по дисциплине *Tehnici de proiectare a produselor software*. Автор: Smelov Eduard.

Система моделирует работу бэк-офиса брокера. Оператор рассматривает заявки на перевод денег
и ценных бумаг между счетами. Система проверяет заявку по набору правил, объясняет решение
(`ELIGIBLE` / `INELIGIBLE` со списком причин) и выполняет **условный** перевод на тестовых данных.
Реальных платежей нет; счета, клиенты и бумаги вымышлены.

## Репозитории

Проект разделён на два репозитория. Здесь они подключены как git-подмодули:

| Папка | Репозиторий | Что внутри |
|---|---|---|
| [`palm-bank-be`](https://github.com/solomonRei/palm-bank-be) | backend | Java 17, Spring Boot 3.3, многомодульный Maven: монолит, микросервисы IAM, EsPortfolio, Eligibility, Alert, модули `domain` и `messaging`, Docker Compose, UML, отчёт, Postman-коллекция |
| [`palm-bank-fe`](https://github.com/solomonRei/palm-bank-fe) | frontend | веб-консоль на React 19, Vite, TypeScript, Tailwind, TanStack; языки EN, RO, RU |

Клонировать всё сразу:

```bash
git clone --recurse-submodules https://github.com/solomonRei/palm-bank-pr.git
```

Если репозиторий уже склонирован без подмодулей:

```bash
git submodule update --init
```

## Запуск

Нужны Docker, JDK 17+ и Node 22.

```bash
cd palm-bank-be
docker compose up -d --build
./scripts/seed-stocks.sh
```

```bash
cd palm-bank-fe
npm install && npm run dev
```

- Веб-консоль: <http://localhost:5173>
- Swagger монолита: <http://localhost:8080/swagger-ui.html>
- Только монолит, без Docker: `java -jar jar/target/palm-transactions.jar` (после `./mvnw package` в `palm-bank-be`)

## Паттерны проектирования

В коде 13 паттернов: 11 из каталога GoF и 2 интеграционных.

| Категория | Паттерн | Где реализован |
|---|---|---|
| Порождающие | Builder | `EligibilityResult.Builder` — результат проверки создаётся только после `build()` |
| | Factory Method | `TransferWorkflowCreator` — подкласс выбирает процессор для типа актива |
| | Prototype | `TransferTemplate.copy()` — копия шаблона перевода с `id = null` |
| Структурные | Adapter | `DemoExternalAccountAdapter` — внешний источник счетов под порт `AccountDataPort` |
| | Decorator | `AccountMetricsDecorator` — метрики вокруг любого источника счетов |
| | Facade | `TransferEligibilityFacade` — загрузка перевода, правила и событие в одном вызове |
| Поведенческие | Chain of Responsibility | `RuleHandler` — цепочка правил, `RulesConfig` связывает звенья |
| | Template Method | `RuleHandler.handle()` — фиксированный порядок шагов, правило пишет только `check()` |
| | Strategy | `SecurityEligibilityStrategy`, `CashEligibilityStrategy` — проверка по типу актива |
| | State | `OrderStatus` — граф допустимых переходов заказа |
| | Observer | `TransferEventPublisher` — история статусов и аудит пишут слушатели |
| Интеграционные | Transactional Outbox | `OutboxRelay` — сообщение пишется в БД в той же транзакции |
| | Idempotent Consumer | `InboxGuard` — повторная доставка из RabbitMQ пропускается |

Подробно: README и `docs/UML.md` в [`palm-bank-be`](https://github.com/solomonRei/palm-bank-be),
отчёт — в `docs/report/` там же.
