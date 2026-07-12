# Database Schema

The schema is designed for PostgreSQL with PostGIS. It keeps Kashmir as seed data, not a special case.

## Extensions

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS vector;
```

`vector` may be replaced by a dedicated vector database later. The first production design can use pgvector to keep retrieval operations close to destination content.

## Entity relationship diagram

```mermaid
erDiagram
  users ||--o{ user_sessions : has
  users ||--o{ user_oauth_accounts : has
  users ||--o{ trips : owns
  users ||--o{ conversations : owns
  users ||--o{ wishlists : owns
  users ||--o{ booking_requests : creates
  users ||--o{ reviews : writes
  users ||--o{ audit_logs : acts

  roles ||--o{ user_roles : grants
  users ||--o{ user_roles : has

  destinations ||--o{ places : contains
  destinations ||--o{ knowledge_documents : scopes
  destinations ||--o{ seasonal_rules : has
  destinations ||--o{ emergency_contacts : has

  places ||--o{ hotels : nearby
  places ||--o{ restaurants : nearby
  places ||--o{ activities : offers
  places ||--o{ media_assets : has
  places ||--o{ reviews : receives

  hotels ||--o{ hotel_rooms : has
  hotels ||--o{ booking_requests : requested
  activities ||--o{ booking_requests : requested
  restaurants ||--o{ reviews : receives

  trips ||--o{ trip_days : has
  trip_days ||--o{ trip_items : has
  trips ||--o{ packing_lists : has

  conversations ||--o{ conversation_messages : has
  knowledge_documents ||--o{ knowledge_chunks : chunks

  booking_requests ||--o{ booking_events : tracks
  notification_templates ||--o{ notifications : creates
```

## Core tables

### users

| Column | Type | Notes |
|---|---|---|
| id | uuid pk | Generated with `gen_random_uuid()` |
| email | citext unique | Lowercase normalized |
| password_hash | text nullable | Null for OAuth-only accounts |
| full_name | text | User display name |
| phone | text nullable | E.164 format |
| avatar_url | text nullable | Storage URL/key |
| locale | text | Default `en` |
| status | enum | `active`, `pending_verification`, `suspended`, `deleted` |
| email_verified_at | timestamptz nullable |  |
| last_login_at | timestamptz nullable |  |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |
| deleted_at | timestamptz nullable | Soft delete |

### user_sessions

Stores refresh token families and device/session metadata.

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| user_id | uuid fk users |  |
| refresh_token_hash | text | Never store raw token |
| token_family_id | uuid | Rotation/reuse detection |
| user_agent | text nullable |  |
| ip_address | inet nullable |  |
| expires_at | timestamptz |  |
| revoked_at | timestamptz nullable |  |
| created_at | timestamptz |  |

### user_oauth_accounts

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| user_id | uuid fk users |  |
| provider | text | `google` initially |
| provider_user_id | text | Unique with provider |
| email | text |  |
| created_at | timestamptz |  |

### roles, permissions, user_roles

RBAC is table-driven.

Core roles:

- user
- content_editor
- operator
- admin
- super_admin

### destinations

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| parent_id | uuid nullable fk destinations | Enables country/region hierarchy |
| name | text | Example: Kashmir |
| slug | text unique | Example: `kashmir` |
| destination_type | enum | `country`, `region`, `city`, `area` |
| description | text |  |
| country_code | char(2) |  |
| center | geography(Point, 4326) | Map center |
| timezone | text | Example: `Asia/Kolkata` |
| currency | char(3) | Example: `INR` |
| status | enum | `draft`, `published`, `archived` |
| seo_title | text nullable |  |
| seo_description | text nullable |  |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |

### places

Represents attractions and local areas such as Gulmarg, Dal Lake, Aru Valley, Betaab Valley, or Mughal Gardens.

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| destination_id | uuid fk destinations |  |
| name | text |  |
| slug | text | Unique per destination |
| place_type | enum | `attraction`, `town`, `lake`, `garden`, `viewpoint`, `religious_site`, `market`, `utility` |
| description | text |  |
| location | geography(Point, 4326) |  |
| address | text nullable |  |
| best_season | text[] |  |
| opening_hours | jsonb | Structured by weekday/season |
| entry_fee | jsonb nullable | Local/international/child pricing |
| average_visit_minutes | integer nullable |  |
| accessibility_info | text nullable |  |
| safety_tips | text[] |  |
| status | enum | `draft`, `published`, `archived` |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |

### hotels

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| destination_id | uuid fk destinations |  |
| place_id | uuid nullable fk places | Nearest primary area |
| name | text |  |
| slug | text | Unique per destination |
| description | text |  |
| location | geography(Point, 4326) |  |
| address | text |  |
| star_rating | numeric nullable |  |
| price_min | numeric |  |
| price_max | numeric |  |
| currency | char(3) |  |
| amenities | text[] |  |
| check_in_time | time nullable |  |
| check_out_time | time nullable |  |
| contact_info | jsonb | Encrypted if sensitive |
| booking_mode | enum | `request`, `external_link`, `instant_provider` |
| status | enum | `draft`, `published`, `suspended`, `archived` |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |

### hotel_rooms

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| hotel_id | uuid fk hotels |  |
| name | text | Example: Deluxe Room |
| occupancy_adults | integer |  |
| occupancy_children | integer |  |
| price_per_night | numeric |  |
| currency | char(3) |  |
| amenities | text[] |  |
| availability_mode | enum | `manual`, `provider` |
| status | enum | `active`, `inactive` |

### restaurants

Includes cafés and food experiences.

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| destination_id | uuid fk destinations |  |
| place_id | uuid nullable fk places |  |
| name | text |  |
| slug | text |  |
| cuisine_types | text[] |  |
| price_level | integer | 1-5 |
| location | geography(Point, 4326) |  |
| opening_hours | jsonb |  |
| dietary_tags | text[] | vegetarian, halal, etc. |
| status | enum | `draft`, `published`, `archived` |

### activities

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| destination_id | uuid fk destinations |  |
| place_id | uuid nullable fk places |  |
| name | text | Shikara, Gondola, Skiing, Trekking, etc. |
| slug | text |  |
| description | text |  |
| category | text |  |
| duration_minutes | integer nullable |  |
| difficulty | enum | `easy`, `moderate`, `hard`, `expert` |
| price_min | numeric nullable |  |
| price_max | numeric nullable |  |
| currency | char(3) |  |
| seasonality | jsonb | Month/season availability |
| safety_requirements | text[] |  |
| age_min | integer nullable |  |
| booking_mode | enum | `request`, `external_link`, `instant_provider` |
| status | enum | `draft`, `published`, `suspended`, `archived` |

### trips

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| user_id | uuid nullable fk users | Guest trips can be temporary |
| destination_id | uuid fk destinations |  |
| title | text |  |
| status | enum | `draft`, `generated`, `confirmed`, `archived` |
| input_snapshot | jsonb | Original planner inputs |
| estimated_total_cost | numeric nullable |  |
| currency | char(3) |  |
| ai_model | text nullable |  |
| ai_generation_id | text nullable | Traceability |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |

### trip_days and trip_items

`trip_days` stores date/day sequence. `trip_items` stores scheduled activities, meals, hotel stays, transit, free time, warnings, and notes.

### packing_lists

Stores generated packing recommendations with categories:

- clothing
- medicines
- electronics
- documents
- weather-specific items
- family/child-specific items

### conversations and conversation_messages

| Table | Purpose |
|---|---|
| conversations | One AI chat thread per user/destination/trip |
| conversation_messages | User, assistant, system, and tool messages |

Conversation messages store retrieved context IDs and tool call metadata for auditability.

### knowledge_documents

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| destination_id | uuid fk destinations |  |
| place_id | uuid nullable fk places | Optional narrower scope |
| title | text |  |
| source_type | enum | `admin`, `official`, `operator`, `faq`, `policy`, `import` |
| category | enum | `safety`, `weather`, `packing`, `transport`, `culture`, `activity`, `hotel`, `faq`, `road`, `emergency` |
| body | text | Canonical content |
| metadata | jsonb |  |
| approval_status | enum | `draft`, `pending`, `approved`, `rejected`, `archived` |
| effective_from | date nullable |  |
| effective_until | date nullable |  |
| created_by | uuid fk users |  |
| approved_by | uuid nullable fk users |  |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |

### knowledge_chunks

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| document_id | uuid fk knowledge_documents |  |
| destination_id | uuid fk destinations | Denormalized for filtering |
| chunk_text | text |  |
| embedding | vector | Dimension depends on embedding model |
| token_count | integer |  |
| metadata | jsonb |  |
| created_at | timestamptz |  |

### booking_requests

Generic workflow for hotels, taxis, guides, houseboats, and activities.

| Column | Type | Notes |
|---|---|---|
| id | uuid pk |  |
| user_id | uuid fk users |  |
| destination_id | uuid fk destinations |  |
| resource_type | enum | `hotel`, `taxi`, `guide`, `activity`, `houseboat`, `custom` |
| resource_id | uuid nullable | References module table by type |
| trip_id | uuid nullable fk trips |  |
| requested_date | date nullable |  |
| party_size | integer |  |
| details | jsonb | Resource-specific request data |
| status | enum | `draft`, `submitted`, `in_review`, `quoted`, `accepted`, `rejected`, `cancelled`, `completed` |
| quoted_amount | numeric nullable |  |
| currency | char(3) nullable |  |
| idempotency_key | text nullable |  |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |

### payments

Payment table should be linked to booking requests and provider events. Initial workflows can remain request-based, but payment abstractions should exist before provider integration.

### weather_snapshots and travel_alerts

Weather data is cached and attached to destinations/places. Alerts notify users about snow, rainfall, road closures, landslides, traffic, or itinerary changes.

### media_assets

Generic media table for destinations, places, hotels, restaurants, activities, user avatars, and downloadable trip files.

### reviews

Generic review table with resource type/resource ID, rating, body, moderation status, and ownership.

### audit_logs

Immutable event table for:

- Auth events.
- Admin changes.
- Booking status changes.
- Payment status changes.
- Role changes.
- AI generation and moderation events.

## Important indexes

```sql
CREATE INDEX idx_places_destination ON places(destination_id);
CREATE INDEX idx_places_location_gist ON places USING GIST(location);
CREATE INDEX idx_hotels_destination_price ON hotels(destination_id, price_min, price_max);
CREATE INDEX idx_hotels_location_gist ON hotels USING GIST(location);
CREATE INDEX idx_activities_destination_category ON activities(destination_id, category);
CREATE INDEX idx_trips_user_created ON trips(user_id, created_at DESC);
CREATE INDEX idx_booking_user_status ON booking_requests(user_id, status);
CREATE INDEX idx_knowledge_destination_category ON knowledge_documents(destination_id, category, approval_status);
CREATE INDEX idx_knowledge_chunks_embedding ON knowledge_chunks USING ivfflat (embedding vector_cosine_ops);
```

## Multi-destination expansion rule

No production table should contain a `kashmir_*` column or a Kashmir-only enum. Destination-specific behavior belongs in data tables such as `seasonal_rules`, `knowledge_documents`, `travel_alerts`, and content metadata.

