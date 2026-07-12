# AI Kashmir System Architecture

## Goals

AI Kashmir should behave like a polished travel concierge, not a static directory. The system must combine curated destination knowledge, structured inventory, real-time signals, and AI reasoning while keeping booking workflows, destination content, and future expansion modular.

Primary architecture goals:

- Destination-agnostic core domain.
- Secure multi-role SaaS foundation.
- RAG-first AI answers for local travel knowledge.
- Clear separation between content, inventory, trip planning, bookings, and AI orchestration.
- Provider abstraction for maps, payments, storage, weather, messaging, and future booking integrations.
- Strong auditability for admin and AI-generated decisions.

## High-level architecture

```mermaid
flowchart TB
  User["Traveler / Admin"] --> Web["Next.js App Router Frontend"]
  Web --> API["FastAPI Backend API"]
  Web --> CDN["CDN / Optimized Media"]

  API --> Auth["Auth Service"]
  API --> Trip["Trip Planning Service"]
  API --> Catalog["Destination Catalog Service"]
  API --> Booking["Booking Workflow Service"]
  API --> AI["AI Orchestration Service"]
  API --> Notify["Notification Service"]
  API --> Admin["Admin Service"]

  AI --> OpenAI["OpenAI Responses API"]
  AI --> Vector["Postgres pgvector / Vector Store"]
  AI --> Tools["Function Calling Tools"]

  Tools --> Weather["Weather Provider"]
  Tools --> Maps["Google Maps / Mapbox"]
  Tools --> Safety["Curated Safety Data"]
  Tools --> Inventory["Hotels / Activities / Taxi Inventory"]

  API --> Postgres["PostgreSQL + PostGIS"]
  API --> Redis["Redis Cache / Rate Limits / Queues"]
  API --> Storage["Supabase Storage or S3"]
  API --> Payments["Razorpay / Stripe"]

  Worker["Celery Workers"] --> Redis
  Worker --> Postgres
  Worker --> OpenAI
  Worker --> Notify

  API --> Observability["Sentry + OpenTelemetry"]
  Worker --> Observability
```

## Application boundaries

### Frontend

Next.js App Router owns:

- Server-rendered marketing and destination pages.
- Auth flows and dashboard UX.
- Trip planner form and result rendering.
- AI chat interface.
- Admin dashboard surfaces.
- Client-side data fetching with TanStack Query for authenticated app screens.
- Forms with React Hook Form and Zod.
- Shared design system using Tailwind CSS and shadcn/ui.

### Backend

FastAPI owns:

- Authentication and authorization.
- Domain APIs.
- AI orchestration.
- Booking request lifecycle.
- Content moderation and admin operations.
- Rate limiting, audit logging, and integration boundaries.
- Background job dispatch.

### Database

PostgreSQL is the system of record. PostGIS supports location-aware querying for nearby hotels, attractions, hospitals, ATMs, fuel stations, parking, and other map layers.

Redis supports:

- API rate limiting.
- Short-lived cache entries.
- Background job broker/result backend.
- Token/session deny lists if needed.

### Storage

Supabase Storage or S3 stores:

- User avatars.
- Destination galleries.
- Hotel and activity media.
- Admin uploads.
- Generated downloadable trip PDFs.

Files are never trusted solely by extension. Uploads require size limits, MIME sniffing, malware scanning where available, and storage keys scoped by owner/resource.

## Core backend modules

```text
auth
users
destinations
places
hotels
restaurants
activities
transport
trips
ai
rag
bookings
reviews
weather
maps
notifications
payments
admin
analytics
audit
```

## Destination-agnostic design

All travel content is attached to a destination hierarchy:

- Country
- Region
- Destination
- Place
- Experience

Kashmir-specific knowledge appears as seeded content and retrieval documents, not as hard-coded application logic.

Examples:

- `destinations.slug = "kashmir"`
- `places.destination_id` links Gulmarg, Pahalgam, Srinagar, Sonamarg, Doodhpathri, Yusmarg, etc.
- `knowledge_documents.destination_id` scopes RAG answers.
- `seasonal_rules.destination_id` handles snow, road access, weather patterns, and packing suggestions.

## AI architecture

### AI itinerary planner

Planner flow:

1. Validate user input with Pydantic and business rules.
2. Retrieve destination knowledge, seasonal rules, safety notes, hotel/activity inventory, and estimated costs.
3. Call OpenAI Responses API with structured JSON output schema.
4. Validate model output.
5. Run deterministic post-processing:
   - Budget sanity checks.
   - Travel-time feasibility checks.
   - Weather constraints.
   - Age/group suitability.
   - Duplicate activity removal.
6. Persist trip plan and generation metadata.
7. Return a user-facing itinerary plus explainability notes.

### AI travel chat

Chat flow:

1. Classify intent.
2. Retrieve destination-scoped RAG context.
3. Invoke function tools where needed:
   - Weather lookup.
   - Hotel search.
   - Activity search.
   - Taxi estimate.
   - Safety advisory lookup.
4. Generate answer with citations/source labels where possible.
5. Store conversation messages and tool calls.

### RAG knowledge model

Knowledge sources:

- Curated destination guides.
- Local safety and emergency notes.
- Seasonal travel advisories.
- Road condition notes.
- Packing and clothing rules.
- Activity operator policies.
- Admin-approved FAQs.

Knowledge processing:

- Store raw document.
- Chunk into semantically meaningful sections.
- Embed chunks.
- Scope by destination, place, category, season, and audience.
- Track freshness and approval status.

## Security architecture

Required controls:

- Password hashing with Argon2id or bcrypt.
- JWT access tokens with short expiry.
- Rotating refresh tokens with reuse detection.
- Google OAuth via backend callback.
- Role-based access control.
- Admin permissions separate from customer roles.
- Rate limits per IP, user, and endpoint.
- Pydantic/Zod validation at API and UI boundaries.
- SQLAlchemy parameterized queries.
- CSRF protection for cookie-backed flows.
- Strict Content Security Policy.
- Secure upload validation.
- Secrets via environment variables and deployment secret stores.
- Audit logs for auth, admin, booking, payment, and content changes.
- AI prompt/tool safety boundaries.

## Roles

- Guest: browse public content and start planning.
- User: save trips, chat, wishlist, request bookings.
- Travel agent/operator: manage assigned booking requests or inventory, if enabled later.
- Content editor: manage destination content with approval workflow.
- Admin: manage platform data, users, bookings, and system settings.
- Super admin: full system configuration and role management.

## Observability

Every request should include a correlation ID.

Instrumentation:

- Sentry for frontend/backend exceptions.
- OpenTelemetry traces across API, workers, database, Redis, OpenAI, payments, and notifications.
- Prometheus metrics.
- Grafana dashboards.
- Structured JSON logs.

Important metrics:

- API latency and error rates.
- Auth failures.
- AI token usage and cost.
- RAG retrieval quality signals.
- Booking conversion funnel.
- Weather alert delivery.
- Admin content approval latency.

## Deployment architecture

Initial production path:

- Frontend: Vercel, Railway, or containerized Next.js.
- Backend: Railway or AWS ECS/App Runner.
- Database: Managed PostgreSQL with PostGIS.
- Redis: Managed Redis.
- Storage: Supabase Storage or S3.
- Reverse proxy: Nginx when self-hosted.
- HTTPS everywhere.

Docker Compose should support local development with:

- frontend
- backend
- worker
- postgres
- redis
- object-storage emulator if needed

## Non-functional requirements

- API pagination for list endpoints.
- CDN-ready media.
- Lazy-loaded maps and galleries.
- Database indexes for geospatial, slug, search, and ownership queries.
- Background tasks for AI generation, email, media processing, and notifications.
- Idempotency keys for booking and payment workflows.
- Soft delete for user-owned and admin-managed business records where auditability matters.

