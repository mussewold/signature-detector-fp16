# Task: Extract a Python/FastAPI template repo from my existing projects

## Goal
Build ONE GitHub template repo for new pure-Python and FastAPI projects.
Take the best practices that already exist across my projects. Do not invent a new style.

## Source projects (in ~/Documents)
agentic-event-ledger, jobify, url-shortener, url-shortener-project, tena-sabi,
react-fastapi (backend only), project-demo, proj-demo, Tenx, Car-Insurance-Risk-Analysis

Skip any of these that turn out not to be Python. Ignore third-party/cloned repos.

## Phase 1: Survey (read-only, change nothing)
For each project, record:
- Layout: src/ or flat, how routers, models, schemas, services and config are split
- Dependency tool: pip/requirements.txt, poetry, or uv; how the Python version is pinned
- Config and secrets: pydantic-settings, .env handling, .env.example
- DB / ORM / migrations: SQLAlchemy or SQLModel, Alembic
- Lint, format and type checks: ruff, black, mypy, pre-commit
- Tests: pytest setup, fixtures, test DB, coverage
- Docker: Dockerfile quality (multi-stage, non-root user, slim base), docker-compose
- CI: GitHub Actions workflows
- Logging, error handling, health check endpoint, API versioning
- README and Makefile/task runner

Output a comparison table: rows = practices, columns = projects.
Mark the best version of each practice and say why.

## Phase 2: Decide
- For each practice, choose the best existing version.
- Where projects disagree, prefer: the most recent project > the simplest approach > the most widely used option.
- List the decisions in DECISIONS.md, one line each with the source project.
- Stop and show me the table and the decisions before building.

## Phase 3: Build the template at ~/Documents/python-fastapi-template
Must include:
- pyproject.toml (single source for deps and tool config), lockfile
- src/app/ layout: main.py, core/config.py, api/v1/routers, models, schemas, services
- /health endpoint
- pydantic-settings config + .env.example (no real secrets)
- pytest with one passing test for /health
- ruff (lint + format), pre-commit config
- Multi-stage Dockerfile running as non-root, docker-compose.yml (app + Postgres)
- .github/workflows/ci.yml: lint + test on every PR
- Makefile: install, dev, test, lint, format, up, down
- README: quickstart in 5 commands or fewer, "how to use this template"
- .gitignore, .dockerignore

Rules:
- Keep it minimal. Only include what at least 2 projects use, or what is clearly best practice.
- No business logic, no placeholder features, no auth unless most projects share one auth pattern.
- Leave `# TEMPLATE:` comments where a new project should customize something.
- Pure-Python (non-API) projects: make FastAPI removable. Note the steps in the README.

## Phase 4: Verify
- `make install && make lint && make test` all pass.
- `docker compose up` starts and GET /health returns 200.
- git init, one commit. Do not push. I will create the GitHub repo and mark it as a template.

## Final report
What was taken from which project, what was skipped and why, and the commands to start a new project from the template.
