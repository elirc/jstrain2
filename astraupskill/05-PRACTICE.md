# Practice: predict the trace before reading the test

Use the production route at [`src/app/api/workflows/[id]/route.ts`](../src/app/api/workflows/[id]/route.ts). For each request, write the expected response and database trace. Assume `requireTenantContext` returns `tenant-1`, the parent update returns workflow `workflow-1`, and the fixture's transaction commits unless an operation is configured to fail.

1. Payload: `{ name: "Rename" }`. Does the route delete children? Which fields should be present in the parent update? Explain why `steps` is absent rather than an empty array.
2. Payload: `{ steps: [] }`. Predict the calls and explain why `insert` is absent. What data is intentionally removed?
3. Payload: `{ steps: [step] }` with `conditionBranches` omitted. Predict the inserted row's `conditionBranches` value and the order of parent, delete, and insert.
4. The parent update returns `[]`. Does the route call delete? What response data should the caller receive?
5. The insert rejects with `new Error("step insert failed")`. Which calls occur after the rejection, and where is the error converted to a response?
6. The schema parser throws before the transaction function is called. Predict the calls array and status.
7. A reviewer removes `eq(workflows.tenantId, tenantId)` while keeping the id predicate. Which test should fail, and what cross-tenant behavior becomes possible?

For a harder exercise, sketch a property-based invariant: whenever `payload.steps` is omitted, no child delete or insert may occur; whenever it is an array, delete must precede any insert. Then identify the limit of that invariant: it checks application call order, not whether a database transaction rolls back after a connection failure. Link each answer to the exact fixture assertions in [`tests/runtime-workflow-transaction.test.mjs`](../tests/runtime-workflow-transaction.test.mjs), and use [`snapshots/workflow-route.ts.original.txt`](snapshots/workflow-route.ts.original.txt) to explain the behavior that the change repaired.

Add one design exercise. Suppose a product manager asks for append semantics instead of replacement semantics. Identify the production branch that would have to change, list the duplicate-step and ordering questions, and explain why changing the test alone would be insufficient. Your answer should name the current delete-before-insert behavior and state whether an omitted list should still preserve children. This forces a distinction between a regression test and a revised API contract.
