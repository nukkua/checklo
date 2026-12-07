# Checklo

A web app for couples to manage shared daily checklists, track task completions and payments in Bolivianos (Bs), and sync updates in real time.

## Features

- **Cookie-based authentication**: sign up (`/signup`), login and logout (`/login`), session check (`/auth/me`), and route guards via `router.beforeEach`.
- **Couple workspace and invites**: create a shared workspace, invite a partner by email with a shareable link/token (`?invite=<token>`), join with a token, view members, and delete the workspace.
- **Monthly daily-task calendar**: browse by month and day, create daily tasks with a title, optional description, price in `Bs`, and completion limit, and mark tasks as done or paid (editable only by the task creator).
- **Real-time updates via SSE**: `EventSource` connection to `/events` with automatic reconnect listening for `task.*` events (`created`, `updated`, `deleted`, `done`, `undone`, `paid`, `unpaid`).
- **User profile**: account summary, role in the couple workspace, creation date, and sign out.

## Tech Stack

- **Vue 3** + **TypeScript** + **Vite 8**
- **Vue Router 5** with file-based routing (`vue-router/vite`, `src/pages/`)
- **Pinia** for state management (`auth`, `couple`, `tasks`, `user`)
- **Tailwind CSS v4** (`@tailwindcss/vite`) + **Lucide Vue** (`@lucide/vue`)
- **Oxlint**, **ESLint**, **Oxfmt**, and **vue-tsc**

## Requirements

- Node.js `^20.19.0` or `>=22.12.0`
- [pnpm](https://pnpm.io/)

## Environment Variables

`.env` sets the backend base URL:

```env
VITE_API_URL=https://checkco.onrender.com
```

Optional overrides for API paths:

| Variable | Default |
| --- | --- |
| `VITE_AUTH_ME_PATH` | `/auth/me` |
| `VITE_COUPLE_PATH` | `/couples/me` |
| `VITE_CREATE_COUPLE_PATH` | `/couples` |
| `VITE_COUPLE_INVITE_PATH` | `/couples/invite` |
| `VITE_COUPLE_JOIN_PATH` | `/couples/join` |

## Development

Install dependencies:

```sh
pnpm install
```

Start the dev server:

```sh
pnpm dev
```

Type-check and build for production (runs `type-check` and `vite build` in parallel):

```sh
pnpm build
```

Preview the production build:

```sh
pnpm preview
```

Other scripts:

```sh
pnpm type-check  # Run vue-tsc type checking
pnpm lint        # Run oxlint + eslint (--fix)
pnpm format      # Format src/ with oxfmt
```

## Project Structure

```text
src/
├── pages/
│   ├── (auth)/          # login.vue and signup.vue
│   ├── (home).vue       # Authenticated layout with navigation bar
│   └── (home)/          # index.vue (couple setup), calendar.vue, and me.vue
├── router/routes.ts     # Router with auth guard and ?invite= handling
├── stores/              # Pinia stores: auth, couple, tasks, and user
└── styles/base.css      # Tailwind v4 theme tokens and button utilities
```
