# Verification and limits

The staged regression command was:

```text
node --experimental-vm-modules --test tests/runtime-workflow-transaction.test.mjs
```

It executed the actual PUT route and passed seven tests. The fixture asserts transaction scope, operation order, tenant predicates, parent version expression, child mapping, omitted-versus-empty behavior, missing-parent behavior, callback rejection, and pre-transaction payload rejection. The production route and test are linked from [`src/app/api/workflows/[id]/route.ts`](../src/app/api/workflows/[id]/route.ts) and [`tests/runtime-workflow-transaction.test.mjs`](../tests/runtime-workflow-transaction.test.mjs). The original direct-client implementation is available at [`snapshots/workflow-route.ts.original.txt`](snapshots/workflow-route.ts.original.txt).

The evidence boundary is precise. The test uses explicit Drizzle, authentication, schema, validation, and NextResponse adapter doubles. The route and its ok/fromError response helpers execute from production source. Its transaction double records whether calls occur inside the callback and whether a thrown delete or insert prevents the simulated commit. That supports claims about production route control flow and API error conversion. It does not prove PostgreSQL rollback, isolation, lock behavior, generated SQL, database constraints, native Next.js behavior, browser behavior, or real Zod validation. It also does not change the route's existing authorization policy or validate referenced step ids.

For a release review, rerun the portable regression, then add native database coverage that fails after a child delete or insert and checks that the parent and children remain unchanged. Add a real schema test for invalid step fields and two tenants with distinct workflow ids, then attempt to update tenant B’s workflow while authenticated as tenant A. The workflow id is globally primary-keyed, so a duplicate-id fixture would violate the schema. Keep omitted steps and empty steps as separate assertions because their data effects differ. A passing unit-style double is valuable evidence for call ordering, but it is not a substitute for an integration transaction test. This document records that distinction so later readers can use the evidence without overstating runtime guarantees.

The verification checklist for a reviewer is: inspect the source predicate, compare the original snapshot, run the seven-test command, read the evidence JSON, and confirm that course claims stop at the double's boundary. If a future implementation moves child writes outside `db.transaction`, the trace and the first test should fail. If a future API changes empty-list semantics, update both the route contract and the practice answers. This keeps documentation, tests, and CRUD behavior aligned.

## Astra execution evidence

The captured focused production-source suite executed 7 tests: all passed, zero failed and zero skipped. The [exact command and limits](evidence/results.json) are recorded, dated 2026-09-22. That JSON names a log file, `crud-b03-astra-runtime.log`, but the log was not committed to this repository, so `results.json` is the only stored evidence.

*Re-run, 2026-10-06 (fresh clone, Node 22.16, no `npm install`):* 7 of 7 passed. The same run showed one gap the seven tests do not cover. Test 7 throws a plain `Error` from the parser and expects a 500. A real `ZodError` takes the same path through `fromError` (`src/lib/utils/api.ts:25-33`), so an invalid request body also returns `500 INTERNAL_ERROR` instead of a 400. [05-PRACTICE](05-PRACTICE.md) exercise 8 turns that gap into a red-then-green test.
