# Proposed Folder Structure

This structure keeps frontend, backend, infrastructure, docs, and shared contracts separate while allowing tight local development.

```text
ai-kashmir/
├── apps/
│   ├── web/
│   │   ├── app/
│   │   │   ├── (marketing)/
│   │   │   ├── (auth)/
│   │   │   ├── dashboard/
│   │   │   ├── admin/
│   │   │   ├── destinations/
│   │   │   ├── hotels/
│   │   │   ├── activities/
│   │   │   └── trip-planner/
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   ├── layout/
│   │   │   ├── forms/
│   │   │   ├── maps/
│   │   │   ├── ai/
│   │   │   └── travel/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── providers/
│   │   ├── styles/
│   │   ├── tests/
│   │   └── package.json
│   └── api/
│       ├── alembic/
│       ├── app/
│       │   ├── main.py
│       │   ├── core/
│       │   │   ├── config.py
│       │   │   ├── security.py
│       │   │   ├── logging.py
│       │   │   └── observability.py
│       │   ├── db/
│       │   │   ├── base.py
│       │   │   ├── session.py
│       │   │   └── repositories/
│       │   ├── modules/
│       │   │   ├── auth/
│       │   │   ├── users/
│       │   │   ├── destinations/
│       │   │   ├── places/
│       │   │   ├── hotels/
│       │   │   ├── restaurants/
│       │   │   ├── activities/
│       │   │   ├── trips/
│       │   │   ├── ai/
│       │   │   ├── rag/
│       │   │   ├── bookings/
│       │   │   ├── weather/
│       │   │   ├── notifications/
│       │   │   ├── payments/
│       │   │   ├── reviews/
│       │   │   ├── admin/
│       │   │   └── audit/
│       │   ├── integrations/
│       │   │   ├── openai/
│       │   │   ├── maps/
│       │   │   ├── weather/
│       │   │   ├── storage/
│       │   │   ├── email/
│       │   │   ├── sms/
│       │   │   ├── whatsapp/
│       │   │   └── payments/
│       │   ├── workers/
│       │   └── tests/
│       ├── pyproject.toml
│       └── Dockerfile
├── packages/
│   ├── contracts/
│   │   ├── openapi/
│   │   └── schemas/
│   └── config/
├── infra/
│   ├── docker/
│   ├── nginx/
│   ├── github-actions/
│   ├── terraform/
│   └── monitoring/
├── docs/
│   ├── architecture.md
│   ├── database-schema.md
│   ├── api-specification.md
│   ├── ui-wireframes.md
│   ├── folder-structure.md
│   └── implementation-roadmap.md
├── scripts/
│   ├── seed/
│   ├── maintenance/
│   └── dev/
├── .env.example
├── docker-compose.yml
├── README.md
└── RELEASE_NOTES.md
```

## Backend module pattern

Each backend module should follow a consistent shape:

```text
modules/hotels/
├── models.py
├── schemas.py
├── repository.py
├── service.py
├── router.py
├── permissions.py
└── tests/
```

Responsibilities:

- `models.py`: SQLAlchemy ORM models.
- `schemas.py`: Pydantic request/response schemas.
- `repository.py`: database query logic.
- `service.py`: business rules and orchestration.
- `router.py`: FastAPI endpoints.
- `permissions.py`: module-specific authorization checks.

## Frontend feature pattern

Each major feature should contain:

```text
feature/
├── components/
├── hooks/
├── queries.ts
├── schemas.ts
├── types.ts
└── utils.ts
```

Shared UI primitives stay in `components/ui`. Business components stay close to their feature area.

## Testing layout

- Backend unit tests near modules.
- Backend integration tests under `apps/api/app/tests/integration`.
- Frontend component tests near components.
- E2E tests under `apps/web/tests/e2e`.
- Contract tests under `packages/contracts`.

