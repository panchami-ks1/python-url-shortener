# Python URL Shortener

A backend URL-shortening service built with **FastAPI**, **PostgreSQL**, and **Redis**, complete with JWT authentication, cache-first redirection, Alembic migrations, automated testing, AWS CloudFormation Infrastructure as Code (ECS Fargate, RDS, ElastiCache, ALB), and a 4-stage GitHub Actions CI/CD pipeline.

---

## Key Features

- **Authentication & Ownership:** User registration and OAuth2 password login with `bcrypt` password hashing and HS256 JWT bearer tokens. Users can list and delete only their own shortened URLs.
- **URL Management:** Generate random short codes or custom aliases (1–6 characters) with configurable expiration timestamps (defaults to 1 hour).
- **Cache-First Redirection:** `GET /{short_code}` checks Redis (`url:{short_code}`) first for low-latency `307 Temporary Redirect` responses; on cache miss, falls back to PostgreSQL, verifies active/expiration state (`404` / `410 Gone`), and populates Redis with a dynamic TTL capped at 24 hours (`min(86400, remaining_seconds)`).
- **Layered Architecture & DI:** Clean separation across `api/`, `services/`, `db/`, `cache/`, and `core/`, leveraging FastAPI dependency injection (`get_db`, `get_redis`, `get_current_user`) for testability.
- **Database Migrations:** Schema evolution managed with Alembic (`alembic/versions/`).
- **Observability:** Custom request-logging middleware capturing method, path, status code, and latency, plus a centralized unhandled-exception handler.
- **Cloud-Native Deployment & CI/CD:** Modular AWS CloudFormation templates (`aws-deploy/`) and an automated GitHub Actions pipeline (`.github/workflows/deploy.yml`) with manual approval gates.

---

## Architecture

```mermaid
flowchart LR
    Client["Client"] --> ALB["Application Load Balancer"]
    ALB --> API["FastAPI Service (ECS Fargate / Docker)"]
    API -->|"1. Cache Lookup (url:{code})"| Redis[("Redis / ElastiCache")]
    API -->|"2. Fallback & CRUD"| Postgres[("PostgreSQL / RDS")]
    API --> Logs["Stdout / CloudWatch Logs"]
```

### AWS Deployment Topology
Infrastructure is split into three CloudFormation stacks under [`aws-deploy/`](./aws-deploy/README.md):
1. **`vpc.yml`** — VPC (`10.0.0.0/16`), 2 public subnets, 2 isolated private subnets, Internet Gateway, and ECR repository (with `ScanOnPush` and image lifecycle policy).
2. **`database.yml`** — Amazon RDS (PostgreSQL 15) and Amazon ElastiCache (Redis 7.0) deployed in private subnets.
3. **`ecs-service.yml`** — Application Load Balancer, ECS Fargate service (256 CPU / 512 MiB RAM), Container Insights, CloudWatch Logs (7-day retention), and least-privilege security-group chaining.

See [`aws-deploy/README.md`](./aws-deploy/README.md) for the full AWS deployment, GitHub Secrets, and teardown guide.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **API Framework** | FastAPI `0.104.1`, Uvicorn, Pydantic v2 (`pydantic-settings`) |
| **Database & ORM** | PostgreSQL `15`, SQLAlchemy `2.0`, Alembic `1.12`, `psycopg2-binary` |
| **Caching** | Redis `7` (`redis-py`), `fakeredis` (testing) |
| **Security** | `bcrypt`, `python-jose[cryptography]` (HS256 JWT), OAuth2 Password Flow |
| **Testing** | `pytest`, `httpx` (`TestClient`), SQLAlchemy nested-savepoint rollbacks |
| **Infrastructure & CI/CD** | Docker, Docker Compose, AWS CloudFormation (VPC, ECR, RDS, ElastiCache, ECS Fargate, ALB), GitHub Actions |

---

## Project Structure

```text
python-url-shortener/
├── app/
│   ├── api/                 # FastAPI route handlers (auth, urls, redirect) & DI deps
│   ├── cache/               # Redis client singleton & dependency provider
│   ├── core/                # Pydantic Settings config, JWT/bcrypt security, logger
│   ├── db/                  # SQLAlchemy Base, ORM models (User, URL), session setup
│   ├── services/            # Business logic & request/response schemas
│   └── main.py              # App entrypoint, CORS, timing middleware, router mounting
├── alembic/                 # Database migration environment & revision scripts
├── aws-deploy/              # CloudFormation stacks (vpc, database, ecs-service) & guide
├── tests/
│   ├── unit/                # Security unit tests (password hashing, JWT)
│   └── integration/         # Auth, URL CRUD, and redirect API tests
├── .github/workflows/       # 4-stage CI/CD pipeline (test -> infra -> build -> deploy)
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

---

## API Reference

Interactive Swagger UI is available at `http://localhost:8000/docs` (ReDoc at `/redoc`).

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Public | Register a new user (`email`, `password`) |
| `POST` | `/auth/login` | Public | Exchange form credentials (`username`, `password`) for a Bearer JWT |
| `POST` | `/api/v1/urls` | Bearer JWT | Create a short URL (`original_url`, optional `custom_alias` [1–6 chars], optional `expires_at`) |
| `GET` | `/api/v1/urls` | Bearer JWT | List all URLs owned by the authenticated user (ordered by `expires_at DESC`) |
| `DELETE` | `/api/v1/urls/{url_id}` | Bearer JWT | Delete a URL owned by the authenticated user (`403` if not owner, `404` if missing) |
| `GET` | `/{short_code}` | Public | Redirect (`307`) to the original URL (`404` if not found/inactive, `410` if expired) |

### Quick Example

```bash
# 1. Register
curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "dev@example.com", "password": "strongpassword"}'

# 2. Login (OAuth2 form-encoded)
TOKEN=$(curl -s -X POST http://localhost:8000/auth/login \
  -d "username=dev@example.com&password=strongpassword" | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")

# 3. Shorten a URL
curl -X POST http://localhost:8000/api/v1/urls \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"original_url": "https://example.com/some/long/path", "custom_alias": "demo1"}'

# 4. Follow redirect
curl -i http://localhost:8000/demo1
```

---

## Environment Variables

Configured via `app/core/config.py` (`pydantic_settings.BaseSettings`). All variables have local development defaults and should be overridden via environment variables in production.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PROJECT_NAME` | `URL Shortener` | FastAPI application title |
| `BASE_URL` | `http://localhost:8000` | Base URL used when constructing returned `short_url` values |
| `SECRET_KEY` | *(dev fallback)* | Secret key for signing HS256 JWT tokens (**override in production**) |
| `ALGORITHM` | `HS256` | JWT signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | JWT access token lifetime in minutes |
| `POSTGRES_SERVER` | `localhost` | PostgreSQL hostname (`db` in Docker Compose) |
| `POSTGRES_PORT` | `5432` | PostgreSQL port |
| `POSTGRES_USER` | `user` | PostgreSQL username |
| `POSTGRES_PASSWORD` | `password` | PostgreSQL password |
| `POSTGRES_DB` | `url_shortener` | PostgreSQL database name |
| `REDIS_HOST` | `localhost` | Redis hostname (`redis` in Docker Compose) |
| `REDIS_PORT` | `6379` | Redis port |
| `REDIS_DB` | `0` | Redis database index |

---

## Getting Started

### Option 1: Docker Compose (Recommended)

Starts PostgreSQL 15, Redis 7, automatically runs `alembic upgrade head`, and launches the FastAPI server on port `8000`:

```bash
git clone https://github.com/panchami-ks1/python-url-shortener.git
cd python-url-shortener
docker-compose up --build -d
```

- API & Swagger docs: `http://localhost:8000/docs`
- Stop containers: `docker-compose down`

### Option 2: Local Python Development

Start only the database and cache containers, then run FastAPI locally with auto-reload:

```bash
docker-compose up -d db redis
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000 --no-access-log
```

### Database Migrations

```bash
# Generate a new migration after editing app/db/models.py
alembic revision --autogenerate -m "describe change"

# Apply migrations
alembic upgrade head
```

---

## Testing

The test suite includes unit tests (`tests/unit/`) and integration tests (`tests/integration/`). Integration tests use **SQLAlchemy nested savepoint rollbacks** against PostgreSQL so tests never pollute database state, and **`fakeredis`** to isolate cache behavior.

> **Prerequisite:** PostgreSQL must be running locally (e.g., `docker-compose up -d db`) with the configured `POSTGRES_*` credentials.

```bash
PYTHONPATH=. pytest -v tests/
```

GitHub Actions (`.github/workflows/deploy.yml`) automatically runs `pytest` against a PostgreSQL 15 service container on every pull request and push to `main`.

---

## Roadmap & Hardening Opportunities

- **Cache Invalidation on Delete:** Evict `url:{short_code}` from Redis immediately when a URL is deleted via `DELETE /api/v1/urls/{url_id}`.
- **Dedicated Health Endpoint:** Add `/health` checking PostgreSQL and Redis connectivity (currently ALB health checks target `/docs`).
- **Production Security Hardening:** Move ECS runtime secrets to AWS Secrets Manager / SSM Parameter Store, add HTTPS/ACM termination on the ALB, restrict CORS origins, and expand SSRF validation to block private IP/CIDR ranges.
- **Rate Limiting & Analytics:** Add Redis sliding-window rate limiting and asynchronous click-count analytics.
- **Auth Endpoint Cleanup:** Complete `/auth/user/me` profile endpoint and add dedicated Alembic migration job separation for multi-replica ECS deployments.
