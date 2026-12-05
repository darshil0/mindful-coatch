# Changelog

All notable changes to **Mindful Coach** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Added `.nvmrc` to pin the Node.js version used by CI and local development.
- Documented the coach endpoint's server safeguards (rate limiting, bounded concurrency, disconnect-aware cancellation, crisis short-circuiting, and production security headers) in the README.

### Changed

- Updated CI actions to `actions/checkout@v7`, `actions/setup-node@v7`, and `actions/cache@v5`.
- Disabled `actions/setup-node` automatic package-manager caching; Bun dependencies use the dedicated `actions/cache` step.
- Scoped the Bun cache key to the root `bun.lock` / `bun.lockb` instead of a recursive glob.
- Removed the redundant `CI` environment variable from the workflow.

### Fixed

- Fixed CI failing at Node setup because the version file was missing.
- Fixed cascading CI failures: lint, typecheck, test, and build are now skipped when dependency installation fails, so the real error stays visible.
- Fixed coach chat requests aborting immediately: disconnect cancellation now listens on the response instead of the request, which Node closes as soon as the body is read. This previously left requests hanging and stalled the test suite.
- Fixed leaked concurrency-guard slots: cancelled queued requests now remove the correct queue entry, preventing stale entries from blocking subsequent requests.
- Corrected formatting drift in the Gemini coach service.

## [1.5.1] - 2026-11-15

### Added

- Added Helmet security middleware with production Content Security Policy and optional HSTS support.
- Replaced external font loading with self-hosted Fontsource assets.
- Added an application error boundary and accessible crisis-resources dialog.
- Added ESLint, Prettier, TypeScript checking, expanded tests, and a GitHub Actions CI workflow.
- Added Apache License 2.0 and environment configuration documentation.

### Changed

- Added versioned, explicit consent for Live AI coaching.
- Expanded coach safety normalization and multi-turn crisis isolation.
- Hardening improvements for proxy configuration, rate limiting, upstream errors, and model failover.
- Improved timer grace handling, storage recovery, overnight reminders, and client performance.

### Fixed

- Removed unsupported `bun` package caching from `actions/setup-node`; Bun dependencies are installed by the dedicated setup action and `bun install --frozen-lockfile`.
- Improved reminder fallback behavior and schedule ordering.
- Preserved guided session timers across tab navigation.
- Improved coach cancellation, retry, and failover handling.
- Improved storage hydration and stale-state recovery.
- Improved invalid-date handling, accessibility, and UI documentation.

## [1.5.0] - 2026-11-14

### Added

- Added a shareable weekly progress report and score-based insight cards.
- Added a weighted weekly wellness score for sleep, energy, consistency, and movement.
- Added reflective note entries and chronological journal views.
- Added a 7-day Recharts trend visualization.
- Added customizable morning and evening reminders.

### Fixed

- Corrected reminder fallback and schedule ordering.
- Preserved guided session timers across tabs.
- Hardened coach chat safety, rate limiting, storage, and Live AI handling.
- Improved metrics, accessibility, and weekly-score export behavior.

## [1.4.0] - 2026-11-12

### Added

- Added DST-safe Mindful Streak calculation and persistent tracking.
- Added a Home dashboard streak card and state synchronization.
- Added streak coverage for mixed entries and sessions across month boundaries.

## [1.3.0] - 2026-11-02

### Changed

- Reorganized the application into feature-aligned frontend modules and separate server layers.
- Unified shared API and coach-safety modules for client/server use.
- Split static catalogs, domain logic, services, hooks, UI features, and test suites into focused modules.

## [1.2.0] - 2026-11-02

### Added

- Added multi-model Live AI failover and cached model selection.
- Added clearly labeled built-in fallback responses and Live AI retry actions.
- Expanded curated wellness guidance.
- Added initial project documentation.

### Fixed

- Fixed suggested Coach prompts to submit immediately.
- Fixed consecutive role messages in Gemini request formatting.
- Prevented Coach mode-banner flashing during status resolution.
- Scoped chat auto-scrolling to the conversation container.

## [1.1.0] - 2026-11-02

### Changed

- Updated runtime and development dependencies.
- Enabled strict TypeScript and Node type definitions.
- Migrated deprecated Lucide icon names to canonical names.

### Fixed

- Added Express 5-compatible SPA fallback and API 404 handling.
- Added structured JSON error handling and bounded rate-limiter storage.
- Added coach request cancellation and stale-state guards.
- Improved Home check-in validation and local-data deletion behavior.
- Removed impure timer render calls and corrected other UI and accessibility behavior.

## [1.0.0] - 2026-11-02

### Added

- Initial release with onboarding and a warm, minimalist visual system.
- Home dashboard with wellness metrics and 7-day summaries.
- Four guided mindfulness sessions with timer controls.
- Demo and Live AI Coach chat, including crisis safeguards.
- Profile, statistics, preferences, and local-data deletion controls.
- Initial deterministic test suite.
