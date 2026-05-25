<html><head></head><body><h1>Hardening Mode</h1>
<p>Hardening Mode is Layer 7 — and it is the most unusual layer in Kairo's architecture. It is <strong>dormant under normal conditions</strong>. It activates automatically when the aggregate entropy of incoming traffic crosses configured thresholds, and relaxes when traffic returns to normal. The developer never triggers or configures it manually.</p>
<p>Its core design principle: <strong>legitimate users should feel nothing. Attackers should believe they are succeeding.</strong></p>
<hr>
<h2>Activation</h2>
<p>Hardening Mode is not triggered by a single high-entropy request. It is triggered by a pattern — a sustained elevation in aggregate entropy across recent traffic that indicates active scanning, credential stuffing, or probing behavior rather than occasional anomalous legitimate requests.</p>
<p>The thresholds are configurable. The defaults:</p>

Aggregate entropy | Hardening state
-- | --
0.0–0.3 | Inactive. No changes to behavior.
0.3–0.6 | Soft mode. Minor rate limiting. No visible changes to users.
0.6–0.8 | Active. Hard rate limits. Shadow execution begins for flagged sessions.
0.8–1.0 | Aggressive. Stealth deflection on all high-entropy sessions.


<hr>
<h2>Elastic rate limiting</h2>
<p>Rate limits in Kairo are not static numbers. They are <strong>curves tied to session entropy</strong>.</p>
<p>A legitimate user with a low entropy score (normal behavior) experiences no rate limiting at any volume of traffic. A session whose entropy score has risen — through ghost route hits, anomalous timing patterns, or behavioral drift — progressively encounters slower responses, queued requests, and eventually fake responses — without ever seeing a rate limit error.</p>
<p><strong>At soft limits (entropy 0.3–0.6):</strong> Responses slow slightly. Requests are not rejected. The user's experience degrades imperceptibly; an attacker's scanning throughput drops.</p>
<p><strong>At hard limits (entropy 0.6–0.8):</strong> Excess requests are queued, not dropped. They receive valid responses, just delayed. An attacker's automated tooling continues to receive responses — just not at the rate that makes scanning efficient.</p>
<p><strong>At aggressive limits (entropy 0.8–1.0):</strong> Excess requests are deflected to ghost responses — syntactically valid, semantically plausible, entirely synthetic. The scanner's tooling processes the responses and finds nothing useful.</p>
<hr>
<h2>Shadow execution</h2>
<p>When a request from a flagged high-entropy session reaches a route handler, Kairo can route that execution to a <strong>shadow environment</strong> — a completely isolated execution context with a read-only snapshot of the real database state at a recent point in time.</p>
<p>The handler runs normally. Reads return real-looking data. Writes appear to succeed. The attacker's session receives a realistic response.</p>
<p>The real database is <strong>never touched</strong> by shadow-executed requests. Any writes performed in the shadow environment are discarded when the context is torn down.</p>
<p>Shadow execution is the most operationally significant defensive capability in Kairo. An attacker who has breached authentication, discovered a vulnerable endpoint, and begun exfiltrating data is interacting entirely with a snapshot. They cannot know this. The data they extract is real in structure and format, but not current, and the exfiltration produces no lasting effect.</p>
<hr>
<h2>Stealth deflection</h2>
<p>High-entropy sessions in Hardening Mode <strong>never receive HTTP error codes</strong>. Instead, they receive carefully constructed fake success responses.</p>
<p>This matters because error codes are information. A <code>403</code> tells an attacker the endpoint exists and they are not authorized. A <code>429</code> tells them their rate is too high. A <code>401</code> tells them their credentials are wrong. An attacker who receives these signals can adjust their approach.</p>
<p>Under stealth deflection:</p>
<p><strong>Failed authentication</strong> returns a valid-looking token — one that is logged and flagged, and that returns empty or synthetic results from every subsequent call. The attacker believes they have authenticated. They have not.</p>
<p><strong>Scanning probes</strong> receive valid responses with subtly incorrect data — data that matches the expected schema and format but contains values that are slightly off in ways that will not be obvious during automated scanning.</p>
<p><strong>Injection attempts</strong> receive responses that suggest the injection succeeded — but the response is generated from a synthetic dataset. The attacker sees "results" from their injection. Those results are fabricated.</p>
<p>The attacker believes they are making progress. They are not.</p>
<hr>
<h2>Circuit breaker mesh</h2>
<p>Service-to-service calls in Kairo include a behavioral circuit breaker that opens not on failure rates but on <strong>anomaly patterns</strong> in calling behavior:</p>
<ul>
<li>Calls happening at unusual intervals</li>
<li>Calls to unusual combinations of services</li>
<li>Calls with unusual parameter shapes</li>
<li>Call volumes outside the normal range for the time of day</li>
</ul>
<p>When the circuit opens, it substitutes a cached or synthetic response silently. The calling service receives a valid response and continues operating. Other services are unaffected. The anomalous behavior is logged and the originating service's entropy score rises.</p>
<p>This is designed to contain the blast radius of a compromised internal service — one that is behaving unusually but whose credentials are still valid.</p>
<hr>
<h2>What legitimate users experience</h2>
<p>Nothing.</p>
<p>Legitimate users — browsers, mobile apps, and API clients operating with normal behavioral patterns — have entropy scores near 0. Hardening Mode's elastic limits are designed so that these users never encounter any of the defensive behaviors described on this page.</p>
<p>The entire system is tuned around the premise that false positives (defensive behavior triggered against a legitimate user) are more harmful than false negatives (a malicious session that slips through without triggering the full defensive posture). Security that degrades the experience of legitimate users is not security — it is a tax.</p>
<hr>
<p><em>← [[Runtime Sentinel]] · [[Developer Experience]] →</em></p></body></html>