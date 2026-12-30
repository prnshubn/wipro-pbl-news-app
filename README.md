# NewsApp

News platform built as a Wipro project-based-learning capstone. Readers browse top, business and sports headlines, search, save favorites and read editorials; editors publish editorials; admins manage users. An Angular app talks to Spring Boot microservices through an API gateway.

## Architecture

```mermaid
flowchart LR
    UI[Angular app<br/>:4200] --> GW[API gateway<br/>:7070]
    GW --> AUTH[user-authentication]
    GW --> ADMIN[admin-service]
    GW --> US[user-service]
    GW --> UF[user-feeder]
    GW --> EV[editor-voice]
    GW --> NS[newsapp-service]
    GW --> NEWS[top / business / sports / search-news]
    NEWS --> API[(NewsAPI)]
    EUR[Eureka registry<br/>:8761] -. discovery .- GW
```

Services register with Eureka; the gateway routes by service name. Each service owns a MySQL database and verifies the same JWT.

## Services

| Service | Port | Gateway path | Role |
| ------- | ---- | ------------ | ---- |
| `eureka-server` | 8761 | | Service registry |
| `api-gateway` | 7070 | | Single entry point |
| `user-authentication` | 8080 | `/authentication/user/**` | Signup, login, logout, JWT |
| `admin-service` | 9090 | `/authentication/admin/**` | List, activate, deactivate and delete users |
| `user-service` | 8082 | `/user/interaction/**` | Likes, reports, read news and editorials |
| `user-feeder` | 8084 | `/user/feeder/**` | Favorite news and editorials |
| `editor-voice` | 9092 | `/admin/editorial/**` | Editorial CRUD and reports |
| `newsapp-service` | 7072 | `/newsapp/service/**` | Stores news and editorials, favorites |
| `top-news` | 6060 | `/api/top/**` | Top headlines from NewsAPI |
| `sports-news` | 6062 | `/api/sports/**` | Sports headlines |
| `business-news` | 6064 | `/api/business/**` | Business headlines |
| `search-news` | 6066 | `/api/search/**` | News search |

Stack: Java 17, Spring Boot 2.7, Spring Security with JWT, Spring Cloud (Eureka, Gateway), Spring Data JPA, MySQL, Angular 15.

## Layout

```
backend/    one Maven project per service
frontend/   Angular app
pom.xml     aggregator: builds every service
.env.example
```

## Setup

Requires JDK 17 (not newer: the Lombok version in Spring Boot 2.7 fails on JDK 21), Maven, Node 18+ and MySQL 8 on `localhost:3306` (user `root`, empty password; change it in each service's `application.properties`).

1. Create the databases: `User`, `UserService`, `UserFeeder`, `Editorial`, `Top_News`, `Sports_News`, `Business_News`, `Search_News`.
2. Set the secrets. Never commit them.

   ```sh
   cp .env.example .env     # fill in NEWSAPI_KEY and JWT_SECRET
   set -a; . ./.env; set +a
   ```

   - `NEWSAPI_KEY`: free key from [newsapi.org](https://newsapi.org/account).
   - `JWT_SECRET`: shared signing secret, for example `openssl rand -base64 48`.

3. Build everything:

   ```sh
   mvn -DskipTests package
   ```

4. Start the services in this order: `eureka-server`, `api-gateway`, then the rest.

   ```sh
   mvn -f backend/eureka-server spring-boot:run
   ```

5. Start the UI at <http://localhost:4200>:

   ```sh
   cd frontend && npm install && npm start
   ```

## Tests

```sh
mvn test
```

Context-loading tests need MySQL, Eureka and the environment variables above.
