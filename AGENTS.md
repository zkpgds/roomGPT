# AGENTS.md

## Cursor Cloud specific instructions

### Overview

RoomGPT is a single Next.js 13 (App Router) application that uses Replicate's ControlNet model to generate AI room redesigns. It is **not** a monorepo. There is one service: the Next.js dev server.

### Running the dev server

```bash
npm run dev    # starts on http://localhost:3000
```

Standard scripts are in `package.json`: `dev`, `build`, `start`.

### Environment variables

Copy `.example.env` to `.env` and populate as needed. See `README.md` "Running Locally" section for details.

| Variable | Required | Purpose |
|----------|----------|---------|
| `REPLICATE_API_KEY` | Yes (for generation) | Replicate API token for ControlNet model |
| `NEXT_PUBLIC_UPLOAD_API_KEY` | No | Upload.io key; falls back to `"free"` tier |
| `UPSTASH_REDIS_REST_URL` | No | Upstash Redis URL for rate limiting |
| `UPSTASH_REDIS_REST_TOKEN` | No | Upstash Redis token for rate limiting |

### Key routes

- `/` — Landing page
- `/dream` — Main room generation page (theme/room type dropdowns + image upload)
- `/generate` (POST) — API route that proxies to Replicate

### Gotchas

- The app compiles and runs fully without any API keys. The UI is fully interactive; only the actual room generation (POST to `/generate`) requires `REPLICATE_API_KEY`.
- There is no ESLint config or dedicated lint script in this project. TypeScript type checking is done during `next build`.
- No automated test framework is configured (no Jest, Vitest, etc.).
- The `next build` command includes type-checking and linting validation — use it as the primary correctness check.
