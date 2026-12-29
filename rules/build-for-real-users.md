# Build for real users

Whenever you implement a feature, assume real users will use it, not a demo or a prototype. Do not take shortcuts that only work on the happy path.

## Handle what real users will hit
- **API and network calls:** handle errors, show the user a clear error message, and give them a way to retry (a retry button, or automatic retry with backoff for transient errors like timeouts, 429 and 5xx).
- **Loading and empty states:** show loading indicators, and handle empty results and missing data.
- **User input:** validate it on the client and the server.
- **Never fail silently:** no empty `catch` blocks, no swallowed errors. Log errors with enough context to debug them.
- **Never show raw errors or stack traces to users.** Show a friendly message; log the details.

## Basics that are not optional
- No hardcoded secrets, URLs, or credentials: use config or environment variables.
- Set timeouts on network calls.
- Clean up resources (connections, subscriptions, timers).

## How this fits with "Simplicity First"
- Handle every failure a real user **can** run into. Skip only scenarios that truly cannot happen.
- This does not mean extra features: still build only what was asked, just build it robustly.
- If doing it properly needs a significant decision (e.g. which retry strategy, where errors are reported), ask the user.

## If anything is unclear, ask
- Do not assume. If a requirement, behavior, or edge case is unclear, stop and ask the user before building it.
- Never fill gaps with guesses.
