# GLASS AI 2.0 — GitHub Dashboard Benchmark & Design Synthesis

**Status:** RESEARCH / DESIGN INPUT — NOT IMPLEMENTED OR VERIFIED IN THE AllFX PRO application  
**Target branch:** `feature/glass-ai-2.0-architecture`  
**Review date:** 2026-11-30  
**Scope:** Repository-level feature and architecture review from public GitHub project descriptions, READMEs, and surfaced repository metadata. This is not a line-by-line source-code audit of all ten projects.

## 1. Executive decision

Do not clone a single dashboard. Build GLASS AI as a purpose-built, independent observability command center by combining:
- Observability correlation and drill-down patterns from SigNoz and OpenObserve.
- Lightweight host/resource telemetry presentation from Beszel.
- Service availability and incident-state clarity from Uptime Kuma.
- Agent fleet/task/cost/communication concepts from Mission Control and Agency.
- Reusable, accessible, responsive component patterns from shadcn-dashboard and Dashral.
- Customizable widget composition from Glance.

The AllFX PRO implementation must remain read-only with respect to trading and core runtime authority. GLASS AI is a consumer of evidence, not a new source of truth.

## 2. Ten GitHub projects reviewed

| # | Project | Relevant strengths observed in repository materials | GLASS AI adaptation |
|---|---|---|---|
| 1 | [SigNoz](https://github.com/SigNoz/signoz) | OpenTelemetry-native logs, metrics, traces, APM, infrastructure views, query builder, alerting, LLM/agent observability. | Correlated telemetry explorer; link event → metric → trace/log → evidence; common time-range and filters. |
| 2 | [OpenObserve](https://github.com/openobserve/openobserve) | Unified signals, service graph, trace waterfalls/flame graphs, flexible dashboards, alert/incident workflows, LLM observability. | Neural dependency map; event timelines; incident grouping; drill-down trace and replay views. |
| 3 | [Beszel](https://github.com/henrygd/beszel) | Lightweight hub/agent split, historical host/container metrics, alerting, multi-user access, backup and API. | Resource telemetry adapter with low overhead, history, source freshness and per-process/container attribution where available. |
| 4 | [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Clear monitor states, uptime history, notifications, status-page concepts and push/live updates. | Simple availability/status tiles, heartbeat age, degraded/unknown states and incident timeline. |
| 5 | [shadcndashboard](https://github.com/shadcndashboard/shadcndashboard) | React/Vite, shadcn/ui, Tailwind and TypeScript component-oriented admin dashboard foundation. | Reusable card, table, navigation, filter and layout primitives; adopt patterns only if compatible with current AllFX UI stack. |
| 6 | [Dashral](https://github.com/hasral/dashral) | Accessible React components, motion, interactive metric cards, charts, command UI and dashboard template. | Restrained motion, keyboard-accessible interactions, metric transitions and accessible command palette. |
| 7 | [Thouhidalmahmud Dashboard](https://github.com/thouhidalmahmud/dashboard) | Feature-based dashboard structure, charts/tables, query caching, URL-backed filters, themes and role-aware navigation. | Feature isolation, deep-linkable filters, saved views, predictable loading/error states and permission-aware navigation. |
| 8 | [Mission Control Dashboard](https://github.com/crates/mission-control-dashboard) | Agent fleet/task views, costs, logs, tokens, memory, security, alerts, pipelines, SSE/WebSocket updates and role separation; project labels itself alpha. | Agent fleet operations and task/event streams; adopt freshness-aware streaming and role boundaries, not alpha code blindly. |
| 9 | [Agent Mission Control](https://github.com/CheungSKei/agent-mission-control) | Agent/session discovery, task board, GitHub sync, agent messaging, webhooks, alert rules, update checking and workspace isolation concepts. | Agent lifecycle/heartbeat panel, collaboration graph, task provenance, webhook delivery status and independent update center. |
| 10 | [Agency](https://github.com/christag/agency) | Unified multi-agent dashboard across different coding/LLM tools, proposal review and decision workflows; markdown/YAML-backed storage and reported test suite. | Provider-agnostic agent registry, proposal inbox, review/approve/reject records and explicit agent capability boundaries. |

### Selection notes

This is a deliberately mixed benchmark: observability platforms, lightweight monitoring, agent command centers and UI foundations. Star counts are not used as a quality score. Repository claims (including test counts, performance, or alpha labels) are not independently reproduced here. Licenses and dependency compatibility must be checked before any code reuse; architecture and interaction patterns can be learned without copying code.

## 3. Reverse-engineered patterns worth adopting

### A. One event, many correlated views
Every event should be navigable to its related cycle, source module, severity, metrics, logs, traces, incident and evidence references. Correlation IDs and cycle IDs must be first-class fields. Never correlate solely by approximate text similarity when deterministic identifiers exist.

### B. Explicit telemetry provenance
Every metric and status tile should expose:
- source module and source reference;
- event/measurement timestamp and ingestion timestamp;
- freshness/age and clock quality;
- unit, aggregation window and sample count;
- verification state and evidence ID;
- whether the value is real, derived, synthetic, stale, missing or contradicted.

Missing data must render UNKNOWN / NOT AVAILABLE, never zero or green.

### C. Incident-first diagnosis
Group related symptoms into a single incident with a deterministic rule set first. AI may then summarize candidate causes and suggest read-only investigation steps. Each proposed cause must cite supporting and contradicting evidence and show uncertainty. No automatic repair, configuration edit or trading action.

### D. Resource-aware telemetry
Use a low-overhead collector/adapter boundary. Sample rates, retention, queue limits and backpressure must be configurable and observable. GLASS AI must not starve Scanner, Engine, Journal or other critical runtime workers.

### E. Agent fleet as an operational system
Represent JARVIS, ECC, APEX, Master Teacher and other agents with lifecycle state, heartbeat, last activity, task, provider/model, latency, usage/cost (only when emitted), error rate, evidence quality and communication edges. Unknown metrics stay unknown. Keep their advisory permissions separate from core application authority.

### F. Dashboard composition and accessibility
Use responsive grid layouts, compact KPI cards, meaningful charts, searchable tables, keyboard-operable command palette, visible focus, accessible labels, reduced-motion support and user-controlled density. Motion should explain state transitions, not decorate every number.

### G. Reliable live updates
Prefer a typed event stream with sequence IDs, reconnect/backoff, duplicate suppression, gap detection and a visible last-updated marker. If stream connectivity fails, switch to a clearly labeled stale/polling mode; never silently present stale data as live.

## 4. Proposed GLASS AI information architecture

Dedicated top-level navigation item: **GLASS AI**.

1. **Executive Glass** — overall system state, active incidents, critical changes, data freshness, evidence coverage and recent cycle outcome.
2. **Intelligence Operations** — incidents, correlated events, agent fleet, command bar and time-machine comparisons.
3. **Deep Engineering** — neural dependency map, module telemetry, logs/events, performance profiles, resource timeline and evidence ledger.
4. **Saved Views** — user-defined read-only layouts, filters and time ranges.
5. **Update Center** — GLASS module version, host/API/schema compatibility, signed artifact/checksum, backup, migration preview, human approval and rollback.

Each capability must show one of: AVAILABLE, DEGRADED, DISABLED, NOT IMPLEMENTED, UNAVAILABLE, UNKNOWN. A UI placeholder is not proof of a working backend.

## 5. Proposed component and data architecture

```text
Authoritative AllFX modules
  ├─ Scanner / Engine / V57 / Kill Switch / Journal
  └─ JARVIS / ECC / APEX / Master Teacher runtimes
          │ read-only typed events and snapshots
          ▼
Telemetry Adapters → Validation & Redaction → Event Normalizer
          ▼
Evidence Ledger + Time-series/Indexed Event Store
          ▼
Correlation Engine → Incident Grouper → Glass Brain (advisory)
          ├─ Executive Glass
          ├─ Intelligence Operations
          └─ Deep Engineering
```

No reverse write path to Scanner, Engine, V57, Kill Switch, broker, order execution or live-trading controls. Any future non-trading administrative setting must be separately authorized, audited and outside the telemetry pipeline.

## 6. Required interaction details

- Global time range and cycle selector; all panels share the same selected context.
- Every chart supports drill-down to the underlying rows/evidence.
- Tables support search, filter, sort, pagination/virtualization and export with provenance.
- Incident detail includes timeline, affected components, linked evidence, competing hypotheses and next safe diagnostic queries.
- Neural map supports zoom, pan, focus mode, dependency direction, edge telemetry and UNKNOWN state.
- Time Machine supports before/during/after snapshots, diff, missing-data markers and replay confidence.
- Command Bar produces a visible read-only query plan before execution; allowlisted diagnostics only.
- User can pin/reorder/resize panels and save layouts without changing system behavior.
- Responsive desktop/tablet/mobile layouts; no critical status communicated by color alone.

## 7. Security, safety and data integrity gates

- Read-only adapters; no order API, broker action, shell execution or arbitrary file/config write.
- Server-side authorization for all data routes; UI hiding is not authorization.
- Redact credentials, account identifiers and secrets before indexing or rendering.
- Immutable audit records for access to sensitive diagnostic views and any approved settings changes.
- Event schema validation, bounded payload size, retention policy and corruption handling.
- Stale, missing, contradictory and synthetic evidence must remain distinguishable.
- AI output must cite evidence IDs; unsupported diagnosis returns INSUFFICIENT EVIDENCE.
- Kill Switch and all existing safety controls remain authoritative and cannot be overridden by GLASS AI.
- Predictive health remains disabled until there is enough representative historical data, documented labels, backtesting and uncertainty reporting.
- No unapproved feature deletion, test skipping or threshold changes.

## 8. Implementation and acceptance plan

| Gate | Deliverable | Acceptance evidence |
|---|---|---|
| G1 | Dashboard shell, independent route, responsive navigation | Route tests, mobile layout checks, feature discovery tests |
| G2 | Typed read-only telemetry adapters | Contract tests, provenance tests, permission tests |
| G3 | Executive and operations views | UI tests using labeled fixtures; no fixture shown as live |
| G4 | Event explorer and Evidence Ledger | Every displayed value resolves to source/evidence; stale/missing states tested |
| G5 | Incident correlation and Glass Brain | Deterministic grouping tests; AI claims cite evidence; insufficient-evidence tests |
| G6 | Neural map and Time Machine | Dependency integrity, replay gaps, clock skew and diff tests |
| G7 | Agent fleet and read-only command bar | Agent capability tests; command allowlist and denial tests |
| G8 | Update Center and independent upgrades | Signature/checksum, compatibility, backup/rollback and audit tests |
| G9 | Windows QA and performance | Full regression suite retained; measured overhead, latency, memory and CPU report |

Release criteria: all safety gates pass; no regression suite is removed or skipped; every green status has real verification evidence; unimplemented capabilities remain visibly unimplemented.

## 9. Compatibility and licensing

Before reusing any source code, inspect the exact repository license, notices, dependency tree, security posture and compatibility with the existing AllFX PRO stack. Prefer clean-room implementation of interaction/architecture patterns where practical. Do not import entire observability platforms or their server/database stacks into AllFX merely to reproduce dashboard features.

## 10. Current implementation status

- GitHub benchmark and design synthesis: documented in this file.
- Existing GLASS AI architecture and event contract: documented separately.
- Actual AllFX UI integration: NOT IMPLEMENTED.
- Live telemetry adapters: NOT IMPLEMENTED.
- Predictive models and incident AI: NOT IMPLEMENTED / NOT VERIFIED.
- Windows integration and performance QA: NOT RUN.

The public AllFX PRO repository README previously inspected describes a QA/bootstrap repository and does not contain the complete application source archive. Therefore implementation against the real dashboard requires the current full source ZIP or a source-bearing repository branch. This benchmark must not be represented as a completed application upgrade.


## 11. Elite-grade capabilities — professional expansion

The following capabilities raise the design from a feature-rich dashboard to an operationally dependable command center. They are requirements, not claims of current implementation.

### 11.1 Service-level objectives and reliability budgets
- Define measurable SLI/SLO candidates for telemetry freshness, event ingestion delay, UI query latency, stream reconnect time, evidence resolution and dashboard availability.
- Set targets only after measuring the actual Windows runtime baseline; do not invent targets or claim compliance without a measurement window.
- Show rolling windows, sample counts, error-budget burn and confidence intervals where statistically meaningful.
- Separate application health from observability-pipeline health. A healthy dashboard must never imply the trading engine is healthy if its telemetry feed is missing.

### 11.2 Data quality and observability-of-observability
- Track event loss, duplicate rate, out-of-order rate, schema rejection, ingestion lag, clock skew, queue depth, dropped samples and adapter health.
- Display a telemetry coverage matrix by module, event family, time range and evidence completeness.
- Provide a visible "last known good" timestamp and explain why a feed is stale or unavailable.
- Alert on broken instrumentation independently of application incidents.

### 11.3 Causal investigation graph
- Build a directed graph of observed events and dependencies with explicit edge provenance and time ordering.
- Distinguish observed causal evidence from temporal correlation and AI-generated hypotheses.
- Show alternative explanations, counter-evidence and confidence basis.
- Never label correlation as root cause without a verified causal chain.

### 11.4 Safe diagnostic playbooks
- Provide versioned, read-only investigation playbooks for common incidents: Scanner data rejection, Journal backlog, worker stalls, duplicate-instance lock, provider timeout, stale telemetry and resource saturation.
- Each playbook states prerequisites, allowed queries, expected evidence, stop conditions and escalation criteria.
- Playbooks cannot execute shell commands, edit files/configuration, alter thresholds, restart services or place orders.
- Store the playbook version and query plan with the resulting evidence bundle.

### 11.5 Evidence bundles and reproducible incident reports
- Export an incident package containing incident ID, time window, cycle/correlation IDs, source events, evidence references, schema versions, clock-quality notes, redaction summary and analyst conclusions.
- Include checksums and a manifest; preserve original timestamps and distinguish raw from derived values.
- Reports must be reproducible from retained source evidence or explicitly disclose missing inputs.
- Redact secrets and sensitive account identifiers before export.

### 11.6 Explainable predictive intelligence
- Separate descriptive diagnostics, anomaly detection, forecasting and causal inference into different product labels.
- Every model card records training data window, feature lineage, label definition, validation split, backtest period, calibration, known failure modes and model version.
- Detect drift and out-of-distribution input; abstain when input quality or sample count is insufficient.
- Show prediction horizon, uncertainty interval, calibration status and baseline comparator.
- Predictions remain advisory and must never modify trading behavior or system configuration.

### 11.7 Query governance and resource budgets
- Use a typed, allowlisted query language; prohibit arbitrary SQL, shell, filesystem, network and broker commands from the natural-language interface.
- Show the planned query, time range, data sources, estimated scan volume and expected resource cost before execution.
- Apply query timeouts, row limits, concurrency budgets, cancellation and audit logging.
- Cache only with explicit freshness metadata; never let cached results masquerade as live measurements.

### 11.8 Security and privacy hardening
- Threat-model the dashboard, telemetry ingestion, event store, AI prompt/context boundary, exports and update mechanism.
- Apply least privilege, session expiry, CSRF protection where applicable, secure transport, secret redaction, input validation and dependency scanning.
- Prevent prompt injection from untrusted log/event payloads; treat all telemetry text as data, never instructions.
- Audit access to sensitive evidence and all administrative actions; support retention and deletion policy requirements.
- Update packages must be authenticated, integrity-checked and rollback-capable.

### 11.9 Operational resilience
- Define bounded queues, backpressure, circuit breakers, retry budgets and dead-letter handling for telemetry adapters.
- Ensure dashboard degradation cannot block or slow Scanner, Engine, Journal or Kill Switch.
- Test partial outage, corrupted events, disk-full, process restart, clock drift, reconnect storms and schema mismatch.
- Keep a static degraded-mode status page when the analytics store or AI service is unavailable.

### 11.10 Professional UX quality bar
- Support keyboard-only navigation, screen-reader semantics, contrast checks, reduced motion and clear focus management.
- Provide density modes, saved filters, shareable deep links, panel pinning and per-user layouts.
- Use consistent units, time zones, precision, empty states and loading skeletons.
- Charts require axis labels, aggregation windows, sample counts and drill-through; avoid decorative gauges without decision value.
- Use color plus text/icon/shape for every critical state; never rely on color alone.
- Provide a compact mobile incident workflow without hiding safety or evidence metadata.

## 12. Additional acceptance matrix

| Domain | Required tests / proof |
|---|---|
| SLO and freshness | Deterministic clock tests, freshness boundary tests, rolling-window math, missing-feed behavior |
| Telemetry quality | Duplicate/out-of-order/loss/schema-rejection/clock-skew injection tests |
| Causal graph | Edge provenance, temporal ordering, counter-evidence and non-causal correlation tests |
| Playbooks | Allowlist enforcement, denied dangerous operation tests, version pinning and reproducible output |
| Evidence export | Manifest/checksum verification, redaction tests, deterministic export and missing-input disclosure |
| Predictive models | Leakage checks, time-based holdout, calibration, drift, abstention and reproducibility |
| Query governance | Injection tests, resource limits, cancellation, timeout, audit and cache freshness |
| Security | Role enforcement, secret redaction, prompt-injection resilience, dependency and artifact integrity |
| Resilience | Adapter crash, queue saturation, disk pressure, restart, stream gap and core-runtime isolation |
| UX | Keyboard navigation, accessibility audit, responsive snapshots, timezone/unit and empty-state tests |

## 13. Release scoring rubric

A release score is published only after evidence is collected. Each category is scored 0–5 with linked test/report references; unknown categories remain UNRATED rather than receiving assumed points.

- Visual and interaction quality.
- Information architecture and discoverability.
- Data correctness and provenance.
- Incident investigation usefulness.
- Neural map and time-replay fidelity.
- Agent fleet observability.
- Performance overhead and responsiveness.
- Security, privacy and permission enforcement.
- Resilience and graceful degradation.
- Maintainability, upgradeability and test coverage.

No overall "professional-grade" or "production-ready" label may be applied while any critical safety, data-integrity, security or rollback gate is unverified.

## 14. Version boundary

This release is scoped exclusively to the independent GLASS AI dashboard and its read-only observability plane. It must not refactor or change Scanner, Engine, trading strategies, V57 thresholds, Kill Switch policy, broker integrations, risk controls or order execution. Any required host integration is limited to a documented read-only adapter contract and isolated navigation registration.
