# Harness Runtime Mode Guide for Developers

*Developer Integration Guide* | March 26, 2026

---

## 1. Purpose

This guide explains how Harness developers should implement, switch, degrade, and recover runtime modes for the Vue business UI redesign system.

It is a companion to the main design spec:

- [2025-03-26-ui-redesign-harness-design.md](/d:/xxq/work/claude-code-sdk-agent/docs/superpowers/specs/2025-03-26-ui-redesign-harness-design.md)

This document is written for **Harness developers**, not Harness end users. Its focus is:

- runtime mode responsibilities
- mode transition rules
- Playwright MCP behavior in each mode
- real backend upgrade path
- static fallback and recovery path

---

## 2. Runtime Model Overview

Harness uses three runtime modes:

1. `mock-assisted contract-preserving`
2. `real-runtime verification`
3. `static-fallback`

These are not three separate products. They are three verification states inside one redesign workflow.

The key invariant is:

> Business contract stays fixed while runtime evidence quality changes.

That means:

- the same `business-contract.yaml` remains authoritative
- the same critical user flows remain authoritative
- the same Playwright MCP scenarios remain authoritative
- only the runtime backing and evidence strength change

---

## 3. Recommended State Flow

The default state flow is:

```text
mock-assisted contract-preserving
  -> optional real-runtime verification
  -> static-fallback only if primary validation cannot be sustained
```

In practical terms:

1. Start in `mock-assisted contract-preserving`
2. If real backend becomes available, add `real-runtime verification`
3. If primary validation is blocked, degrade to `static-fallback`
4. Recover from `static-fallback` back to `mock-assisted`
5. Optionally re-upgrade to `real-runtime verification`

Important:

- `real-runtime verification` is an upgrade, not the default requirement
- `static-fallback` is a degradation path, not a normal second phase

---

## 4. Mode Responsibilities

### 4.1 Mock-Assisted Contract-Preserving

This is the primary runtime mode.

Responsibilities:

- run real Vue application code
- provide HTTP responses through route-level mocks
- provide WebSocket behavior through event-script mocks
- preserve business semantics even when the backend is unavailable
- support the main redesign/evaluation loop without depending on real services

This mode should be considered the baseline implementation target for v1.

### 4.2 Real-Runtime Verification

This is an optional enhancement mode.

Responsibilities:

- re-run the same contract and Playwright MCP scenarios against real backend services
- increase confidence in the redesign by validating against live integration behavior
- detect true contract mismatches between mocked assumptions and real systems

This mode should not introduce a second testing architecture. It should reuse the same scenario definitions used in mock-assisted mode.

### 4.3 Static-Fallback

This is the last-resort mode.

Responsibilities:

- preserve route meaning and page semantics
- preserve key interaction skeletons
- preserve required state presentation where possible
- continue design and usability evaluation even when mock-assisted runtime cannot be stabilized

This mode does not prove backend fidelity. It proves that the redesigned UI still carries the required semantic structure and user flow shape.

---

## 5. Mode Transition Rules

### 5.1 Primary Startup Rule

Harness should start new redesign work in:

`mock-assisted contract-preserving`

Do not require a real backend to begin redesign work.

### 5.2 Upgrade Rule: Mock-Assisted -> Real-Runtime

Allow upgrade only when all of the following are true:

- a reachable real HTTP base URL exists
- a reachable real WebSocket endpoint exists when relevant
- at least one critical flow can run with stable credentials or test data
- the environment is stable enough that failures are meaningful
- side effects are controlled or explicitly allowed

When upgraded:

- do not replace the existing mock-assisted path
- run real-runtime verification as an additional evidence pass
- compare results against the same business contract and same scenario expectations

### 5.3 Degrade Rule: Mock-Assisted -> Static-Fallback

Allow degradation only when the primary mode cannot sustain trustworthy validation.

Typical triggers:

- mocked HTTP contract cannot be stabilized
- mocked WebSocket ordering cannot be made reliable
- target scope cannot mount or run despite bounded retries
- normal business-gate validation remains blocked for the same scope across repeated attempts

### 5.4 Recovery Rule: Static-Fallback -> Mock-Assisted

Attempt recovery when:

- mocks are available again
- blocked runtime dependencies are now reproducible
- the page or module can run in a controlled browser session

Recovery should be attempted before final acceptance of any scope that entered `static-fallback`.

### 5.5 Re-Upgrade Rule: Mock-Assisted -> Real-Runtime

After recovering from `static-fallback`, developers may re-upgrade to `real-runtime verification` when real services exist.

---

## 6. Playwright MCP by Mode

Playwright MCP is the primary active-testing runtime across all three modes.

### 6.1 In Mock-Assisted Contract-Preserving

Playwright MCP should verify:

- critical route navigation
- form input and submission behavior
- state transitions
- list/detail navigation
- mocked HTTP-driven UI updates
- mocked WebSocket-driven UI updates
- console errors
- responsive behavior

Evidence quality:

- strong browser-level evidence
- controlled backend assumptions

### 6.2 In Real-Runtime Verification

Playwright MCP should verify the same scenarios, but against real services.

Additional checks may include:

- real auth/session bootstrap
- real network timing behavior
- real backend error handling
- real WebSocket event semantics

Evidence quality:

- strongest available evidence
- dependent on environment stability

### 6.3 In Static-Fallback

Playwright MCP should still be used, but expectations must narrow.

Playwright MCP should verify:

- route navigation and shell integrity
- visual hierarchy and interaction skeleton
- semantic state rendering
- non-network-dependent user flows
- console stability

Playwright MCP should not claim:

- real backend correctness
- full async fidelity
- full real-time fidelity

Evidence quality:

- UI-semantic evidence
- lowest backend confidence

---

## 7. Configuration and Interface Requirements

### 7.1 Core Runtime Configuration

Developers should expose runtime mode controls explicitly.

Example:

```ts
runtime: {
  mode: "mock-assisted-contract-preserving",
  allowStaticFallback: true,
  allowRealRuntimeUpgrade: true
}
```

### 7.2 Real-Runtime Configuration

Developers should add a separate real-runtime block rather than overload mock config.

```ts
verification: {
  realRuntime: {
    enabled: true,
    apiBaseUrl: process.env.API_BASE_URL,
    wsUrl: process.env.WS_URL,
    authMode: "test-account",
    allowWrites: false
  }
}
```

### 7.3 Contract Reuse Requirement

The following must not change between mock-assisted and real-runtime:

- business contract definitions
- sprint contract expectations
- core Playwright MCP scenarios
- business gate interpretation

Only runtime bindings should change.

---

## 8. Real-Runtime Upgrade Checklist

Before enabling real-runtime verification, developers should confirm:

- HTTP endpoint is reachable from the Harness execution environment
- WebSocket endpoint is reachable when needed
- test account or sandbox credentials exist
- at least one stable test dataset exists
- side effects are blocked, reversible, or explicitly permitted
- the target scope already passes mock-assisted contract validation
- Playwright MCP scenarios run successfully in mock mode first

If the scope does not pass mock-assisted validation first, do not upgrade it.

---

## 9. Side-Effect Policy

Real-runtime verification can easily become unsafe if write operations are uncontrolled.

Developers should define:

- whether write requests are allowed at all
- which routes are read-only safe
- whether a sandbox tenant or test account is required
- whether cleanup or rollback is required after test execution

Recommended default:

- allow reads
- block writes
- permit writes only for explicitly approved verification scenarios

---

## 10. Static-Fallback Design Rules

Static fallback must not become an excuse to stop preserving business meaning.

When building static fallback:

- preserve route names and page purpose
- preserve required information hierarchy
- preserve critical interaction paths in skeletal form
- preserve loading, empty, error, and success states where relevant

Do not:

- collapse the page into a static poster
- remove core business fields
- remove key navigation pathways
- declare backend fidelity from static-only evidence

---

## 11. Recovery Checklist

Before promoting a static-fallback scope back to mock-assisted runtime, developers should verify:

- the scope mounts successfully
- the scope can receive mocked HTTP data
- the scope can receive mocked WebSocket event scripts when required
- Playwright MCP can complete at least one critical flow
- no blocking console errors occur in the recovered scope

Recovery should be recorded in checkpoint or degradation artifacts.

---

## 12. Failure Classification

Do not treat all runtime failures the same.

Classify failures into:

- **contract mismatch**
  - the redesign broke route meaning, field meaning, or critical flow logic
- **runtime instability**
  - the environment, mocks, or integration system is unstable
- **test harness failure**
  - Playwright MCP setup, orchestration, or scenario wiring failed

This classification matters because:

- contract mismatch should block acceptance
- runtime instability may justify degradation
- test harness failure should be fixed in tooling, not blamed on redesign output

---

## 13. Recommended Artifact Updates

Developers should ensure runtime mode transitions are visible in artifacts.

Recommended artifacts:

- `business-contract.yaml`
- `sprint-contract.yaml`
- `degradation-record.yaml`
- `state-handoff.json`
- `summary.yaml`

Recommended summary fields:

- `mockVerifiedScopes`
- `realVerifiedScopes`
- `staticOnlyScopes`
- `pendingRecoveryScopes`

---

## 14. Implementation Notes

### 14.1 Scenario Reuse

Implement Playwright MCP scenarios once and bind them to different runtime providers:

- mock runtime provider
- real runtime provider
- static runtime provider

Do not fork scenario logic unless absolutely necessary.

### 14.2 Runtime Binding Layer

Keep runtime switching in a narrow binding layer:

- endpoint selection
- auth/session bootstrapping
- mock injection
- websocket event source selection

Do not spread mode-specific conditionals across Evaluator business logic.

### 14.3 Acceptance Discipline

Mock-assisted validation is sufficient to move redesign work forward.

Real-runtime verification increases confidence, but should not block all progress when the environment is unavailable.

Static fallback may preserve momentum, but should never be confused with full integration validation.

---

## 15. Troubleshooting

### Problem: Mock mode passes, real mode fails

Interpretation:

- likely contract mismatch or hidden environment assumption

Action:

- compare real responses/events to the business contract
- inspect whether mocks are incomplete or incorrect
- do not immediately discard redesign output

### Problem: Mock mode is unstable

Interpretation:

- mock binding or event-script design is incomplete

Action:

- repair mock provider first
- degrade to static-fallback only if repeated attempts still block validation

### Problem: Static fallback passes, mock mode fails

Interpretation:

- UI semantics may be sound, but runtime integration is not yet recovered

Action:

- do not mark the scope as fully validated
- keep the scope in pending recovery

---

## 16. Recommended Next Step

After this guide is approved, the next implementation task should be:

1. define runtime binding interfaces
2. define shared Playwright MCP scenario format
3. implement mock-assisted runtime first
4. implement static-fallback transitions
5. implement real-runtime upgrade path last

---

*Document Version:* 1.0
*Last Updated:* March 26, 2026
*Status:* Draft
