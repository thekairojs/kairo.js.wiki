<html><head></head><body><h1>Flexibility &amp; Overrides</h1>
<p>Kairo's governing principle is that <strong>it never says no to the developer</strong>. Every security behavior is byppassable. Every layer can be disabled per route. Every convention can be overridden.</p>
<p>This page documents Kairo's explicit commitments to developer freedom, and what happens when a bypass is invoked.</p>
<hr>
<h2>The override policy</h2>
<p>When a developer disables a security behavior for a specific route, two things happen:</p>
<ol>
<li>Kairo applies the override immediately and without friction</li>
<li>The override is recorded in the audit log with the reason string</li>
</ol>
<p>Kairo does not warn. It does not re-enable the behavior on the next request. It does not compensate in ways the developer cannot see. It records what was disabled, why, by which route, and when — and moves on.</p>
<p>The recorded overrides are visible in the security dashboard as the <strong>Security Decisions</strong> timeline. This is the complete history of deliberate security trade-offs in the codebase.</p>
<hr>
<h2>Disabling layers per route</h2>
<p>Any security layer can be disabled for any specific route. The developer provides a <code>reason</code> string, which is required and logged.</p>
<p><strong>Layers that can be disabled per route:</strong></p>

Layer | What disabling it removes
-- | --
membrane | Entropy scoring for this route. Ghost route check still applies globally.
sentinel | Taint tracking and canary frames for this route's handler.
shield | Data redaction on responses from this route. Encryption at rest is unaffected.
lattice | Authorization checks for this route. Also disables step-up auth.


<p>Disabling a layer does not affect any other route. It does not cascade. It does not reduce protection for the application as a whole — though Kairo silently monitors adjacent routes more closely when a layer is disabled on a nearby one.</p>
<hr>
<h2>Public routes</h2>
<p>A route can be declared entirely public — no authentication, no Lattice check, no step-up consideration. This is the appropriate pattern for health checks, public content endpoints, and webhook receivers with their own signature verification.</p>
<p>A <code>reason</code> is required and logged.</p>
<hr>
<h2>Using any database</h2>
<p>The Data Shield operates through a database adapter interface. Adapters are available for:</p>
<ul>
<li>Prisma</li>
<li>Drizzle ORM</li>
<li>TypeORM</li>
<li>Mongoose / MongoDB</li>
<li>Raw <code>pg</code> (PostgreSQL)</li>
<li>Raw <code>mysql2</code></li>
<li>Raw <code>better-sqlite3</code></li>
<li>Any database with a query builder interface</li>
</ul>
<p>The adapter layer is where field encryption, contextual redaction, poison pill seeding, and query injection analysis are applied. Using an unsupported database means those protections operate at a reduced level — query analysis in particular requires adapter integration to inspect query structure rather than query strings.</p>
<hr>
<h2>Using any auth system</h2>
<p>The Trust Lattice is an authorization layer, not an authentication layer. It does not care how the caller was authenticated — only what identity it resolves to.</p>
<p>The developer provides an identity resolver function that takes the request context and returns the authenticated identity. Compatible systems include: JWT (any library), sessions, Clerk, Supabase Auth, Auth.js, Passport.js, and any custom implementation.</p>
<hr>
<h2>Writing raw SQL</h2>
<p>Kairo does not ban raw SQL. A developer who writes a raw SQL query has that query intercepted for structural injection analysis by the Data Shield before it reaches the database. The query then executes as written.</p>
<p>There is no "safe SQL mode" that forbids raw queries. There is only injection analysis that neutralizes structurally altered queries — and taint tracking that catches unsanitized input reaching the query regardless of whether the developer used an ORM or raw SQL.</p>
<hr>
<h2>Returning any response shape</h2>
<p>Contextual redaction applies only to objects that are typed as model instances via <code>defineModel</code>. An ad-hoc object returned from a handler — a plain JSON object, an array, a string — passes through without modification.</p>
<p>The developer has full control over the response shape. Redaction is opt-in by typing, not applied universally.</p>
<hr>
<h2>Running without the MCP</h2>
<p><code>@kairo/mcp</code> is optional. The framework operates identically without it. The MCP server adds AI coding tool integration for developer experience features — it does not affect runtime security behavior in any layer.</p>
<hr>
<h2>The compensation principle</h2>
<p>When a developer disables a layer or makes a deliberate trade-off, Kairo applies one internal rule: <strong>it increases monitoring around the override, not the workload on the developer</strong>.</p>
<p>Disabling taint tracking on a specific route does not reduce taint monitoring on adjacent routes. It causes the Sentinel to pay slightly more attention to data flowing from those adjacent routes into or out of the unprotected one. The developer sees none of this — it is an internal adjustment to the monitoring posture.</p>
<p>Kairo's job is to protect the application, not to enforce conformity with a security checklist. When a developer makes an informed decision, Kairo respects it and adapts.</p>
<hr>
<p><em>← [[Developer Experience]] · [[Performance]] →</em></p></body></html>