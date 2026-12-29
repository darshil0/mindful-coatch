```markdown
# Mindful Coach

Mindful Coach is a mobile-first wellness app for tracking daily energy, sleep, steps, and guided mindfulness sessions, with educational coaching guidance. No account is required.

Built with React, TypeScript, Vite, and Express. Wellness data stays in browser local storage by default. Live coach requests require explicit pre-send consent and route through the app server for safety checks.

## Features

- **Local onboarding** with a preferred name and wellness goal.
- **Daily check-ins** for energy, sleep, steps, and notes.
- **Reminders** for morning check-ins and evening reflection with overnight-safe scheduling.
- **Seven-day trends** and weekly wellness scoring.
- **Guided sessions** with timer accuracy and grace-window handling.
- **AI wellness coaching** through a server-routed Gemini integration with explicit consent and crisis safeguards.
- **Privacy and resilience** with local-first storage and recovery behaviors.

## Server Safeguards

The coach endpoint uses layered server-side controls:

- **Rate limiting** with sliding-window per-client limits and a shared global request/character budget.
- **Bounded concurrency** with a capped queue; excess or cancelled requests fail cleanly without blocking others.
- **Disconnect-aware cancellation**: in-progress AI calls abort when the client disconnects mid-request.
- **Crisis short-circuiting**: urgent safety responses are served locally and never sent upstream.
- **Security headers** in production via Helmet (CSP, HSTS when enabled), bounded JSON body parsing, and structured JSON error responses.

Proxy, HSTS, and rate-limit settings use environment variables; see `.env.example`.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4
- **Backend:** Express 5 on Node.js
- **AI:** `@google/genai` SDK with configurable model failover
- **Quality & Testing:** ESLint, Prettier, TypeScript, Node test runner, and CI checks

Exact dependency versions are defined in `package.json`.

## Prerequisites

- **Node.js 22.18 or newer** (`engines.node` in `package.json`). CI sets up Node 22.
- **Bun** (preferred). Match the version pinned in `package.json` (`packageManager`) and the committed lockfile (`bun.lock` or `bun.lockb`).
- `npm` works for local development, but it ignores the Bun lockfile and is not covered by CI.

## Getting Started

### 1. Install dependencies

```bash
bun install

```

Use `bun install --frozen-lockfile --ignore-scripts` to match CI; it fails if the lockfile is out of sync with `package.json`.

### 2. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env

```

To enable live AI coaching, set a server-side Gemini API key (do not commit `.env`):

```env
GEMINI_API_KEY="your_server_side_gemini_api_key"

```

### 3. Run the app

```bash
bun run dev

```

Open `http://localhost:3000`.

## Available Scripts

| Command | Description |
| --- | --- |
| `bun run dev` | Starts the Express + Vite development server on port `3000`. |
| `bun run test` | Runs unit and React/JSDOM integration tests. |
| `bun run typecheck` | Runs TypeScript type checking. |
| `bun run lint` | Runs ESLint across the project. |
| `bun run format` | Formats files with Prettier. |
| `bun run format:check` | Verifies Prettier formatting. |
| `bun run build` | Builds production bundles into `dist/`. |
| `bun run preview` | Previews the built client bundle. |
| `bun run start` | Starts the Express production server (`NODE_ENV=production`); run `bun run build` first. |
| `bun run clean` | Removes the `dist` build directory. |

> **Note:** Use `bun run test`, not bare `bun test`. Bare `bun test` invokes Bun's test runner and bypasses the `test` script in `package.json`.

## Continuous Integration

GitHub Actions (`.github/workflows/ci.yml`) runs on `push` and `pull_request` to `main`, `merge_group`, and manual `workflow_dispatch`. The workflow:

1. Validates `bun.lock` or `bun.lockb`, `packageManager` in `package.json`, and required scripts.
2. Sets up Node 22 and Bun, then checks `bun --version` against `packageManager`.
3. Caches and installs dependencies with `bun install --frozen-lockfile --ignore-scripts`.
4. Runs these checks in order:
1. `bun run format:check`
2. `bun run lint`
3. `bun run typecheck`
4. `bun run test`
5. `bun run build`



If dependency installation fails, later steps do not run. By default, a failing check stops subsequent steps; run the commands locally in order to collect every failure in one pass.

## Project Structure

The project splits into feature-aligned frontend modules, separate server layers, and shared API and coach-safety modules used by both client and server. Catalogs, domain logic, services, hooks, UI features, and tests live in focused modules.

## Privacy and Safety

* Wellness entries and chat history stay local by default.
* Live AI requests run only after explicit consent is recorded.
* Crisis safety checks run before upstream model requests (see [Server Safeguards](https://www.google.com/search?q=%23server-safeguards)).

## Release History

See [CHANGELOG.md](https://www.google.com/search?q=./CHANGELOG.md) for release details.

## License

Licensed under the Apache License, Version 2.0 (`SPDX-License-Identifier: Apache-2.0`). See [LICENSE](https://www.google.com/search?q=./LICENSE) for the full text.

```

```
