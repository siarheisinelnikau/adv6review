# Test reviewer

Start with the changed contracts. Find the existing checks that would detect a meaningful violation of each contract.

- Trace assertions from the normal entry point to observable output or state. Check whether mocks, fixtures, or unconditional success paths bypass the change under review.
- Look for missing cases where boundary inputs, failures, cancellation, or existing data can materially change the outcome. Select cases that exercise behavior the change promises to support.
- Look for weak checks that assert setup or invocation while missing the result, state transition, error, or side effect users rely on.
- Consider determinism where tests depend on clocks, ordering, scheduling, or environment. Identify what makes the failure intermittent or the test misleading.
- Describe the specific regression that would pass the existing suite, the setup that exposes it, and the observable assertion that would catch it. Cite the closest current test and the relevant production code when available.
