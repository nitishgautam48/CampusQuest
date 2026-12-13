# CampusQuest Tech Stack

A beginner-friendly guide to every core technology in CampusQuest: what it is, why we use it, and where it lives in the repo. Read this before picking up a coding issue so you know which part of the stack you will be working in.

> **Status legend:** ✅ **In repo** = already installed and wired up in the current scaffold. 🗓️ **Planned** = part of the project design, added by upcoming issues.

## Table of Contents

- [Stack at a Glance](#stack-at-a-glance)
- [How the Stack Connects](#how-the-stack-connects)
- [1. Monorepo & Tooling](#1-monorepo--tooling)
  - [pnpm Workspaces](#pnpm-workspaces)
  - [GitHub Actions (CI)](#github-actions-ci)
- [2. Frontend & Retro UI](#2-frontend--retro-ui)
  - [Vite, React and TypeScript](#vite-react-and-typescript)
  - [Tailwind CSS and NES.css](#tailwind-css-and-nescss)
- [3. Map & 2D Game Layer](#3-map--2d-game-layer)
  - [Leaflet, react-leaflet and OpenStreetMap](#leaflet-react-leaflet-and-openstreetmap)
  - [Phaser 3 and Tiled](#phaser-3-and-tiled)
  - [Howler.js](#howlerjs)
- [4. Backend & Security](#4-backend--security)
  - [Node.js and Fastify](#nodejs-and-fastify)
  - [OAuth, httpOnly Cookie Sessions and DEV_AUTH](#oauth-httponly-cookie-sessions-and-dev_auth)
  - [Sharp](#sharp)
- [5. Database & Shared Logic](#5-database--shared-logic)
  - [Docker and PostgreSQL 16](#docker-and-postgresql-16)
  - [Prisma ORM](#prisma-orm)
  - [Zod and packages/shared](#zod-and-packagesshared)

## Stack at a Glance

| Layer               | Technologies                                                      | Lives in                                                     |
| :------------------ | :---------------------------------------------------------------- | :----------------------------------------------------------- |
| Monorepo & Tooling  | pnpm Workspaces, GitHub Actions, ESLint, Prettier, Vitest         | root `package.json`, `.github/workflows/`                    |
| Frontend & Retro UI | Vite, React, TypeScript, Tailwind CSS, NES.css                    | `apps/web/`                                                  |
| Map & 2D Game Layer | Leaflet, react-leaflet, OpenStreetMap, Phaser 3, Tiled, Howler.js | `apps/web/src/features/`, `assets/`                          |
| Backend & Security  | Node.js, Fastify, OAuth, cookie sessions, DEV_AUTH, Sharp         | `apps/api/`                                                  |
| Database & Shared   | Docker, PostgreSQL 16, Prisma, Zod, `packages/shared`             | `docker-compose.yml`, `apps/api/prisma/`, `packages/shared/` |

## How the Stack Connects

```mermaid
flowchart LR
  subgraph Browser["apps/web (Vite + React + TS)"]
    UI["Retro UI<br/>Tailwind + NES.css"]
    MAP["Map tab<br/>Leaflet + OSM"]
    GAME["Explore tab<br/>Phaser 3 + Tiled"]
    SFX["Howler.js SFX"]
  end

  subgraph Shared["packages/shared"]
    ZOD["Zod schemas + TS types"]
    HOURS["isOpenAt() IST hours engine"]
    BUS["React-Phaser event bus types"]
  end

  subgraph Server["apps/api (Node.js + Fastify)"]
    ROUTES["REST routes / modules"]
    AUTH["OAuth + cookie sessions<br/>DEV_AUTH locally"]
    IMG["Sharp image pipeline"]
    PRISMA["Prisma Client"]
  end

  DB[("PostgreSQL 16<br/>Docker container")]

  UI --> ROUTES
  MAP --> ROUTES
  GAME <--> BUS
  Browser -. imports .-> Shared
  Server -. imports .-> Shared
  ROUTES --> AUTH
  ROUTES --> IMG
  ROUTES --> PRISMA
  PRISMA --> DB
```

**In words:**

1. The **frontend** (`apps/web`) runs on Vite at `http://localhost:5173`. In development, Vite proxies `/api` and `/health` requests to the API.
2. The **API** (`apps/api`) is a Fastify server on `http://localhost:3001`. It validates input with Zod, handles auth, and talks to the database through Prisma.
3. **PostgreSQL 16** runs locally in Docker (`docker-compose.yml`) and is the single source of truth for places, hours, menus, lore, trivia, quests, badges and XP.
4. **`packages/shared`** is imported by both apps, so the frontend and backend always use the same types, validation rules and business logic.

---

## 1. Monorepo & Tooling

### pnpm Workspaces

**Status:** ✅ In repo

- **What it is:** pnpm is a fast, disk-efficient package manager. Its _workspaces_ feature manages several packages inside one repository.
- **Use in CampusQuest:** `pnpm-workspace.yaml` registers `apps/*` and `packages/*`, so `apps/web`, `apps/api` and `packages/shared` live in one repo. The apps import shared code as `@campusquest/shared` (a `workspace:` dependency) instead of copy-pasting it. Root scripts such as `pnpm dev`, `pnpm lint`, `pnpm typecheck`, `pnpm test` and `pnpm build` run across every workspace at once, and `pnpm dev:web` / `pnpm dev:api` start a single app.
- **Docs:** [pnpm Workspaces](https://pnpm.io/workspaces)

### GitHub Actions (CI)

**Status:** ✅ In repo

- **What it is:** GitHub's built-in automation service that runs jobs on every push or Pull Request.
- **Use in CampusQuest:** `.github/workflows/ci.yml` runs on every PR to `main`. It installs dependencies with `pnpm install --frozen-lockfile`, then runs `pnpm db:validate` (Prisma schema check), `pnpm lint` (ESLint), `pnpm typecheck` (TypeScript), `pnpm test` (Vitest) and `pnpm build`. A PR must pass all of these before review, so run the same commands locally first.
- **Docs:** [GitHub Actions](https://docs.github.com/en/actions)

---

## 2. Frontend & Retro UI

### Vite, React and TypeScript

**Status:** ✅ In repo

- **What they are:**
  - **Vite:** a dev server and bundler with near-instant startup and hot reload.
  - **React:** a component-based UI library.
  - **TypeScript:** JavaScript with static types, so mistakes are caught before the code runs.
- **Use in CampusQuest:**
  - `apps/web/vite.config.ts` runs the frontend on port `5173` and proxies `/api` and `/health` to the Fastify server, so the browser can call the backend without CORS issues in development.
  - The UI is built from React components. Each feature (the map, the explorer, quests, leaderboards and so on) gets its own folder under `apps/web/src/features/` to keep PRs from colliding.
  - TypeScript runs in strict mode across all workspaces (`pnpm typecheck`), and the frontend uses the same types as the API through `@campusquest/shared`, giving end-to-end type safety.
- **Docs:** [Vite](https://vite.dev/guide/) · [React](https://react.dev/) · [TypeScript](https://www.typescriptlang.org/docs/)

### Tailwind CSS and NES.css

**Status:** Tailwind CSS ✅ In repo · NES.css 🗓️ Planned

- **What they are:**
  - **Tailwind CSS:** utility-first CSS. You style elements with small classes such as `p-6` or `text-xl` directly in JSX.
  - **NES.css:** a CSS framework that gives an 8-bit, NES-style look (pixel borders, retro buttons, containers).
- **Use in CampusQuest:** Tailwind (wired in via the `@tailwindcss/vite` plugin) handles layout, spacing and responsiveness. NES.css adds the retro identity: pixel borders, 8-bit typography and game-like dialogs. Together they power the shared design tokens, including the day/night themes.
- **Docs:** [Tailwind CSS](https://tailwindcss.com/docs) · [NES.css](https://nostalgic-css.github.io/NES.css/)

---

## 3. Map & 2D Game Layer

### Leaflet, react-leaflet and OpenStreetMap

**Status:** 🗓️ Planned

- **What they are:**
  - **Leaflet:** a lightweight, open-source library for interactive maps.
  - **react-leaflet:** React components that wrap Leaflet.
  - **OpenStreetMap (OSM):** free, community-made map data and tiles.
- **Use in CampusQuest:** the **Map tab** shows IIIT Allahabad and Jhalwa on OSM tiles. Approved places from the `Place` table appear as custom category markers (food, chai stalls, services) with popups for price, rating and live open/closed status. Quick-jump buttons fly the map to key areas, and filters narrow results by budget, rating, category and IST timings. No API key is needed, but contributors must follow OSM's tile usage policy and show attribution.
- **Docs:** [Leaflet](https://leafletjs.com/reference.html) · [react-leaflet](https://react-leaflet.js.org/) · [OpenStreetMap tile usage policy](https://operations.osmfoundation.org/policies/tiles/)

### Phaser 3 and Tiled

**Status:** 🗓️ Planned

- **What they are:**
  - **Phaser 3:** an HTML5 2D game framework (rendering, input, physics, cameras).
  - **Tiled:** a free map editor that exports tilemaps as JSON.
- **Use in CampusQuest:** the **Explore tab** hosts an isolated Phaser game, a retro 2D walk through the IIITA campus and across the Main Gate into Jhalwa.
  - Campus maps are drawn in Tiled and loaded as JSON tilemaps (stored under `assets/tiles/`).
  - **Arcade Physics** handles player movement and wall collisions.
  - Approved places spawn dynamically as **NPCs and stalls** with live prices and ratings.
  - A **day/night lighting** layer follows the real IST time.
  - The game talks to the React UI only through a **typed event bus** whose contracts live in `packages/shared`, so the game and the UI stay decoupled.
- **Docs:** [Phaser](https://docs.phaser.io/) · [Tiled](https://doc.mapeditor.org/en/stable/)

### Howler.js

**Status:** 🗓️ Planned

- **What it is:** a small JavaScript audio library that works the same way across browsers.
- **Use in CampusQuest:** a lightweight sound-effects (SFX) manager plays 8-bit sounds (`assets/audio/`, under 50 KB each) for UI clicks, XP gains and game events. A **persistent mute toggle** remembers the player's choice across sessions.
- **Docs:** [Howler.js](https://howlerjs.com/)

---

## 4. Backend & Security

### Node.js and Fastify

**Status:** ✅ In repo (Helmet 🗓️ Planned)

- **What they are:**
  - **Node.js:** the JavaScript runtime the API runs on.
  - **Fastify:** a fast, low-overhead web framework with a plugin system.
- **Use in CampusQuest:**
  - `apps/api/src/app.ts` builds the Fastify server (`buildApp()`), and `src/index.ts` starts it on port `3001`.
  - **CORS** (`@fastify/cors`) only allows the origins in `CORS_ORIGIN` (the Vite dev server by default) and sends credentials so cookies work.
  - **Health checks:** `GET /health` (API is up) and `GET /health/db` (database reachable through Prisma).
  - Features are organised as modules under `apps/api/src/modules/` (places, reviews, quests and so on), each registering its own routes.
  - **Helmet** (`@fastify/helmet`) will add standard security headers, and **auth/role middleware** will protect student-only and moderator-only routes.
- **Docs:** [Node.js](https://nodejs.org/docs/latest/api/) · [Fastify](https://fastify.dev/docs/latest/) · [@fastify/cors](https://github.com/fastify/fastify-cors) · [@fastify/helmet](https://github.com/fastify/fastify-helmet)

### OAuth, httpOnly Cookie Sessions and DEV_AUTH

**Status:** 🗓️ Planned (environment variables already defined in `.env.example`)

- **What they are:**
  - **OAuth (GitHub / Google):** lets users sign in with an existing account instead of a new password.
  - **httpOnly cookie sessions:** the session ID is kept in a cookie that JavaScript cannot read, which protects it from XSS theft.
  - **DEV_AUTH:** a local-only shortcut that skips real OAuth during development.
- **Use in CampusQuest:**
  - `GITHUB_*` and `GOOGLE_*` variables configure the OAuth apps, and callbacks land on `/api/auth/github/callback` and `/api/auth/google/callback`.
  - `SESSION_SECRET` signs the session cookie.
  - Every user is a `Profile` with a `role` of `student` (default) or `moderator`. Emails in `MODERATOR_EMAILS` get moderator rights to approve or reject submissions.
  - With `DEV_AUTH=true` you can switch instantly between student and moderator test accounts, with no OAuth setup needed locally.
- **Docs:** [GitHub OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps) · [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2) · [HTTP cookies (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)

### Sharp

**Status:** 🗓️ Planned

- **What it is:** a high-performance Node.js image processing library.
- **Use in CampusQuest:** every user photo upload (`PlacePhoto`) goes through a security pipeline before it is stored:
  1. **Magic-byte check:** confirms the file really is an image, whatever its extension says.
  2. **Resize** to sensible dimensions.
  3. **Convert to WebP** for smaller files.
  4. **Strip EXIF/GPS metadata**, so students' locations and device details are never leaked.

  Processed images are then held for moderator approval.

- **Docs:** [Sharp](https://sharp.pixelplumbing.com/)

---

## 5. Database & Shared Logic

### Docker and PostgreSQL 16

**Status:** ✅ In repo

- **What they are:**
  - **Docker:** runs software in isolated containers.
  - **PostgreSQL 16:** a robust open-source relational database.
- **Use in CampusQuest:** `docker-compose.yml` starts a `postgres:16` container (`campusquest-postgres`) on port `5432`, with a named volume (`campusquest_pgdata`) so data survives restarts and a health check (`pg_isready`). Run `docker compose up -d` and every contributor gets the same database without installing Postgres by hand. It is the single source of truth for places, hours, menus, lore, trivia, NPCs, quests, badges, XP and moderation data.
- **Docs:** [Docker Compose](https://docs.docker.com/compose/) · [PostgreSQL 16](https://www.postgresql.org/docs/16/)

### Prisma ORM

**Status:** ✅ In repo (migrations and seeding 🗓️ Planned)

- **What it is:** a TypeScript ORM. You describe tables in a schema file, and Prisma generates a fully typed client and SQL migrations.
- **Use in CampusQuest:**
  - **Schema:** `apps/api/prisma/schema.prisma` defines models including `Profile`, `Place`, `PlaceHour`, `PlaceItem`, `PlacePhoto`, `PlaceLore`, `TriviaQuestion`, `Npc`, `Review`, `Quest`, `UserQuest`, `Badge`, `UserBadge`, `XpEvent`, `MinigameScore`, `Report` and `AuditLog`. This file is protected (CODEOWNERS), so only change it when your issue asks for it.
  - **Client:** `apps/api/src/lib/prisma.ts` exports a single shared Prisma Client.
  - **Scripts:** `pnpm db:validate` (also run in CI) and `pnpm db:generate`.
  - **Atomic transactions** keep the **XP ledger** consistent: an approved submission writes an `XpEvent` and updates the profile's `xp` in one transaction.
  - **Migrations and idempotent seeding** (`prisma migrate dev`, `prisma db seed` with `seed.ts`) will let everyone load the same starter data safely, any number of times.
- **Docs:** [Prisma](https://www.prisma.io/docs)

### Zod and packages/shared

**Status:** Zod ✅ In repo · shared schemas, `isOpenAt()` and event bus types 🗓️ Planned

- **What they are:**
  - **Zod:** a TypeScript-first schema validation library. One schema gives you both runtime validation and an inferred static type.
  - **`packages/shared`:** the workspace package (`@campusquest/shared`) used by both apps.
- **Use in CampusQuest:**
  - **Already in use:** `apps/api/src/index.ts` validates the API's environment variables (`HOST`, `PORT`, `CORS_ORIGIN`) with a Zod schema at startup, so a bad config fails fast.
  - **Single source of truth:** a schema such as a place submission is written once with Zod in `packages/shared`. React forms use it for client-side validation, Fastify routes use it to validate requests, and `z.infer` gives both sides the same TypeScript type.
  - **IST hours engine (`isOpenAt()`):** decides whether a place is open at a given India Standard Time, including overnight stalls (for example, open at 3 AM). The map filters and the Phaser NPCs both use it.
  - **React-Phaser event bus contracts:** typed event names and payloads, so the React UI and the Phaser game exchange messages safely.
  - Changes here affect every app, so this folder is protected (CODEOWNERS) and needs maintainer review.
- **Docs:** [Zod](https://zod.dev/) · [pnpm workspace protocol](https://pnpm.io/workspaces#workspace-protocol-workspace)

---

_Spotted something outdated as the stack evolves? Update this file in the same PR that changes the technology._
