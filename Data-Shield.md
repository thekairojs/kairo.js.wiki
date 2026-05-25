# Data Shield

The Data Shield is Layer 4. It protects data at rest, in transit between services, and in outgoing API responses — without the developer writing any protection logic.

The Data Shield operates entirely through model definitions and the database adapter layer. The developer declares what protection a field needs once. The framework enforces it everywhere.

---

## Field-level encryption

Sensitive fields are marked as encrypted in the model definition. The Data Shield's database adapter layer intercepts all reads and writes to those fields, handling encryption and decryption transparently using **AES-256-GCM**.

From the developer's perspective, encrypted fields behave like any other field. They read and write plain values. Kairo handles the cryptographic layer invisibly.

Fields can also be marked as `never()` — meaning they are encrypted at rest and **never included in any API response** under any circumstances, regardless of caller identity. Useful for password hashes, internal tokens, and other values that should never leave the backend.

---

## Contextual redaction

The same route handler returning the same database object can produce different response shapes for different callers, based on their Trust Lattice identity.

A field marked `visibleTo('owns | admin')` is automatically stripped from responses sent to callers who do not satisfy the ownership or admin relationship. The developer returns the full object from their handler. The Data Shield shapes what each caller actually receives.

**Why this matters:** Without contextual redaction, developers must either write filtering logic in every handler (tedious, error-prone, easy to forget on new endpoints) or accept that all callers receive all fields (a common source of data leakage). Kairo eliminates both problems by making field visibility a declaration on the model rather than logic in the handler.

---

## Poison pill records

Poison pill records are synthetic database entries that the Data Shield seeds automatically across every table in your application. They are indistinguishable from real records in structure and format, but they are seeded with values that fall entirely outside the ID ranges and patterns used by the application's real data.

Because of this, they will **never appear in normal application queries** — queries that use real IDs, real foreign keys, or any filtering condition derived from actual user data. The only way a poison pill record can be returned is through a bulk extraction query or a full-table scan — both patterns characteristic of data exfiltration.

When a poison pill record is returned by any query:
- A **high-severity security alert** is emitted immediately
- The entropy score of the originating session is elevated to maximum
- The event is written to the security event stream

The developer does not configure this. No schema changes are required. Kairo manages the synthetic records entirely, seeding and updating them as the application evolves.

---

## Differential privacy on aggregates

Statistical queries that aggregate sensitive fields — average salary, total revenue by segment, count of users by status — automatically receive **calibrated noise injection** using the Laplace mechanism.

The noise is proportional to the sensitivity of the field being aggregated and the number of records involved. Individual record lookups are completely unaffected. But repeated statistical queries with slightly varied parameters — the hallmark of statistical extraction attacks — cannot converge on precise values because each query returns a slightly different result.

This makes bulk statistical extraction of sensitive data mathematically impractical, while preserving the accuracy of individual queries and honest aggregate reporting.

---

## Query injection analysis

Before any query reaches the database, the Data Shield performs **structural analysis** on the query object.

This is not regex pattern matching on query strings. It is AST-level analysis of the query structure itself — looking for signs that the intended query structure has been altered by injected content. A `WHERE id = ?` that has been turned into `WHERE id = ? OR 1=1` has a structurally different AST than the intended query, regardless of how the injection is encoded or obfuscated.

When injection is detected:
- The query is **neutralized** — the handler receives an empty result set
- The developer is not notified of an error (in production)
- A security event is logged
- The session's entropy score rises

The handler receives empty results and can proceed normally. The attacker receives no signal that the injection was detected.

---

## What the developer does not need to do

Because of the Data Shield, a Kairo developer does not need to:

- Write encryption/decryption logic for sensitive fields
- Write response filtering logic to hide fields from certain callers
- Configure anti-exfiltration monitoring
- Add differential privacy to aggregate queries
- Sanitize query inputs for injection prevention

These are declared once in model definitions. The framework enforces them everywhere, on every query, on every response, forever.

---

*← [[Trust Lattice]] · [[Runtime Sentinel]] →*