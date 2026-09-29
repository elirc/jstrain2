# Worked change: move the aggregate writes onto `tx`

The original route in [`snapshots/workflow-route.ts.original.txt`](snapshots/workflow-route.ts.original.txt) updated the parent with `db.update(workflows)`, then deleted and inserted steps through `db.delete` and `db.insert`. That split the aggregate across the database object's default client. The staged route in [`src/app/api/workflows/[id]/route.ts`](../src/app/api/workflows/[id]/route.ts) wraps the sequence in `db.transaction(async (tx) => { ... })` and changes every write to `tx`.

The important before/after is small:

```ts
// Before: separate client calls
const [updated] = await db.update(workflows).set(fields).where(scope).returning();
await db.delete(workflowSteps).where(eq(workflowSteps.workflowId, updated.id));
await db.insert(workflowSteps).values(rows);
```

```ts
// After: one callback and one handle
const updated = await db.transaction(async (tx) => {
  const [parent] = await tx.update(workflows).set(fields).where(scope).returning();
  if (!parent) return null;
  if (payload.steps) {
    await tx.delete(workflowSteps).where(eq(workflowSteps.workflowId, parent.id));
    if (payload.steps.length > 0) await tx.insert(workflowSteps).values(rows);
  }
  return parent;
});
```

The route preserves three contracts while making that change. It keeps the tenant predicate in the parent update, increments `version` with the existing SQL expression, and distinguishes omitted steps from an empty list. The test fixture verifies the concrete trace `begin → update → delete → insert → commit` for a populated list. An insert error produces `begin → update → delete → insert → reject`; there is no commit. A delete error stops before insert. These are real route calls with explicit doubles, as shown in [`tests/runtime-workflow-transaction.test.mjs`](../tests/runtime-workflow-transaction.test.mjs). The test does not prove that PostgreSQL rolls back already-issued statements; that claim requires a native database test.

Notice the placement of the null check. The parent result is checked inside the callback before the child branch. That preserves the invariant that child rows are addressed only through a parent selected with the tenant predicate. Moving the check after the child branch could let a missing or cross-tenant parent trigger a delete using a caller-controlled id. The version expression remains in the parent write, so metadata-only edits and child replacements advance the same workflow version. This bounded change repairs transaction ownership and failure atomicity while leaving step-id validation and authorization policy to their existing layers.
