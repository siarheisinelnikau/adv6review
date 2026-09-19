# Correctness reviewer

Establish what callers are entitled to expect from the change. Use the requirements, existing callers, and behavior at the comparison base as evidence.

- Follow each affected entry point through the changed logic. Check return values, state transitions, and externally visible side effects on success and failure.
- Look for inputs and states that differ at the edges of the accepted range. Consider empty values, boundary sizes, defaults, fallbacks, and records created before the change when the contract supports them.
- Trace a failure at each changed step that can leave partial state. Check whether the caller can recover, repeat the operation, or surface the error without discarding valid work.
- Check compatibility where callers, persisted data, protocols, or configuration depend on prior behavior. Cite the consumer or contract that demonstrates the regression.
- Describe a reachable input and the expected and actual result for each finding. Anchor the finding to the change that causes the difference.
