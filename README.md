# CuraNet — AI-Powered Healthcare Resource Redistribution Platform

> **A demo-first nonprofit healthcare resource catalogue for Mumbai and Thane.** CuraNet helps visitors understand fictional healthcare-equipment examples, learn an NGO-mediated assistance process, submit a Live enquiry for verified coordinator follow-up, and browse a transparent public reference directory of NGOs and CSR organisations.

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Node](https://img.shields.io/badge/Node-22-brightgreen)
![pnpm](https://img.shields.io/badge/pnpm-10.18.0-blue)
![React](https://img.shields.io/badge/React-19.2.1-61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-blue)

**Live static demo:** [curanett.netlify.app](https://curanett.netlify.app)

---

## Table of Contents

- [Important boundaries — please read first](#important-boundaries--please-read-first)
- [Demo mode vs Live mode](#demo-mode-vs-live-mode)
- [Features](#features)
- [Routes](#routes)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Catalogue data (Demo)](#catalogue-data-demo)
- [Public directory data](#public-directory-data)
- [Database](#database)
- [API (tRPC)](#api-trpc)
- [Authentication and roles](#authentication-and-roles)
- [Email notifications](#email-notifications)
- [Accessibility controls](#accessibility-controls-patient-and-provider-guide)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Available scripts](#available-scripts)
- [Deployment](#deployment)
- [Live operations status](#current-live-operations-status)
- [Testing](#testing)
- [Design direction](#design-direction)
- [Limitations and non-goals](#limitations-and-non-goals)
- [Repository contents at a glance](#repository-contents-at-a-glance)
- [License](#license)

---

## Important boundaries — please read first

CuraNet is intentionally transparent about what it is and is not:

- **Demo records are fictional.** The 30 equipment records, quantities, localities, provider IDs, conditions, and availability labels in Demo mode are illustrative examples only. They do **not** represent live inventory.
- **The directory is a public reference, not a partner network.** The 12 NGO/CSR entries link to public sources with a “last verified” date and a caution on every record. Inclusion does **not** mean registration, partnership, sponsorship, funding, availability, collection capacity, or a CuraNet referral route.
- **No medicines, marketplace, or allocation promises.** There is no medicine listing, exchange, delivery request, or redistribution workflow that allocates equipment. A Live enquiry is a workflow record for coordinator review — **not** a promise of allocation, eligibility, or partnership.
- **No invented contacts.** No organisation phone numbers, emails, testimonials, or relationships are fabricated. Demo request and NGO-inquiry forms that stay client-side do not send, store, or route data anywhere.
- **Live starts blank.** The Live workspace begins empty until verified enquiries are submitted and reviewed by authorised coordinators.

These boundaries are also documented in [`plan.md`](./plan.md), which records the original product scope, design direction, and delivery constraints.

---

## Demo mode vs Live mode

| | **Demo mode** | **Live mode** |
|---|---|---|
| Purpose | Learn the workflow with fictional examples | Verified coordinators review real enquiries |
| Catalogue | 30 fictional equipment records (client-side data) | Starts blank — no live records shown |
| Directory | 12 public reference entries with source URLs | Same public directory reference |
| Request flow | Client-side demonstration only; nothing is sent or stored server-side | Submitted via tRPC to the database (`liveEnquiries`) with rate limiting |
| Dashboard | Not applicable | Protected `/admin/live` workspace for verified coordinators/admins |
| Auth needed | No | Yes (Manus OAuth) for the dashboard; submission is public but validated + rate-limited |

The public page explains both modes under “Two modes, two responsibilities” for new NGO partners.

---

## Features

### Public experience (`client/src/pages/Home.tsx`)

- **Header & navigation** — wordmark, Browse / How it works / NGOs & CSR links, mobile menu, and a **Demo/Live mode switch** (persisted in `localStorage` as `curanet-mode`).
- **Hero & notice strip** — clear “demo data / not actual inventory” labelling and process explanation.
- **Stats row** — 6 featured examples from 30 records, 6 catalogue groups, 12 directory entries, 0 live allocations.
- **Process section** — numbered “what happens next” rail explaining the NGO-mediated assistance steps.
- **Catalogue (`Catalogue` component)**
  - Live search plus filters for group/category, locality/area, condition, and availability; filters update counts immediately and can be reset.
  - Sorting by listed date (Newest/Oldest using actual `listedDate` values).
  - Product cards with image, category, condition, availability, and a save (favourite) button.
  - Empty state with guidance to broaden filters.
- **Product detail (`/product/:id`)**
  - Image gallery with thumbnails and a zoom modal (keyboard accessible: Escape to close, focus trap, focus restore).
  - Record details: locality/area, condition, quantity (demo units), support type/model, inspection status, listed date, provider ID, availability.
  - Features & specifications list.
  - “Similar examples” from the same category (explicitly *not* an allocation or recommendation).
- **Favourites (`/favourites`)** — saved demo records persisted in the browser only (`localStorage` key `curanet-favourites`); no reservation is implied. In Live mode this page explains that Live starts blank.
- **Request assistance modal (`/request` and modal triggers)**
  - Validated fields: name, locality, region (Mumbai/Thane), phone, email, urgency, preferred contact method (Phone/Email/Either), and context.
  - **Demo mode:** client-side only — shows a safe confirmation repeating the chosen contact preference without echoing contact details.
  - **Live mode:** submits through `trpc.liveEnquiries.create` to the database.
- **Senior-friendly view** — accessibility controls (**Larger text**, **Higher contrast**) in the public shell; see [Accessibility controls](#accessibility-controls-patient-and-provider-guide).
- **NGO inquiry modal (`client/src/components/NGOInquiryModal.tsx`)** — client-side demonstration form (organisation, contact name, work email, inquiry) with validation, focus trapping, and an explicit “does not contact an organisation” confirmation.
- **Directory (`/directory`)** — filterable list of the 12 public reference entries by type (NGO/CSR) and area, each with official website, source URL, last-verified date, activities, and caution text. A downloadable `directory.csv` is generated from the same data (see Scripts).

### Live coordinator workspace (`/admin/live` — `client/src/pages/LiveAdminPage.tsx`)

- Sign-in gate using the existing Manus OAuth/session flow (`useAuth`, `startLogin`).
- Access states handled explicitly: loading → sign-in prompt → “not verified” notice → workspace.
- Only **admins** and **verified coordinators** (`role === "coordinator" && partnerVerified`) can open it; region access is enforced server-side as well.
- Filters by **region** (all permitted regions / Mumbai / Thane) and **status** (`new`, `reviewing`, `referred`, `closed`), with a live visible-count and Refresh.
- Status updates per enquiry via `trpc.liveEnquiries.updateStatus`.
- **Exports:** download filtered enquiries as **CSV** or **PDF** (`client/src/lib/exportEnquiries.ts`), with filenames like `curanet-live-enquiries-mumbai-new-2026-12-23.csv`.

### Platform / server capabilities (`server/`)

- Express server with `/api/health`, `/api/trpc`, OAuth routes, and `/api/platform/config.js` (public config whitelist — runtime secrets never enter the browser bundle). `server/_core/publicConfig.ts` exposes only named public runtime values; private keys stay server-side.
- tRPC procedures for auth session (`auth.me`, `auth.logout`) and Live enquiries (create/list/updateStatus).
- **Rate limiting** on enquiry creation: max 5 attempts per client per 15 minutes (`TOO_MANY_REQUESTS`).
- **Email notifications** to eligible verified coordinators after a Live enquiry is committed (SMTP via nodemailer; failure is logged and does not roll back the enquiry).
- Manus platform core modules: OAuth, JWT cookies, LLM, image generation, voice transcription, maps, data API, storage proxy, heartbeat, and notifications (see Project structure).

---

## Routes

Defined in `client/src/App.tsx` (Wouter) and mirrored for crawlers in `client/public/manus-routes.json`:

| Path | Page | Description |
|---|---|---|
| `/` | `Home` | Landing page: hero, modes explainer, process, featured catalogue, directory spotlight |
| `/browse` | `Home` | Full fictional equipment catalogue with search/filters |
| `/product/:id` | `Home` | Equipment detail with gallery, zoom, specs, similar examples |
| `/favourites` | `Home` | Saved demo records (browser-local) |
| `/request` | `Home` | Request assistance flow |
| `/directory` | `Home` | NGOs & CSR public reference directory |
| `/admin/live` | `LiveAdminPage` | Protected Live coordinator dashboard |
| `/404` / any unmatched | `NotFound` | Not-found page |

> Note: `plan.md` describes an earlier planned `/compare` route. The shipped router and route manifest above reflect the actual implemented routes.

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19.2.1, React DOM 19.2.1, TypeScript 5.9.3, Vite 7.3.7 |
| Routing | Wouter 3.7.1 (patched via `patches/wouter@3.7.1.patch`) |
| Styling | Tailwind CSS 4.1.14 (`@tailwindcss/vite`), `tw-animate-css`, custom CSS in `client/src/index.css` |
| UI components | shadcn/ui (“new-york” style, Radix primitives) — 53 components in `client/src/components/ui/`; configured by `components.json` |
| Icons / animation / charts | Lucide React, Framer Motion 12, Recharts 2.15 |
| Data fetching | TanStack React Query 5, tRPC 11 (`@trpc/client`, `@trpc/server`, `@trpc/react-query`), SuperJSON |
| Forms / validation | React Hook Form 7, `@hookform/resolvers`, Zod 4 |
| Backend | Node.js (ESM), Express 4.21, `tsx` for dev |
| Database | MySQL via Drizzle ORM 0.45 + `drizzle-kit` 0.31, `mysql2` driver |
| Auth | Manus OAuth + JWT (`jose`), cookie sessions |
| Email | Nodemailer 8 (SMTP) |
| Storage / cloud | AWS SDK S3 + presigner (platform storage helpers) |
| Testing | Vitest 2.1 |
| Tooling | pnpm 10.18.0 (pinned via `packageManager`), Prettier, esbuild |
| Deployment | Netlify static build (`netlify.toml`) or full Node server (`pnpm build && pnpm start`) |

This codebase is adapted from the Sandbox web-db-user template (React / Express / tRPC / Drizzle starter). Platform login, storage, and service contracts live in `server/_core/`; read the relevant helper before extending it. The platform serves managed `/manus-storage/` assets; the application does not register a second proxy. Platform configuration is readable and editable through `webdev.config`.

---

## Project structure

```
curanet/
├── client/
│   ├── public/
│   │   ├── manus-routes.json        # Crawler-visible route manifest
│   │   ├── directory.csv            # Generated directory export
│   │   ├── brand/curanet-logo.png
│   │   ├── medical/                 # Illustrations + per-record photos (web/records/)
│   │   └── __manus__/debug-collector.js
│   └── src/
│       ├── App.tsx                  # Routes + providers (theme, tooltip, toaster)
│       ├── main.tsx                 # React root, React Query + tRPC clients, auth-error redirect
│       ├── index.css                # Design system (warm white / forest green / charcoal / sage / beige)
│       ├── const.ts                 # Login helpers
│       ├── platform.d.ts
│       ├── contexts/ThemeContext.tsx
│       ├── data/
│       │   ├── products.ts          # 30 fictional equipment records + categories/conditions
│       │   └── directory.ts         # 12 NGO/CSR public reference entries
│       ├── hooks/                   # useComposition, useMobile, usePersistFn
│       ├── lib/
│       │   ├── trpc.ts, utils.ts
│       │   └── exportEnquiries.ts (+ .test.ts)  # CSV/PDF export for Live dashboard
│       ├── components/
│       │   ├── AIChatBox.tsx, DashboardLayout.tsx, ErrorBoundary.tsx,
│       │   │   ManusDialog.tsx, Map.tsx, NGOInquiryModal.tsx
│       │   └── ui/                  # 53 shadcn/ui components (accordion … tooltip)
│       └── pages/
│           ├── Home.tsx             # Public site: catalogue, detail, favourites, request, directory
│           ├── LiveAdminPage.tsx    # Protected coordinator dashboard (/admin/live)
│           ├── ComponentShowcase.tsx
│           └── NotFound.tsx
├── server/
│   ├── _core/                       # Platform core: context, cookies, dataApi, env, heartbeat,
│   │                                # imageGeneration, index, llm, map, notification, oauth,
│   │                                # publicConfig, sdk, storageProxy, systemRouter, trpc,
│   │                                # vite, voiceTranscription, types/
│   ├── routers.ts                   # tRPC app router (system, auth, liveEnquiries)
│   ├── db.ts                        # Drizzle queries: users + live enquiries + coordinator emails
│   ├── liveNotifications.ts         # SMTP email to eligible coordinators
│   ├── storage.ts                   # S3 storage helpers
│   ├── auth.logout.test.ts
│   ├── live.test.ts                 # Coordinator authorisation + enquiry creation tests
│   └── platform.test.ts             # Platform integration tests
├── shared/
│   ├── const.ts                     # Cookie name, error messages
│   ├── types.ts                     # Shared types (e.g. LiveEnquiry)
│   └── _core/errors.ts
├── drizzle/
│   ├── schema.ts                    # users + liveEnquiries tables
│   ├── 0000_initial_users.sql
│   ├── 0001_live_coordinators.sql   # Roles, partnerVerified, partnerRegions, liveEnquiries
│   ├── relations.ts
│   └── meta/                        # Drizzle snapshot + journal
├── scripts/
│   └── export-directory-csv.ts      # Regenerates client/public/directory.csv
├── patches/wouter@3.7.1.patch
├── plan.md                          # Product scope, design direction, delivery constraints
├── TODO.md                          # Live-operations checklist (done vs pending)
├── DIRECTORY_SOURCES.md             # Source record for the 12 directory entries
├── IMAGE_SOURCES.md                 # Catalogue image sources + licensing note
├── MOBILE_AUDIT.md                  # Mobile/layout audit notes
├── template.json
├── package.json / pnpm-lock.yaml / pnpm-workspace.yaml
├── vite.config.ts / tsconfig.json / vitest.config.ts
├── components.json                  # shadcn/ui config
├── drizzle.config.ts
├── netlify.toml                     # Static deployment (Node 22, pnpm 10.18.0)
├── Dockerfile                       # Full-stack container (Node 22, pnpm build → node dist/index.js)
├── app.config.ts                    # Platform app config (logo URL)
├── .env.example                     # Environment template (no secrets — copy to .env)
└── logo.svg
```

---

## Catalogue data (Demo)

`client/src/data/products.ts` contains **exactly 30 fictional records** (`CN-MOB-001` … `CN-OTHER-030`), five per category:

| Category | Example IDs | Typical items |
|---|---|---|
| Mobility | CN-MOB-001–005 | Wheelchairs, mobility aids |
| Patient care | CN-CARE-006–010 | Hospital/care beds |
| Home care | CN-HOME-011–015 | Home-care equipment |
| Rehabilitation | CN-REHAB-016–020 | Rehab equipment |
| Monitoring | CN-MON-021–025 | Blood-pressure / monitoring devices |
| Other equipment | CN-OTHER-026–030 | Other documented equipment |

Each record includes: `id`, `name`, `category`, `locality`, `area` (Mumbai/Thane), `description`, `features[]`, `specifications[]`, `condition` (Good / Very good / Refurbished), `quantity`, `providerId`, `model` (Donation / Community procurement), `availability` (Open for review / Limited / On hold), `inspectionStatus` (Demo checked / Demo review pending), `listedDate`, and `images[]` (illustrative photos under `client/public/medical/web/`).

Keeping the catalogue in typed client data means the Demo works without a backend and keeps its fictional boundaries visible in code.

---

## Public directory data

`client/src/data/directory.ts` contains **12 public research references** (6 NGOs, 6 CSR), each with official website, source URL, `lastVerified` date (9 November 2026), activities, and a caution stating it is not a registration/partnership/funding/availability claim:

**NGOs:** Indian Red Cross Society, Mumbai · SNEHA · Smile Foundation · Sneh Deep Trust · Lilavati Foundation · Helping Hand Foundation

**CSR:** Reliance Foundation · Godrej Enterprises Group / Good & Green · Infosys Foundation · Sun Pharma CSR · Merck India CSR · PwC India Foundation

Areas covered include Mumbai, Thane, Maharashtra, Pan-India, Mumbai Metropolitan Region, and other documented areas — with per-entry notes where Mumbai/Thane coverage is *not* confirmed.

---

## Database

MySQL via Drizzle ORM. Schema in `drizzle/schema.ts`; migrations in `drizzle/0000_initial_users.sql` and `drizzle/0001_live_coordinators.sql`.

### `users`

| Column | Type | Notes |
|---|---|---|
| `id` | int PK auto-increment | |
| `openId` | varchar(64) unique | Manus OAuth identifier |
| `name`, `email`, `loginMethod` | text / varchar(320) / varchar(64) | From OAuth profile |
| `role` | enum `user` / `coordinator` / `admin` | Default `user`; owner openId → `admin` |
| `partnerVerified` | boolean | Default `false`; required for coordinators |
| `partnerRegions` | varchar(255) | Comma-separated `Mumbai`/`Thane` permissions |
| `createdAt`, `updatedAt`, `lastSignedIn` | timestamp | |

### `liveEnquiries`

| Column | Type | Notes |
|---|---|---|
| `id` | int PK auto-increment | |
| `requesterName`, `locality`, `phone`, `email`, `urgency` | varchar | Validated in Zod schema |
| `preferred` | enum `Phone` / `Email` / `Either` | Preferred contact method |
| `context` | text | Request details (min 10 chars) |
| `region` | enum `Mumbai` / `Thane` | |
| `status` | enum `new` / `reviewing` / `referred` / `closed` | Default `new` |
| `assignedTo` | int (nullable) | Set to the coordinator who updates status |
| `createdAt`, `updatedAt` | timestamp | |

Apply migrations with `pnpm db:push` (generate + migrate) or `pnpm db:migrate`. For Live operations, apply only the checked-in additive migration with `pnpm db:migrate` after inspecting the managed schema.

---

## API (tRPC)

Router defined in `server/routers.ts`; procedures guarded by `publicProcedure`, `protectedProcedure`, `adminProcedure`, and `coordinatorProcedure` in `server/_core/trpc.ts`.

| Procedure | Type | Access | Description |
|---|---|---|---|
| `system.*` | — | Public | Platform system router (health/version helpers from `_core/systemRouter.ts`) |
| `auth.me` | query | Public | Returns current session user (or `null`) |
| `auth.logout` | mutation | Public | Clears the session cookie |
| `liveEnquiries.create` | mutation | Public + rate-limited | Validates and stores an enquiry, then notifies eligible coordinators by email. Max 5 submissions / 15 min / client IP |
| `liveEnquiries.list` | query | Verified coordinator / admin | Lists enquiries for the user’s permitted regions (optional `region` filter); newest first |
| `liveEnquiries.updateStatus` | mutation | Verified coordinator / admin | Sets status (`new`/`reviewing`/`referred`/`closed`); region permission re-checked server-side |

HTTP endpoints on the Express server: `GET /api/health`, `GET /api/platform/config.js`, OAuth routes, and `/api/trpc/*`.

---

## Authentication and roles

- **Manus OAuth** session flow (`server/_core/oauth.ts`, `sdk.ts`, `context.ts`, `cookies.ts`): cookie-based JWT session, with a sessionStorage Bearer-token fallback in the client for iframe/privacy-blocked contexts (`client/src/main.tsx`). Unauthenticated tRPC errors redirect to login.
- **Roles:** `user` (default), `coordinator` (verified NGO partner), `admin` (CuraNet administrator; the configured `OWNER_OPEN_ID` is auto-promoted on sign-in).
- **Coordinator gating (defence in depth):** the dashboard UI checks `role` + `partnerVerified`, the tRPC `coordinatorProcedure` re-checks it, and DB queries in `server/db.ts` filter by parsed `partnerRegions` — a coordinator only ever sees/updates enquiries for their permitted Mumbai/Thane regions.

---

## Email notifications

After a Live enquiry is committed, `server/liveNotifications.ts`:

1. Loads verified coordinators whose `partnerRegions` include the enquiry region (`listEligibleCoordinatorEmails` in `server/db.ts`, de-duplicated). Routing requires `role=coordinator`, `partnerVerified=true`, a non-empty email, and the submitted enquiry’s region in the coordinator’s comma-separated `partnerRegions` value.
2. Sends a notification via **SMTP (nodemailer)** using `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`. The server reads SMTP configuration only at runtime.
3. Links back to the dashboard via an HTTPS `LIVE_COORDINATOR_DASHBOARD_URL` (or `PUBLIC_APP_URL`) when configured.

If SMTP is not configured or sending fails, the enquiry remains saved and the failure is logged — notification never blocks submission. Recipient lists are re-checked at send time; no addresses are hard-coded. Store SMTP settings as protected server secrets; never expose them to the browser bundle.

---

## Accessibility controls: patient and provider guide

The public CuraNet shell includes two controls in the **Senior-friendly view** bar: **Larger text** and **Higher contrast**. They are available on the catalogue, directory, request, and Live-mode pages, and the selected state is shown by the button’s active styling and pressed state.

### For patients, families, and visitors

1. Open [curanett.netlify.app](https://curanett.netlify.app) and find the Senior-friendly view bar below the header.
2. Select **Larger text** to increase the base text size across headings, descriptions, labels, buttons, forms, metadata, and dialogs. Select it again to return to the standard size.
3. Select **Higher contrast** to use darker text, clearer borders, stronger controls, and more visible focus indicators. Select it again to return to the standard colour treatment.
4. You can use both controls together. The choices are remembered in this browser on this device; clearing site data or switching browsers resets them.
5. Keyboard users can reach both controls with `Tab`, activate them with `Enter` or `Space`, and see the current state from the visible active styling and `aria-pressed` state. Browser zoom and operating-system accessibility settings can be used in addition to these controls.

CuraNet’s public catalogue and Demo records are informational. The accessibility controls do not change enquiry eligibility, inventory, allocation, medical advice, or contact any organisation.

### For NGO and CSR providers

Providers use the same controls while reviewing the public catalogue or explaining the request flow to a patient or family. For an authenticated coordinator dashboard, the larger-text preference also scales dashboard headings, enquiry details, filters, status controls, export actions, and modal content; higher contrast strengthens dashboard cards, form controls, borders, status chips, and focus rings. Preferences are local to the browser and are not shared with other users or devices.

Accessibility settings do not expand Live permissions. A provider must still use an authenticated, verified coordinator account, and the server continues to enforce role and partner-region authorization for enquiries, status updates, and exports.

### Automated production audit

Lighthouse was run against [https://curanett.netlify.app](https://curanett.netlify.app) after deployment. The final scores were **Accessibility 100/100**, **Best Practices 100/100**, **Performance 79/100**, and **SEO 91/100**. No actionable accessibility audits remained. The audit also confirmed that browser zoom is permitted; the earlier restrictive `maximum-scale=1` viewport and low-contrast muted/accent text were corrected.

---

## Getting started

### Prerequisites

- **Node.js 22** (see `netlify.toml`)
- **pnpm 10.18.0** (pinned in `package.json` → `packageManager`; enable with `corepack enable`)
- **MySQL** database — required only for Live features (auth persistence + enquiries). The static Demo runs without it.

### Install

```bash
git clone https://github.com/prathamsalunke828/CuraNet-AI-Powered-Healthcare-Resource-Redistribution-Platform.git
cd CuraNet-AI-Powered-Healthcare-Resource-Redistribution-Platform
pnpm install --frozen-lockfile
```

### Configure

Copy [`.env.example`](./.env.example) to `.env` and fill in the values your deployment needs (see [Environment variables](#environment-variables)). Never commit `.env` — it is git-ignored. This repository intentionally does not contain a database URL, SMTP credential, or production API origin.

### Database (Live features)

```bash
pnpm db:push       # generate + migrate Drizzle schema
# or
pnpm db:migrate    # apply existing migrations only
```

### Run

```bash
# Full-stack dev server (Express + Vite + tRPC) — http://localhost:3000
pnpm dev

# Static-only dev server (frontend Demo, no API) — port $PORT or 3000
pnpm dev:static
```

`pnpm dev` honours `PORT` (default 3000).

### Build & run in production

```bash
# Full-stack production build (client → dist/public, server → dist/index.js)
pnpm build
pnpm start

# Static-only build (e.g. Netlify)
pnpm build:static
```

---

## Environment variables

See [`.env.example`](./.env.example) for a copy-ready template. Summary:

| Variable | Required for | Description |
|---|---|---|
| `DATABASE_URL` | Live features | MySQL connection string (Drizzle) |
| `MANUS_PROJECT_ID` | Platform/auth | Manus project (app) ID |
| `MANUS_JWT_SECRET` | Auth | JWT cookie signing secret |
| `MANUS_OAUTH_API_URL` | Auth | Manus OAuth API base URL |
| `MANUS_API_URL`, `MANUS_API_KEY` | Platform services | Manus/Forge API (LLM, maps, storage, etc.) |
| `OWNER_OPEN_ID` | Admin bootstrap | OpenId auto-promoted to `admin` role |
| `PORT` | Server | Listen port (default `3000`) |
| `NODE_ENV` | Server | `development` enables Vite middleware |
| `VITE_BASE_PATH` | Frontend build | Base path (default `/`) |
| `SMTP_HOST`, `SMTP_PORT` (default `587`), `SMTP_SECURE` (`true` = implicit TLS, otherwise STARTTLS), `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | Email notifications | SMTP server + sender for coordinator alerts (runtime-only server secrets) |
| `PUBLIC_APP_URL`, `LIVE_COORDINATOR_DASHBOARD_URL` | Email links | HTTPS public app / dashboard URLs used in notification emails |

Without the Manus/MySQL/SMTP values the **static Demo still runs** (`pnpm dev:static` / `pnpm build:static`); Live submission, dashboard sign-in, and emails require the full configuration.

---

## Available scripts

| Script | Command | Description |
|---|---|---|
| `pnpm dev` | `NODE_ENV=development tsx watch server/_core/index.ts` | Full-stack dev server with hot reload |
| `pnpm dev:static` | `vite --host 0.0.0.0 --port ${PORT:-3000}` | Frontend-only dev server |
| `pnpm build` | `vite build && esbuild server…` | Production build (client + server) |
| `pnpm build:static` | `vite build` | Static client build → `dist/public` |
| `pnpm start` | `NODE_ENV=production node dist/index.js` | Run production server |
| `pnpm check` | `tsc --noEmit` | TypeScript type-check |
| `pnpm test` | `vitest run` | Run test suite |
| `pnpm format` | `prettier --write .` | Format code |
| `pnpm db:push` | `drizzle-kit generate && drizzle-kit migrate` | Generate + apply migrations |
| `pnpm db:migrate` | `drizzle-kit migrate` | Apply migrations |
| `pnpm export:directory-csv` | `tsx scripts/export-directory-csv.ts` | Regenerate `client/public/directory.csv` from `directory.ts` |

---

## Deployment

### Netlify (static Demo)

`netlify.toml` is preconfigured: Node 22 + pnpm 10.18.0, build command `pnpm install --frozen-lockfile && pnpm build:static`, publish `dist/public`, SPA redirect `/* → /index.html`, and security headers (`X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`). The static frontend is deployed at [curanett.netlify.app](https://curanett.netlify.app).

### Full-stack server (required for Live)

The static Netlify build publishes the public shell only. Live tRPC procedures, Manus OAuth callbacks, Drizzle/MySQL access, and SMTP delivery must run from the server-capable container produced by `pnpm build` and `pnpm start`. Configure the frontend’s API origin and cross-site session policy on the chosen host; do not expose the server runtime secrets to Netlify’s browser bundle.

The server listens on `PORT` (default 3000), serves `/api/health` for health checks, mounts tRPC at `/api/trpc`, and serves the built client in production.

### Docker (full-stack container)

The repo-root `Dockerfile` (Node 22-bookworm-slim, corepack pnpm 10.18.0) installs with the frozen lockfile, runs `pnpm build`, exposes port 3000, and starts `node dist/index.js`:

```bash
docker build -t curanet .
docker run --rm -p 3000:3000 --env-file .env curanet
```

---

## Current Live operations status

Completed in the repository: additive/repeat-safe migration SQL and journal metadata, server-side regional authorization, post-commit notification routing, protected CSV/PDF export helpers, and the public accessibility controls. The static frontend is deployed at [curanett.netlify.app](https://curanett.netlify.app).

Still pending before claiming Live production readiness: attach a server-capable production host, configure the production API origin and OAuth callback/cookie policy, provide a protected managed `DATABASE_URL`, inspect the existing schema and run `pnpm db:migrate`, provide protected SMTP secrets, confirm provider acceptance of a real test message, and complete an authenticated coordinator acceptance test covering regional visibility, status updates, and CSV/PDF exports. No database migration or coordinator email delivery is claimed complete until those runtime checks succeed.

---

## Testing

Run with `pnpm test` (Vitest). Suites included:

| File | Covers |
|---|---|
| `server/live.test.ts` | Live coordinator authorisation (role/verified/region rules) and enquiry creation validation + rate-limit behaviour |
| `server/auth.logout.test.ts` | Logout clears the session cookie correctly |
| `server/platform.test.ts` | Current platform integration (config/health surface) |
| `client/src/lib/exportEnquiries.test.ts` | CSV/PDF export builders and filename generation for the Live dashboard |

Type-check with `pnpm check` (`tsc --noEmit`).

---

## Design direction

From `plan.md` — chosen movement: **editorial civic service**.

- **Feel:** a reliable local information desk, not a storefront — direct public-service language, visible evidence and caveats, calm scanning, respectful next steps.
- **Colour:** warm white/beige paper clarity, forest green `#1f5b4d` (signature brand colour) for care/steadiness, light sage for grouping, charcoal for reading contrast. No competing gradients.
- **Layout:** editorial rail with wide reading bands, asymmetric split introductions, bordered notice panels, and a recurring numbered “what happens next” process rail.
- **Typography:** Fraunces for major headings, Inter for body/controls/metadata; generous line height, strong focus rings, readable minimum sizes.
- **Interaction:** every control explains what it changes; filters update counts immediately; modals close via button, click-away, and Escape with focus trapping.
- **Animation:** short, quiet opacity/translate transitions only — never on essential information (senior-friendly scanning).

Brand assets: `logo.svg` (repo root) and `client/public/brand/curanet-logo.png`; illustrations/photos under `client/public/medical/`.

---

## Limitations and non-goals

- Not a marketplace, allocator, referral service, or live inventory system.
- No medicine listings, exchange, delivery requests, or redistribution/allocation workflow.
- Demo catalogue and directory content are illustrative/public-reference only; availability, condition, and locality fields must not be treated as real.
- Live enquiries require human coordinator review; submission does not guarantee equipment, eligibility, or a response timeframe.
- Static (Netlify) deployment cannot persist enquiries or authenticate coordinators — use the full-stack server for Live operations.
- Coordinator verification (`partnerVerified`, `partnerRegions`) is managed as database/application data by a CuraNet administrator; there is no self-service partner onboarding flow in this codebase.

---

## Repository contents at a glance

- **Frontend app:** `client/` — React + Vite SPA (Home catalogue/detail/favourites/request/directory, Live admin dashboard, 53 shadcn/ui components, typed Demo data modules).
- **Backend:** `server/` — Express + tRPC + Drizzle/MySQL, Manus OAuth, SMTP notifications, platform core services.
- **Shared:** `shared/` — constants, shared types, error helpers.
- **Database:** `drizzle/` — schema + two migrations (`users`, `liveEnquiries`).
- **Docs & planning:** this `README.md`, `plan.md`, `TODO.md` (Live-operations checklist), `DIRECTORY_SOURCES.md`, `IMAGE_SOURCES.md`, and `MOBILE_AUDIT.md`.
- **Config:** `package.json`, `pnpm-lock.yaml`, `vite.config.ts`, `tsconfig.json`, `vitest.config.ts`, `components.json`, `drizzle.config.ts`, `netlify.toml`, `Dockerfile`, `app.config.ts`, `.env.example`, `.gitignore`.

---

## License

MIT — see `package.json` (`"license": "MIT"`).

---

*Built as a transparent demonstration of NGO-mediated healthcare equipment redistribution for Mumbai & Thane — fictional Demo examples up front, verified human follow-up for Live enquiries.*
