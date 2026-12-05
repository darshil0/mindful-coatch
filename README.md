# Mindful Coach

Mindful Coach is a calm, mobile-first wellness app for tracking daily energy, sleep, steps, and guided mindfulness sessions, with supportive educational coaching guidance. No account is required.

It is built with React, TypeScript, Vite, and Express. Personal wellness data stays in your browser's local storage by default. Live coach requests require explicit pre-send user consent and are routed through the app server for safety checks.

## Features

- **Local onboarding** with a preferred name and wellness goal.
- **Daily check-ins** for energy, sleep, steps, and reflective notes.
- **Reminders** for morning check-ins and evening reflection with overnight-safe scheduling.
- **Seven-day trends** and weekly wellness scoring.
- **Guided sessions** with timer accuracy and grace-window handling.
- **AI wellness coaching** through a server-routed Gemini integration with explicit consent and crisis safeguards.
- **Privacy and resilience** with local-first data storage and recovery behaviors.

## Server Safeguards

The coach endpoint is protected by layered server-side controls:

- **Rate limiting** with sliding-window per-client limits and a shared global request/character budget.
- **Bounded concurrency** with a capped queue; excess or cancelled requests are rejected cleanly without blocking others.
- **Disconnect-aware cancellation**: in-progress AI calls abort when the client disconnects mid-request.
- **Crisis short-circuiting**: urgent safety responses are served locally and never sent upstream.
- **Strict security headers** in production via Helmet (CSP, HSTS when enabled), plus bounded JSON body parsing and structured JSON error responses.

Proxy, HSTS, and rate-limit settings are configured through environment variables; see `.env.example`.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4
- **Backend:** Express 5 on Node.js
- **AI:** `@google/genai` SDK with configurable model failover
- **Quality & Testing:** ESLint, Prettier, TypeScript, Node test runner, and CI checks

Exact dependency versions are defined in `package.json`.

## Prerequisites

- **Node.js 22.18 or newer** (`engines.node` in `package.json`). CI runs Node 22.
- **Bun 1.4 or newer** (preferred). The checked-in `bun.lock` uses `lockfileVersion` 2, which older Bun releases cannot read. The exact Bun version is pinned by the `packageManager` field in `package.json`.
- npm works as an alternative for local development, but it ignores `bun.lock` and is not covered by CI.

## Getting Started

### 1. Install dependencies

```bash
bun install
```

Use `bun install --frozen-lockfile` to reproduce CI exactly; it fails if `bun.lock` is out of sync with `package.json`.

If you prefer npm, `npm install` also works, but the repository lockfile and CI use Bun.

### 2. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env
```

To enable Live AI coaching, set a server-side Gemini API key (never commit `.env`):

```env
GEMINI_API_KEY="your_server_side_gemini_api_key"
```

### 3. Run the app

```bash
bun run dev
```

Then open `http://localhost:3000`.

## Available Scripts

| Command                | Description                                                                              |
| :--------------------- | :--------------------------------------------------------------------------------------- |
| `bun run dev`          | Starts the Express + Vite development server on port `3000`.                             |
| `bun run test`         | Runs all unit and React/JSDOM integration tests.                                         |
| `bun run typecheck`    | Runs strict TypeScript checking.                                                         |
| `bun run lint`         | Runs ESLint across the project.                                                          |
| `bun run format`       | Formats files with Prettier.                                                             |
| `bun run format:check` | Verifies Prettier formatting.                                                            |
| `bun run build`        | Builds production bundles into `dist/`.                                                  |
| `bun run preview`      | Previews the built client bundle.                                                        |
| `bun run start`        | Starts the Express production server (`NODE_ENV=production`); run `bun run build` first. |
| `bun run clean`        | Removes the `dist` build directory.                                                      |

> **Note:** Use `bun run test`, not bare `bun test`. Bare `bun test` invokes Bun's built-in test runner and bypasses the project's `test` script.

## Continuous Integration

GitHub Actions (`.github/workflows/ci.yml`) runs on every push and pull request to `main`, and can be started manually. A preflight step prints the Node and Bun versions and verifies that a Bun lockfile and the required scripts exist. CI then installs dependencies with `bun install --frozen-lockfile` and runs these checks in order:

1. `bun run format:check`
2. `bun run lint`
3. `bun run typecheck`
4. `bun run test`
5. `bun run build`

If dependency installation fails, the remaining checks are skipped so the root cause stays visible. If any other check fails, the rest still run so a single run reports every problem. To reproduce CI locally, run the same commands in that order.

## Project Structure

The project is organized into feature-aligned frontend modules, separate server layers, and shared API and coach-safety modules used by both client and server. Static catalogs, domain logic, services, hooks, UI features, and test suites live in focused modules rather than in a single monolithic layer.

## Privacy and Safety

- Wellness entries and chat history are kept local by default.
- Live AI requests happen only after explicit consent is recorded.
- Crisis safety checks run before upstream model requests (see [Server Safeguards](#server-safeguards)).

## Release History

See [CHANGELOG.md](./CHANGELOG.md) for release details.

## License

Licensed under the Apache License, Version 2.0 (`SPDX-License-Identifier: Apache-2.0`). See [LICENSE](./LICENSE) for the full text.
