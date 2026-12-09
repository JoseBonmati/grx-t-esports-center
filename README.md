# GRX-T Esports Center — Booking System

Multi-platform booking system for gaming PCs, VIP streaming booths, and competitive esports rooms at **GRX-T Esports Center**.

## Repository Structure
- `database/`: SQL creation/seed scripts and backup utilities.
- `docs/`: Official deliverables (PDFs) and system/UI diagrams.
- `src/backend/`: REST API service and business rules.
- `src/desktop-client/`: Reception desktop application.
- `src/mobile-android/`: Android client application for players.

## Core API Overview (Planned)
- `GET /api/resources/availability` — Check available 1-hour time slots by date and category.
- `POST /api/bookings` — Create a new confirmed booking.
- `GET /api/bookings/me` — Retrieve active and past bookings for the logged-in user.
- `PATCH /api/bookings/{id}` — Modify or cancel an existing booking (>2h policy for clients).