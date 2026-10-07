# Practice: predict the trace before reading the test

Run the regression suite before and after each answer. It needs no `npm install` (Node 22.13+, verified on 22.16: 7 of 7 pass):

```text
node --experimental-vm-modules --test tests/runtime-workflow-transaction.test.mjs
```

Use the production route at [`src/app/api/workflows/[id]/route.ts`](../src/app/api/workflows/[id]/route.ts). For each request, write the expected response and database trace. Assume `requireTenantContext` returns `tenant-1`, the parent update returns workflow `workflow-1`, and the fixture's transaction commits unless an operation is configured to fail.

1. Payload: `{ name: "Rename" }`. Does the route delete children? Which fields should be present in the parent update? Explain why `steps` is absent rather than an empty array.
   **Check:** `omitted steps preserve children` (`tests/runtime-workflow-transaction.test.mjs:45`).
2. Payload: `{ steps: [] }`. Predict the calls and explain why `insert` is absent. What data is intentionally removed?
   **Check:** `empty steps delete children without insert` (line 48).
3. Payload: `{ steps: [step] }` with `conditionBranches` omitted. Predict the inserted row's `conditionBranches` value and the order of parent, delete, and insert.
   **Check:** `parent update and step replacement use one transaction in order` (line 27) asserts the call order and `conditionBranches === null` (line 34).
4. The parent update returns `[]`. Does the route call delete? What response data should the caller receive?
   **Check:** `tenant-scoped missing parent returns null without touching children` (line 51).
5. The insert rejects with `new Error("step insert failed")`. Which calls occur after the rejection, and where is the error converted to a response?
   **Check:** `insert failure rejects transaction callback before API error response` (line 36), then `fromError` at `src/lib/utils/api.ts:25-33`.
6. The schema parser throws before the transaction function is called. Predict the calls array and status.
   **Check:** `payload rejection happens before starting transaction` (line 56).
7. A reviewer removes `eq(workflows.tenantId, tenantId)` while keeping the id predicate. Which test should fail, and what cross-tenant behavior becomes possible?
   **Check:** delete `eq(workflows.tenantId, tenantId)` from `src/app/api/workflows/[id]/route.ts:49` in a scratch copy and re-run. The exact-condition assertions at lines 31 and 54 fail.

For a harder exercise, sketch a property-based invariant: whenever `payload.steps` is omitted, no child delete or insert may occur; whenever it is an array, delete must precede any insert. Then identify the limit of that invariant: it checks application call order, not whether a database transaction rolls back after a connection failure. Link each answer to the exact fixture assertions in [`tests/runtime-workflow-transaction.test.mjs`](../tests/runtime-workflow-transaction.test.mjs), and use [`snapshots/workflow-route.ts.original.txt`](snapshots/workflow-route.ts.original.txt) to explain the behavior that the change repaired.

Add one design exercise. Suppose a product manager asks for append semantics instead of replacement semantics. Identify the production branch that would have to change, list the duplicate-step and ordering questions, and explain why changing the test alone would be insufficient. Your answer should name the current delete-before-insert behavior and state whether an omitted list should still preserve children. This forces a distinction between a regression test and a revised API contract.

## Exercise 8: a validation failure should not be a 500

**Goal:** `workflowUpdateSchema.parse` (route line 35) throws a `ZodError` for a bad body. `fromError` (`src/lib/utils/api.ts:25-33`) maps only `FlowPilotError` to 400, and every other `Error` becomes `500 INTERNAL_ERROR`. So a client typo is reported as a server fault and counts against your error-rate alerts. Map `ZodError` to `400 VALIDATION_ERROR` in `fromError`. Change nothing in the route.

**Check:** the loader resolves only stubbed or relative imports, so give the fixture a `zod` stub. Declare `class ZodError extends Error {}` at the top of the test file, add `zod: { ZodError }` to the `stubs` object next to `'drizzle-orm'`, and add a test that passes `parseError: new ZodError('name: Required')`. It should assert status 400, error code `VALIDATION_ERROR` and `f.calls` deep-equal to `[]`. Run the suite before your fix and the new test fails (`expected: 400, actual: 500`). After the fix, all 8 pass. Both runs were checked on a scratch copy on 2026-10-06. Test 7 still expects 500 for a plain `Error`, and that is correct: an unknown error should remain a 500.
