# Claude Code SDK Harness for Vue Business UI Redesign

*Design Document* | March 26, 2026

---

## 1. Executive Summary

This document specifies a **business UI redesign agent** built on the **Claude Code SDK** for a **single Vue project**. The agent's job is not to produce a disconnected visual prototype, and it is not a "safe reskin" tool. Its purpose is to **preserve business contract while replacing legacy visual expression**.

The system uses a **Planner -> Contract Builder -> Generator -> Evaluator -> Orchestrator** architecture:

- **Planner** analyzes the existing Vue application, business flows, HTTP APIs, WebSocket usage, and design baseline.
- **Contract Builder** turns that analysis into explicit business and sprint contracts.
- **Generator** rebuilds the UI under those contracts, with permission to replace layout skeletons, design tokens, and component composition.
- **Evaluator** first verifies business gates, then judges design quality and originality.
- **Orchestrator** manages sprint lifecycle, checkpoints, context reset, and controlled degradation.

The default operating mode is **contract-preserving redesign**. When runtime verification becomes unstable, the system may degrade to **mock-assisted** validation and, only when necessary, to **static fallback**. Degradation is a controlled engineering strategy, not an escape hatch from business requirements.

---

## 2. Product Positioning

### 2.1 What This Agent Is

This agent is a **Vue business UI redesign agent** with the following product promise:

- Keep the application recognizable as the same product
- Keep business routes, data meaning, and critical user flows intact
- Replace the old visual system, layout expression, and component presentation
- Produce outputs that can be evaluated against real project constraints

### 2.2 What This Agent Is Not

This agent is not:

- A generic multi-framework redesign platform
- A model-provider orchestration platform
- A backend redesign system
- A pure prototype generator
- A "change colors, radius, and shadows" cosmetic enhancer

### 2.3 Core Principle

The core product principle is:

> Preserve business contract. Do not preserve legacy design expression.

This means the system should preserve:

- Route meaning
- HTTP contract semantics
- WebSocket event semantics
- Critical user flows
- State semantics such as loading, empty, error, and success

And it should assume that the following are replaceable unless explicitly exempted:

- Legacy design tokens
- Legacy page skeletons
- Legacy component look and feel
- Legacy spacing rhythm and typography hierarchy
- Legacy UI library defaults

---

## 3. Goals and Non-Goals

### 3.1 Goals

- Support **one Vue project at a time**
- Use **Claude Code SDK** as the only LLM runtime in v1
- Redesign UI while preserving explicit business contracts
- Support **HTTP mock** and **WebSocket event-script mock** for evaluation
- Support **controlled static fallback** when real verification is not feasible
- Enforce a redesign outcome that is materially different from the legacy visual baseline
- Manage long-running work through sprints, checkpoints, and context reset

### 3.2 Non-Goals

- React, Angular, Svelte, or multi-framework support
- Multi-provider model routing
- Backend implementation changes
- Full replication of backend real-time infrastructure
- Multi-project orchestration
- Automatic deployment, CI/CD, or production rollout

---

## 4. V1 Scope

Version 1 is intentionally narrow.

### 4.1 Supported Stack

- Framework: Vue
- Runtime: Claude Code SDK
- Project scope: single repository or single application directory
- Network dependencies:
  - HTTP APIs
  - WebSocket channels

### 4.2 Supported Output Modes

- **Contract-preserving redesign**
- **Mock-assisted redesign validation**
- **Static fallback validation**

### 4.3 Explicit V1 Exclusions

- Multi-provider abstraction
- Native mobile app redesign
- Full end-to-end backend fidelity
- Cross-project shared design system migration

---

## 5. Core Architecture

### 5.1 High-Level Architecture

```
Harness
  -> Planner
  -> Contract Builder
  -> Generator
  -> Evaluator
  -> Orchestrator
```

### 5.2 Component Responsibilities

| Component | Responsibility | Primary Output |
| --- | --- | --- |
| Planner | Analyze Vue project structure, business flows, API/WebSocket usage, and legacy design baseline | `project-analysis.yaml` |
| Contract Builder | Convert analysis into enforceable business and sprint contracts | `business-contract.yaml`, `sprint-contract.yaml` |
| Generator | Rebuild pages and modules under contract constraints | code changes, `sprint-output.json` |
| Evaluator | Verify business gates first, then design jury scores | `sprint-evaluation.yaml` |
| Orchestrator | Control sprint lifecycle, degradation, reset, checkpoint, and resume | `checkpoint.json`, `summary.yaml` |

### 5.3 Architectural Rules

- Evaluator must verify business contract before design scoring.
- Generator may rebuild layout skeletons and design tokens, but may not silently break business semantics.
- Orchestrator may degrade runtime mode, but may not degrade core business meaning.

---

## 6. Governance and Context Strategy

The design follows the harness principle that long-running work needs governance and context control.

### 6.1 Governance Files

The system should support layered instructions through `CLAUDE.md`:

- Root `CLAUDE.md` for global engineering rules
- Feature-area `CLAUDE.md` files when the Vue project is large enough to justify narrower local rules

These governance files should shape how the agent edits, verifies, and reports changes, without bloating every sprint context.

### 6.2 Context Reset Strategy

The system should support:

- **Compaction** when context remains healthy
- **Full reset with handoff** when sprint boundaries or pivot events justify a fresh session

### 6.3 Handoff Artifact

Every reset should pass forward a structured handoff containing:

- Completed sprint summaries
- Accepted design decisions
- Open business risks
- Current runtime mode per module
- Outstanding degradation records
- Next sprint contract

---

## 7. Business Contract Model

The **business contract** is the system's main protection against redesign drift.

### 7.1 Purpose

It defines what must remain true about the application even after the UI is rebuilt.

### 7.2 Required Sections

```yaml
project:
  framework: vue
  rootPath: ./app

routes:
  preserve:
    - /dashboard
    - /orders
    - /orders/:id

httpContracts:
  preserve:
    - method: GET
      path: /api/orders
      semanticPurpose: "load order list"
    - method: POST
      path: /api/orders/filter
      semanticPurpose: "filter visible order results"

websocketContracts:
  preserve:
    - channel: orders
      events:
        - name: order.created
          semanticEffect: "prepend new order or mark new state"
        - name: order.updated
          semanticEffect: "refresh visible status fields"

userFlows:
  preserve:
    - "load dashboard and inspect summary metrics"
    - "filter order list and open order detail"
    - "observe websocket-driven status updates"

stateSemantics:
  preserve:
    - loading
    - empty
    - error
    - success

nonNegotiables:
  - "critical flows must remain completable"
  - "core business fields may not be removed or relabeled without explicit approval"
```

### 7.3 Non-Degradable Contract Elements

The following are never optional:

- Core route meaning
- Critical user flow availability
- Core business field meaning
- Page state semantics
- Information architecture required to understand the business task

---

## 8. Legacy Design Baseline

To prevent the redesign from collapsing into incremental restyling, the system must extract a **legacy design baseline** before implementation.

### 8.1 Baseline Signals

Planner should identify:

- Color palette and token usage
- Typography stack and weight patterns
- Spacing scale
- Page skeletons
- Repeated component presentation patterns
- UI library defaults that visibly dominate the current product

### 8.2 Purpose of Baseline Extraction

This baseline is used to detect:

- Cosmetic-only redesigns
- Excessive legacy token reuse
- Old layout skeleton preservation
- Minimal visual delta disguised as "refactor"

---

## 9. Sprint Contract Model

The **sprint contract** turns broad redesign intent into enforceable sprint-level scope.

### 9.1 Required Sections

```yaml
sprint: 2

scope:
  pages:
    - /dashboard
    - /messages
  modules:
    - dashboard-shell
    - realtime-panel

businessContract:
  inheritFrom: business-contract.yaml
  preserveRoutes:
    - /dashboard
    - /messages/:id
  preserveHttp:
    - GET /api/dashboard/summary
    - GET /api/messages
  preserveWebSocket:
    - notifications.message.created
    - notifications.unread.updated
  preserveUserFlows:
    - "open dashboard and inspect summary content"
    - "open a message detail from list"
  preserveStates:
    - loading
    - empty
    - error
    - success

designMandates:
  mustChange:
    - "replace legacy dashboard shell layout"
    - "replace legacy card and panel visual hierarchy"
    - "replace legacy color tokens"
  mustNotUse:
    - "legacy layout classes"
    - "legacy token names"
    - "default library appearance without redesign"

runtime:
  primaryMode: contract-preserving
  fallbackOrder:
    - mock-assisted
    - static-fallback

acceptanceGates:
  hard:
    - "page starts successfully"
    - "critical routes reachable"
    - "critical flow passes"
    - "no blocking console errors"
  soft:
    - "visual language materially diverges from legacy baseline"
    - "originality meets threshold"
```

### 9.2 Contract Rules

- Generator may not start without a sprint contract.
- Evaluator may not accept a sprint against unwritten criteria.
- Orchestrator must attach the active sprint contract to every checkpoint.

---

## 10. Runtime Modes and Degradation Rules

### 10.1 Runtime Modes

The system supports exactly three runtime modes in v1.

#### L0: `contract-preserving`

Default mode.

- Real Vue application code is redesigned in place
- Real project runtime is preferred
- Business contracts are verified against the actual application whenever possible

#### L1: `mock-assisted`

Fallback mode when the real environment is not stable enough for trustworthy evaluation.

- Vue application code remains real
- HTTP responses may be served from route-level mocks
- WebSocket behavior may be served from event-script mocks
- Business contract is still expected to hold

#### L2: `static-fallback`

Last-resort validation mode.

- Used only when L0 and L1 cannot sustain reliable evaluation
- Preserves route semantics, core information architecture, and key interaction structure
- Allows static or semi-static data in place of unstable runtime dependencies

### 10.2 Degradation Principles

- Degradation changes **runtime and verification strategy**, not business meaning
- Degradation should occur at **page**, **module**, or **sprint** scope
- Whole-project degradation is not the default path and should be treated as exceptional

### 10.3 Degradation Triggers

Degradation may be triggered by:

- Target module cannot start or mount reliably
- HTTP dependencies are unavailable or too unstable to validate
- WebSocket flows cannot be reproduced within current sprint constraints
- Real execution would cause high-risk side effects
- Two consecutive sprint attempts fail the business gates for the same scope

### 10.4 What May Be Degraded

- Data source origin
- HTTP response generation
- WebSocket event source
- Risky write-side effects
- Deep cross-module synchronization

### 10.5 What May Not Be Degraded

- Route meaning
- Critical user flows
- Core business field semantics
- Page state semantics
- Required information hierarchy

### 10.6 Degradation Record

Every degradation must produce a `degradation-record.yaml`:

```yaml
scope:
  page: /messages
  module: realtime-panel

transition:
  from: mock-assisted
  to: static-fallback

reason:
  - "event ordering could not be reproduced reliably"
  - "evaluation blocked for two consecutive attempts"

contractCoverage:
  real:
    - route reachability
  mocked:
    - websocket unread count updates
  staticOnly:
    - realtime panel sample list rendering

recovery:
  shouldAttemptRecovery: true
  targetMode: mock-assisted
```

### 10.7 Recovery Rules

- If mocks become reliable, recover from L2 to L1
- If real runtime stabilizes, recover from L1 to L0
- Any scope that entered L2 must be evaluated for recovery before final acceptance

---

## 11. Agent Designs

### 11.1 Planner

Planner analyzes:

- Vue application structure
- Page and module boundaries
- Existing design system or lack thereof
- HTTP entry points
- WebSocket channels and event handling
- Legacy visual baseline

Primary output:

- `project-analysis.yaml`

### 11.2 Contract Builder

Contract Builder transforms analysis into:

- `business-contract.yaml`
- `sprint-contract.yaml`

It is responsible for making preservation and redesign boundaries explicit.

### 11.3 Generator

Generator performs the redesign under contract constraints.

Generator is explicitly allowed to:

- Replace layout skeletons
- Replace design tokens
- Recompose components
- Replace visual hierarchy
- Remove library defaults and introduce custom presentation

Generator is explicitly not allowed to:

- Break critical user flows without declaring failure
- Remove business-critical fields silently
- Reuse legacy design structures when the sprint contract marks them as must-change

Primary output:

- code changes
- `sprint-output.json`

### 11.4 Evaluator

Evaluator must operate adversarially.

Evaluator:

- never writes code
- checks business gates before visual scoring
- collects evidence from runtime behavior, screenshots, and DOM inspection
- produces clear accept/refine/pivot/degrade recommendations

Primary output:

- `sprint-evaluation.yaml`

### 11.5 Orchestrator

Orchestrator coordinates:

- sprint execution
- checkpointing
- context reset
- degradation transitions
- resume logic
- final summary generation

---

## 12. Evaluator Decision Model

The Evaluator must use a **two-layer decision model**.

### 12.1 Layer One: Business Gates

These are hard gates. If they fail, the sprint cannot be accepted.

Required gates:

- Target page or module starts successfully
- Critical routes are reachable
- Critical user flows complete
- HTTP contract meaning is preserved, or explicit mock-assisted coverage exists
- WebSocket semantic effect is preserved, or explicit event-script coverage exists
- Loading, empty, error, and success states remain available where applicable
- No blocking console errors
- Responsive behavior and baseline accessibility are not materially broken

### 12.2 Layer Two: Design Jury

Only evaluated after business gates pass.

Dimensions:

- **Design Quality**
- **Originality**
- **Craft**

### 12.3 Functionality Handling

Functionality is not treated as a lightly weighted aesthetic score in v1. It is part of the hard business gate layer.

### 12.4 Decision Logic

```
if businessGatesFail:
  decision = "refine" or "degrade"
elif designDeltaTooSmall:
  decision = "micro-pivot"
elif designScoresPlateauAcrossApprovedBusinessRuns:
  decision = "micro-pivot" or "hard-pivot"
else:
  decision = "accept"
```

---

## 13. Anti-Incrementalism Rules

This system must actively resist collapsing into low-risk cosmetic edits.

### 13.1 Pseudo-Redesign Detection

The following patterns should be flagged as redesign failure:

- Main page structure is unchanged and only colors or corner radius shift
- Legacy token reuse remains dominant
- Legacy layout classes or shell containers remain dominant
- Main component visual hierarchy is substantially unchanged

### 13.2 Required Design Delta

Each sprint should include at least one high-impact visual or structural redesign mandate, such as:

- replace navigation architecture
- replace page shell composition
- replace dashboard card system
- replace list/detail information hierarchy

### 13.3 Legacy Reuse Thresholds

The system should measure and report:

- legacy token reuse ratio
- legacy layout skeleton reuse ratio
- legacy class or container reuse ratio

If reuse exceeds configured thresholds for a must-change area, the sprint should not pass design review.

---

## 14. Refine and Pivot Strategy

### 14.1 Refine

Use refine when:

- business gates are close to passing
- design direction is viable
- failures are local and fixable

### 14.2 Micro-Pivot

Use micro-pivot when:

- business gates pass
- design originality or visual break-from-legacy is insufficient
- a different layout or token direction is needed without abandoning the sprint scope

Micro-pivot may change:

- page shell composition
- visual hierarchy
- design token set
- component presentation direction

### 14.3 Hard-Pivot

Use hard-pivot when:

- multiple micro-pivots fail to improve approved redesign quality
- the current direction cannot escape the legacy baseline
- the sprint repeatedly converges to pseudo-redesign

Hard-pivot should revert to a safe checkpoint and restart the affected scope with a new design direction.

---

## 15. Checkpoint, Reset, and Resume

### 15.1 Checkpoint Contents

Each sprint checkpoint should capture:

- active business contract reference
- active sprint contract
- current runtime mode by scope
- degradation records
- accepted design decisions
- open issues
- file change summary

### 15.2 Context Reset

At sprint boundaries or after pivots, Orchestrator may:

- compact the session
- create a fresh Claude session with a structured handoff

### 15.3 Resume

Resume should restore:

- current sprint position
- last successful checkpoint
- active degradation state
- next required verification tasks

---

## 16. Public API

The public API should reflect the narrower v1 scope.

```typescript
import { Harness } from "@anthropic/harness";

const harness = new Harness({
  projectPath: "./my-vue-app",
  runtime: {
    provider: "claude",
    model: "claude-sonnet"
  },
  mode: "contract-preserving",
  maxSprints: 6,
  outputDir: "./harness-output",
  degradation: {
    allowMockAssisted: true,
    allowStaticFallback: true
  }
});

await harness.redesign({
  designBrief: "Rebuild the dashboard and list-detail experience with a stronger editorial visual identity.",
  preserveBusinessContract: true
});
```

### 16.1 Configuration Priorities

The public API should prioritize:

- runtime clarity
- contract visibility
- degradation controls
- checkpoint and resume operations

It should not prioritize:

- provider switching
- broad model routing
- framework abstraction

---

## 17. Output Artifacts

The system should produce:

```text
harness-output/
  project-analysis.yaml
  business-contract.yaml
  sprints/
    1/
      sprint-contract.yaml
      sprint-output.json
      sprint-evaluation.yaml
      degradation-record.yaml
      state-handoff.json
  summary.yaml
```

### 17.1 Summary Requirements

Final summary must explicitly report:

- which scopes passed under real runtime
- which scopes passed under mock-assisted runtime
- which scopes only passed under static fallback
- which scopes remain incomplete or risky

---

## 18. Implementation Phases

### Phase 1: Vue Analysis and Contract Extraction

- Vue codebase analysis
- HTTP contract extraction
- WebSocket semantic extraction
- legacy baseline extraction
- business contract generation

### Phase 2: Contract-Preserving Generator

- sprint contract generation
- redesign-safe file editing
- must-change enforcement
- checkpoint artifact generation

### Phase 3: Evaluator and Runtime Support

- browser automation
- HTTP mock support
- WebSocket event-script mock support
- business gate verification
- design jury scoring

### Phase 4: Degradation State Machine

- L0/L1/L2 transitions
- degradation record generation
- recovery logic
- context reset and resume

### Phase 5: CLI, Examples, and Validation

- CLI commands
- sample Vue fixtures
- documentation
- integration tests

---

## 19. Testing Strategy

### 19.1 Unit Tests

- Vue project analysis
- contract extraction
- degradation state transition logic
- baseline extraction
- pseudo-redesign detection

### 19.2 Integration Tests

- full redesign cycle on sample Vue app
- L0 to L1 degradation
- L1 to L2 degradation
- L2 recovery attempt
- checkpoint and resume

### 19.3 Evaluator Validation

- business gate pass/fail scenarios
- visual delta against legacy baseline
- originality checks against library-default-heavy fixtures
- WebSocket event-script validation

---

## 20. Acceptance Criteria

This design is complete when the implementation can demonstrate all of the following:

- Analyze a single Vue project and output a valid `business-contract.yaml`
- Generate sprint contracts with explicit must-change areas
- Complete at least one contract-preserving redesign sprint
- Validate HTTP-dependent flows through real runtime or route-level mocks
- Validate WebSocket-dependent flows through real runtime or event-script mocks
- Trigger static fallback only through explicit degradation rules
- Produce degradation records and recovery intent
- Reject pseudo-redesign outcomes that preserve too much legacy visual structure
- Accept a sprint only after business gates pass and design review clears

---

## 21. Open Questions

The following questions should remain visible during implementation planning:

- How strict should legacy token reuse thresholds be for early sprints?
- How much DOM or component-tree comparison should be used to detect pseudo-redesign?
- Which WebSocket patterns are supported in v1 event-script mocks?
- What is the minimum evidence required before recovering from L2 to L1?

---

## 22. Next Step

The next step after user review is to write an implementation plan focused on:

- contract extraction
- redesign-safe generation
- business-gate-first evaluation
- degradation state machine

---

*Document Version:* 2.0
*Last Updated:* March 26, 2026
*Status:* Draft - revised after scope alignment
