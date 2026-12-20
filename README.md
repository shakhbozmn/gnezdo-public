# Gnezdo Travel — web app

Gnezdo is a property management system (PMS) and channel manager for short-term rentals, hotels and aparthotels. Operators run bookings, availability, channel sync, guest messages, reviews and reporting from one workspace, and stay in sync with 50+ booking channels, including Airbnb and Booking.com.

This repository is the web client: a multi-tenant Next.js app used by property owners, property managers and platform admins.

## Features

- **Bookings and calendar.** Booking list and detail views, availability calendar, stays and guest records.
- **Channel manager.** Channel mapping, availability/rates/inventory (ARI) sync, full sync and reconciliation, sync state and rate-limit monitoring, built on [Channex](https://channex.io).
- **Guest communication.** OTA message threads and reviews in one inbox.
- **Dashboard and reporting.** Occupancy, revenue and performance by property.
- **Property setup.** Properties, facilities, policies, taxes, media uploads.
- **Roles and access.** `super-admin`, `manager` and `client` roles with route-level guards, invitations and user groups.
- **Multi-language.** Russian, English and Uzbek, with locale-aware dates, numbers and currency.
- **Installable PWA** with offline fallback, plus a **Telegram Mini App** entry point.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Data and state | TanStack Query, TanStack Virtual, Zustand, React Hook Form, Zod |
| Backend client | FeathersJS v5 client (REST and Socket.IO), Axios |
| UI | Tailwind CSS 4, Radix UI / shadcn/ui, Ant Design 6, Recharts, dnd-kit, Leaflet |
| i18n | next-intl (RU / EN / UZ) |
| PWA and platform | Serwist service worker, Telegram Mini Apps SDK, Firebase |
| Quality | Vitest, Testing Library, ESLint, Prettier, Husky + lint-staged, strict type checking |

## Project structure

```text
src/
  app/          Next.js App Router routes ([locale] segments, API routes, service worker)
  api/          Typed data-access functions per domain (bookings, channex, properties, ...)
  containers/   Page-level feature containers
  components/   Shared UI components
  hooks/        Reusable React hooks
  services/     Auth, session, cookies and Feathers client setup
  store/        Zustand stores
  i18n/         Routing config and RU / EN / UZ message catalogs
```

## Getting started

Requirements: Node.js 20+ and pnpm 10.

```bash
pnpm install
cp .env.example .env.local   # fill in the API and Firebase settings
pnpm dev                     # http://localhost:3000
```

Useful scripts:

| Command | What it does |
| --- | --- |
| `pnpm test` | Run unit and component tests with Vitest |
| `pnpm typecheck` | Type-check the project |
| `pnpm lint:strict` | Lint with zero warnings allowed |
| `pnpm build` | Production build |

The app needs the Gnezdo API to be running. It is not part of this repository.

## License

[MIT](LICENSE)
