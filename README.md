# Reviewer exam

A small exam for an AI code reviewer: pull requests with known issues, an answer key, and a score you can run again whenever the model, the rules or the settings change.

This is the demo repository for the session "Who Reviews the AI Reviewer?". The reviewer is [PR-Agent](https://github.com/The-PR-Agent/pr-agent), an open-source tool, running as a GitHub Action. The model is an Azure OpenAI deployment. The application under review is TaskTracker, a FastAPI and React task board with a real CI pipeline.

## What is in here

| Piece | Where |
|---|---|
| The reviewer, one workflow file | `.github/workflows/pr_agent.yml` |
| The exam paper and its answer key | `evals/review_cases.yaml` |
| The marker | `evals/run_evals.py`, run by `.github/workflows/evals.yml` |
| Three test pull requests | branches `demo/add-search`, `eval/cross-tenant-lookup`, `eval/clean-change` |

## The exam

Twelve cases across three pull requests:

- `demo/add-search` adds task search and carries ten known issues, from a hardcoded token and an SQL injection to a missing debounce.
- `eval/cross-tenant-lookup` rebuilds one real production finding: a lookup that could reach another tenant's data.
- `eval/clean-change` is a correct small change with a test. Silence is the right answer, because a reviewer that always finds something gets ignored.

The marker re-runs the reviewer on each pull request three times per setting and posts nothing. The report shows each case as `2/3` (passed in two of three runs), how many cases passed every run, and the cost side: findings per review, findings no case covers, tokens and seconds per review. Details and limits are in [`evals/README.md`](evals/README.md).

## Sit the exam yourself

1. Copy the two workflow files and the `evals` folder into a repository you own, and open pull requests for your own test branches.
2. Create an Azure OpenAI resource and deploy a model. Microsoft's guide: https://learn.microsoft.com/azure/ai-foundry/openai/how-to/create-resource
3. Add two repository secrets, `AZURE_OPENAI_KEY` and `AZURE_OPENAI_ENDPOINT`, and four repository variables, `AZURE_OPENAI_DEPLOYMENT`, `AZURE_OPENAI_MODEL`, `AZURE_OPENAI_API_VERSION` and `AZURE_OPENAI_MODELS` (Settings, then Secrets and variables, then Actions).
4. Comment `/review` on a pull request to see one review. Run the Evals workflow from the Actions tab to see the score.
5. To compare models, deploy another one, add its deployment name to the `deployment` options in `evals.yml`, and describe each deployment in the variable `AZURE_OPENAI_MODELS`, for example `{"review-large": {"model": "gpt-6.2-sol", "max_tokens": 922000}, "review-small": {"model": "gpt-5.4-mini"}}`. Then pick the deployment when you run the workflow.
6. If the reviewer does not know the model yet, it has no token limit for it and stops. Give it one: the variable `AZURE_OPENAI_MAX_TOKENS` for the review workflow, and `"max_tokens"` in the map for the exam.
7. If you name a deployment by its role (`review-large`) and not by its model, the reviewer's model library can no longer tell what the model accepts. For a reasoning model that takes no temperature, list the model in `config.no_temperature_models`, as both workflows here do.

No Azure account? Set one secret named `OPENAI_KEY` and leave the Azure settings empty: the marker then uses OpenAI, and in `pr_agent.yml` you keep `OPENAI_KEY` and delete the lines below it from `OPENAI.API_TYPE` to `config.no_temperature_models`.

The same test pull requests work with any reviewer that comments on pull requests, GitHub Copilot code review included. Only the marker's input changes.

## What the score does not tell you

A passed case means the reviewer said the right thing. It does not mean a developer read it or changed the line. Keep measuring that in production, and turn every miss your team reports into the next case.

## Features

- **Projects**: group work into projects scoped to their owner.
- **Task board**: Kanban-style columns (`todo`, `in_progress`, `done`) with one-call moves between columns.
- **Rich tasks**: title, description, priority (`low` / `medium` / `high`), assignee and due date.
- **Filtering & pagination**: list tasks by project, status or assignee with paginated responses.
- **JWT authentication**: register, log in and call the API with a bearer token; passwords hashed with bcrypt.
- **Typed end to end**: Pydantic v2 models on the backend mirrored by TypeScript types on the frontend.
- **Production-shaped**: service layer, dependency injection, centralized config, structured logging, CORS, Docker and CI.
- **Interactive API docs**: OpenAPI / Swagger UI served automatically by FastAPI at `/docs`.

## Tech stack

| Layer    | Technologies |
|----------|--------------|
| Frontend | React 18, TypeScript, Vite, React Router, CSS Modules, Vitest + Testing Library, ESLint |
| Backend  | Python 3.12, FastAPI, SQLAlchemy 2.x, Pydantic v2 + pydantic-settings, python-jose (JWT), passlib[bcrypt], uvicorn, pytest, ruff |
| Data     | SQLite by default; Postgres-ready via `DATABASE_URL` |
| Ops      | Docker, docker-compose, GitHub Actions CI |

## Run it locally

### Docker (quickest)

```bash
docker-compose up --build
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:8000
- Swagger UI: http://localhost:8000/docs

The backend runs an idempotent seed on startup. Sign in with the demo account:

- **Email:** `demo@tasktracker.dev`
- **Password:** `change-me`

### Local development

**Backend:**

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Optionally load demo data:

```bash
python -m app.seed
```

**Frontend:**

```bash
cd frontend
npm install
npm run dev
```

To build for production:

```bash
npm run build && npm run preview
```

## Project structure

```
reviewer-exam/
├── README.md
├── docker-compose.yml
├── .github/workflows/
│   ├── ci.yml                    # CI: backend ruff+pytest, frontend eslint+build+vitest
│   ├── pr_agent.yml              # the reviewer
│   └── evals.yml                 # the exam
├── evals/                        # cases, answer key, marker
├── backend/
│   ├── requirements.txt
│   ├── .env.example
│   ├── Dockerfile
│   └── app/
│       ├── main.py
│       ├── config.py
│       ├── database.py
│       ├── logging_config.py
│       ├── seed.py
│       ├── api/
│       │   ├── deps.py
│       │   └── routers/
│       ├── core/security.py
│       ├── models/
│       ├── schemas/
│       └── services/
│   └── tests/
└── frontend/
    ├── package.json
    ├── tsconfig.json
    ├── vite.config.ts
    ├── .eslintrc.cjs
    ├── index.html
    ├── Dockerfile
    └── src/
        ├── main.tsx
        ├── App.tsx
        ├── types.ts
        ├── api/client.ts
        ├── components/
        ├── pages/
        ├── hooks/
        ├── styles/
        └── __tests__/
```

## API

All endpoints are versioned under `/api/v1`, except the health check. Bearer token required except where noted.

| Method | Path | Description |
|--------|------|-------------|
| `GET`    | `/health`                  | Liveness check. |
| `POST`   | `/api/v1/auth/register`    | Register: `{email, password, full_name}` returns `UserOut`. |
| `POST`   | `/api/v1/auth/login`       | Log in: `{email, password}` returns `{access_token, token_type}`. |
| `GET`    | `/api/v1/users/me`         | Current user. |
| `GET`/`POST`/`PATCH`/`DELETE` | `/api/v1/projects[/{id}]` | Projects CRUD. |
| `GET`/`POST`/`PATCH`/`DELETE` | `/api/v1/tasks[/{id}]` | Tasks CRUD with filters. |
| `POST`   | `/api/v1/tasks/{id}/move`  | Move task: `{status}` returns `TaskOut`. |

Full spec at `/docs` when backend is running.

## Testing

**Backend:** `cd backend && ruff check . && pytest`  
**Frontend:** `cd frontend && npm run lint && npm run build && npm run test`

CI runs all checks on every push and PR (`.github/workflows/ci.yml`). CI is red on the `demo/add-search` branch by design: three of the ten known issues are the kind a linter catches, and a linter is the right tool for them.

## Configuration

Environment-driven via `pydantic-settings`. Copy the template:

```bash
cp backend/.env.example backend/.env
```

Key variables: `APP_NAME`, `ENVIRONMENT`, `LOG_LEVEL`, `DATABASE_URL`, `SECRET_KEY`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `BACKEND_CORS_ORIGINS`, `VITE_API_BASE_URL` (frontend build-time).

See `backend/.env.example` and `frontend/.env.example` for all options.

## License

MIT.

---

Built for the O'Reilly live course *AI Code Review in Production* (November 2026). The application and its planted pull request were first used in a hands-on workshop at TechLeadConf 2026.
