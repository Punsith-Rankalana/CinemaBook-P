# CinemaBook

A cinema platform that replaces the cinema hall. Film owners upload films and set ticket prices, watchers buy a ticket and stream the film in the browser, and a built-in social network lets everyone post, follow, comment and share short clips.

> **Status:** Phases 1-4 (foundation, film owner side, watcher side, social platform) are built. Messaging, avatars, admin tools and a mobile app are planned. See the [Roadmap](#roadmap) and [Known limitations](#known-limitations).

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [API overview](#api-overview)
- [How the key features work](#how-the-key-features-work)
- [Database migrations](#database-migrations)
- [Roadmap](#roadmap)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)

## Features

### Film owners
- Register and log in as a film owner
- Create a film, upload the video (MP4, MKV, MOV or AVI, up to 10 GB) and set the ticket price
- Publish and unpublish films; recover a film stuck in `PROCESSING` with **Mark Ready**
- Edit film details and change the price (every price change is kept in a price history)
- Dashboard with film list, tickets sold and revenue
- Start Stripe Connect onboarding for payouts (simulated in development)

### Watchers
- Register, browse published films and buy a ticket (one ticket per film)
- Stream the film with short-lived signed URLs and resume where you left off
- One active device per account: logging in on a second device signs the first one out
- Request server-side clips, watermarked with the viewer's user ID, up to 5 minutes in total per ticket

### Social
- Text posts with an optional film tag; posts are deleted automatically after 5 days
- Follow users, follower feed, user search and public profile pages
- Hashtags with a trending list and a page per tag
- Likes on posts
- A comment thread and a community post feed on every film page

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 3.2, Spring Security, Spring Data JPA (Hibernate 6), Bean Validation |
| Authentication | JWT (jjwt) access tokens with rotating refresh tokens, BCrypt password hashing |
| Database | PostgreSQL, Flyway migrations |
| Sessions | Redis (active device per user) |
| Media | FFmpeg (clip extraction and watermarking) |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query, Zustand, React Hook Form with Zod, Axios |
| Tooling | Maven, Docker Compose (PostgreSQL 16, Redis 7) |

## Architecture

The backend is split into layers:

- `api`: REST controllers and request/response DTOs (Java records). Controllers only map HTTP and contain no business logic.
- `application`: services that implement the use cases (auth, films, tickets, streaming, social) and the scheduled cleanup jobs.
- `domain`: interfaces and value objects for the parts expected to change (payments, storage, streaming, user roles).
- `infrastructure`: JPA entities and repositories, JWT and Redis security, and the concrete providers (local storage, Stripe, local streaming).

The design follows SOLID, with the Open/Closed principle applied where requirements are likely to change:

| Concern | Interface | Current implementation | To add another provider |
|---|---|---|---|
| Payments | `PaymentProvider` | `StripePaymentProvider` (mock mode by default) | Implement the interface and change the bean in `PaymentConfig` |
| File storage | `StorageProvider` | `LocalStorageProvider` (dev), `S3StorageProvider` (prod stub) | Add a class and activate it with a Spring profile |
| Streaming and clips | `StreamingProvider` | `LocalStreamingProvider` | Implement the interface and change the bean in `StreamingConfig` |

Two classes still reference concrete providers directly: `BankLinkService` (Stripe Connect calls) and `StreamingController` (local stream-token validation). They would move behind interfaces when real providers are added.

## Project structure

```
cinemabook/
├── docker-compose.yml           PostgreSQL + Redis for local development
├── backend/                     Spring Boot API
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/cinemabook/
│       │   ├── api/             controllers and DTO records
│       │   ├── application/     services (use cases) and scheduled jobs
│       │   ├── config/          security, CORS, provider wiring
│       │   ├── domain/          interfaces and value objects
│       │   ├── infrastructure/  JPA, JWT/Redis security, storage, Stripe, streaming
│       │   └── shared/          ApiResponse, exceptions, utilities
│       └── resources/
│           ├── application.properties
│           └── db/migration/    Flyway SQL migrations
└── frontend/                    React + TypeScript app
    └── src/
        ├── components/          auth guard, social widgets
        ├── hooks/               auth and React Query hooks
        ├── pages/               auth, dashboard, owner, watcher, social
        ├── services/            Axios client and API modules
        ├── store/               Zustand auth store
        └── types/               TypeScript models that mirror the API
```

## Getting started

### Prerequisites

- JDK 21
- Node.js 20 or newer
- Docker Desktop (or a local PostgreSQL and Redis)
- FFmpeg, if you want real watermarked clips (optional for the rest of the app)

### 1. Start PostgreSQL and Redis

```bash
docker compose up -d
```

This starts PostgreSQL on port 5432 (database `cinemabook_db`, user `cinemabook`) and Redis on port 6379. Redis is required: login uses it to track the active device.

### 2. Run the backend

Run `CinemaBookApplication` from IntelliJ, or:

```bash
cd backend
mvn spring-boot:run
```

Flyway creates the schema on first start. The API is served at `http://localhost:8082/api/v1` and a health check is at `/api/v1/actuator/health`.

### 3. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000`.

### 4. Try it

1. Register a **film owner**, upload a short MP4, click **Mark Ready** if the film is still `PROCESSING`, then **Publish**.
2. In a second browser or a private window, register a **watcher**, open the film, buy a ticket (payments are simulated) and watch it.

Use a second browser or a private window for the second role. Tokens are kept in `localStorage`, so two roles in the same browser overwrite each other.

### Changing the backend port

The port appears in several places. Keep them in sync:

- `server.port` and `cinemabook.storage.local-base-url` in `backend/src/main/resources/application.properties`
- `VITE_API_URL` in `frontend/.env`
- the proxy `target` in `frontend/vite.config.ts`

## Configuration

Backend settings have development defaults in `application.properties` and can be overridden with environment variables (for example in the IntelliJ run configuration).

| Variable | Default | Purpose |
|---|---|---|
| `DB_USERNAME` | `cinemabook` | PostgreSQL user |
| `DB_PASSWORD` | `cinemabook_secret` | PostgreSQL password |
| `REDIS_HOST` | `localhost` | Redis host |
| `REDIS_PORT` | `6379` | Redis port |
| `REDIS_PASSWORD` | empty | Redis password |
| `JWT_SECRET` | development placeholder | HMAC signing key, at least 32 characters |
| `CORS_ORIGINS` | `http://localhost:3000` | Allowed frontend origins, comma-separated |
| `STRIPE_MOCK` | `true` | `true` simulates Stripe, no real charges |
| `STRIPE_SECRET_KEY` | `sk_test_mock` | Stripe secret key (unused in mock mode) |
| `STRIPE_RETURN_URL` | `http://localhost:3000/owner/bank/return` | Where Stripe Connect sends the owner back |

Other properties: `cinemabook.storage.local-path` (default `~/cinemabook-storage`, where uploaded films and clips are stored) and `cinemabook.storage.local-base-url`.

Frontend: `VITE_API_URL` in `frontend/.env`.

The credentials in `docker-compose.yml` and `application.properties` are for local development only.

## API overview

All endpoints live under `/api/v1` (about 50 in total). Responses use a common envelope: `{ "success": true, "data": ..., "error": null, "timestamp": ... }`.

| Area | Prefix | What it covers |
|---|---|---|
| Auth | `/auth` | Register (watcher or film owner), login, refresh, logout |
| Users | `/users` | Current user, public profile by username, user search |
| Film owner | `/owner` | Create film, confirm upload, mark ready, publish, edit, price and price history, stats, bank linking (requires `FILM_OWNER`) |
| Films | `/films` | Browse published films, film details |
| Watcher | `/watcher` | Buy ticket, list tickets, watch progress, start stream, request clip, clip history (requires `WATCHER`) |
| Files | `/files` | Token-gated video stream, clip download, development upload |
| Social | `/social` | Posts, feed, likes, follows, hashtags, film comments |

## How the key features work

**Authentication and single-device login.** Access tokens last 15 minutes. Refresh tokens last 7 days and are rotated on every use; only a SHA-256 hash of each refresh token is stored. On login the device ID is written to Redis under `cinemabook:session:{userId}`. `JwtAuthFilter` rejects any token whose device ID does not match, so logging in on a new device invalidates the old one.

**Tickets and streaming.** A watcher can hold one ticket per film. `POST /watcher/stream/start` checks the ticket and returns a signed stream URL that expires after 4 hours. `GET /files/stream?token=...` validates the token and serves the film in 1 MB HTTP range chunks with `Content-Disposition: inline` and `Cache-Control: no-store`. The `<video>` element sends no `Authorization` header, so the signed token in the URL is the credential for this route.

**Clips.** Each ticket carries a budget of 300 seconds. A clip request is checked against the remaining budget, the seconds are deducted up front (and refunded if extraction fails), and FFmpeg cuts the clip and burns in a watermark with the viewer's user ID and a timestamp.

**Posts and auto-delete.** Every post is created with `auto_delete_at = now + 5 days`. Feed and profile queries exclude expired posts, and an hourly `@Scheduled` job deletes them. Hashtags are extracted from the post text with the pattern `#(\w+)` and linked through a join table.

## Database migrations

The schema is owned by Flyway (Hibernate runs with `ddl-auto=validate`).

```
db/migration/
├── V1__foundation_schema.sql     users, profiles, films, tickets, posts, follows, messaging, payments
├── V2__performance_indexes.sql
├── V4__phase2_film_owner.sql     upload jobs, price history, payouts
├── V5__phase3_streaming.sql      streaming sessions, clip jobs, watch events
└── V6__phase4_social.sql         hashtags, film comments, shares
```

There is no V3; it was removed during development, and Flyway only needs increasing version numbers. Never edit a migration that has already run. Add a new one instead.

## Roadmap

| Phase | Scope | Status |
|---|---|---|
| 1 | Foundation: auth, roles, JWT, single-device sessions, schema | Done |
| 2 | Film owner: upload, pricing, bank linking | Done (Stripe simulated, local storage) |
| 3 | Watcher: tickets, streaming, watermarked clips | Done (signed URLs, no Widevine DRM) |
| 4 | Social: posts, feed, follows, hashtags, film comments | Done |
| 5 | Messaging: direct messages, groups, ephemeral photos and clips | Planned |
| 6 | Avatar builder and avatar posts | Planned |
| 7 | Admin dashboard, analytics, notifications, email verification | Planned |
| 8 | Mobile app (React Native) | Planned |

## Known limitations

### Simulated or incomplete

1. **Payments and bank linking are simulated.** `STRIPE_MOCK=true` returns fake charge and account IDs. The real Stripe SDK is not wired in.
2. **Storage is local disk only.** `S3StorageProvider` is a stub.
3. **This is not DRM.** Signed short-lived URLs, range streaming and no-cache headers deter casual downloading, but Widevine is not implemented and a browser cannot block screen recording. The clip feature is a sanctioned, watermarked alternative, not a block.
4. **Clips have no UI to view or download them yet.** The watch page creates clips, but they are only reachable through `GET /watcher/clips/history`. Sharing clips in chats and posts arrives with Phase 5.
5. **Posting is text-only in the UI.** The API accepts image and clip media URLs, but there is no media upload flow for posts yet.
6. **The feed shows posts from people you follow.** Your own posts appear on your profile.
7. **Email verification is not implemented.** Accounts are active immediately after registration.
8. **Hashtag post counts are not decremented when posts auto-expire,** so trending counts can drift upward over time.

### Before a public launch

1. Replace `JWT_SECRET` and all database and Redis credentials, and set `CORS_ORIGINS` to the real frontend origin.
2. Remove or lock down the development routes. `PUT /files/upload/**` and `GET /files/clips/**` are unauthenticated.
3. Remove the fallback in `LocalStreamingProvider` that, when FFmpeg is missing, copies the whole source film as the "clip" with no watermark.
4. Switch to real Stripe, S3 or R2 storage and a CDN with signed URLs (and Widevine if DRM is required).
5. Tokens are stored in `localStorage`. Consider httpOnly cookies and a Content-Security-Policy, and serve everything over HTTPS.

## Troubleshooting

| Problem | Fix |
|---|---|
| Upload or video fails with 403 or does not load | The backend port must match everywhere. See [Changing the backend port](#changing-the-backend-port). |
| Login fails or hangs | Check that Redis is running. It stores the active device for each user. |
| Database connection refused on startup | Start PostgreSQL (`docker compose up -d`) and check `DB_USERNAME` and `DB_PASSWORD`. |
| Flyway warns that your PostgreSQL version is untested | Flyway 9 warns on PostgreSQL newer than 15. It is a warning, not an error. |
| `cannot find symbol` on getters or builders in IntelliJ | Install the Lombok plugin and enable annotation processing (Settings > Build, Execution, Deployment > Compiler > Annotation Processors). |
| A film is stuck in `PROCESSING` | Click **Mark Ready** on the owner dashboard. If it reports the file is missing, upload the video again. |
| Clips have no watermark | FFmpeg is not installed or not on `PATH`. Install it (for example `winget install Gyan.FFmpeg`) and restart the backend. |
