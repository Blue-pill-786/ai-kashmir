# API Specification

The backend exposes a versioned REST API under `/api/v1`. Internal service boundaries should stay clean enough that selected features can later move to event-driven or provider-specific services without breaking clients.

## API conventions

- JSON request/response bodies.
- ISO 8601 timestamps.
- UUID resource identifiers.
- Cursor pagination for large lists.
- `X-Request-ID` on every response.
- `Idempotency-Key` for booking and payment mutation endpoints.
- Standard error envelope:

```json
{
  "error": {
    "code": "validation_error",
    "message": "One or more fields are invalid.",
    "details": []
  },
  "request_id": "req_..."
}
```

## Authentication

### POST `/auth/register`

Registers a user with email/password.

Request:

```json
{
  "email": "traveler@example.com",
  "password": "strong-password",
  "full_name": "Aisha Khan"
}
```

Response:

```json
{
  "user": {
    "id": "uuid",
    "email": "traveler@example.com",
    "full_name": "Aisha Khan"
  },
  "access_token": "jwt",
  "refresh_token": "opaque-token"
}
```

### POST `/auth/login`

### POST `/auth/refresh`

Rotates refresh token and returns a new access token.

### POST `/auth/logout`

Revokes the current refresh token.

### POST `/auth/password/forgot`

### POST `/auth/password/reset`

### GET `/auth/google/start`

Starts OAuth flow.

### GET `/auth/google/callback`

Handles OAuth callback.

## Users

### GET `/users/me`

Returns authenticated profile.

### PATCH `/users/me`

Updates profile fields.

### POST `/users/me/avatar`

Uploads avatar using secure upload pipeline.

### DELETE `/users/me`

Soft deletes account and revokes active sessions.

## Destinations

### GET `/destinations`

Query params:

- `q`
- `country_code`
- `status`
- `cursor`
- `limit`

### GET `/destinations/{slug}`

Returns destination detail with summary stats and SEO fields.

### GET `/destinations/{slug}/places`

Filters:

- `type`
- `best_season`
- `near`
- `radius_km`
- `interests`

### GET `/destinations/{slug}/map-layers`

Returns visible map markers grouped by:

- hotels
- restaurants
- activities
- hospitals
- police
- ATMs
- fuel stations
- public toilets
- parking

## Places

### GET `/places/{place_id}`

Returns description, gallery, videos, map data, best season, opening hours, entry fees, nearby attractions, hotels, restaurants, activities, safety tips, accessibility information, and reviews summary.

### GET `/places/{place_id}/nearby`

Query params:

- `resource_type`
- `radius_km`
- `limit`

## Hotels

### GET `/hotels`

Filters:

- `destination`
- `place_id`
- `check_in`
- `check_out`
- `guests`
- `price_min`
- `price_max`
- `amenities`
- `sort`
- `cursor`
- `limit`

### GET `/hotels/{hotel_id}`

### POST `/hotels/{hotel_id}/wishlist`

### DELETE `/hotels/{hotel_id}/wishlist`

### POST `/hotels/{hotel_id}/booking-requests`

Creates a hotel booking request.

## Restaurants

### GET `/restaurants`

Filters:

- `destination`
- `place_id`
- `cuisine`
- `price_level`
- `dietary_tags`
- `open_now`

### GET `/restaurants/{restaurant_id}`

## Activities

### GET `/activities`

Filters:

- `destination`
- `place_id`
- `category`
- `month`
- `difficulty`
- `price_min`
- `price_max`
- `group_size`

### GET `/activities/{activity_id}`

### POST `/activities/{activity_id}/booking-requests`

## AI Trip Planner

### POST `/ai/trips/generate`

Generates and stores a structured itinerary. This endpoint may return immediately with a job ID for long-running generations.

Request:

```json
{
  "destination_slug": "kashmir",
  "budget": {
    "amount": 80000,
    "currency": "INR"
  },
  "number_of_days": 6,
  "travel_month": "January",
  "travel_style": "family",
  "group_size": {
    "adults": 2,
    "children": 1
  },
  "interests": ["snow", "photography", "food", "houseboat"],
  "arrival_city": "Srinagar",
  "departure_city": "Srinagar",
  "constraints": {
    "avoid_long_drives": true,
    "accessibility_needs": []
  }
}
```

Response:

```json
{
  "trip_id": "uuid",
  "status": "generated",
  "itinerary": {
    "title": "6-Day Family Winter Kashmir Trip",
    "estimated_total_cost": 76000,
    "currency": "INR",
    "days": []
  },
  "packing_checklist": [],
  "local_tips": [],
  "emergency_contacts": []
}
```

### GET `/trips/{trip_id}`

### PATCH `/trips/{trip_id}`

Allows user edits to title, dates, notes, and selected items.

### DELETE `/trips/{trip_id}`

Soft deletes or archives trip.

### POST `/trips/{trip_id}/regenerate`

Regenerates selected parts of a trip:

- full itinerary
- one day
- packing list
- hotel recommendations
- weather adjustments

## AI Travel Chat

### POST `/ai/conversations`

Creates a destination/trip-scoped conversation.

### GET `/ai/conversations`

### GET `/ai/conversations/{conversation_id}/messages`

### POST `/ai/conversations/{conversation_id}/messages`

Request:

```json
{
  "message": "Is Gulmarg open in January and what clothes should I pack?",
  "destination_slug": "kashmir",
  "trip_id": "uuid-or-null"
}
```

Response:

```json
{
  "message_id": "uuid",
  "answer": "Gulmarg is typically accessible in January, but road and gondola operations can be affected by snowfall. Pack layered thermals, waterproof boots, gloves, and a warm jacket.",
  "sources": [
    {
      "title": "Kashmir winter travel advisory",
      "category": "weather"
    }
  ],
  "tool_calls": [
    {
      "name": "weather_lookup",
      "status": "completed"
    }
  ]
}
```

## Smart Packing Assistant

### POST `/ai/packing-list`

Generates a packing list using destination, month, itinerary, group composition, and weather.

## Weather Intelligence

### GET `/weather/destinations/{destination_slug}`

Returns forecast and cached weather snapshot.

### POST `/trips/{trip_id}/weather-adjustments`

Returns proposed itinerary adjustments when weather changes.

### GET `/travel-alerts`

Filters:

- `destination`
- `severity`
- `active`

## Booking Requests

### POST `/booking-requests`

Generic booking request endpoint for hotel, taxi, guide, activity, houseboat, and custom requests.

### GET `/booking-requests`

Authenticated user sees their requests. Admins can filter all requests.

### GET `/booking-requests/{booking_id}`

### PATCH `/booking-requests/{booking_id}/status`

Admin/operator only.

### POST `/booking-requests/{booking_id}/messages`

Adds user/operator communication to a request.

## Reviews

### POST `/reviews`

### GET `/reviews`

### PATCH `/reviews/{review_id}`

### DELETE `/reviews/{review_id}`

## Notifications

### GET `/notifications`

### PATCH `/notifications/{notification_id}/read`

### PATCH `/users/me/notification-preferences`

Supports email, push, SMS-ready, and WhatsApp-ready preferences.

## Admin APIs

All admin endpoints require RBAC permission checks and audit logs.

### Destination management

- `POST /admin/destinations`
- `PATCH /admin/destinations/{id}`
- `POST /admin/destinations/{id}/publish`

### Content management

- `POST /admin/places`
- `PATCH /admin/places/{id}`
- `POST /admin/media`
- `POST /admin/knowledge-documents`
- `POST /admin/knowledge-documents/{id}/approve`
- `POST /admin/knowledge-documents/{id}/reindex`

### Inventory management

- `POST /admin/hotels`
- `PATCH /admin/hotels/{id}`
- `POST /admin/activities`
- `PATCH /admin/activities/{id}`
- `POST /admin/restaurants`
- `PATCH /admin/restaurants/{id}`

### Operations

- `GET /admin/bookings`
- `PATCH /admin/bookings/{id}/status`
- `GET /admin/users`
- `PATCH /admin/users/{id}/status`
- `GET /admin/audit-logs`
- `GET /admin/analytics/overview`
- `GET /admin/system/logs`

## OpenAPI

FastAPI should generate OpenAPI automatically. The implementation should also maintain request/response examples and error cases so API docs remain useful to frontend and integration developers.

