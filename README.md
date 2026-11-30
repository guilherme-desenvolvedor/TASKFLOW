# TaskFlow

## Overview

TaskFlow is a task and project management application built with React 19, TypeScript and Vite. It uses a white-and-blue palette with a persistent light mode and dark mode, and helps a single user organise personal and professional work around projects, prioritise tasks, follow deadlines and track real progress.

This build keeps the full CRUD and team workflows on one of two adapters: Supabase (Auth + Postgres + RLS + Realtime) when `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are present, and a local storage adapter for tests/offline development. Stores and screens never import an adapter directly.

## Features

- Project CRUD with name, description, colour and automatically derived progress.
- Task CRUD with title, description, project, status, priority and due date.
- Kanban board with three columns, pointer/keyboard drag and drop, and persisted ordering.
- Combined filters for project, status, priority, due date and completion state, plus search and sorting.
- Dashboard with live metrics, overall progress, project progress and recent activity.
- Calendar month view with deadline markers and per-day detail panel.
- Reports with status distribution, priority mix, project progress and overdue list.
- Authentication-ready architecture: sign up, sign in, sign out, recovery token flow and protected routes.
- Loading states, empty states, error notifications, success toasts and confirmation dialogs.
- Responsive layout with a mobile navigation drawer.
- Supabase Auth, Postgres persistence, restrictive RLS, audited team RPCs and Realtime sync with reconnect/backoff.
- Local adapter remains available for tests and development; the anonymous key is the only backend credential in the browser.
- Persistent light/dark theme toggle in the topbar and Settings, with a white-and-blue palette and blue accent.
- Full PT-BR / English interface with an accessible language selector in the topbar, auth screens and Settings.
- Language changes apply immediately across navigation, tasks, projects, teams, forms, toasts, validation and dates; the choice persists in `taskflow.lang.v1`.
- Strict TypeScript, Zod validation, React Hook Form and automated tests.

## Technology stack

| Area | Technology |
| --- | --- |
| UI | React 19, TypeScript, Vite 8 |
| Styling | Tailwind CSS v4 (`@tailwindcss/vite`) |
| Routing | React Router 7 |
| State | Zustand |
| Forms / validation | React Hook Form, Zod |
| Drag and drop | dnd-kit |
| Internationalisation | i18next, react-i18next |
| Icons | Lucide React |
| Database target | Supabase / PostgreSQL |
| Tests | Vitest, React Testing Library, jsdom |
| Deploy | Vercel (SPA rewrite included) |

## Architecture

```text
src/
  components/
    layout/AppLayout.tsx     shell, sidebar, topbar and global new-task dialog
    projects/                project form dialog
    tasks/                   task dialog and Kanban board
    teams/                   team dialogs, join form, members, activity and settings
    ui/LanguageSelect.tsx    accessible PT-BR / EN switcher
    ui/primitives.tsx        buttons, fields, badges, modal, toasts, feedback states
  i18n/
    index.ts                 i18next setup, persistence and non-React translate helper
    ptBR.ts                  master translation catalog
    en.ts                    English catalog, typed against ptBR
    format.ts                locale-aware dates, numbers, months and weekdays
  lib/task-utils.ts          filtering, sorting, metrics and date helpers
  pages/                     dashboard, tasks, projects, calendar, reports, teams, settings, auth
  services/
    contracts.ts             TaskService / ProjectService / AuthService interfaces
    local/                   localStorage implementations and one-time legacy demo cleanup
    index.ts                 active adapter exports
  store/
    authStore.ts             session and account actions
    dataStore.ts             projects/tasks state and CRUD actions
    filterStore.ts           global task filters
    themeStore.ts            persisted light/dark palette
    uiStore.ts               toasts and new-task dialog state
  types.ts                   domain model
  validation/schemas.ts      shared Zod schemas
supabase/schema.sql          tables, indexes, triggers and RLS policies
```

Rules that keep the architecture consistent:

- Components call Zustand stores; stores call services; services own persistence.
- All metrics are derived from `tasks` through `lib/task-utils.ts`; nothing is hardcoded.
- The local adapter implements the same contracts that a future Supabase adapter must satisfy.
- User-facing copy lives in `src/i18n/`; components call `t('section.key')` and never hardcode labels.
- Zod messages, toasts and team activity rows store/resolve translation keys, so switching language updates open forms, notifications and history immediately.
- Dates and numbers go through `src/i18n/format.ts` and follow the active locale.
- Colours come from CSS variables in `src/index.css`; components use semantic Tailwind tokens and never hardcode the palette.

## Installation

```bash
git clone <your-repository-url> taskflow
cd taskflow
npm install
cp .env.example .env
npm run dev
```

Vite prints the local URL (by default `http://127.0.0.1:5173`).

## Configuration

Environment variables are read with Vite's `VITE_` prefix:

| Variable | Purpose |
| --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL; presence of this and the key switches to the real adapter |
| `VITE_SUPABASE_ANON_KEY` | Supabase anonymous key (never use a service role key in the browser) |
| `VITE_ERROR_REPORT_URL` | Optional endpoint that receives render-error beacons |
| `VITE_APP_NAME` | Display name used in deployment metadata |

Without both Supabase values the app uses the local adapter. `npm test` keeps using the local adapter; `npm run test:integration` needs a disposable Supabase project.

## Language

The app defaults to **Português (Brasil)**. Use the selector in the protected topbar, on any auth screen, or in Settings to switch to **English**. The choice is saved under `taskflow.lang.v1` and applied to the whole interface without a reload.

To add a new string:

1. Add the key to `src/i18n/ptBR.ts` (the master catalog).
2. Add the matching value to `src/i18n/en.ts`; TypeScript enforces parity.
3. Render it with `t('key')` in components or `translate('key')` in stores/services.
4. For interpolation, pass named params: `t('common.taskCount', { count })`.

## Database setup

1. Create a Supabase project.
2. Open the SQL editor and run [`supabase/schema.sql`](supabase/schema.sql).
3. The script creates the tables, enables RLS, adds indexes, timestamp triggers, team RPCs, workspace activity triggers and the Realtime publication. `team_activity.message` stores an i18n key and `team_activity.params` holds its interpolation values.
4. Fill `.env` with the project URL and anonymous key, then restart Vite. No service role key belongs in the frontend.

New accounts start completely empty: projects, tasks and teams only appear after the user creates or joins them. All displayed metrics are computed from those real rows. Accounts created by older builds get a one-time cleanup that removes the old demo projects/tasks while keeping user-created data (`taskflow.seedCleanup.v1` marks the migration as done).

## Authentication

Production uses Supabase Auth. The local adapter (used when Supabase is not configured) still:

- hashes passwords with Web Crypto when available;
- persists the session in `localStorage`;
- protects app routes through `AuthBoundary`;
- supports password recovery with a generated token, because no SMTP is configured.

The local adapter displays the token on screen because there is no SMTP; the Supabase adapter calls `resetPasswordForEmail()` with `/reset-password` as redirect and returns no token. Password changes invalidate older local sessions; Supabase handles session invalidation on its side.

## Environment variables

See [`.env.example`](.env.example). Never commit `.env` or expose a Supabase service role key.

## Development commands

```bash
npm run dev        # start Vite
npm run lint       # oxlint
npm run build      # strict TypeScript check + production build
npm test             # run Vitest once (integration suite skips without credentials)
npm run test:watch   # watch mode
npm run test:integration # real RLS tests against a disposable Supabase project
npm run preview      # preview the production build
npm run test:smoke    # HTTP smoke test against the preview server
```

## Testing

Tests cover validation rules, task filtering/sorting/metrics, local service CRUD with cascade deletion and cross-user isolation, team creation/join/roles/permissions/rate limiting, login form validation, and language defaults, switching and persistence.

```bash
npm test
```

The unit suite uses jsdom and React Testing Library. `src/test/supabase.integration.test.ts` is skipped unless real Supabase credentials are configured; when enabled it creates two authenticated users and checks cross-user/team isolation, role enforcement, wrong join credentials and loss of access after member removal. The smoke test expects `npm run preview` running on port 4173 and checks the SPA fallback for `/`, `/login` and `/tasks`.

## Deployment

The project is ready for Vercel:

- framework preset: Vite;
- build command: `npm run build`;
- output directory: `dist`;
- `vercel.json` rewrites all routes to `index.html` and applies CSP plus security headers;
- set the environment variables listed above in the Vercel dashboard; never add the service role key;
- CI runs lint, unit tests, build and dependency audit on Node 22.

## Screenshots

Screenshots are not committed in this build. Run `npm run dev` and capture the Dashboard, Tasks board, Projects, Calendar and Reports screens for portfolio documentation.

## Known limits

- The Supabase integration and RLS tests could not be executed here because no project credentials are available. They are gated, not mocked.
- Browser-level E2E for drag and drop is still manual; the smoke script only verifies the served build and SPA fallback.
- The production bundle is a single chunk over 500 kB; code splitting is a later optimisation, not a blocker.
