# Vue UI Redesign Harness - Implementation Plan

*Implementation Plan* | March 26, 2026

---

## 0. Overview

This implementation plan translates the design document (`2025-03-26-ui-redesign-harness-design.md`) into executable development phases. It expands the original 5-phase structure into 7 phases to properly address all architectural components.

### Input Documents

1. **Primary**: `2025-03-26-ui-redesign-harness-design.md` - Complete architecture and requirements
2. **Principles**: `harness设计理念.md` - Engineering patterns for long-running agent systems
3. **Framework**: Design doc §18 - Original phase structure (expanded here)

### Phase Structure Refinement

| Original §18 | This Plan | Rationale |
|---|---|---|
| Phase 1: Vue Analysis and Contract Extraction | Phase 1: Foundation<br>Phase 2: Planner + Contract Builder | Separate infrastructure from domain logic; Contract Builder is a distinct component |
| Phase 2: Contract-Preserving Generator | Phase 3: Generator | No change |
| Phase 3: Evaluator and Runtime Support | Phase 4: Evaluator | Split runtime support into separate phase |
| Phase 4: Degradation State Machine | Phase 5: Orchestrator<br>Phase 6: Degradation State Machine | Orchestrator (sprint lifecycle, context reset) is distinct from degradation logic |
| Phase 5: CLI, Examples, and Validation | Phase 7: CLI + Integration | No change |

---

## Phase 1: Foundation

### Objectives

Establish project structure, Claude SDK integration, and core abstractions before implementing domain logic.

### Engineering Principles Applied

- **Governance layer**: Support for CLAUDE.md loading (will be used in Phase 3)
- **Context management**: File I/O abstractions that support checkpoint serialization

### Tasks

#### 1.1 Project Structure Setup

Create base directory structure:

```
vue-redesign-harness/
├── src/
│   ├── foundation/
│   │   ├── sdk-client.ts       # Claude SDK wrapper
│   │   ├── file-system.ts      # File I/O abstractions
│   │   └── yaml-handler.ts     # YAML read/write utilities
│   ├── planner/
│   ├── contract-builder/
│   ├── generator/
│   ├── evaluator/
│   ├── orchestrator/
│   └── cli/
├── tests/
├── fixtures/                    # Sample Vue projects for testing
└── docs/
```

**Deliverables**:
- TypeScript project with proper tsconfig
- Package.json with Claude SDK dependency
- Basic test infrastructure (vitest)

#### 1.2 Claude SDK Integration

Implement `SDKClient` wrapper:

```typescript
// src/foundation/sdk-client.ts
export class SDKClient {
  async createSession(config: SessionConfig): Promise<Session>
  async sendMessage(sessionId: string, message: string): Promise<Response>
  async compactContext(sessionId: string): Promise<void>
  async resetWithHandoff(sessionId: string, handoff: Handoff): Promise<Session>
}
```

**Key features**:
- Session lifecycle management
- Context compaction support
- Handoff artifact handling for context reset

#### 1.3 File System Abstractions

Implement file operations with checkpoint support:

```typescript
// src/foundation/file-system.ts
export class FileSystem {
  async readYaml<T>(path: string): Promise<T>
  async writeYaml<T>(path: string, data: T): Promise<void>
  async scanDirectory(path: string, pattern: string): Promise<string[]>
  async createCheckpoint(data: CheckpointData): Promise<string>
  async loadCheckpoint(checkpointPath: string): Promise<CheckpointData>
}
```

### Acceptance Criteria

- [ ] Project builds without errors
- [ ] Can create and manage Claude SDK sessions
- [ ] Can read/write YAML files
- [ ] Can create and load checkpoint files
- [ ] Unit tests pass for all foundation modules

---

## Phase 2: Planner + Contract Builder

### Objectives

Implement Vue project analysis and business contract generation. Planner extracts project structure, HTTP/WebSocket usage, and legacy design baseline. Contract Builder transforms analysis into enforceable contracts.

### Engineering Principles Applied

- **Planner never writes code**: Only reads and analyzes
- **Contract-first approach**: All redesign work must operate under explicit contracts

### Tasks

#### 2.1 Vue Project Scanner

Implement `VueProjectScanner` to analyze project structure:

```typescript
// src/planner/vue-scanner.ts
export class VueProjectScanner {
  async scanProject(projectPath: string): Promise<ProjectStructure>
  async findVueFiles(projectPath: string): Promise<string[]>
  async extractRoutes(projectPath: string): Promise<RouteInfo[]>
  async identifyModuleBoundaries(projectPath: string): Promise<Module[]>
}
```

**Capabilities**:
- Detect Vue 2 vs Vue 3
- Find router configuration (vue-router)
- Identify page components vs shared components
- Extract module/feature boundaries

#### 2.2 HTTP Contract Extractor

```typescript
// src/planner/http-extractor.ts
export class HttpContractExtractor {
  async extractContracts(vueFiles: string[]): Promise<HttpContract[]>
  async parseAxiosUsage(fileContent: string): Promise<ApiCall[]>
  async parseFetchUsage(fileContent: string): Promise<ApiCall[]>
  async inferSemanticPurpose(apiCall: ApiCall): Promise<string>
}
```

**Output format** (per design doc §7):
```yaml
httpContracts:
  preserve:
    - method: GET
      path: /api/orders
      semanticPurpose: "load order list"
```

#### 2.3 WebSocket Pattern Detector

```typescript
// src/planner/websocket-detector.ts
export class WebSocketDetector {
  async detectPattern(vueFiles: string[]): Promise<WebSocketPattern>
  async identifyLibrary(): Promise<'native' | 'socket.io' | 'other'>
  async extractEventHandlers(fileContent: string): Promise<EventHandler[]>
  async inferSemanticEffect(event: EventHandler): Promise<string>
}
```

**V1 support scope**:
- ✅ Single-direction push events
- ✅ Simple JSON format
- ❌ Complex handshake, binary messages

#### 2.4 Legacy Design Baseline Extractor

```typescript
// src/planner/design-baseline.ts
export class DesignBaselineExtractor {
  async extractColorTokens(vueFiles: string[]): Promise<ColorToken[]>
  async extractTypography(vueFiles: string[]): Promise<TypographyStack>
  async identifyLayoutPatterns(vueFiles: string[]): Promise<LayoutPattern[]>
}
```

#### 2.5 Contract Builder

```typescript
// src/contract-builder/builder.ts
export class ContractBuilder {
  async buildBusinessContract(analysis: ProjectAnalysis): Promise<BusinessContract>
  async buildSprintContract(
    businessContract: BusinessContract,
    sprintScope: SprintScope
  ): Promise<SprintContract>
}
```

### Acceptance Criteria

- [ ] Analyzes sample Vue project and outputs `project-analysis.yaml`
- [ ] Identifies HTTP contracts (axios/fetch)
- [ ] Detects WebSocket patterns
- [ ] Extracts legacy design baseline
- [ ] Generates valid `business-contract.yaml` (§7 schema)
- [ ] Generates valid `sprint-contract.yaml` (§9 schema)

---


## Phase 3: Generator

### Objectives

Implement contract-preserving UI redesign. Generator rebuilds Vue components under sprint contract constraints, with explicit permission to replace layouts/tokens/components but not to break business semantics.

### Engineering Principles Applied

- **CLAUDE.md governance**: Generator loads project-specific rules
- **Must-change enforcement**: Sprint contract mandates are non-negotiable
- **Anti-incrementalism**: Actively resist cosmetic-only changes

### Tasks

#### 3.1 Sprint Contract Parser

```typescript
// src/generator/contract-parser.ts
export class SprintContractParser {
  async parseContract(contractPath: string): Promise<ParsedContract>
  async extractMustChangeAreas(contract: SprintContract): Promise<MustChange[]>
  async extractMustNotUse(contract: SprintContract): Promise<string[]>
}
```

#### 3.2 Code Redesign Engine

```typescript
// src/generator/redesign-engine.ts
export class RedesignEngine {
  async redesignComponent(
    componentPath: string,
    contract: ParsedContract
  ): Promise<CodeChange[]>

  async replaceLayoutSkeleton(component: VueComponent): Promise<VueComponent>
  async replaceDesignTokens(component: VueComponent): Promise<VueComponent>
  async recomposeComponent(component: VueComponent): Promise<VueComponent>
}
```

**Allowed operations** (per design doc §11.3):
- Replace layout skeletons
- Replace design tokens
- Recompose components
- Remove library defaults

**Forbidden operations**:
- Break critical user flows
- Remove business-critical fields silently
- Reuse legacy structures marked as must-change

#### 3.3 CLAUDE.md Loader

```typescript
// src/generator/governance-loader.ts
export class GovernanceLoader {
  async loadRules(projectPath: string): Promise<GovernanceRules>
  async mergeRules(global: Rules, local: Rules): Promise<Rules>
}
```

Supports multi-level governance (design doc §6.1).

#### 3.4 Sprint Output Generator

```typescript
// src/generator/output-generator.ts
export class OutputGenerator {
  async generateSprintOutput(changes: CodeChange[]): Promise<SprintOutput>
  async recordChanges(changes: CodeChange[]): Promise<ChangeLog>
}
```

Produces `sprint-output.json` (design doc §11.3).

### Acceptance Criteria

- [ ] Parses sprint contract and extracts must-change areas
- [ ] Loads and merges CLAUDE.md governance rules
- [ ] Redesigns Vue components while preserving business logic
- [ ] Enforces must-change mandates (fails if legacy reuse exceeds threshold)
- [ ] Generates valid `sprint-output.json`
- [ ] Integration test: redesign sample component under contract

---


## Phase 4: Evaluator

### Objectives

Implement adversarial validation using Playwright MCP. Evaluator verifies business gates first, then scores design quality. Never writes code.

### Engineering Principles Applied

- **Adversarial stance**: Evaluator's job is to find problems, not approve work
- **Active testing**: Use Playwright MCP to interact like real users
- **Two-layer model**: Business gates before design scoring

### Tasks

#### 4.1 Playwright MCP Integration

```typescript
// src/evaluator/playwright-client.ts
export class PlaywrightClient {
  async launchBrowser(mode: RuntimeMode): Promise<Browser>
  async navigateToPage(url: string): Promise<Page>
  async executeScenario(scenario: TestScenario): Promise<ScenarioResult>
  async captureScreenshot(page: Page): Promise<Buffer>
}
```

Supports all three runtime modes (mock-assisted, real-runtime, static-fallback).

#### 4.2 Business Gate Validator

```typescript
// src/evaluator/business-gates.ts
export class BusinessGateValidator {
  async validateRoutes(contract: BusinessContract): Promise<RouteValidation>
  async validateUserFlows(flows: UserFlow[]): Promise<FlowValidation>
  async validateHttpSemantics(contract: HttpContract[]): Promise<HttpValidation>
  async validateWebSocketSemantics(contract: WebSocketContract[]): Promise<WsValidation>
  async checkConsoleErrors(page: Page): Promise<ErrorCheck>
}
```

All gates must pass before design scoring (design doc §12.1).

#### 4.3 Design Jury Scorer

```typescript
// src/evaluator/design-jury.ts
export class DesignJuryScorer {
  async scoreOriginality(
    output: SprintOutput,
    baseline: DesignBaseline
  ): Promise<Score> // Weight: 40%

  async scoreDesignQuality(output: SprintOutput): Promise<Score> // Weight: 35%
  async scoreCraft(output: SprintOutput): Promise<Score> // Weight: 25%
  async calculateWeightedScore(scores: Scores): Promise<number>
}
```

Thresholds: each dimension ≥ 3/5, weighted total ≥ 3.0 (design doc §12.2).

#### 4.4 Visual Archiver

```typescript
// src/evaluator/visual-archiver.ts
export class VisualArchiver {
  async captureScreenshots(pages: string[]): Promise<Screenshot[]>
  async generateVisualDiff(before: Screenshot, after: Screenshot): Promise<Diff>
  async createVisualReport(
    sprint: Sprint,
    screenshots: Screenshot[],
    evaluation: SprintEvaluation
  ): Promise<HTMLReport>
}
```

**Purpose**: Enable visual review without running code.

**Outputs**:
```
sprints/N/
├── screenshots/
│   ├── dashboard-before.png
│   ├── dashboard-after.png
│   └── ...
└── visual-report.html
```

**visual-report.html** includes:
- Before/After screenshot comparisons
- Design Jury scores visualization
- Legacy token reuse charts
- Clickable evaluation feedback

#### 4.5 Anti-Incrementalism Detector

```typescript
// src/evaluator/pseudo-redesign-detector.ts
export class PseudoRedesignDetector {
  async measureLegacyTokenReuse(
    output: SprintOutput,
    baseline: DesignBaseline
  ): Promise<number>

  async detectLayoutSkeletonReuse(
    output: SprintOutput,
    baseline: DesignBaseline
  ): Promise<boolean>
}
```

Enforces thresholds: <60% (Sprint 1-2), <40% (Sprint 3+) for must-change areas (design doc §21).

#### 4.6 Decision Engine

```typescript
// src/evaluator/decision-engine.ts
export class DecisionEngine {
  async makeDecision(
    gateResults: GateResults,
    juryScores: JuryScores,
    history: SprintHistory
  ): Promise<Decision> // "accept" | "refine" | "micro-pivot" | "hard-pivot" | "degrade"
}
```

Decision logic per design doc §12.4.

#### 4.7 Evaluation Report Generator

```typescript
// src/evaluator/report-generator.ts
export class ReportGenerator {
  async generateEvaluation(
    gateResults: GateResults,
    juryScores: JuryScores,
    decision: Decision
  ): Promise<SprintEvaluation>
}
```

Produces `sprint-evaluation.yaml` (design doc §11.4).

### Acceptance Criteria

- [ ] Integrates Playwright MCP for all three runtime modes
- [ ] Validates all business gates (routes, flows, HTTP, WebSocket, errors)
- [ ] Scores design on three dimensions with correct weights
- [ ] Detects pseudo-redesign via legacy reuse measurement
- [ ] Makes correct decision (accept/refine/pivot/degrade)
- [ ] Generates valid `sprint-evaluation.yaml`
- [ ] Integration test: evaluate sample sprint output end-to-end

---


## Phase 5: Orchestrator

### Objectives

Implement sprint lifecycle management, checkpoint generation, context reset, and handoff artifacts.

### Engineering Principles Applied

- **Context reset strategy**: Preserve key state, discard noise
- **Handoff artifacts**: Structured state transfer between sessions
- **Sprint boundaries**: Clear checkpoints for governance

### Tasks

#### 5.1 Sprint Lifecycle Manager

```typescript
// src/orchestrator/sprint-manager.ts
export class SprintManager {
  async initializeSprint(sprintNumber: number, contract: SprintContract): Promise<Sprint>
  async executeSprint(sprint: Sprint): Promise<SprintResult>
  async handleDecision(decision: Decision, sprint: Sprint): Promise<Action>
}
```

Coordinates Generator → Evaluator loop.

#### 5.2 Checkpoint Manager

```typescript
// src/orchestrator/checkpoint-manager.ts
export class CheckpointManager {
  async createCheckpoint(sprint: Sprint, state: SystemState): Promise<Checkpoint>
  async loadCheckpoint(checkpointPath: string): Promise<SystemState>
}
```

Checkpoint contents per design doc §15.1.

#### 5.3 Context Reset Handler

```typescript
// src/orchestrator/context-reset.ts
export class ContextResetHandler {
  async shouldReset(context: ContextMetrics): Promise<boolean>
  async generateHandoff(state: SystemState): Promise<HandoffArtifact>
  async resetWithHandoff(handoff: HandoffArtifact): Promise<Session>
}
```

Handoff structure per design doc §6.3.


#### 5.4 Refine/Pivot Handler

```typescript
// src/orchestrator/pivot-handler.ts
export class PivotHandler {
  async handleRefine(sprint: Sprint, feedback: Feedback): Promise<Sprint>
  async handleMicroPivot(sprint: Sprint): Promise<Sprint>
  async handleHardPivot(sprint: Sprint, checkpoint: Checkpoint): Promise<Sprint>
}
```

Pivot strategies per design doc §14.

#### 5.5 Summary Generator

```typescript
// src/orchestrator/summary-generator.ts
export class SummaryGenerator {
  async generateFinalSummary(sprints: Sprint[]): Promise<Summary>
}
```

Reports which scopes passed under which runtime modes (design doc §17.1).

### Acceptance Criteria

- [ ] Manages sprint lifecycle (init → execute → evaluate → decide)
- [ ] Creates checkpoints with all required state
- [ ] Generates handoff artifacts for context reset
- [ ] Handles refine/micro-pivot/hard-pivot correctly
- [ ] Generates final summary with runtime mode breakdown
- [ ] Integration test: run 2-sprint cycle with checkpoint and resume

---


## Phase 6: Degradation State Machine

### Objectives

Implement runtime mode transitions (mock-assisted ↔ real-runtime ↔ static-fallback) with degradation records and recovery logic.

### Engineering Principles Applied

- **Controlled degradation**: Changes verification strategy, not business meaning
- **Recovery intent**: Always attempt to upgrade back when conditions improve

### Tasks

#### 6.1 Runtime Mode Manager

```typescript
// src/degradation/mode-manager.ts
export class RuntimeModeManager {
  async getCurrentMode(scope: Scope): Promise<RuntimeMode>
  async transitionMode(
    scope: Scope,
    from: RuntimeMode,
    to: RuntimeMode,
    reason: string
  ): Promise<void>
}
```

#### 6.2 Degradation Trigger Detector

```typescript
// src/degradation/trigger-detector.ts
export class DegradationTriggerDetector {
  async shouldDegrade(
    gateResults: GateResults,
    history: SprintHistory
  ): Promise<boolean>
}
```

Triggers per design doc §10.3.


#### 6.3 Degradation Record Manager

```typescript
// src/degradation/record-manager.ts
export class DegradationRecordManager {
  async createRecord(
    scope: Scope,
    transition: Transition,
    reason: string[]
  ): Promise<DegradationRecord>
  
  async recordContractCoverage(
    record: DegradationRecord,
    coverage: ContractCoverage
  ): Promise<void>
}
```

Record format per design doc §10.6.

#### 6.4 Recovery Manager

```typescript
// src/degradation/recovery-manager.ts
export class RecoveryManager {
  async canRecover(record: DegradationRecord): Promise<boolean>
  async attemptRecovery(record: DegradationRecord): Promise<RecoveryResult>
}
```

Recovery rules per design doc §10.7 and §21.

### Acceptance Criteria

- [ ] Manages runtime mode per scope (page/module level)
- [ ] Detects degradation triggers correctly
- [ ] Creates valid `degradation-record.yaml`
- [ ] Attempts recovery when conditions improve
- [ ] Integration test: trigger degradation and recovery cycle

---


## Phase 7: CLI + Integration

### Objectives

Implement command-line interface and end-to-end integration tests.

### Tasks

#### 7.1 CLI Implementation

```typescript
// src/cli/commands.ts
export class CLI {
  async redesign(projectPath: string, options: RedesignOptions): Promise<void>
  async resume(checkpointPath: string): Promise<void>
  async analyze(projectPath: string, options: AnalyzeOptions): Promise<void>
}
```

Commands per design doc §16.2.

#### 7.2 Fixture Projects

Create sample Vue projects for testing:
- `fixtures/simple-dashboard/` - Basic Vue 3 app with routes, HTTP, no WebSocket
- `fixtures/realtime-app/` - Vue app with WebSocket events
- `fixtures/legacy-tokens/` - App with heavy UI library defaults

#### 7.3 Integration Tests

```typescript
// tests/integration/full-cycle.test.ts
describe('Full redesign cycle', () => {
  test('analyzes project and generates contracts')
  test('executes sprint with mock-assisted mode')
  test('evaluates and accepts sprint')
  test('creates checkpoint and resumes')
  test('triggers degradation when needed')
})
```


#### 7.4 Documentation

- CLI usage guide
- Configuration examples
- Troubleshooting guide

### Acceptance Criteria

- [ ] CLI commands work (redesign, resume, analyze)
- [ ] Fixture projects cover key scenarios
- [ ] Integration tests pass for full cycle
- [ ] Documentation is complete

---

## Implementation Order

Recommended execution sequence:

1. **Phase 1** (Foundation) - 1 week
2. **Phase 2** (Planner + Contract Builder) - 2 weeks
3. **Phase 3** (Generator) - 2 weeks
4. **Phase 4** (Evaluator) - 2 weeks
5. **Phase 5** (Orchestrator) - 1.5 weeks
6. **Phase 6** (Degradation) - 1 week
7. **Phase 7** (CLI + Integration) - 1.5 weeks

**Total estimated time**: 11 weeks

---

## Critical Dependencies

- Phase 2 requires Phase 1
- Phase 3 requires Phase 2 (needs contracts)
- Phase 4 requires Phase 3 (needs sprint output to evaluate)
- Phase 5 requires Phase 3 + 4 (orchestrates both)
- Phase 6 can be developed in parallel with Phase 5
- Phase 7 requires all previous phases

---


## Overall Acceptance Criteria

The implementation is complete when:

- [ ] Can analyze a real Vue project and generate valid contracts
- [ ] Can execute at least one sprint in mock-assisted mode
- [ ] Business gates correctly block sprints with broken flows
- [ ] Design jury correctly rejects pseudo-redesigns (high legacy reuse)
- [ ] Originality threshold enforced from Sprint 1
- [ ] Can create checkpoint and resume from it
- [ ] Can trigger and recover from degradation
- [ ] CLI works for basic redesign workflow
- [ ] All integration tests pass

---

## Risk Mitigation

### High-Risk Areas

1. **Playwright MCP integration complexity**: Start with simple scenarios, expand gradually
2. **Legacy reuse measurement accuracy**: May need iteration on detection heuristics
3. **Context reset timing**: Monitor token usage to tune reset triggers

### Mitigation Strategies

- Build fixture projects early (Phase 1) to enable testing throughout
- Implement Phase 4 (Evaluator) with mock data before full Generator integration
- Create detailed logging for degradation decisions

---

*Document Version:* 1.0  
*Last Updated:* March 26, 2026  
*Status:* Ready for implementation


## Example: Complete Redesign Cycle

This example demonstrates the full workflow from project analysis to final output.

### Input: Sample Vue Project

```
my-vue-app/
├── src/
│   ├── views/
│   │   ├── Dashboard.vue      # Uses Element UI cards, default colors
│   │   └── OrderList.vue      # Table with default styling
│   ├── router/
│   │   └── index.js           # Routes: /dashboard, /orders
│   └── api/
│       └── orders.js          # axios.get('/api/orders')
```

**Legacy characteristics**:
- Heavy Element UI defaults (purple primary, white cards)
- Standard table layouts
- Minimal custom styling

### CLI Invocation

```bash
harness redesign ./my-vue-app \
  --brief "Rebuild with editorial magazine-style visual identity" \
  --max-sprints 3
```


### Phase 1: Analysis

**Planner output** (`project-analysis.yaml`):
```yaml
framework: vue3
routes:
  - /dashboard
  - /orders
httpContracts:
  - method: GET
    path: /api/orders
    semanticPurpose: "load order list"
legacyBaseline:
  colorTokens:
    - primary: "#409EFF" (Element UI default)
    - background: "#FFFFFF"
  uiLibrary: element-ui
  dominantPatterns:
    - "white card containers"
    - "default table styling"
```

**Contract Builder output** (`business-contract.yaml`):
```yaml
routes:
  preserve: [/dashboard, /orders]
httpContracts:
  preserve:
    - method: GET
      path: /api/orders
      semanticPurpose: "load order list"
userFlows:
  preserve:
    - "navigate to dashboard and view summary"
    - "navigate to orders and view list"
```


### Phase 2: Sprint 1 - Dashboard Redesign

**Sprint Contract** (`sprints/1/sprint-contract.yaml`):
```yaml
sprint: 1
scope:
  pages: [/dashboard]
designMandates:
  mustChange:
    - "replace Element UI card system"
    - "replace default color palette"
  mustNotUse:
    - "Element UI default components without customization"
```

**Generator Attempt 1**:
- Replaces white cards with custom containers
- Changes primary color to dark editorial tone
- Keeps similar layout structure

**Evaluator Result**:
```yaml
businessGates: PASS
designJury:
  originality: 2.5/5  # Legacy layout skeleton preserved
  designQuality: 3.5/5
  craft: 4/5
  weighted: 3.1/5
decision: refine
feedback: "Layout structure too similar to legacy. Need structural change."
```


**Generator Attempt 2**:
- Replaces grid layout with asymmetric editorial layout
- Introduces custom typography hierarchy
- Uses magazine-style visual rhythm

**Evaluator Result**:
```yaml
businessGates: PASS
designJury:
  originality: 4/5
  designQuality: 4.5/5
  craft: 4/5
  weighted: 4.2/5
legacyTokenReuse: 35%  # Below 60% threshold
decision: accept
```

**Visual Archive** (`sprints/1/visual-report.html`):
- Before: Standard Element UI dashboard with white cards
- After: Editorial layout with asymmetric grid, custom typography
- Delta: Major structural change visible


### Final Output

After 3 sprints complete, the system produces:

```
harness-output/
├── project-analysis.yaml
├── business-contract.yaml
├── sprints/
│   ├── 1/
│   │   ├── sprint-contract.yaml
│   │   ├── sprint-evaluation.yaml
│   │   ├── screenshots/
│   │   │   ├── dashboard-before.png
│   │   │   └── dashboard-after.png
│   │   └── visual-report.html
│   ├── 2/
│   │   └── ... (OrderList redesign)
│   └── 3/
│       └── ... (refinements)
└── summary.yaml
```

**summary.yaml**:
```yaml
totalSprints: 3
completedScopes:
  - page: /dashboard
    mode: mock-assisted-contract-preserving
    status: accepted
  - page: /orders
    mode: mock-assisted-contract-preserving
    status: accepted
overallResult: success
visualDelta: significant
legacyTokenReuseAverage: 32%
```

### Verification

User opens `sprints/1/visual-report.html` in browser:
- Sees before/after screenshots side-by-side
- Confirms major visual transformation
- Reviews evaluation scores and feedback
- No need to run code to verify results

---

*End of Implementation Plan*

