# Agent Note: Silent session-action failures become visible

Status: implemented

English | [中文](2026-08-20-silent-session-action-failures-visible.zh.md)

## Problem

Two client actions reported failures only to the console, leaving the user a blank interaction with no reason and no retry path.

- **Fork.** `forkAt` in ui-conversation called `sessions.fork` — which rejects with `SessionForkError` on business or transport failure — and swallowed the rejection with an empty `.catch`. A `fork-unavailable` refusal left the source view looking untouched and the reader uninformed.
- **Load older history.** `Session.loadOlder` returned early on `!result.ok` and logged transport failures with `console.error` only. A failed page (for example the `Failed to fetch (internal)` transport case) left the reader with no error and no retry affordance.

## Decision

- `forkAt` surfaces the rejection through the session input shell's notice channel (`inputHub.shell(sessionId).notify('error', …)`), carrying the thrown message. The bare-child-id flow is untouched: `ISessions.fork` already unwraps the manager's RPC envelope and rejects on failure.
- `Session` gains an `olderError: RpcError | null` snapshot field. `loadOlder` clears it before each page, records `result.error` on business failure and `transportError(error).error` on transport failure, and exposes it in the snapshot. `ChatView` renders it with the new `chat.loadOlderError` copy (both locales) and a retry hint; the existing load-earlier button remains the retry entry.
- `SessionManager.fork`'s JSDoc now documents its actual return: the `{ ok: true, value: { sessionId } }` RPC result envelope, not the bare child id.

## Alternatives considered

- **Unwrap the fork envelope in the caller.** Rejected: `sessions.fork` is the `ISessions` service, which already returns a bare `SessionId` and rejects on failure; treating its result as the manager's envelope would break the open.
- **Surface history-page discontinuity as `olderError`.** Rejected for now: the page gap is a client data-integrity case outside the closed `RpcError` union; `loadOlder` keeps its fail-soft stop for that branch.

## Consequences

Fork refusals and older-history page failures are now visible with their code and message, and the load-earlier button doubles as a retry. The session snapshot gains one field; the runtime and conversation client bundles must be rebuilt from source.

## Testing

This commit is the source change; it has not been typechecked or tested in this clone because the repository has no installed workspace (`node_modules` absent). The intended verification before PR: runtime session suite covering `loadOlder` business-failure and transport-failure recording plus retry-clear, a ui-conversation spec for the fork notice, a `ChatView` spec for the `chat.loadOlderError` render, and the assembled web snapshot (`DSH_SNAPSHOT=replay pnpm run test:web`).
