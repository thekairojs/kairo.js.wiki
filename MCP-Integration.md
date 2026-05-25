# MCP Integration

`@kairo/mcp` implements the [[Model Context Protocol](https://modelcontextprotocol.io/)](https://modelcontextprotocol.io) over stdio and SSE. When connected to an MCP-compatible AI coding tool — such as Claude Code — it exposes Kairo's security telemetry as callable tools.

This allows an AI coding assistant to understand and reason about the security state of a Kairo project while writing application code, without the developer having to explain security context manually in every session.

---

## What problem this solves

When an AI assistant writes a new route handler, it typically has no visibility into:
- What security behaviors are already active on adjacent routes
- What taint detections have been occurring in production
- Whether the pattern it is about to write has caused issues before
- What the current attack surface looks like

Without this context, the AI may write technically correct code that creates unnecessary security gaps — not because of a knowledge failure, but because it is operating without the project's security state.

With `@kairo/mcp` connected, the AI can query the security state of the project in real time and make informed decisions.

---

## Connecting to Claude Code

Add the following to your project's MCP configuration file:

```json
{
  "servers": {
    "kairo": {
      "command": "npx",
      "args": ["@kairo/mcp"],
      "cwd": "/path/to/your/project"
    }
  }
}
```

Once connected, Claude Code has access to all tools described below.

---

## Available tools

### `kairo_surface`

Returns the current attack surface map — all registered routes with:
- HTTP method and path
- Risk level
- Intent declaration (or absence of one)
- Trust Lattice requirements
- Which layers are active
- Whether any layers have been overridden and with what reason

Useful when writing a new route to understand what patterns already exist in the codebase and what the expected security posture looks like.

---

### `kairo_audit`

Returns recent security events from the audit log:
- Taint neutralizations (what input, which handler, what sink was targeted)
- Ghost route hits (which paths, from which IPs, at what frequency)
- Entropy spikes (sessions whose scores rose sharply and why)
- Intent drift detections (handlers behaving outside their declared intent)
- Trust Lattice denials (which relationships failed, for which routes)

Useful when reviewing code to understand whether a pattern is producing security events in practice.

---

### `kairo_fuzz`

Runs the built-in fuzzer against specified routes and returns a structured report of findings. Can be targeted at a specific route path or run against all routes.

Output includes findings grouped by severity and route, with mitigated findings clearly marked so attention can be focused on what requires developer action.

---

### `kairo_explain`

Given a route path or handler name, explains every security decision Kairo is making for it:
- Which layers are active and what each one is doing
- What Trust Lattice relationships are being evaluated
- What fields are being redacted and why
- What intent the handler has declared and whether drift has been detected
- What the current entropy baseline looks like for traffic to this route

Useful when reviewing unfamiliar code or when debugging unexpected security behavior.

---

### `kairo_policy`

Generates a human-readable security policy document from the codebase in its current state. Same output as `kairo export policy` from the CLI.

Useful when preparing compliance documentation or security review materials.

---

### `kairo_patch`

Lists available hot patches with CVE references and descriptions. Can apply pending patches when invoked with an apply directive.

---

### `kairo_override`

Records a security override for a specific route with a stated reason. Used when the AI assistant or the developer needs to bypass a security layer for a specific use case.

The override is recorded in the audit log exactly as it would be if the developer had written `kairo: { membrane: false, reason: '...' }` directly in the code.

---

### `kairo_mutate`

Reports behavioral changes between the current running instance and the previous deployment — routes whose observed behavior has changed in ways that differ from their declared intent.

Useful during code review to surface whether a recent change has caused a handler to begin doing things outside its declared scope.

---

## What the MCP does not do

The MCP integration is a **developer experience layer**. It does not affect runtime security behavior in any of the seven layers. An application running without `@kairo/mcp` connected has identical security behavior to one with it connected.

The MCP is also not a backdoor. It operates under the same override recording policy as any other bypass — any action it takes on behalf of the developer is logged.

---

*← [[CLI Reference]] · [[Roadmap]] →*