# Architecture

Kairo's architecture is a **seven-layer pipeline** that every request passes through. Your application code sits in the middle. The layers before it handle filtering, authorization, and behavioral validation. The layers after it handle data protection, runtime monitoring, and adaptive defense.

---

## The pipeline

```
INCOMING REQUEST
       │
       ▼
┌──────────────────────────────────────┐
│  Layer 1 · Request Membrane          │
│  Entropy scoring · Ghost routes      │
│  Behavioral fingerprinting           │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│  Layer 2 · Intent Engine             │
│  Behavioral contract validation      │
│  Zero-trust intent graph             │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│  Layer 3 · Trust Lattice             │
│  Relationship-graph authorization    │
│  Temporal tokens · Step-up auth      │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│  YOUR APPLICATION CODE               │
│  Handlers · Logic · Business rules   │
│  Kairo wraps around this. Not inside.│
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│  Layer 4 · Data Shield               │
│  Field encryption · Redaction        │
│  Poison pills · Query analysis       │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│  Layer 5 · Runtime Sentinel          │
│  Taint tracking · Canary frames      │
│  Memory alarms · Hot-patch bus       │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│  Layer 6 · Developer Experience      │
│  Coaching · Audit mode · Dashboard   │
│  Override recording                  │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│  Layer 7 · Hardening Mode            │
│  Dormant until entropy threshold     │
│  Shadow execution · Stealth deflect  │
└──────────────────┬───────────────────┘
                   │
                   ▼
OUTGOING RESPONSE
```

---

## Layer summary

### Layer 1 — Request Membrane
The first thing every request touches. Assigns an entropy score (0.0–1.0) based on behavioral, structural, and timing signals. Intercepts requests to ghost routes. Builds session behavioral fingerprints. This entropy score flows through all subsequent layers and causes each one to tighten or relax proportionally.

→ [[Request Membrane]] (detailed page coming in v1.1 docs)

### Layer 2 — Intent Engine
Validates that route handlers behave consistently with their declared intent. Catches behavioral drift caused by supply chain compromises or insider threats. Tracks all service-to-service calls against a known-good intent graph.

→ See [[Architecture#intent-engine-detail|Intent Engine detail]] below

### Layer 3 — Trust Lattice
Authorization layer. Evaluates access based on named entity relationships rather than static roles. Manages temporal token decay and step-up authentication. Applies behavioral biometrics to detect session hijacking silently.

→ [[Trust Lattice]]

### Layer 4 — Data Shield
Protects data leaving the application. Applies field-level encryption at rest. Strips response fields the caller is not permitted to see. Seeds poison pill records to detect data exfiltration. Injects differential privacy noise into sensitive aggregate queries. Analyzes all queries for injection patterns before execution.

→ [[Data Shield]]

### Layer 5 — Runtime Sentinel
Runs alongside the application throughout every request. Tags user input with taint markers and tracks those markers through every function call and transformation. Intercepts tainted data reaching dangerous sinks. Inserts canary stack frames to detect prototype pollution and eval injection. Monitors heap allocation for memory exhaustion attacks. Manages the hot-patch bus.

→ [[Runtime Sentinel]]

### Layer 6 — Developer Experience
Not a security layer in the strict sense — a communication layer. Delivers inline coaching during development, audit mode logging, the security budget dashboard, and override recording. Makes security legible and learnable rather than invisible and opaque.

→ [[Developer Experience]]

### Layer 7 — Hardening Mode
Dormant under normal conditions. Activates automatically when entropy thresholds are crossed. Applies elastic rate limiting curves, shadow execution for high-entropy sessions, stealth deflection (fake responses instead of 4xx errors), and behavioral circuit breakers on service-to-service calls.

→ [[Hardening Mode]]

---

## Key design principles

**Security wraps around code, not inside it.** Your handler functions are never modified. Security is applied at the boundaries — before and after execution — using the context proxy and response interception.

**Every layer is independently configurable.** Any layer can be disabled for any specific route with a stated reason. The override is recorded in the audit log. No layer can be removed globally without losing its protection, but no layer can block the developer from doing what they need to do.

**Every layer is independently tree-shakeable.** Layers you do not use are not included in your production bundle. A deployment without WebSockets does not include the WebSocket security layer.

**The entropy score connects everything.** The single float produced by the Request Membrane flows through all seven layers, causing each one to tighten or relax. This is the mechanism that makes the system adaptive rather than binary.

---

## Intent Engine detail

The Intent Engine solves a problem no mainstream framework addresses: a route handler can be compromised — through a supply chain attack, a dependency update, or an insider threat — without its declaration changing at all. Traditional security measures do not catch this because they look at the route's configuration, not its behavior.

Kairo's Intent Engine monitors what a handler *actually does* at runtime: what data it reads, what it writes, what external services it calls. This observed behavior is validated against the intent declared at route registration. Deviation triggers an alert. Repeated deviation triggers quarantine in production.

The Intent Graph extends this to service-to-service calls. During development, Kairo observes which services call which other services. This forms a baseline graph. In production, any call outside the graph is flagged — the entropy score of the originating service rises, and a security event is logged.

---

*← [[Home]] · [[Request Lifecycle]] →*