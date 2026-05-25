<html><head></head><body><h1>Kairo</h1>
<blockquote>
<p><em>Act at the right moment. Secure from the first line.</em></p>
</blockquote>
<p>Kairo is a TypeScript web framework where <strong>security is the substrate, not a feature</strong>. Every request passes through seven purpose-built security layers automatically. You write your application code exactly as you normally would — Kairo wraps protection around it without asking you to change how you think or build.</p>
<hr>
<h2>What makes Kairo different</h2>
<p>Most frameworks give you zero security by default. You bolt on middleware, configure rate limiters, remember to sanitize inputs, install a helmet package, and hope you got it all. Security is always playing catch-up with the code.</p>
<p>Kairo inverts this. Security is not applied to your routes — it forms <em>around</em> them. An endpoint that handles payments gets different, deeper protection than one serving static content. Automatically. Without configuration.</p>
<p>And when your application comes under attack, Kairo tightens elastically — without blocking or degrading the experience for legitimate users.</p>
<hr>
<h2>The one rule</h2>
<blockquote>
<p><strong>Kairo never says no to the developer. It says "yes, and here is how I made that safe."</strong></p>
</blockquote>
<p>You can disable any security layer for any route. You can use any database, any auth system, any response shape. When you make a deliberate trade-off, Kairo records it in the audit log and moves on.</p>
<hr>
<h2>Wiki pages</h2>

Page | What it covers
-- | --
[[Architecture]] | The seven-layer pipeline every request passes through
[[Request Lifecycle]] | End-to-end walkthrough of a single request
[[Trust Lattice]] | Relationship-based authorization and temporal tokens
[[Data Shield]] | Field encryption, contextual redaction, poison pills
[[Runtime Sentinel]] | Taint tracking, canary frames, hot-patch bus
[[Hardening Mode]] | Elastic rate limiting, shadow execution, stealth deflection
[[Developer Experience]] | Coaching, audit mode, dashboard, override recording
[[CLI Reference]] | All kairo commands
[[MCP Integration]] | Connecting Kairo to Claude Code and AI tooling
[[Flexibility & Overrides]] | How to bypass any layer, and what happens when you do
[[Performance]] | Benchmarks and why security layers cost almost nothing
[[Roadmap]] | What is coming in v1.1, v1.2, and v2.0
[[Glossary]] | Definitions for Kairo-specific terms


<hr>
<h2>Quick orientation</h2>
<p>If you are new to Kairo, read these three pages in order:</p>
<ol>
<li><strong>[[Architecture]]</strong> — understand the seven layers and how they relate to each other</li>
<li><strong>[[Request Lifecycle]]</strong> — see exactly what happens to a request from arrival to response</li>
<li><strong>[[Trust Lattice]]</strong> — understand the authorization model, which is the most novel part of the system</li>
</ol>
<hr>
<p><em>Version: 0.1.0-design · Status: Pre-implementation specification</em></p></body></html>