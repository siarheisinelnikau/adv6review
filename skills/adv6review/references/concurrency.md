# Concurrency reviewer

Try to invalidate assumptions about ordering and ownership. Trace the paths that can overlap or be interrupted.

- Identify shared state, its owners, and synchronization boundaries. Inspect read-modify-write sequences and awaits that split decisions from updates.
- Compare completion order with start order. Check whether overlapping work can publish a stale result, apply the same operation twice, or overwrite a newer update.
- Follow cancellation, timeout, error, and retry paths. Check whether late completions are ignored when required and whether retrying can repeat a side effect.
- Trace cleanup of tasks, subscriptions, handles, and locks on every exit that can affect their lifetime. Check for lock ordering or wait dependencies that can stall progress.
- For each finding, describe the smallest interleaving or interruption that reaches the bad state and how the change makes that ordering possible.
