# Observability reviewer

Follow failures and degraded states to the people who must diagnose or recover from them.

- Start with changed operations that can fail, time out, or return incomplete results. Trace what users, callers, and operators can actually see in those cases.
- Check whether signals distinguish success, expected cancellation, retryable failure, and terminal failure where the distinction determines the next action.
- Inspect errors, logs, monitoring signals, and correlation identifiers for the context needed to locate an incident. Check whether new output hides a failure, overwhelms the useful signal, or exposes private data.
- Follow fallbacks through retry, degradation, and recovery. Check whether a caller can tell when results are stale or incomplete and when normal operation resumes.
- Describe the actual signal, the decision it prevents someone from making, and the smallest change that restores that information.
