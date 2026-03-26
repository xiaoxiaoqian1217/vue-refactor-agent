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

The default operating mode is **mock-assisted contract-preserving redesign**. When a real backend is available, the system may additionally run **real-runtime verification** against the same business contract. When runtime verification remains unstable, the system may fall back to **static fallback**. Degradation is a controlled engineering strategy, not an escape hatch from business requirements.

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
- Support optional **real backend verification** without changing the contract model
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

- **Mock-assisted contract-preserving redesign**
- **Optional real-runtime verification**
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
  primaryMode: mock-assisted-contract-preserving
  optionalVerification:
    - real-runtime
  fallbackOrder:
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

#### Primary: `mock-assisted contract-preserving`

Default mode.

- Real Vue application code is redesigned in place
- HTTP responses are provided through route-level mocks by default
- WebSocket behavior is provided through event-script mocks by default
- Business contracts are verified through a controlled runtime that preserves semantic behavior without requiring a real backend

#### Optional Enhancement: `real-runtime verification`

Used when a real backend or integration environment exists and is trustworthy enough to validate against.

- Vue application code remains real
- The same business contract and Playwright MCP scenarios are re-run against real services
- This mode raises evidence quality but does not replace the mock-assisted contract model
- Failure in this mode should not invalidate mock-verified redesign work unless it reveals a genuine contract mismatch

#### Fallback: `static-fallback`

Last-resort validation mode.

- Used only when the primary mode cannot sustain reliable evaluation
- Preserves route semantics, core information architecture, and key interaction structure
- Allows static or semi-static data in place of unstable runtime dependencies

### 10.2 Degradation Principles

- Degradation changes **runtime and verification strategy**, not business meaning
- Degradation should occur at **page**, **module**, or **sprint** scope
- Whole-project degradation is not the default path and should be treated as exceptional
- Real-runtime verification is an **upgrade path**, not the default requirement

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
  from: mock-assisted-contract-preserving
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
  targetMode: mock-assisted-contract-preserving
```

### 10.7 Recovery Rules

- If mock-assisted runtime becomes reliable again, recover from static-fallback to mock-assisted contract-preserving
- If a trustworthy integration environment becomes available, optionally upgrade from mock-assisted contract-preserving to real-runtime verification
- Any scope that entered static-fallback must be evaluated for recovery before final acceptance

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

Evaluator must operate adversarially. **Evaluator uses Playwright MCP as the primary active-testing runtime across mock-assisted, real-runtime, and static-fallback modes.**

Evaluator:

- never writes code
- checks business gates before visual scoring
- collects evidence from runtime behavior, screenshots, and DOM inspection via Playwright automation
- produces clear accept/refine/pivot/degrade recommendations

#### Playwright MCP Evidence by Mode

- In **mock-assisted contract-preserving** mode, Playwright MCP verifies real browser behavior against HTTP mocks and WebSocket event-script mocks.
- In **real-runtime verification** mode, Playwright MCP replays the same core scenarios against real backend services when available.
- In **static-fallback** mode, Playwright MCP verifies UI semantics, interaction skeleton, navigation, and state presentation, but does not claim full backend fidelity.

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
- HTTP contract meaning is preserved through mock-assisted coverage or real-runtime verification
- WebSocket semantic effect is preserved through event-script coverage or real-runtime verification
- Loading, empty, error, and success states remain available where applicable
- No blocking console errors
- Responsive behavior and baseline accessibility are not materially broken
- Playwright-verified core interactions work as expected:
  - Route navigation between critical pages completes without failures
  - Form submissions produce the expected semantic state changes
  - WebSocket event triggers result in the correct UI updates
  - No uncaught console errors are logged during normal operation

### 12.2 Layer Two: Design Jury

Only evaluated after business gates pass.

Dimensions and default weights:

| Dimension | Weight | Threshold to Pass | Rationale |
|---|---|---|---|
| **Originality** | 40% | ≥ 3 / 5 | Explicitly penalizes over-reliance on UI library defaults and legacy token reuse |
| **Design Quality** | 35% | ≥ 3 / 5 | Visual identity coherence; penalizes generic AI aesthetics |
| **Craft** | 25% | ≥ 3 / 5 | Spacing consistency, typography hierarchy, color harmony |

Overall Design Jury pass condition: weighted score ≥ 3.0 / 5 **and** no single dimension below threshold.

Weight rationale: Originality and Design Quality carry higher weight because AI systems naturally produce technically acceptable Craft, but require deliberate pressure to escape generic or legacy visual patterns. Adjusting these weights upward forces the system to take aesthetic risk rather than converge on safe incremental output.

Originality threshold is **non-negotiable from Sprint 1**. There is no relaxation period. Every sprint that touches a must-change scope must demonstrate material visual divergence from the legacy baseline. A sprint that passes business gates but only produces minor color or spacing adjustments will not pass design review, regardless of sprint sequence.

### 12.3 Functionality Handling

**Architectural note:** This design intentionally diverges from the base harness model, which treats Functionality as one of four co-equal design scoring dimensions. In the base model, Functionality is scored and weighted alongside aesthetic criteria.

For a business UI redesign context, this is architecturally incorrect. Functionality—meaning that critical user flows complete, routes are reachable, and state semantics are preserved—is not a matter of degree or aesthetic judgment. Either the business contract is preserved or it is not. Treating it as a weighted score would allow a sprint to pass with "mostly working" critical flows as long as visual scores compensated.

In this design, Functionality is therefore promoted to the hard business gate layer (Layer One). It is binary: pass or fail. It is evaluated before design scoring begins. A sprint with a failing business gate cannot pass regardless of design quality.

The Design Jury (Layer Two) operates only on the three remaining aesthetic dimensions: Originality, Design Quality, and Craft.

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

The public API should reflect the narrower v1 scope and provide both programmatic and command-line interfaces.

### 16.1 Programmatic API

```typescript
import { Harness } from "@anthropic/harness";

const harness = new Harness({
  projectPath: "./my-vue-app",
  runtime: {
    provider: "claude",
    model: "claude-sonnet"
  },
  mode: "mock-assisted-contract-preserving",
  maxSprints: 6,
  outputDir: "./harness-output",
  degradation: {
    allowStaticFallback: true
  },
  verification: {
    allowRealRuntimeUpgrade: true
  }
});

await harness.redesign({
  designBrief: "Rebuild the dashboard and list-detail experience with a stronger editorial visual identity.",
  preserveBusinessContract: true
});
```

### 16.2 Command-Line Interface

```bash
# Basic usage
harness redesign <project-path> --brief "<design-brief>"

# Full options
harness redesign ./my-vue-app \
  --brief "Rebuild dashboard with stronger editorial visual identity" \
  --max-sprints 6 \
  --output ./harness-output \
  --mode mock-assisted-contract-preserving \
  --allow-static-fallback \
  --allow-real-runtime

# Resume from checkpoint
harness resume ./harness-output/sprints/3/state-handoff.json

# Analyze only (no redesign)
harness analyze ./my-vue-app --output ./analysis-only
```

CLI flags:

| Flag | Description | Default |
|---|---|---|
| `--brief` | Design brief describing redesign intent | Required |
| `--max-sprints` | Maximum number of sprints | 6 |
| `--output` | Output directory for artifacts | `./harness-output` |
| `--mode` | Runtime mode | `mock-assisted-contract-preserving` |
| `--allow-static-fallback` | Enable static fallback degradation | `true` |
| `--allow-real-runtime` | Enable real-runtime verification upgrade | `false` |
| `--model` | Claude model to use | `claude-sonnet` |

### 16.3 Configuration Priorities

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

- which scopes passed under mock-assisted runtime
- which scopes were additionally re-verified under real runtime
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

- Playwright MCP integration for automated end-to-end validation
- HTTP mock support
- WebSocket event-script mock support
- optional real-runtime verification support
- business gate verification
- design jury scoring

### Phase 4: Degradation State Machine

- mock-assisted, real-runtime, and static-fallback transitions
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
- mock-assisted to static-fallback degradation
- mock-assisted to real-runtime upgrade when backend exists
- static-fallback recovery attempt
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
- Complete at least one mock-assisted contract-preserving redesign sprint
- Validate HTTP-dependent flows through route-level mocks and optionally re-verify them against real runtime
- Validate WebSocket-dependent flows through event-script mocks and optionally re-verify them against real runtime
- Trigger static fallback only through explicit degradation rules
- Produce degradation records and recovery intent
- Reject pseudo-redesign outcomes that preserve too much legacy visual structure
- Accept a sprint only after business gates pass and design review clears

---

## 21. Open Questions

The following questions have been resolved for v1. Answers are recorded here to prevent implementation drift.

### Resolved

**Q: How strict should legacy token reuse thresholds be for early sprints?**

Early sprints (1–2): legacy token reuse ratio must be below 60% for any must-change area. If a sprint scope includes a page marked as must-change but more than 60% of its color, spacing, or typography tokens originate from the legacy token set, the sprint does not pass design review.

Later sprints (3+): threshold tightens to 40%.

These thresholds apply only to areas declared `mustChange` in the sprint contract. Areas not declared as must-change are not subject to token reuse measurement.

**Q: What is the minimum evidence required before recovering from static-fallback to mock-assisted runtime?**

Recovery from static-fallback to mock-assisted contract-preserving requires all of the following:

1. The target module mounts successfully without errors in a controlled mock environment.
2. At least one HTTP mock scenario completes without timeout or route failure.
3. If the module originally triggered degradation due to WebSocket instability, at least one event-script mock scenario must replay successfully end-to-end.
4. Playwright MCP confirms the critical user flow for the affected scope reaches completion (not just renders without errors).

Recovery is not automatic. It must be explicitly proposed by the Orchestrator and recorded in the degradation record before being applied.

### Remaining Open

- How much DOM or component-tree comparison should be used to detect pseudo-redesign? (Deferred to Phase 3 implementation; static heuristics are acceptable in v1.)
- Which WebSocket patterns are supported in v1 event-script mocks? (Scope to be confirmed against target project before Sprint 1.)
- What minimum integration evidence is required before claiming real-runtime verification? (To be defined when real-runtime upgrade path is first exercised.)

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
