# Testing and debugging the transaction boundary

Begin with the seven runtime cases in [`tests/runtime-workflow-transaction.test.mjs`](../tests/runtime-workflow-transaction.test.mjs). The fixture exposes `calls`, the parent update fields, the tenant condition, and inserted rows. The first test is a contract trace:

| Input | Expected calls | Important observation |
|---|---|---|
| `{name, steps:[step]}` | `begin, update, delete, insert, commit` | all writes use `tx` |
| `{steps:[]}` | `begin, update, delete, commit` | empty means clear |
| `{name}` | `begin, update, commit` | omitted preserves children |
| insert failure | `begin, update, delete, insert, reject` | no commit |

If a test reports “outside transaction,” inspect the receiver of the failing operation. The production route should call `tx.update`, `tx.delete`, and `tx.insert`; a lingering `db.delete` is the likely defect. If the test sees `insert` after a delete failure, inspect whether the awaited delete promise is inside the callback. If a tenant test inserts steps, inspect the `where(and(...))` expression and confirm both id and tenant predicates remain on the parent update.

Debug response conversion separately. The route's `catch` surrounds both parsing and `db.transaction`; `fromError` runs after an exception escapes the callback. The insert-failure test asserts status 500 and the original message, proving the error reaches the API boundary. The parse-error test expects no calls at all, proving validation occurs before `db.transaction`. The fixture's schema parser is a pass-through double, so it cannot detect a real malformed step. Run native Next.js and database tests before claiming validation or rollback coverage. The snapshot is a useful diff oracle: compare [`snapshots/workflow-route.ts.original.txt`](snapshots/workflow-route.ts.original.txt) with the staged route to find accidental scope changes.

When debugging a failing child replacement, log the payload shape first: `steps` absent, `steps: []`, and `steps: [step]` are three different traces. Then check the parent result. A missing parent must short-circuit before delete. Finally check the mapped row: the workflow id must come from `updated.id`, while nullable `conditionBranches` comes from `?? null`. This sequence isolates request, authorization, transaction, and data-mapping failures without pretending the double is a database.
