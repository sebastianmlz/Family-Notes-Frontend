# Family Notes Frontend

Web client for [Family Notes](https://github.com/sebastianmlz/Family-Notes). A family shares one account, each member enters through their own PIN-protected profile, and everyone writes on a shared notes wall where each note shows who wrote it.

**Live:** [family-notes-frontend.vercel.app](https://family-notes-frontend.vercel.app)

## Features

- Sign up and log in with JWT. When the access token expires, the app refreshes it and retries the request; if the refresh fails, it logs out.
- Profile selection with PIN verification. Profiles are created from the app and can be marked as admin.
- Shared notes wall: create, edit and delete notes, with "load more" pagination.
- Route guards: login pages are only for guests, and the notes wall needs a logged-in user with an active profile.
- Light and dark theme.

## Stack

Angular 21 (standalone components, signals) · PrimeNG 21 · Tailwind CSS 4 · Vitest · ESLint and Prettier on every commit through Husky and lint-staged · Vercel

## Project structure

```text
src/app/
├── core/          auth service, JWT interceptor, route guards, active profile state
├── features/
│   ├── auth/      landing page, login and register
│   ├── families/  profile list, PIN check and profile form
│   └── notes/     notes wall and note form
└── shared/        navbar and theme toggle
```

## Running locally

Requirements: Node.js 20.19+, 22.12+ or 24, pnpm, and the [backend](https://github.com/sebastianmlz/Family-Notes) running on port 8000.

1. Install dependencies:

   ```bash
   pnpm install
   ```

2. Create `src/environments/environment.ts` (Git ignores it):

   ```ts
   export const environment = {
     production: false,
     apiBaseUrl: 'http://localhost:8000/api',
   };
   ```

3. Start the dev server on http://localhost:4200:

   ```bash
   pnpm start
   ```

## Scripts

| Command | What it does |
|---|---|
| `pnpm start` | Development server |
| `pnpm test` | Unit tests with Vitest |
| `pnpm lint` | ESLint on TypeScript and templates |
| `pnpm format` | Prettier |
| `pnpm build` | Production build (see Deployment) |

## Deployment

Vercel runs `pnpm run build` (see [`vercel.json`](vercel.json)). Before the build, a `prebuild` script writes the environment files from the `apiBaseUrl` environment variable, so the API URL lives in Vercel and is never committed. Every route falls back to `index.html`, so deep links work.
