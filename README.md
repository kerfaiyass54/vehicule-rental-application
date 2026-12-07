# Vehicle Rental Management Platform 🚗

[![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?logo=python&logoColor=white)](https://python.org/)
[![Keycloak](https://img.shields.io/badge/Identity-Keycloak-4D4D4D?logo=keycloak&logoColor=white)](https://www.keycloak.org/)

[![My Skills](https://skillicons.dev/icons?i=java,spring,angular,ts,python,fastapi,postgres,mongodb,elasticsearch,kafka,docker,keycloak,git,github)](https://skillicons.dev)

A multi-application vehicle rental management system combining a role-aware Angular frontend, Spring Boot APIs, identity management, Python analytics/ML services, and an event-driven infrastructure. The repository includes rental operations, account synchronization, budget tracking, event analytics, vehicle suggestions, repair estimation and login-risk analysis.

---

## ✨ Platform Features

### Rental Operations
- Vehicle inventory and category management.
- Rental and booking workflows.
- Subscription and customer-facing operations.
- Repair tickets and maintenance workflows.
- Separate portals for administrators, suppliers, repairers and clients.
- REST API documentation through SpringDoc / OpenAPI.

### Identity & Security
- Keycloak-based OpenID Connect / OAuth2 authentication.
- JWT resource-server validation in Spring Boot.
- Role-aware access for Admin, Supplier, Repairer and Client.
- Dedicated account service for account operations.
- Session-related data and login analytics stored in Elasticsearch.

### Analytics & AI
- Budget history API backed by Kafka event consumption.
- Event-driven rental analytics indexed in Elasticsearch.
- Vehicle recommendations based on budget and vehicle attributes.
- Vehicle catalogue matching using text similarity.
- Repair task and shop-time estimation from a maintenance dataset.
- Password-strength classification.
- Suspicious-login classification.

## 🧠 Python Services

| Service | Responsibility | Main technologies / data |
|---|---|---|
| `budget_service` | FastAPI budget-history endpoint and Kafka consumer for budget events. | FastAPI, aiokafka, Elasticsearch async client |
| `car_rental_eda` | Consumes rental events and stores analytical data in Elasticsearch. | FastAPI, aiokafka, Elasticsearch, PostgreSQL |
| `vehicule_ai/password_check` | Classifies password strength into weak / medium / strong categories. | FastAPI, pandas, NumPy, scikit-learn, joblib |
| `vehicule_ai/repair_estimator` | Estimates repair task cost/time from ticket descriptions and maintenance records; persists estimates in Elasticsearch. | FastAPI, pandas, scikit-learn, Elasticsearch |
| `vehicule_ai/suspicious` | Scores login context for suspicious-login detection. | FastAPI, NumPy, pandas, scikit-learn, joblib |
| `vehicule_ai/vehicle_sender` | Uses a normalized vehicle catalogue and TF-IDF similarity to extract/rank vehicle matches, then publishes vehicle data to Kafka. | Python, TF-IDF, Kafka; Car Features and MSRP dataset |
| `vehicule_ai/vehicule_suggest` | On-demand vehicle suggestions based on budget and vehicle preferences. | FastAPI, PostgreSQL, Kafka |

### Dataset notes

- The repair estimator uses the public Kaggle *My Car's Maintenance Diary: Real Service Cost Data* dataset. The dataset is small, so its outputs are prototype estimates, not a substitute for inspection by a repair professional.
- The vehicle sender uses a normalized subset of Kaggle's *Car Features and MSRP* dataset. Check the original dataset's licence and attribution requirements before redistribution.
- Model predictions are estimates or review signals, not guarantees.

## 🏗️ System Architecture

```mermaid
flowchart TD
  User[Admin / Supplier / Repairer / Client] --> UI[Angular 21 frontend]
  UI --> Rental[car_rental Spring Boot API]
  UI --> Account[account_service]
  Rental --> PG[(PostgreSQL)]
  Account --> Keycloak[Keycloak]
  Rental <--> Kafka[(Kafka)]
  Account <--> Kafka
  Rental --> ES[(Elasticsearch)]
  Budget[Budget FastAPI] <--> Kafka
  EDA[Rental EDA FastAPI] <--> Kafka
  EDA --> ES

  subgraph AI[Python AI services]
    Suggest[Vehicle Suggestion]
    Sender[Vehicle Sender]
    Repair[Repair Estimator]
    Password[Password Check]
    Suspicious[Suspicious Login]
  end
  Suggest --> PG
  Suggest <--> Kafka
  Sender --> Kafka
  Repair --> ES
```

The repository contains independent services. The Compose stack does not start every application; several APIs and the Angular frontend must be started separately.

## 🧩 Java Backend Services

### `car_rental`
Main Spring Boot rental application. Java 21 / Spring Boot 3.3.4 with Spring MVC, Spring Security, OAuth2 client/resource-server support, Spring Data JPA, PostgreSQL, Spring Kafka, Elasticsearch, Keycloak Admin Client, GeoIP2 and SpringDoc.

### `account_service`
Java 21 / Spring Boot 3.3.4 account-management service. Uses Spring Security, OAuth2 resource-server support, Keycloak Admin Client, Kafka and Elasticsearch.

## 🎨 Angular Frontend

The UI lives in `vad-front-app/` and uses:

- Angular 21 and TypeScript 5.9
- Angular Material / CDK and Bootstrap 5
- Keycloak Angular and keycloak-js
- RxJS
- Chart.js and country flag icons

Run it locally:

```bash
cd vad-front-app
npm ci
npm start
```

The Angular development server normally runs at [http://localhost:4200](http://localhost:4200).

## 🗄️ Infrastructure & Ports

The root `docker-compose.yml` defines:

| Component | Host port / default | Role |
|---|---:|---|
| PostgreSQL 17 | configurable, default 5432 | Rental and Keycloak databases |
| pgAdmin | configurable | PostgreSQL administration |
| Elasticsearch 8.13 | configurable, default 9200 | Search, sessions and analytics |
| Kibana | configurable, default 5601 | Elasticsearch visualization |
| Keycloak 25 | configurable, default 8080 | Authentication and realm administration |
| Zookeeper | configurable | Kafka coordination |
| Kafka | host 9194; internal 9092 | Event streaming |
| MongoDB 7 | configurable | Document persistence |
| Mongo Express | configurable | MongoDB browser |
| Vehicle suggestion AI | 8090 | On-demand recommendations |
| Vehicle sender | 8091 | Catalogue matching / Kafka producer |
| Repair estimator | 8092 | Repair estimate API |
| Account service | 8101 | User/account API |

The Compose file currently builds and starts the database/infrastructure plus selected AI services and `account_service`. It does **not** start the main `car_rental` Spring Boot API, Angular frontend, `budget_service`, `car_rental_eda`, `password_check` or `suspicious` service. Those must be run independently.

## 🚀 Getting Started

### Prerequisites

- Java 21 and Maven
- Node.js and npm
- Python 3.10+ (check each service's requirements)
- Docker Desktop / Docker Engine with Compose
- Keycloak, PostgreSQL, Kafka and Elasticsearch (Compose can provide these)

### Configure Compose

The Compose file references a set of variables but the repository does not provide one root-level Compose `.env.example`. Create a local `.env` file with the variables referenced in `docker-compose.yml`, including PostgreSQL, Keycloak, Elasticsearch, Kibana, MongoDB, pgAdmin and exposed-port settings. Use unique local passwords and never commit the file.

Start the available stack:

```bash
docker compose up --build -d
docker compose ps
```

### Run the main backend

```bash
cd car_rental
./mvnw spring-boot:run
```

Configure the database, Keycloak, Kafka and Elasticsearch values using `car_rental/.env.example` and the application's property configuration. The main backend is configured separately from the Compose-managed account service.

### Run the account service

```bash
cd account_service
./mvnw spring-boot:run
```

Review `account_service/.env.example` and the Compose environment before starting it outside Docker.

### Run Python APIs

Use a separate virtual environment per service:

```bash
cd budget_service
python -m venv .venv
# activate the environment
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8062
```

```bash
cd car_rental_eda
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8063
```

For the AI services, follow each service's README and entry point:

- `vehicule_ai/password_check`: `python main.py`
- `vehicule_ai/repair_estimator`: `python app.py`
- `vehicule_ai/suspicious`: use its service entry point and local configuration
- `vehicule_ai/vehicle_sender`: `python app.py`
- `vehicule_ai/vehicule_suggest`: `python main.py`

### Run the frontend

```bash
cd vad-front-app
npm ci
npm start
```

## ⚙️ Configuration & Security

- Keep Keycloak client secrets, database passwords and Elasticsearch credentials outside Git.
- Use HTTPS and secure Keycloak settings outside local development.
- Restrict CORS to the deployed frontend origin.
- Secure Kafka and Elasticsearch; local Compose defaults are for development.
- Do not expose password-check or login-risk APIs as authentication authorities without additional controls and validation.
- Protect user-session and GeoIP data as sensitive operational information.
- Review model dataset licences and document training/evaluation assumptions.

## 🧪 Testing & Quality

- Java modules: `./mvnw test` or `./mvnw clean verify` within each Maven project.
- Angular: `npm test` and `npm run build` inside `vad-front-app`.
- Python: install each service's requirements and run its own tests/health checks.
- Validate Kafka event contracts with the broker and Elasticsearch before relying on analytics consumers.

## 📁 Repository Structure

```text
vehicule-rental-application/
├── car_rental/                 # Main Spring Boot rental API
├── account_service/            # Keycloak/account management
├── budget_service/             # Python budget history + Kafka
├── car_rental_eda/             # Python event-driven analytics
├── car_rental_db/              # SQL schema and seed data
├── vad-front-app/              # Angular frontend
├── vehicule_ai/
│   ├── password_check/
│   ├── repair_estimator/
│   ├── suspicious/
│   ├── vehicle_sender/
│   └── vehicule_suggest/
├── diagrams/
└── docker-compose.yml
```

## 🤝 Contributing

1. Create a branch scoped to the service being changed.
2. Keep API contracts and Kafka event schemas documented.
3. Isolate Python dependencies and model artifacts by service.
4. Add tests for authorization, business rules and data access.
5. Update Compose configuration and this README when ports or dependencies change.

---

**A modular vehicle rental ecosystem connecting operational workflows, identity, event analytics and machine-learning services.**
