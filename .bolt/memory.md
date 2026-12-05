# Project memory

## Product intent & audience

- App includes an AI "coach" chat feature backed by a mock upstream; served via Express (`createApp` from root `server.ts`).

## Brand personality & voice

- No inferred brand voice yet.

## Visual design & UX direction

- Nothing design-related inferred yet (work so far is backend/testing only).

## Decisions, constraints & rationale

- Framework: Vite + React.
- Cancellation of in-progress AI calls on client disconnect must listen on the **response** (`res` close/finish), not the request — Node fires request `close` when the body is fully read, causing spurious aborts and hung requests.
- `ConcurrencySemaphore` queue stores wrapped waiter objects; abort cleanup must remove the pushed wrapper (do removal inside the promise executor where `resolve`/`reject` are in scope) to avoid leaking queue slots.
- CI runs: format, lint, typecheck, tests (33 across 6 subtests incl. Express integration), production build; test runner has a ~20-min limit and hangs on pending promises/never-resolving fetches.
- Workflow file was sound; pipeline fixes were app-code bugs, not CI config.

## Open questions & assumptions

- AI coach is currently mocked upstream; real provider integration details unknown.
- Whether request-abort semantics are covered elsewhere (other routes) is unverified.