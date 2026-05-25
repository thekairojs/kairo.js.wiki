<html><head></head><body><h1>Trust Lattice</h1>
<p>The Trust Lattice is Kairo's authorization system. It replaces traditional <strong>role-based access control (RBAC)</strong> with something more expressive: <strong>relationship-graph-based authorization with temporal decay</strong>.</p>
<hr>
<h2>Why not roles</h2>
<p>Static roles have one fundamental problem: authorization in real applications is contextual, but roles are binary.</p>
<p>A user might be allowed to read a record because they created it. Or because they are assigned to the project it belongs to. Or because they have been temporarily delegated access by a manager. Or because the record belongs to a subordinate in their org chart. Expressing all of this in static roles produces either a combinatorial explosion of role types (<code>project-member-read</code>, <code>project-member-write</code>, <code>project-owner-read</code>, ...) or a leaky over-permissioned system where roles cover too much.</p>
<p>The Trust Lattice expresses authorization as named relationships between entities. A developer defines the relationships that matter for their domain once. Routes reference those relationships by name. The Lattice evaluates them at request time against real data.</p>
<hr>
<h2>Defining relationships</h2>
<p>Relationships are defined once at application startup. Each relationship is a function that takes the requesting user and the target resource and returns whether the relationship holds.</p>
<p><strong>Examples of what relationships look like conceptually:</strong></p>
<ul>
<li><code>owns</code> — the user's ID matches the resource's owner ID</li>
<li><code>memberOf</code> — a database record confirms the user is a member of the resource's project</li>
<li><code>manages</code> — an org chart lookup confirms the resource's owner reports to this user</li>
<li><code>admin</code> — the user's role field equals <code>'admin'</code></li>
<li><code>sameOrg</code> — the user and resource share an org ID</li>
<li><code>isPremium</code> — the user's subscription plan is <code>'premium'</code></li>
</ul>
<p>Any logic can be used — synchronous comparisons, async database lookups, external service calls. Kairo evaluates whichever relationships a route declares at request time and caches results for the duration of the request.</p>
<hr>
<h2>Protecting routes</h2>
<p>Routes reference relationships using a simple expression syntax:</p>
<p><strong>Single relationship required:</strong>
A user must own the resource to access it.</p>
<p><strong>Any of multiple relationships (OR):</strong>
A user must own the resource, or be a member of its project, or be an admin.</p>
<p><strong>All relationships required (AND):</strong>
A user must both own the resource and be an admin.</p>
<p><strong>Combined:</strong>
The user must either own the resource, or be both a member and an admin.</p>
<p><strong>Public — no auth:</strong>
The route requires no authentication. The bypass is recorded in the audit log with a required reason string.</p>
<hr>
<h2>Temporal tokens</h2>
<p>Tokens in Kairo do not expire at a fixed time. They carry a <strong>risk profile</strong> that causes their effective validity to decay based on the risk level of actions performed during the session.</p>

Action type | Token decay
-- | --
Reading public data | No decay
Reading sensitive data | Slow decay
Writing financial records | Fast decay — re-auth required within configured window
Administrative actions | Immediate step-up required, regardless of token age


<hr>
<h2>Behavioral biometrics</h2>
<p>For browser clients, the Trust Lattice silently builds a <strong>behavioral signature</strong> from:</p>
<ul>
<li>Typing rhythm and cadence</li>
<li>Scroll behavior</li>
<li>Click patterns</li>
<li>Pointer movement</li>
</ul>
<p>This signature is never sent to the server in raw form. It is hashed and compared against the session's established baseline on the client side. A significant deviation from the baseline — which can indicate session theft after a successful login — triggers a silent step-up verification request.</p>
<p>This requires no configuration, no code changes, and no developer awareness. It operates entirely within the framework.</p>
<hr>
<h2>Bring your own authentication</h2>
<p>The Trust Lattice is purely an authorization layer. It does not perform authentication. The developer provides an identity resolver function — a function that takes the request context and returns the authenticated identity (or null). The Lattice uses whatever that function returns.</p>
<p>Compatible with any authentication system: JWT, sessions, Clerk, Supabase Auth, Auth.js, Passport, or custom implementations.</p>
<hr>
<h2>How authorization failures behave</h2>
<p>A normal-entropy session that fails a Lattice check receives a standard <code>403 Forbidden</code> response.</p>
<p>A <strong>high-entropy session</strong> that fails a Lattice check receives a syntactically valid, semantically plausible <strong>fake success response</strong> instead. The caller is logged, their entropy score rises further, and subsequent calls return empty results without revealing that authorization failed. This prevents attackers from mapping the shape of your access control by probing for 403s.</p>
<hr>
<h2>Override policy</h2>
<p>Any route can bypass the Trust Lattice entirely with a stated reason. The bypass is recorded in the audit log. Kairo does not argue or warn — it records and moves on.</p>
<hr>
<p><em>← [[Request Lifecycle]] · [[Data Shield]] →</em></p></body></html>