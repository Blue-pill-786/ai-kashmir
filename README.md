# AI Kashmir

AI Kashmir is a production-grade AI travel planning and concierge SaaS platform focused first on Kashmir and designed to expand to other destinations without rewriting the core product.

This repository is currently in Milestone 1: system design, schema, API specifications, UI wireframes, and implementation roadmap.

## Milestone 1 artifacts

- [System Architecture](docs/architecture.md)
- [Database Schema](docs/database-schema.md)
- [API Specification](docs/api-specification.md)
- [UI Wireframes](docs/ui-wireframes.md)
- [Implementation Roadmap](docs/implementation-roadmap.md)
- [Proposed Folder Structure](docs/folder-structure.md)

## Product scope

The platform will support:

- AI itinerary generation
- RAG-powered travel assistant
- Destination explorer
- Hotels, restaurants, activities, taxis, guides, and houseboats
- Weather-aware itinerary intelligence
- Saved trips and user dashboard
- Booking request workflows
- Admin dashboard
- Notifications
- Secure authentication and role-based access
- Production observability, testing, and deployment

## Architecture principle

Kashmir is the first destination, not a hard-coded assumption. All destination content, travel rules, recommendations, and AI retrieval knowledge are modeled as destination-scoped data so the same platform can later support Ladakh, Himachal, Kerala, Bali, Japan, or any other region.

