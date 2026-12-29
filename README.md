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
