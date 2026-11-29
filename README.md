# Aurora Airways — Flight Booking Website

A full-stack flight booking demo: a vanilla-JS frontend over an Express API that serves a simulated, Air India-styled flight dataset. Search, seat selection, and multi-passenger booking are implemented end to end; the flight data, payments, and airline "integration" are simulated, not live.

**Live demo:** https://flight1.vercel.app

## Overview

The backend (`backend.js`) is a Node.js Express server that exposes a small REST API and serves the static frontend. Flights come from an in-memory array modeled on Air India routes and aircraft (DEL–BOM, DEL–LHR, etc.), with per-class pricing and seat counts. The code is written as "Air India API integration patterns," but there is no live airline API — responses are generated from the hardcoded dataset.

Bookings, passenger details, and payment info are accepted and handled in memory for the demo; there is no database or real payment processing.

## Architecture

```mermaid
flowchart LR
    BR["Browser (vanilla JS frontend)"] --> API["Express API (backend.js)"]
    API --> SEARCH["Flight search (one-way / roundtrip)"]
    API --> DETAIL["Flight details + seat map"]
    API --> BOOK["Booking (passengers, contact, payment)"]
    SEARCH --> DATA["In-memory flight dataset"]
    DETAIL --> DATA
    BOOK --> STORE["In-memory booking store"]
    API --> VERCEL["Served on Vercel"]
```

## Features

- Flight search by origin, destination, date, and class, for one-way or round trips.
- Flight details with a generated seat map and per-class pricing (economy / business / first).
- Multi-passenger booking with contact and (simulated) payment details.
- Static frontend served directly by the Express server.

## API

| Method | Route | Purpose |
|--------|-------|---------|
| POST | `/api/flights/search` | Search flights for a route, date, and class |
| GET | `/api/flights/:flightId` | Flight details, including a generated seat map |
| POST | `/api/bookings` | Create a booking from flight, passengers, contact, and payment |

Responses are built from the in-memory dataset; available-seat counts are randomized per request for the demo.

## Tech stack

- **Runtime:** Node.js (>= 14)
- **Backend:** Express, with `cors`, `uuid`, and `moment`
- **Frontend:** HTML, CSS, vanilla JavaScript
- **Hosting:** Vercel

## Run locally

```bash
git clone https://github.com/HarshaAlamanda/aurora-airways-booking.git
cd aurora-airways-booking
npm install
npm start
```

The server listens on `http://localhost:3000` (or `PORT`) and serves both the API and the frontend.

## Notes

- The flight data is static and simulated; this is a booking-flow demo, not a connection to any real airline system.
- Bookings are not persisted and payments are not processed — do not enter real card details.
