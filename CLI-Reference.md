# CLI Reference

The `kairo` CLI is a standalone binary — it does not require a global Node.js installation. It ships as part of `@kairo/cli`.

---

## Commands

### `kairo new <project-name>`

Scaffolds a new Kairo project with a secure baseline already in place.

What happens during scaffolding:
- TypeScript configured in strict mode
- Security baseline established (entropy thresholds, ghost route seed, patch channel)
- Field encryption keys generated and written to `.env`
- Ghost routes seeded based on common scanner targets
- MCP server configured for the project

After scaffolding:
```
cd <project-name> && npm install && kairo dev
```

---

### `kairo generate route <name>`

Generates a secure route scaffold for the given name. The generated file includes:
- Empty intent declaration slot
- Trust Lattice `requires` declaration (defaults to `'owns'`, editable)
- Handler stub using parameterized database queries by default
- Import structure with correct types

---

### `kairo generate model <name>`

Generates a model definition with field-level security declarations pre-applied.

Fields whose names match known sensitivity conventions (`password`, `ssn`, `token`, `secret`, `key`, `credit_card`, `api_key`, `private_key`) are automatically marked as `encrypted()` in the generated file. The developer adjusts or removes these as appropriate.

---

### `kairo audit`

Runs a static security audit on the current project. Checks for:

- Routes with no intent declaration
- Routes with `trust: 'none'` and no reason string
- Model fields that contain sensitive-looking names without encryption markers
- Disabled layers with no audit log reason
- Service calls not registered in the intent graph
- Encryption keys that are weak or missing

Outputs a structured report. Does not fail the build by default — this is a developer tool, not a CI gate. (CI integration is planned for v1.2.)

---

### `kairo dashboard`

Launches the local security budget dashboard in the default browser.

Displays: attack surface map, intent graph, encryption coverage, taint activity (last 24 hours), entropy distribution, ghost route hit history.

Requires `NODE_ENV=development`. Will not run against a production configuration.

---

### `kairo fuzz`

Runs the built-in fuzzer against locally running routes.

The fuzzer generates inputs designed to surface: injection vulnerabilities (SQL, command, path traversal), taint tracking gaps, unexpected error responses that leak internal information, and entropy scoring anomalies.

Output is a structured report of findings grouped by route and severity. Findings that Kairo already handles automatically are marked as `[mitigated]` so the developer can focus on what requires attention.

---

### `kairo surface`

Prints the current attack surface map to stdout. Useful for quick review in terminal without opening the dashboard.

Output includes: every registered route, its HTTP method, its Trust Lattice requirements, its risk level, whether an intent declaration is present, and which layers are active.

---

### `kairo patch list`

Lists available hot patches from the configured patch channel. Each patch entry includes:
- CVE reference (if applicable)
- Affected component
- Description of the behavior change
- Status: `pending`, `applied`, or `skipped`

---

### `kairo patch apply`

Applies all pending hot patches from the configured channel. Each application is logged to the audit trail with timestamp and patch identifier.

When `autoApply: true` is configured in the Sentinel, this command is run automatically by running instances — no manual invocation needed.

---

### `kairo export policy`

Generates a human-readable security policy document derived directly from the codebase. The document includes:

- All routes and their access requirements
- Field encryption and redaction declarations by model
- Recorded security overrides and their reasons
- Intent declarations by handler
- Active patch level

The exported document is suitable as a starting point for compliance documentation (SOC 2, ISO 27001). It reflects the actual state of the code, not a manually maintained policy document that can drift out of sync.

---

## Dev server

```
kairo dev
```

Starts the development server with:
- Hot module reload
- Security coaching output enabled
- Live entropy score display in the terminal header
- Audit mode active by default

---

*← [[Home]] · [[MCP Integration]] →*