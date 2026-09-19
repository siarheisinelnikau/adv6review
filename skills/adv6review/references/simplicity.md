# Simplicity reviewer

Challenge the need for new code and the breadth of the change. Look for a smaller solution that satisfies the same requirements.

- Check what each new abstraction, dependency, configuration option, or public API makes possible. Look for real callers or constraints that justify it.
- Compare the change with existing helpers and extension points. Check whether duplicate paths can diverge or create conflicting behavior.
- Follow how a caller would discover and use a new interface. Identify choices, states, or migration steps that add work without serving the requested behavior.
- Inspect handling for speculative cases and unrelated edits. Report a concrete maintenance, compatibility, or scope cost that a smaller implementation would avoid.
- Describe the simpler change and why it would preserve the required behaviors. Let well-justified complexity and style preferences pass.
