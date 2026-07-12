# UI Wireframes

These are low-fidelity product wireframes for Milestone 1. Visual design will be built later using Tailwind CSS, shadcn/ui, Framer Motion, and a Kashmir-inspired visual language.

## Public homepage

```text
┌─────────────────────────────────────────────────────────────┐
│ AI Kashmir                         Destinations Login Start  │
├─────────────────────────────────────────────────────────────┤
│ Hero                                                        │
│ "Plan your Kashmir trip with an AI local concierge"         │
│ [Budget] [Days] [Month] [Plan my trip]                     │
│ Background: seasonal Kashmir imagery                       │
├─────────────────────────────────────────────────────────────┤
│ Trust strip: weather-aware | local knowledge | booking help │
├─────────────────────────────────────────────────────────────┤
│ Popular plans: Family | Honeymoon | Snow | Luxury | Budget  │
├─────────────────────────────────────────────────────────────┤
│ Destination highlights: Srinagar | Gulmarg | Pahalgam       │
├─────────────────────────────────────────────────────────────┤
│ How it works: Tell us → AI plans → Customize → Request      │
├─────────────────────────────────────────────────────────────┤
│ Footer: company, policies, emergency disclaimer, contact    │
└─────────────────────────────────────────────────────────────┘
```

## Trip planner

```text
┌─────────────────────────────────────────────────────────────┐
│ Stepper: Basics → Style → Interests → Review                │
├─────────────────────────────────────────────────────────────┤
│ Destination: Kashmir                                        │
│ Budget: [amount] [currency]                                 │
│ Days: [-] 6 [+]                                             │
│ Travel Month: [January v]                                   │
│ Arrival: [Srinagar v] Departure: [Srinagar v]                │
├─────────────────────────────────────────────────────────────┤
│ Travel Style                                                │
│ [Family] [Couple] [Adventure] [Luxury] [Budget] [Food]      │
├─────────────────────────────────────────────────────────────┤
│ Interests                                                   │
│ [Snow] [Gondola] [Houseboat] [Cafés] [Hidden Gems]          │
├─────────────────────────────────────────────────────────────┤
│ Live side panel                                             │
│ - Expected weather                                          │
│ - Budget hint                                               │
│ - Popular route                                             │
│ [Generate itinerary]                                        │
└─────────────────────────────────────────────────────────────┘
```

## Generated itinerary

```text
┌─────────────────────────────────────────────────────────────┐
│ 6-Day Family Winter Kashmir Trip       [Save] [Download]    │
├─────────────────────────────────────────────────────────────┤
│ Cost estimate: ₹76,000  Confidence: Medium                  │
│ Weather notes: Snow possible in Gulmarg                     │
├─────────────────────────────────────────────────────────────┤
│ Day tabs: Day 1 Day 2 Day 3 Day 4 Day 5 Day 6               │
├───────────────────────────────┬─────────────────────────────┤
│ Timeline                      │ Map                         │
│ 09:00 Arrival Srinagar        │ Pins and route preview       │
│ 12:30 Lunch recommendation    │                             │
│ 15:00 Dal Lake shikara        │                             │
│ 19:00 Houseboat check-in      │                             │
├───────────────────────────────┴─────────────────────────────┤
│ Sections: Hotels | Restaurants | Taxi | Packing | Safety     │
│ [Regenerate day] [Adjust for weather] [Request bookings]     │
└─────────────────────────────────────────────────────────────┘
```

## AI travel chat

```text
┌─────────────────────────────────────────────────────────────┐
│ AI Travel Assistant                 Destination: Kashmir     │
├───────────────────────┬─────────────────────────────────────┤
│ Suggested prompts     │ Chat                                │
│ - Is Gulmarg open?    │ User: What clothes should I pack?   │
│ - Taxi costs?         │ AI: Layered winter clothing...      │
│ - Road conditions?    │ Sources: Winter packing guide       │
│ - Best cafés?         │ Tool: weather lookup                │
├───────────────────────┴─────────────────────────────────────┤
│ Message input: [Ask anything about your trip...] [Send]      │
└─────────────────────────────────────────────────────────────┘
```

## Destination explorer

```text
┌─────────────────────────────────────────────────────────────┐
│ Kashmir                                                     │
│ Description, best season, safety summary                    │
├─────────────────────────────────────────────────────────────┤
│ Gallery / video carousel                                    │
├───────────────────────────────┬─────────────────────────────┤
│ Filters                       │ Interactive map              │
│ [Attractions] [Hotels]        │ Layer controls               │
│ [Food] [Activities]           │                             │
├───────────────────────────────┴─────────────────────────────┤
│ Cards: Gulmarg | Dal Lake | Pahalgam | Sonamarg | Yusmarg   │
└─────────────────────────────────────────────────────────────┘
```

## Hotel listing

```text
┌─────────────────────────────────────────────────────────────┐
│ Hotels in Kashmir                                           │
├───────────────┬─────────────────────────────────────────────┤
│ Filters       │ Results                                     │
│ Price         │ ┌ Hotel card ─────────────────────────────┐ │
│ Area          │ │ Image, name, rating, amenities, price   │ │
│ Amenities     │ │ [Wishlist] [View] [Request booking]     │ │
│ Availability  │ └─────────────────────────────────────────┘ │
│ Sort          │                                             │
└───────────────┴─────────────────────────────────────────────┘
```

## User dashboard

```text
┌─────────────────────────────────────────────────────────────┐
│ Sidebar: Trips | Favorites | Bookings | Chat | Downloads    │
├─────────────────────────────────────────────────────────────┤
│ Saved Trips                                                 │
│ ┌ Trip card ──────────────────────────────────────────────┐ │
│ │ Kashmir, Jan, 6 days | Status: Saved | [Open] [Share]   │ │
│ └─────────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│ Booking requests                                            │
│ Hotel request: Quoted | Taxi request: In review             │
└─────────────────────────────────────────────────────────────┘
```

## Admin dashboard

```text
┌─────────────────────────────────────────────────────────────┐
│ Admin: Overview | Content | Hotels | Activities | Bookings  │
│ Users | Reviews | Analytics | Logs | Roles                  │
├─────────────────────────────────────────────────────────────┤
│ KPI cards: Users | Trips generated | Bookings | AI cost      │
├───────────────────────────────┬─────────────────────────────┤
│ Pending approvals             │ Recent bookings              │
│ - Knowledge doc               │ - Hotel request              │
│ - Review                      │ - Taxi request               │
├───────────────────────────────┴─────────────────────────────┤
│ System health: API, worker, database, queue, AI provider     │
└─────────────────────────────────────────────────────────────┘
```

## Mobile priorities

Mobile UX should optimize for:

- Fast trip generation.
- Swipeable itinerary days.
- Sticky AI chat input.
- Map/list toggle.
- Offline-friendly saved favorites.
- Clear emergency/safety access.

