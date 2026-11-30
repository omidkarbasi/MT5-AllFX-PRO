# GLASS AI 2.0 — Autonomous Intelligence Command Center

**Document type:** Architecture baseline / integration contract  
**Status:** DESIGN BASELINE — NOT IMPLEMENTED / NOT VERIFIED  
**Target product:** MT5 AllFX PRO  
**Baseline context:** V10.1.0 Global Release Readiness Candidate  
**Branch:** `feature/glass-ai-2.0-architecture`

## 1. Purpose

GLASS AI 2.0 is a read-only intelligence and observability plane for the existing AllFX PRO application. It correlates operational events, explains incidents, reconstructs cycles, visualizes dependencies, and presents evidence-backed recommendations. It does not become a second trading engine and does not own trading policy.

The design is an integration architecture, not a claim that application source or live telemetry is currently present in this repository. The repository is currently a QA bootstrap; the application source archive must be supplied and reviewed before production adapters or UI integration can be implemented.

## 2. Non-negotiable safety invariants

- V57 policy remains **75 / 80 / 15** (Weighted Score 75.0, Outer Score 80, Directional GAP 15).
- No threshold reduction, policy rewrite, or automatic policy mutation.
- Scanner universe discovery has **no fixed symbol-count cap**.
- JARVIS, ECC, APEX, Master Teacher, Glass Brain, and all other AI components are analysis/advisory-only.
- No Glass AI component receives an order-placement capability, broker trading credential, or callable order gateway.
- REAL/LIVE execution remains hard-locked.
- Review and Shadow precede any Demo progression.
- Existing application capabilities and tests must be preserved. No deletion or skip of tests to make a gate pass.
- Every capability starts as `NOT_IMPLEMENTED` or `NOT_VERIFIED`; status advances only with recorded evidence.
- Missing, stale, contradictory, or incomplete evidence produces `INSUFFICIENT_EVIDENCE`, never an invented metric or causal claim.

## 3. Architectural boundary

Glass AI is a sidecar/control-room plane. It consumes normalized, append-only telemetry from existing owners and publishes explanations and recommendations. It cannot command trading behavior.

```mermaid
flowchart TB
  subgraph APP["Existing AllFX PRO — authoritative owners"]
    SC["Scanner"]
    EN["Engine / Runtime"]
    V57["V57 Policy 75/80/15"]
    KS["Kill Switch"]
    JR["Journal / SQLite"]
    AG["JARVIS · ECC · APEX · Master Teacher"]
  end
  subgraph GLASS["GLASS AI 2.0 — read-only intelligence plane"]
    AD["Telemetry Adapters"]
    BUS["Normalized Event Bus"]
    BRAIN["Glass Brain / Correlation"]
    HEALTH["Predictive Health"]
    INC["Incident Commander"]
    TM["Cycle Time Machine"]
    GRAPH["Neural Dependency Map"]
    FLEET["Agent Fleet Telemetry"]
    EVID["Evidence & Provenance Ledger"]
    CMD["Command Bar / Query Planner"]
    UI["Executive · Operations · Engineering UI"]
  end
  SC --> AD
  EN --> AD
  V57 --> AD
  KS --> AD
  JR --> AD
  AG --> AD
  AD --> BUS
  BUS --> BRAIN
  BUS --> HEALTH
  BUS --> INC
  BUS --> TM
  BUS --> GRAPH
  BUS --> FLEET
  BRAIN --> EVID
  HEALTH --> EVID
  INC --> EVID
  TM --> EVID
  CMD --> BRAIN
  CMD --> EVID
  BRAIN --> UI
  HEALTH --> UI
  INC --> UI
  TM --> UI
  GRAPH --> UI
  FLEET --> UI
  EVID --> UI
  V57 -. "NO CONTROL PATH" .-> GLASS
  GLASS -. "NO ORDER / POLICY WRITE API" .-> EN
```

**Boundary rule:** telemetry flows from authoritative modules into Glass AI. No reverse command edge is permitted toward Scanner, Engine, V57, Kill Switch, broker adapters, or order execution.

## 4. Logical modules

| Module | Responsibility | Required output |
|---|---|---|
| Telemetry Gateway | Read-only adapters for existing logs, runtime events, journal, SQLite, and agent telemetry | Normalized, timestamped events |
| Glass Brain | Correlation, dependency-aware reasoning, root-cause hypotheses | Ranked hypotheses with evidence links |
| Predictive Health | Trend/anomaly analysis for latency, failures, CPU/RAM and queue pressure | Forecast, horizon, confidence, sample size |
| Neural Map | Dependency graph and live node/edge state | Graph snapshot with freshness |
| Incident Commander | Deduplication, grouping, severity, impact propagation | Incident case and timeline |
| Time Machine | Cycle/event reconstruction and cycle comparison | Replay timeline and explicit gaps |
| Agent Fleet | Queue/task/latency/error/token/memory telemetry | Per-agent operational profile |
| Command Planner | Intent classification and source-scoped read plan | Explainable query plan and result |
| Evidence Ledger | Immutable provenance references and verification state | Evidence bundle |
| UI Shell | Three-level navigation and accessible responsive views | Read-only command center |

## 5. Canonical event contract

All adapters must emit the JSON Schema in `GLASS_AI_2_0_EVENT_CONTRACT.schema.json`.

Required identity and provenance fields:
- `event_id`: globally unique event identifier.
- `event_type`, `schema_version`, `source_module`.
- `occurred_at` and `ingested_at` in UTC RFC 3339 format.
- `cycle_id` and `correlation_id` when known.
- `severity`, `status`, and `evidence_refs`.
- `payload` must be typed and bounded; secrets, credentials, account identifiers, and raw personal data must be redacted before ingestion.

Adapters must preserve source timestamps and original source references. Ingestion time must never be substituted for event occurrence time. Duplicate delivery must be idempotent by `event_id`.

## 6. Glass Brain and root-cause reasoning

The Brain does not assert a root cause from temporal proximity alone. It builds a causal hypothesis graph using:
1. Dependency edges from the canonical architecture tree.
2. Explicit correlation/cycle identifiers.
3. Event ordering with clock-quality metadata.
4. Repeated co-occurrence across independent cycles.
5. Source-specific evidence and known failure signatures.

Every hypothesis contains: candidate cause, affected components, supporting evidence IDs, contradicting evidence IDs, confidence method, sample size, time window, and next read-only diagnostic action.

Confidence is not a decorative AI probability. It must be calibrated against labelled historical incidents. Until calibration exists, show qualitative evidence strength and mark numeric confidence unavailable.

## 7. Predictive System Health

Forecasts are disabled until sufficient timestamped history exists. Each forecast must declare:
- metric and source;
- forecast horizon;
- observation window and sample count;
- model/method and version;
- missing-data rate;
- uncertainty interval or explicit `UNAVAILABLE`;
- last training/evaluation time and backtest result.

No forecast may be represented as a fact. Do not display fabricated failure probabilities, CPU/RAM projections, or anomaly scores when telemetry is missing.

## 8. Neural dependency map

Node state vocabulary:
- `HEALTHY`
- `DEGRADED`
- `FAILED`
- `PROCESSING`
- `AI_ANALYSIS`
- `INACTIVE`
- `UNKNOWN` (mandatory when stale or absent)

Each node exposes owner, dependency list, last event, last-seen timestamp, latency distribution, recent errors, inputs/outputs metadata, and downstream impact. Edges show declared dependency or observed data flow; distinguish the two visually. A stale node must become `UNKNOWN`, not remain green.

## 9. Incident Commander

Incident grouping uses deterministic rules first (same source, error fingerprint, cycle/correlation ID, dependency path, and bounded time window). AI may propose merges/splits but cannot silently rewrite incident history.

Incident lifecycle:
`DETECTED → TRIAGED → INVESTIGATING → MITIGATED_EXTERNALLY / MONITORING → RESOLVED`
with `FALSE_POSITIVE` and `INSUFFICIENT_EVIDENCE` terminal review states.

Each incident records first/last seen, affected nodes, event count, deduplication rationale, impact, safety state, evidence, confidence, and human disposition. Example incidents must be labelled synthetic.

## 10. System Time Machine

The replay timeline is reconstructed from durable journal/runtime events, not inferred from current UI state. Default views include configurable pre/post windows around an event and cycle-to-cycle comparison.

Replay must show missing intervals, delayed ingestion, clock skew, source gaps, and events with unknown order. A replay is read-only and must not re-run or mutate the trading cycle.

## 11. Agent Intelligence Fleet

Track only telemetry actually emitted by the agent runtime:
- queue depth, active/complete/failed task counts;
- task and response latency;
- provider/model identity where safe;
- token usage only when provider usage data is returned;
- memory read/write references without exposing private memory content;
- error and timeout rates;
- collaboration/handoff edges with correlation IDs;
- output quality only where an explicit evaluation rubric and labelled samples exist.

Do not invent token counts, success rates, or agent activity. Missing telemetry is `UNAVAILABLE`.

## 12. Command Bar execution model

The command bar follows a staged, read-only workflow:
1. Parse intent and identify requested time range/entities.
2. Produce a visible source plan and permission summary.
3. Validate source availability and freshness.
4. Execute only allowlisted read queries.
5. Return findings with evidence citations, limitations, and reproducible filters.
6. Record query audit metadata without storing secrets or unnecessary personal data.

The planner has no generic tool execution, shell, file-write, configuration-write, policy-write, broker, or order capability. Destructive or operational actions are out of scope.

## 13. Zero-Hallucination Evidence Layer

Evidence record fields include evidence ID, source module, source reference, event/cycle IDs, occurred/ingested timestamps, content hash where applicable, verification state, and retention metadata.

Verification vocabulary:
- `VERIFIED`: source exists and integrity/reference checks passed.
- `UNVERIFIED`: reference exists but validation is incomplete.
- `CONTRADICTED`: another source conflicts.
- `STALE`: outside configured freshness window.
- `MISSING`: required source unavailable.
- `SYNTHETIC`: test/demo data only.

Every material statement in an AI-generated incident or report must link to evidence. No evidence means `INSUFFICIENT_EVIDENCE`. Confidence must never be used to conceal missing provenance.

## 14. Three-level UX

### Executive Glass
System status, market-data freshness, Scanner state, candidate counts, AI availability, active incidents, Kill Switch state, and security posture. Every KPI shows timestamp and source freshness.

### Intelligence Operations
JARVIS, ECC, APEX, Master Teacher, Agent Fleet, Incident Center, Time Machine, Command Bar, and Evidence Explorer. Keep each existing agent as the authoritative owner of its own function.

### Deep Engineering
Architecture graph, runtime trace, profiler, test intelligence, SQLite lifecycle, Journal reliability, dependency audit, security/supply-chain and root-cause explorer.

The mobile layout must preserve command access and critical safety state without hiding stale/unknown indicators. Respect reduced motion, keyboard navigation, focus order, and contrast.

## 15. Data storage and retention

- Prefer existing durable journal/SQLite sources through read-only queries or explicit export interfaces.
- Do not introduce a second source of truth for Engine, Scanner, V57, Kill Switch, or agent task state.
- If a Glass-specific index is required, it is a derived, rebuildable projection with source pointers and bounded retention.
- Enforce retention, redaction, access controls, schema migration tests, and integrity checks.
- Never store broker secrets, provider API keys, passwords, or raw credentials in event payloads.

## 16. Failure behavior

- Missing telemetry → `UNKNOWN` / `INSUFFICIENT_EVIDENCE`.
- Stale telemetry → visibly stale; no green health state.
- Conflicting clocks → preserve both timestamps and mark ordering uncertain.
- Provider unavailable → local deterministic diagnostics remain available; AI state shows unavailable.
- Storage unavailable → fail closed for evidence-dependent conclusions; never fabricate continuity.
- Correlation engine error → show raw events and diagnostic failure, not a guessed incident.
- Any attempted control/order capability → architecture and test failure.

## 17. Implementation sequence and gates

| Gate | Deliverable | Acceptance evidence |
|---|---|---|
| G0 | Source intake and architecture mapping | Reviewed source archive, file inventory, baseline hashes, current catalog/tree |
| G1 | Event contract and read-only telemetry adapters | Contract tests, redaction tests, idempotency and source parity |
| G2 | Evidence ledger and deterministic event timeline | Provenance, hash/reference validation, gap and clock-skew tests |
| G3 | Neural Map and Incident Commander | Dependency correctness, grouping fixtures, stale-state behavior |
| G4 | Glass Brain and cycle comparison | Labelled incident corpus, explainability, contradiction handling |
| G5 | Predictive Health and Agent Fleet | Sufficient real telemetry, backtesting/calibration, unavailable-state tests |
| G6 | Command Bar and three-level UI | Read-only allowlist, accessibility, responsive and security tests |
| G7 | Integration and release certification | Full regression, Windows QA, source-backed E2E, security review |

No gate is passed by a mockup, static screenshot, generated sample, or architecture document alone.

## 18. Required regression tests

- Assert V57 remains 75/80/15 and no Glass component can mutate it.
- Assert no order API, broker credential, or execution gateway is reachable from Glass modules.
- Assert REAL/LIVE hard lock remains unchanged.
- Assert Scanner has no fixed symbol-count cap.
- Assert missing/stale/conflicting telemetry never renders as healthy or verified.
- Assert event ingestion is idempotent and timestamps/provenance are preserved.
- Assert incident merges require evidence and retain original events.
- Assert replay is read-only and marks gaps/clock skew.
- Assert agent token/quality metrics are unavailable when not supplied.
- Assert command planner rejects write, shell, broker, order, and policy intents.
- Assert no existing test or capability is removed.

## 19. Current implementation status

This commit establishes documentation and an event schema only. It does **not** implement runtime adapters, Glass Brain, predictive models, UI, live event streaming, or production integration. All nine feature groups remain `NOT_IMPLEMENTED` until source-backed code and tests are added.

**Release status:** DESIGN BASELINE ONLY — NOT A RELEASE, NOT VERIFIED.
