# Assignment 13: JWT Login & Registration with Playwright E2E Tests

A FastAPI + PostgreSQL application with **JWT-based registration and login**, two
front-end pages (**register.html** and **login.html**) with client-side validation,
**Playwright** end-to-end tests for the positive and negative paths, and a
**GitHub Actions** pipeline that starts the database and server, runs every test,
and pushes a scanned Docker image to Docker Hub only when they all pass.

It builds on the earlier modules (bcrypt-hashed users, JWT tokens and BREAD
calculation routes), which all still work.

- **GitHub:** [av477/Assignment13-JWT-Login-and-Registration](https://github.com/av477/Assignment13-JWT-Login-and-Registration)
- **Docker Hub:** [av477/601_module_13-jwt_login_registration](https://hub.docker.com/r/av477/601_module_13-jwt_login_registration)
- **Reflection:** [REFLECTION.md](REFLECTION.md)

---

## Contents

- [Assignment 13 requirements](#assignment-13-requirements)
- [1. JWT login and registration routes](#1-jwt-login-and-registration-routes)
- [2. Front-end pages](#2-front-end-pages)
- [3. Playwright E2E tests](#3-playwright-e2e-tests)
- [4. CI/CD pipeline](#4-cicd-pipeline)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Running the tests](#running-the-tests)
- [Manual testing](#manual-testing)
- [Full API reference](#full-api-reference)
- [Project structure](#project-structure)
- [Tech stack](#tech-stack)
- [Docker Hub image](#docker-hub-image)
- [Troubleshooting](#troubleshooting)
- [Reflection](#reflection)

---

## Assignment 13 requirements

| Requirement | Where it is |
|---|---|
| `/register`: receives email + password, checks duplicates, hashes the password, stores the user, returns a JWT | `POST /register` in [app/main.py](app/main.py), `RegisterRequest` in [app/schemas/user.py](app/schemas/user.py) |
| `/login`: valid credentials → JWT, invalid → **401 Unauthorized** | `POST /login` in [app/main.py](app/main.py) |
| `register.html`: email, password, confirm password, client-side checks, success message / stored JWT | [app/templates/register.html](app/templates/register.html), served at `GET /register` |
| `login.html`: email, password, minimal checks, success message / stored JWT | [app/templates/login.html](app/templates/login.html), served at `GET /login` |
| Stored JWT used for authenticated requests | every page calls `GET /users/me` with `Authorization: Bearer <token>` and shows *Logged in as …* with a **Log out** button ([app/templates/base.html](app/templates/base.html)) |
| Playwright positive tests: register with valid data, login with correct credentials | [tests/e2e/test_auth_pages.py](tests/e2e/test_auth_pages.py) |
| Playwright negative tests: short password, wrong password → 401 | [tests/e2e/test_auth_pages.py](tests/e2e/test_auth_pages.py) |
| CI: start DB + server, run Playwright, push to Docker Hub only if everything passes | [.github/workflows/ci-cd.yml](.github/workflows/ci-cd.yml) |

---

## 1. JWT login and registration routes

### `POST /register`

Request body (`RegisterRequest`):

```json
{ "email": "alice@example.com", "password": "Secret123", "confirm_password": "Secret123" }
```

`confirm_password` and `username` are optional. Without a username, one is made from the
email (`jane.doe@example.com` → `jane.doe`, plus a short random suffix if it's taken).

What the server does:
1. **Validates** the input with Pydantic: a valid email, a password of at least
   8 characters with an uppercase letter, a lowercase letter and a digit (at most 72 bytes,
   bcrypt's limit), and matching passwords.
2. **Checks duplicates:** the `UNIQUE` constraints on `users.email` and `users.username`
   reject an existing account (emails are stored in lowercase, so the check ignores case).
3. **Hashes the password** with bcrypt. The plain-text password is never stored or returned.
4. **Stores the user** in PostgreSQL and **returns a JWT**, so the user is logged in immediately.

| Result | Status | Body |
|---|---|---|
| Success | **201 Created** | `Token`: `access_token`, `token_type`, `expires_in`, `user` |
| Invalid input (bad email, short or weak password, passwords don't match) | **400 Bad Request** | Pydantic error list in `detail` |
| Email or username already registered | **409 Conflict** | `{"detail": "Username or email already registered"}` |

### `POST /login`

Request body (`LoginRequest`):

```json
{ "email": "alice@example.com", "password": "Secret123" }
```

| Result | Status | Body |
|---|---|---|
| Valid credentials | **200 OK** | `Token` with a signed JWT |
| Wrong password or unknown email | **401 Unauthorized** | `{"detail": "Invalid email or password"}` |
| Missing fields | **400 Bad Request** | Pydantic error list in `detail` |

The same 401 message is used for an unknown email and a wrong password, so the response
doesn't reveal which accounts exist.

Example answer from either route:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer",
  "expires_in": 1800,
  "user": { "id": "…", "username": "alice", "email": "alice@example.com", "created_at": "…" }
}
```

**About the JWT:** it is signed with HS256 using `JWT_SECRET_KEY`, holds the user's id
(`sub`) and an expiry time (`exp`, 30 minutes by default), and is accepted by protected
routes such as `GET /users/me` as `Authorization: Bearer <token>`.

**Why 400 instead of 422:** FastAPI normally answers validation errors with 422. A custom
`RequestValidationError` handler returns **400** for `/register` and `/login`, as the
assignment asks, while every other route keeps FastAPI's 422.

---

## 2. Front-end pages

Both pages share [app/templates/base.html](app/templates/base.html) (styles, navigation and
small JavaScript helpers) with the calculator page.

### register.html: http://localhost:8000/register

- Fields: **email**, **password**, **confirm password**.
- Client-side checks before anything is sent:
  - email format
  - password at least **8** characters
  - an uppercase letter, a lowercase letter and a digit (the same rule as the server)
  - both passwords match
- A failed check shows a red error message, marks the field as invalid, and **no request
  is sent**.
- On **201** the JWT is stored in `localStorage` under `access_token` and a green
  *Registration successful!* message is shown.
- Server errors are shown as-is, for example *Username or email already registered* (409).

### login.html: http://localhost:8000/login

- Fields: **email**, **password**.
- Minimal client-side checks: a valid email format and a non-empty password.
- On **200** the JWT is stored in `localStorage` under `access_token` and a green
  *Login successful. Welcome back, …!* message is shown.
- On **401** the stored token is cleared and *Invalid email or password* is shown.

### Using the token: "Logged in as …" bar and Log out

Every page (calculator, register and login) shares the same token handling in
[app/templates/base.html](app/templates/base.html):

1. When a page loads and a JWT is in `localStorage`, it calls the protected
   **`GET /users/me`** route with the header `Authorization: Bearer <token>`.
2. **200:** the page shows *Logged in as `username` (`email`)* at the top. This also
   happens right after a successful login or registration.
3. **401** (expired, invalid or tampered token): the token is removed from
   `localStorage` and the bar is hidden, so the user has to log in again.
4. **Log out** removes the token and hides the bar. A failed login also clears any
   previously stored token.

The `authFetch()` helper adds the Bearer header to any request, so new protected
features can reuse it.

> `localStorage` keeps the example simple. Any script on the page can read it, so a
> production app would also need protection against cross-site scripting or would use
> an HttpOnly cookie instead.

---

## 3. Playwright E2E tests

[tests/e2e/test_auth_pages.py](tests/e2e/test_auth_pages.py) opens the real pages in
Chromium, fills in the form fields, clicks the buttons, and checks both what the page
shows and what the server answered. Each test registers its own unique email, so the tests
don't depend on each other.

**Positive**

| Test | What it checks |
|---|---|
| Register with valid data | the server answers **201**, *Registration successful!* is shown, and the JWT returned by the server is the one stored in `localStorage` |
| Login with correct credentials | the server answers **200**, *Login successful* is shown, and the stored JWT is accepted by `GET /users/me` |

**Negative**

| Test | What it checks |
|---|---|
| Register with a short password | the page shows *Password must be at least 8 characters*, marks the field invalid, sends **no** request, and stores no token |
| Server rejects a short password | calling `POST /register` directly (skipping the page) returns **400** for the `password` field |
| Login with a wrong password | the server answers **401**, *Invalid email or password* is shown, no token is stored |

**Token handling**

| Test | What it checks |
|---|---|
| Login uses the token | after login the page itself calls `GET /users/me` with `Authorization: Bearer <stored token>` and shows *Logged in as …* |
| Register uses the token | after registering the bar shows the new account |
| Stays logged in | after a reload, and on the calculator, register and login pages |
| Log out | the token is removed from `localStorage` and the bar stays hidden after a reload |
| Invalid stored token | `/users/me` answers 401, the page clears the token and hides the bar |
| No token | the page doesn't call `/users/me` at all |
| Failed login after a successful one | the old token is cleared and the bar is hidden |

**Extra cases:** invalid email, weak password, mismatched passwords, an already-registered
email (409 shown on the page), an unknown email at login, and an empty login form.

[tests/e2e/test_calculator_page.py](tests/e2e/test_calculator_page.py) still covers the
calculator page from earlier modules.

**How the server is started for the tests:** the session fixture in
[tests/e2e/conftest.py](tests/e2e/conftest.py) rebuilds the database with the Alembic
migrations, starts the app with uvicorn on a free port, waits for `/health`, and stops
the server after the last test.

---

## 4. CI/CD pipeline

Defined in [.github/workflows/ci-cd.yml](.github/workflows/ci-cd.yml). It runs on
**every push to any branch** and on pull requests to `main`.

**Job 1: Test**
1. Starts a **PostgreSQL 17** service container (the DB).
2. Installs the dependencies, including Playwright.
3. Runs `alembic upgrade head` and `alembic check` (the migrations must match the models).
4. Runs the unit tests, then the integration tests with a **90% coverage** minimum.
5. Installs Chromium and runs the **Playwright tests**. The test fixture starts the app with
   uvicorn (the server) against the PostgreSQL service, then tests the register, login and
   calculator pages.
6. Uploads the JUnit results and `coverage.xml` as a build artifact.

**Job 2: Build, scan and deploy** (runs only if Job 1 passes)
1. Builds the Docker image.
2. Scans it with **Trivy**. Any fixable **HIGH** or **CRITICAL** vulnerability fails the build.
3. On a push to `main`: logs in to Docker Hub and pushes the image tagged with the
   commit SHA and `latest`.

So a failing Playwright test stops the pipeline before an image is built, and nothing
is pushed to Docker Hub.

### Required repository secrets

In GitHub go to **Settings → Secrets and variables → Actions → New repository secret** and add:

| Secret | Value |
|---|---|
| `DOCKERHUB_USERNAME` | your Docker Hub username |
| `DOCKERHUB_TOKEN` | a Docker Hub access token with write access (Docker Hub → Account settings → Personal access tokens) |

---

## Getting started

### Prerequisites

- Python **3.12**
- Docker Desktop (for PostgreSQL, or for running the whole stack)
- Git

```bash
git clone https://github.com/av477/Assignment13-JWT-Login-and-Registration.git
```

```bash
cd Assignment13-JWT-Login-and-Registration
```

### Option A: run everything with Docker Compose

This starts PostgreSQL, applies the migrations, then starts the app.

```bash
docker compose up --build
```

Open:
- Register page: http://localhost:8000/register
- Login page: http://localhost:8000/login
- Calculator page: http://localhost:8000/
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

Stop it with `Ctrl+C`, then remove the containers (add `-v` to also delete the database data):

```bash
docker compose down
```

If port 5432 or 8000 is already in use, pick other ports:

```bash
DB_PORT=5434 API_PORT=8001 docker compose up --build
```

### Option B: run the app locally

1. **Create and activate a virtual environment**

   ```bash
   python -m venv .venv
   ```

   Windows (PowerShell):
   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   macOS / Linux:
   ```bash
   source .venv/bin/activate
   ```

2. **Install the dependencies** (Playwright included)

   ```bash
   python -m pip install -r requirements-e2e.txt
   ```

   ```bash
   playwright install chromium
   ```

3. **Start only the database**

   ```bash
   docker compose up -d db
   ```

4. **Create your `.env` file** from the example and set a real secret:

   ```bash
   cp .env.example .env
   ```

   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(48))"
   ```

   Paste the printed value into `JWT_SECRET_KEY` in `.env`.

5. **Apply the migrations**

   ```bash
   alembic upgrade head
   ```

6. **Start the server**

   ```bash
   uvicorn app.main:app --reload
   ```

   Then open http://127.0.0.1:8000/register.

---

## Configuration

Settings are read from environment variables or a `.env` file.

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | see `.env.example` | SQLAlchemy URL, e.g. `postgresql+psycopg2://appuser:apppassword@localhost:5432/secure_users` |
| `JWT_SECRET_KEY` | dev-only value | Key that signs login tokens. **Always set your own long random value outside development.** |
| `JWT_ALGORITHM` | `HS256` | Token signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | How long a login token is valid |

Inside Docker Compose the app reaches Postgres at host `db`. From your own computer use
`localhost`.

---

## Running the tests

The tests are grouped with pytest markers:

| Marker | Folder | Needs |
|---|---|---|
| `unit` | `tests/unit` | nothing |
| `integration` | `tests/integration` | a running PostgreSQL database |
| `e2e` | `tests/e2e` | PostgreSQL + Playwright Chromium |

> **Warning:** the integration and e2e tests drop and recreate the tables in the database
> named by `DATABASE_URL`. Never point them at a database with data you want to keep.

Start the database first with `docker compose up -d db`.

**Playwright end-to-end tests** (register, login and calculator pages)

```bash
pytest tests/e2e -m e2e -v
```

Watch the browser while the tests run:

```bash
pytest tests/e2e -m e2e --headed --slowmo 300
```

**Unit tests**

```bash
pytest tests/unit -m unit
```

**Integration tests**

```bash
pytest tests/integration -m integration --cov=app --cov-report=term-missing
```

What they cover:
- **`/register` and `/login`** ([tests/integration/test_auth_routes.py](tests/integration/test_auth_routes.py)):
  201 with a valid JWT, only a bcrypt hash stored, usernames made from emails, duplicates
  → 409, bad input → 400, mismatched passwords, wrong credentials → 401, and the token
  working on `/users/me`.
- **Earlier user routes:** `/users/register`, `/users/login`, `/users/me`, invalid and
  expired tokens.
- **Calculations:** create → retrieve → update → delete, checked in the database after
  each step.
- **Migrations:** `alembic upgrade head` builds a schema that matches the models.

**Everything with the same coverage gate as CI**

```bash
pytest tests/unit tests/integration --cov=app --cov-fail-under=90
```

---

## Manual testing

### In the browser

1. Start the app (Option A or B).
2. Open **http://localhost:8000/register**.
3. Try a short password such as `abc`: the page shows an error and nothing is sent.
4. Register with a valid email and a password like `Secret123`: *Registration successful!*
5. Open **http://localhost:8000/login** and log in with a wrong password:
   *Invalid email or password*.
6. Log in with the right password: *Login successful*, and *Logged in as …* appears at
   the top. It stays there when you reload or open the calculator page.
7. Check the token in DevTools → **Application → Local Storage → `access_token`**. In the
   **Network** tab, the `users/me` request carries `Authorization: Bearer …`.
8. Click **Log out**: the bar disappears and `access_token` is removed.

### With Swagger UI (http://localhost:8000/docs)

1. `POST /register` → *Try it out* → send an email and password → **201** with an `access_token`.
2. Send the same email again → **409**. Send a 3-character password → **400**.
3. `POST /login` with the same details → **200**. A wrong password → **401**.
4. Click **Authorize**, paste the `access_token`, then call `GET /users/me` → **200**.

**http://localhost:8000/redoc** shows the same API as read-only documentation.

---

## Full API reference

### Pages

| Path | Page |
|---|---|
| `GET /register` | register.html |
| `GET /login` | login.html |
| `GET /` | calculator |

### Authentication and users

| Method | Path | Body | Returns | Errors |
|---|---|---|---|---|
| POST | `/register` | `RegisterRequest` | `Token` (201) | 400 invalid, 409 duplicate |
| POST | `/login` | `LoginRequest` | `Token` | 400 missing fields, 401 wrong credentials |
| GET | `/users/me` | — (Bearer token) | `UserRead` | 401 |
| POST | `/users/register` | `UserCreate` (username, email, password) | `UserRead` (201) | 409, 422 |
| POST | `/users/login` | `UserLogin` (username or email, password) | `Token` | 401, 422 |
| GET | `/users/{user_id}` | — | `UserRead` | 404 |
| GET | `/users/{user_id}/calculations` | — | user with their calculations | 404 |

`/users/register` and `/users/login` are the username-based routes from Module 12.

```bash
curl -X POST http://localhost:8000/register -H "Content-Type: application/json" -d '{"email": "alice@example.com", "password": "Secret123", "confirm_password": "Secret123"}'
```

```bash
curl -X POST http://localhost:8000/login -H "Content-Type: application/json" -d '{"email": "alice@example.com", "password": "Secret123"}'
```

```bash
curl http://localhost:8000/users/me -H "Authorization: Bearer <access_token>"
```

### Calculations (BREAD)

| Method | Path | Body | Returns | Errors |
|---|---|---|---|---|
| GET | `/calculations` | — (`?user_id=` optional) | list of `CalculationRead` | 422 |
| GET | `/calculations/{id}` | — | `CalculationRead` | 404, 422 |
| PATCH | `/calculations/{id}` | `{"a": …}`, `{"b": …}` or both | `CalculationRead` | 404, 422 |
| POST | `/calculations` | `CalculationCreate` | `CalculationRead` (201) | 404 unknown user, 422 |
| DELETE | `/calculations/{id}` | — | empty (204) | 404, 422 |
| POST | `/calculate` | `{"a", "b", "type"}` | result only, nothing saved | 422 |

Supported types: `Add`, `Sub`, `Multiply`, `Divide`.

---

## Project structure

```
.
├── app/
│   ├── main.py              # FastAPI app: pages, /register, /login, users, calculations
│   ├── config.py            # Settings read from environment variables
│   ├── database.py          # Engine, session and get_db dependency
│   ├── auth/
│   │   ├── security.py      # bcrypt hash / verify
│   │   └── tokens.py        # JWT create / decode, get_current_user
│   ├── calculations/        # Calculation types and errors
│   ├── models/              # SQLAlchemy models (User, Calculation + subclasses)
│   ├── operations/          # Database operations (create_user, authenticate_user, ...)
│   ├── schemas/             # Pydantic schemas (RegisterRequest, LoginRequest, Token, ...)
│   └── templates/
│       ├── base.html        # Shared layout, styles, JS helpers, /users/me bar + Log out
│       ├── register.html    # Registration page
│       ├── login.html       # Login page
│       └── index.html       # Calculator page
├── alembic/                 # Database migrations
├── tests/
│   ├── unit/                # No database needed
│   ├── integration/         # Real PostgreSQL (test_auth_routes.py covers /register and /login)
│   └── e2e/                 # Playwright (test_auth_pages.py covers register.html and login.html)
├── .github/workflows/ci-cd.yml
├── Dockerfile
├── docker-compose.yml
├── requirements.txt         # App + test dependencies
└── requirements-e2e.txt     # Adds Playwright for browser tests
```

---

## Tech stack

| Area | Tools |
|---|---|
| API | FastAPI, Uvicorn, Pydantic v2, Jinja2 templates |
| Front end | HTML, CSS, vanilla JavaScript (`fetch`, `localStorage`) |
| Database | PostgreSQL 17, SQLAlchemy 2.0, Alembic migrations |
| Security | bcrypt password hashing, PyJWT (HS256) |
| Tests | pytest, pytest-cov, FastAPI TestClient, Playwright (Chromium) |
| DevOps | Docker, Docker Compose, GitHub Actions, Trivy, Docker Hub |

---

## Docker Hub image

After a successful run on `main`, the image is available as:

```
av477/601_module_13-jwt_login_registration:latest
```

```bash
docker pull av477/601_module_13-jwt_login_registration:latest
```

Run it against your own PostgreSQL database:

```bash
docker run -p 8000:8000 -e DATABASE_URL=postgresql+psycopg2://appuser:apppassword@host.docker.internal:5432/secure_users -e JWT_SECRET_KEY=<your-secret> av477/601_module_13-jwt_login_registration:latest
```

The container applies the migrations on start, then serves the app on port 8000.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `connection refused` on port 5432 | Start the database with `docker compose up -d db`, and check that `DATABASE_URL` uses `localhost` outside Docker. |
| Port 5432 or 8000 already in use | Use `DB_PORT=5434` / `API_PORT=8001` with Docker Compose and update `DATABASE_URL`. |
| `ModuleNotFoundError` after installing | Activate `.venv` and use `python -m pip install -r requirements-e2e.txt`. |
| `relation "users" does not exist` | Run `alembic upgrade head`. |
| Playwright: `Executable doesn't exist` | Run `playwright install chromium`. |
| E2E tests: *The app exited during startup* | PostgreSQL isn't reachable at `DATABASE_URL`. Start the database first. |
| Login page says *Invalid email or password* for a new account | Check the email you registered with; the password is case-sensitive. |
| `401 Invalid or expired token` on `/users/me` | Log in again. Tokens last `ACCESS_TOKEN_EXPIRE_MINUTES`, and tokens signed with a different `JWT_SECRET_KEY` are rejected. |
| Trivy step fails in CI | Read the table in the job log and upgrade the listed package to its *Fixed Version* in `requirements.txt`. |
| Docker Hub push step fails | Check that the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets are set and the token has write access. |

---

## Reflection

The full Module 13 reflection is in [REFLECTION.md](REFLECTION.md). In short:

- **Client-side and server-side validation do different jobs.** The pages give fast
  feedback, but the server enforces the same rules because anyone can call the API
  directly. Both layers are tested separately.
- **JWT login keeps the server stateless.** The page stores the signed token and sends it
  back as a Bearer header; `localStorage` is simple but readable by any script on the page.
- **End-to-end tests should be independent.** Every Playwright test registers its own
  unique email, so the tests pass in any order against a shared database.
- **New requirements don't have to break old behaviour.** A targeted validation handler
  returns 400 for `/register` and `/login` while every earlier route and test keeps its 422.
