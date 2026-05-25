<html><head></head><body><h1>Request Lifecycle</h1>
<p>This page traces a single request from the moment it arrives at a Kairo application to the moment the response is sent. Understanding this flow is the fastest way to build an accurate mental model of how the framework operates.</p>
<hr>
<h2>Step 1 — Arrival at the Request Membrane</h2>
<p>The HTTP engine receives the request. Before any application code runs, the <strong>Request Membrane</strong> processes it.</p>
<p>The membrane computes an <strong>entropy score</strong> from:</p>
<ul>
<li>The shape and content of the payload (field names, nesting, character patterns)</li>
<li>Timing (inter-request interval for this session, deviation from the time-of-day baseline)</li>
<li>Header fingerprint (User-Agent consistency, encoding anomalies)</li>
<li>IP behavioral history from the rolling 15-minute window</li>
<li>URL structure and query string shape</li>
</ul>
<p>This score — a float between <code>0.0</code> (perfectly normal) and <code>1.0</code> (maximally anomalous) — is attached to the request context and flows through every subsequent layer.</p>
<p><strong>Ghost route check:</strong> The membrane checks the incoming path against its table of automatically generated ghost routes (<code>.env</code>, <code>/wp-admin</code>, <code>/api/v1/admin/users</code>, etc.). If the path matches a ghost route, a syntactically plausible fake response is generated and returned immediately. A silent alert is written to the security event stream. The session's entropy score is permanently elevated. The real application code is never reached.</p>
<p>For requests originating from other Kairo services, the membrane also verifies the <strong>signed payload envelope</strong> — a cryptographic HMAC over the payload, timestamp, and originating service identity.</p>
<hr>
<h2>Step 2 — Intent Engine evaluation</h2>
<p>For routes with <strong>intent declarations</strong>, the Intent Engine validates that the request context is consistent with the route's declared purpose.</p>
<p>For <strong>service-to-service calls</strong>, the originating service is checked against the Intent Graph — the directed graph of known-good inter-service call relationships built during development. A call that falls outside the graph does not block the request, but raises a flag, logs a security event, and elevates the originating service's entropy score.</p>
<hr>
<h2>Step 3 — Trust Lattice authorization</h2>
<p>The caller's identity is resolved using the developer-provided identity function (a JWT verifier, a session lookup, a Clerk call — whatever the application uses).</p>
<p>The resolved identity is evaluated against the route's declared access requirements. This is a relationship check, not a role check. "Does this user own the requested resource?" "Are they a member of its project?" "Are they an admin?" These checks run against the <strong>Trust Lattice</strong> relationship definitions.</p>
<p><strong>Temporal token check:</strong> The token's risk profile is evaluated against the risk level of this route. If the token has accumulated enough high-risk actions that its effective validity has decayed for this action type, a <strong>step-up authentication challenge</strong> is issued before proceeding.</p>
<p><strong>Authorization failure:</strong> If the caller does not satisfy the route's requirements:</p>
<ul>
<li>For a normal-entropy session: a <code>403 Forbidden</code> response is returned</li>
<li>For a high-entropy session: a plausible fake success response is returned instead, so the attacker learns nothing about the shape of the access control</li>
</ul>
<hr>
<h2>Step 4 — Developer handler executes</h2>
<p>The developer's route handler runs.</p>
<p>The <code>ctx</code> object passed to the handler is a <strong>transparent proxy</strong>. Property access and method calls on <code>ctx</code> are intercepted by the framework's security machinery without the developer's knowledge:</p>
<ul>
<li>Reading <code>ctx.body.*</code> or <code>ctx.query.*</code> or <code>ctx.params.*</code> tags those values as <strong>tainted</strong>. The developer reads a plain value; the Sentinel records that a user-controlled value was accessed.</li>
<li>Calling <code>ctx.db.*</code> passes the query through the <strong>Data Shield's query analysis</strong> layer before it reaches the database. Injection patterns are detected and neutralized. The handler receives an empty result set rather than an error.</li>
<li>Calling <code>ctx.json()</code>, <code>ctx.send()</code>, or any other response method queues the response for interception before it is written to the socket.</li>
</ul>
<p>The handler function itself is never modified. The security machinery runs entirely at the boundaries.</p>
<hr>
<h2>Step 5 — Response interception by the Data Shield</h2>
<p>Before the response is written to the network socket, the <strong>Data Shield</strong> intercepts it.</p>
<p><strong>Contextual redaction</strong> is applied: any field in the response that is typed as a model instance is inspected, and fields the caller is not permitted to see — based on their Trust Lattice identity — are stripped. The developer returned the full object; the caller receives only the fields they are allowed to see.</p>
<p>This step is completely transparent. The developer does not write filtering logic. They return a full object. Kairo shapes the response.</p>
<hr>
<h2>Step 6 — Runtime Sentinel verification</h2>
<p>The <strong>Runtime Sentinel</strong> performs a final pass before the response is sent:</p>
<ul>
<li>It verifies that no <strong>tainted data</strong> is present in the response in unescaped form. If tainted data has flowed from a user-input source into the response without sanitization, it is intercepted and neutralized here.</li>
<li>The <strong>entropy score</strong> for the session is updated based on the behavior observed during this request.</li>
<li>A <strong>security event</strong> is emitted if any taint interception, ghost route hit, intent drift, or lattice decision of note occurred.</li>
</ul>
<hr>
<h2>Step 7 — Hardening Mode assessment</h2>
<p>If <strong>Hardening Mode</strong> is active (triggered by high aggregate entropy in recent traffic), additional rules are applied:</p>
<ul>
<li>Requests from high-entropy sessions may be deflected to ghost responses without reaching the handler at all</li>
<li>Subsequent requests from this session may be routed to <strong>shadow execution</strong> — an isolated context with a read-only snapshot of real data, where the attacker receives a realistic response while real data remains untouched</li>
</ul>
<hr>
<h2>Step 8 — Response sent</h2>
<p>The response is written to the socket.</p>
<p>In production, Kairo automatically scrubs error responses of: stack traces, file paths, database query strings, internal service names, and environment variable names. The developer can return any error object; Kairo controls what the client actually sees.</p>
<hr>
<h2>Summary table</h2>

Step | Layer | What happens | Blocks?
-- | -- | -- | --
1 | Request Membrane | Entropy scoring, ghost route check | Only for ghost route hits
2 | Intent Engine | Behavioral contract check, intent graph | No — alerts only
3 | Trust Lattice | Authorization, step-up check | Yes (or fake success for high-entropy)
4 | Application code | Handler executes, ctx proxy intercepts | Never
5 | Data Shield | Query analysis, response redaction | Neutralizes, does not block
6 | Runtime Sentinel | Taint verification, entropy update | Neutralizes, does not block
7 | Hardening Mode | Shadow execution, deflection | Only for high-entropy sessions
8 | — | Response written, error scrubbing | —


<hr>
<p><em>← [[Architecture]] · [[Trust Lattice]] →</em></p></body></html>