# Palm Bank — Financial Asset Transfer Eligibility and Simulation System

**Sistem de verificare și simulare a transferurilor de active financiare**

University project for the course *Tehnici de proiectare a produselor software*. Author: Smelov Eduard.

The system models the back office of a broker. An operator reviews requests to transfer cash
and securities between accounts. The system checks each request against a set of rules, explains
the decision (`ELIGIBLE` / `INELIGIBLE` with a list of reasons) and performs a **simulated**
transfer on test data. No real payments are made; accounts, clients and securities are fictional.

## Repositories

The project is split into two repositories. They are linked here as git submodules:

| Folder | Repository | Contents |
|---|---|---|
| [`palm-bank-be`](https://github.com/solomonRei/palm-bank-be) | backend | Java 17, Spring Boot 3.3, multi-module Maven: the monolith, the IAM, EsPortfolio, Eligibility and Alert microservices, the `domain` and `messaging` modules, Docker Compose, UML, the report, a Postman collection |
| [`palm-bank-fe`](https://github.com/solomonRei/palm-bank-fe) | frontend | web console built with React 19, Vite, TypeScript, Tailwind, TanStack; languages EN, RO, RU |

Clone everything at once:

```bash
git clone --recurse-submodules https://github.com/solomonRei/palm-bank-pr.git
```

If the repository is already cloned without submodules:

```bash
git submodule update --init
```

## Running

You need Docker, JDK 17+ and Node 22.

```bash
cd palm-bank-be
docker compose up -d --build
./scripts/seed-stocks.sh
```

```bash
cd palm-bank-fe
npm install && npm run dev
```

- Web console: <http://localhost:5173>
- Monolith Swagger UI: <http://localhost:8080/swagger-ui.html>
- Monolith only, without Docker: `java -jar jar/target/palm-transactions.jar` (after `./mvnw package` in `palm-bank-be`)

## Design patterns

The code uses 13 patterns: 11 from the GoF catalog and 2 integration patterns.

| Category | Pattern | Where it is implemented |
|---|---|---|
| Creational | Builder | `EligibilityResult.Builder` — a check result exists only after `build()` validates it |
| | Factory Method | `TransferWorkflowCreator` — a subclass picks the processor for the asset type |
| | Prototype | `TransferTemplate.copy()` — a copy of a transfer template with `id = null` |
| Structural | Adapter | `DemoExternalAccountAdapter` — an external account source behind the `AccountDataPort` port |
| | Decorator | `AccountMetricsDecorator` — metrics around any account source |
| | Facade | `TransferEligibilityFacade` — loading the transfer, running the rules and publishing the event in one call |
| Behavioral | Chain of Responsibility | `RuleHandler` — a chain of rules; `RulesConfig` links the handlers |
| | Template Method | `RuleHandler.handle()` — a fixed order of steps; a rule implements only `check()` |
| | Strategy | `SecurityEligibilityStrategy`, `CashEligibilityStrategy` — checks by asset type |
| | State | `OrderStatus` — the graph of allowed order transitions |
| | Observer | `TransferEventPublisher` — status history and audit are written by listeners |
| Integration | Transactional Outbox | `OutboxRelay` — the message is stored in the database in the same transaction |
| | Idempotent Consumer | `InboxGuard` — a repeated delivery from RabbitMQ is skipped |

Details: the README and `docs/UML.md` in [`palm-bank-be`](https://github.com/solomonRei/palm-bank-be);
the report is in `docs/report/` in the same repository.
