# TP3 — Microservices Architecture (Kafka, OAuth2 & JWT)

Event-driven Spring Boot 3.5 (Java 21) microservices project secured with RS256 OAuth2/JWT tokens, backed by MySQL, and synchronized asynchronously via Apache Kafka.

## Architecture & Services

| Service | Port | Description |
|---|---|---|
| **auth-service** | `9000` | Issues RS256 JWT access & refresh tokens (`/api/auth/login`, `/api/auth/refresh`) and exposes the public JWK Set at `/.well-known/jwks.json`. Automatically generates RSA 2048-bit keys on first startup. |
| **filiere-service** | `8081` | Manages academic tracks (`Filiere`) in `filiere_db` and publishes `CREATED`, `UPDATED`, and `DELETED` events to Kafka topic `faculte.filieres.v1`. |
| **etudiant-service** | `8082` | Manages students (`Etudiant`) in `etudiant_db` and consumes `faculte.filieres.v1` events to keep its local `FiliereSnapshot` projection in sync. |
| **mysql** | `3306` | MySQL 8.4 instance automatically initialized with `filiere_db`, `etudiant_db`, and user `faculte`. |
| **kafka** | `9092` | Apache Kafka 3.8 broker running in KRaft mode (no Zookeeper needed). |

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose v2+

## Quick Start (One Command)

Build and start the entire stack from the project root:

```bash
docker compose up --build
```

Run in the background (detached mode):

```bash
docker compose up --build -d
```

Stop all containers:

```bash
docker compose down
```

Stop all containers and wipe persisted MySQL data and RSA keys:

```bash
docker compose down -v
```

## Default Users

Configured in `auth-service` (`SecurityConfig`):

| Username | Password | Roles |
|---|---|---|
| `admin` | `admin123` | `ADMIN`, `USER` |
| `user` | `user123` | `USER` |

## Swagger UI & Endpoints

- **JWKS Endpoint:** `http://localhost:9000/.well-known/jwks.json`
- **Filiere Service Swagger UI:** `http://localhost:8081/swagger-ui/index.html`
- **Etudiant Service Swagger UI:** `http://localhost:8082/swagger-ui/index.html`

## End-to-End Test Walkthrough

### 1. Authenticate as `admin`

```bash
TOKEN=$(curl -s -X POST http://localhost:9000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}' | jq -r '.accessToken')
```

*(If you don't have `jq`, run the `curl` command without `| jq ...` and copy the `accessToken` value.)*

### 2. Create a `Filiere` (publishes a Kafka event)

```bash
curl -X POST http://localhost:8081/api/filieres \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code":"GL","libelle":"Genie Logiciel"}'
```

### 3. Create an `Etudiant` linked to that `Filiere`

`etudiant-service` consumes the `faculte.filieres.v1` Kafka event and stores the `FiliereSnapshot` locally:

```bash
curl -X POST http://localhost:8082/api/etudiants \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nom":"El Amrani","prenom":"Sara","cne":"P123456789","filiereId":1}'
```

### 4. Verify Students & Filieres

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8081/api/filieres
curl -H "Authorization: Bearer $TOKEN" http://localhost:8082/api/etudiants
```

## Useful Commands

```bash
# Follow logs for all services
docker compose logs -f

# Follow logs for a single service
docker compose logs -f etudiant-service

# Check container health & status
docker compose ps
```
