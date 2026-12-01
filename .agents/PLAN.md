# GridOps — Product, engineering and learning plan

**Document status:** Proposed implementation baseline. Review before starting; revise through DECISIONS.md when a material change is agreed. This is a specification, not evidence that the implementation exists.

**Project objective:** Build an accessible, reproducible, AI-assisted industrial energy operations platform that combines electrical engineering, data engineering, forecasting, power-system simulation, financial analysis, MCP integrations and a stateful AI investigation workflow.

**Audience:** The developer (learning and building), electrical maintenance/facility engineers, reviewers evaluating AI engineering capability, and eventually consenting pilot customers.

**Constraints:** WSL2 / 8 GB RAM; small CPU-friendly workloads; no required paid APIs or cloud services in early stages; open-source-friendly architecture; simulation/advisory only.

**Companion files:** AGENTS.md governs how the coding agent works; PROGRESS.md records actual progress; DECISIONS.md records architectural choices and scope changes. The current stage is recorded in PROGRESS.md, not inferred from this plan.

---

## 1. Product definition

### 1.1 The problem

An electrical maintenance engineer wants to understand consumption patterns, identify unusual measurements, anticipate excessive equipment loading, assess hypothetical responses and communicate evidence to colleagues. Data is often spread across meter exports, equipment specifications, operating schedules, maintenance history and tariff documents. A dashboard alone tells the engineer what happened; a forecasting model tells them what may happen; a simulator evaluates network effects. GridOps brings these together and makes investigations reproducible.

Our first user is the maintenance or facility engineer of a fictional industrial campus. We deliberately avoid claiming access to actual transformer telemetry or confidential network topology. An authorized future customer may upload suitable data; real-world adoption and financial value must be validated separately.

### 1.2 The end-to-end demonstration

1. The user opens the overview and selects a historical or forecast time window.
2. A forecast indicates that transformer T1 may exceed its nominal rating in the evening. The UI labels this a predicted risk, not a confirmed fault.
3. The user opens T1, checks its rating, connected loads, historical measurements, forecast and data quality.
4. The user requests an investigation. The agent retrieves facts through bounded tools, examines contributing loads, checks assumptions and requests simulation of eligible hypothetical scenarios.
5. Deterministic services compare the baseline and candidate scenarios. They verify convergence, voltage/loading constraints, load scheduling feasibility and cost assumptions. Unsuccessful or incomplete scenarios remain visible as failures.
6. The agent drafts an evidence-backed report explaining the forecast, numerical results, alternatives, uncertainty and limitations. A human reviews the report.
7. Approval or rejection is recorded in the application. It never sends commands to real electrical assets.
8. A trace records tool calls, errors, source IDs, latency and model cost where available. A reviewer can reproduce the deterministic results.

Example: 486 kW at assumed PF 0.90 implies 540 kVA, or 108% of a 500 kVA rating in a simplified calculation. Deferring a hypothetical 60 kW at the same PF yields about 473.3 kVA, or 94.7%, before network losses and detailed modelling. The later demand peak, feasibility and AC simulation must be checked; this is an illustration, not a recommended real operating action.

### 1.3 Product success criteria

- A new reviewer can install and run a documented demo from a fresh checkout without a paid model API.
- Synthetic data and simulations are reproducible, with explicit units, provenance and assumptions.
- A useful dashboard and simulator work even when an LLM is unavailable.
- At least one end-to-end incident investigation demonstrates evidence retrieval, scenario comparison, verification and human review.
- A failed simulation, missing readings, an infeasible scenario and a denied request produce clear outcomes instead of fabricated success.
- Measured forecast performance, agent task success, tool correctness, safety and latency are published with methodology and limitations.
- User feedback determines whether the application merits a real advisory pilot. Do not claim adoption, savings or operational reliability without evidence.

### 1.4 Explicitly out of scope

- National grid simulation, actual electricity dispatch, physical switching, protection settings, SCADA/control integration or certification as an energy audit/protection system.
- Live ingestion of sensitive utility infrastructure or customer data without permission and a specific security review.
- Autonomous operational recommendations presented as guaranteed safe instructions; all outputs are advisory and simulation-only.
- Transient/fault/harmonic analysis, relay coordination, unbalanced three-phase modelling, and renewable/storage dispatch in the initial balanced steady-state model.
- Full enterprise multi-tenancy, billing subscriptions, large-model fine-tuning, Kubernetes, Kafka and complex multi-agent systems until a demonstrated requirement exists.
- A commercial launch or fixed delivery date before validation.

---

## 2. Learning guide: the electrical model

Do not relearn the entire electrical engineering diploma before coding. Learn a topic, document a simple example, implement it and verify the result. The first network is intentionally small.

### 2.1 Concept map

| Concept | Practical meaning | Use in GridOps |
| --- | --- | --- |
| Feeder | Circuit carrying power from a source or substation to downstream distribution points or loads | Connectivity, load aggregation, line loading |
| Distributor | Distribution conductor supplying downstream consumers/loads; terminology depends on network design | Understand distribution hierarchy, not a separate mandatory entity |
| Bus / busbar | Common electrical connection point; simulator node with nominal voltage | Network graph and per-unit voltage results |
| Transformer | Changes AC voltage level, with finite rating, impedance and losses | Asset registry and loading calculations |
| Cable / line | Path between electrical nodes with impedance and current limit | Voltage drop, losses and loading |
| Load | Consumer of electrical active and reactive power | Telemetry, forecast and scenarios |
| Breaker / relay | Switching/protection devices; learn the distinction conceptually | Documentation and context only; no protection or control actions |
| Meter | Measurement source with sampling interval and quality limitations | Input validation and historical data |
| Power factor | Active/apparent power ratio; affected by reactive power and potentially harmonics | Derive simple Q and kVA under documented assumptions |
| Demand / energy | kW is instantaneous or interval-average power; kWh is energy over time | Forecasts, billing and aggregation |
| Diversity / load factor | Coincidence of load peaks / average-to-peak load ratio | Peak demand analysis |
| Power flow | Steady-state calculation of network voltage, power, current and losses | Simulation engine |
| Digital twin | Computational representation of a system | Fictional campus, not an assertion of live synchronization |

Learn the distinction between generation, transmission and distribution, then focus on a customer-side industrial network. Draw a single-line diagram and trace every load to its source.

### 2.2 Proposed fictional campus

```text
External supply (11 kV)
        |
     HV bus
        |
        +---- T1 (11 / 0.415 kV, 500 kVA) ---- LV bus 1
        |                                       |-- L01 Production machinery
        |                                       `-- L02 Auxiliary equipment
        +---- T2 (11 / 0.415 kV, 500 kVA) ---- LV bus 2
        |                                       |-- L03 Office building
        |                                       `-- L04 Cooling / HVAC
        `---- T3 (11 / 0.415 kV, 500 kVA) ---- LV bus 3
                                                |-- L05 Warehouse
                                                `-- L06 Water pumping
```

This is a conceptual topology. Stage 02 chooses explicit buses, cable segments, transformer impedance/loss parameters and reference sources. Do not infer precise ratings or protection settings from this sketch. No load can be shifted between transformers unless a valid topology and an explicitly modelled permitted connection justify it. The initial scenario engine reschedules flexible consumption in time; it does not simulate switching equipment.

### 2.3 Electrical conventions and numerical correctness

- SI-facing dataset units: kW, kVAr, kVA, kWh, kV, A, degrees Celsius, minutes. Power-flow boundary converts kW to MW and kVAr to MVAr exactly once. Never confuse W/kW/MW or V/kV.
- Initial model: balanced sinusoidal steady-state AC with positive active consumption and nonnegative lagging reactive consumption; define sign conventions at module boundaries. Extensions to capacitive/exporting loads require explicit review.
- Apparent power: `S_kva = sqrt(P_kw**2 + Q_kvar**2)`.
- For a positive lagging PF: `Q_kvar = P_kw * tan(acos(PF))`, `S_kva = P_kw / PF` when PF is valid and positive. Define no-load behavior (PF undefined if apparent power is zero); do not divide by zero.
- Balanced three-phase current estimate: `I_A = S_kva / (sqrt(3) * V_ll_kv)`; use line-to-line voltage, not phase voltage. This simplified estimate is not a substitute for simulation/protection design.
- Interval energy: `E_kwh = P_avg_kw * interval_minutes / 60`. Missing samples are not zero energy; report coverage.
- Transformer estimate: `loading_pct = 100 * S_kva / rating_kva`. Detailed simulator loading may differ due to losses, voltage, current-based conventions and equipment parameters.
- Aggregate active and reactive powers separately before deriving apparent power and PF; do not add individual kVA or average PF blindly.
- Limits and warning thresholds are configurable demo assumptions, not universal operating rules. Actual equipment limits depend on ratings, cooling, temperature, conditions and applicable rules.
- Document tolerances and reference examples. Reject invalid ratings, units, timestamps, negative interval lengths and unsupported sign conventions.

---

## 3. Architecture and technology choices

### 3.1 Logical flow

```text
Synthetic generator / approved CSV imports / public benchmark data
      -> Bronze raw data + source manifests
      -> Silver validated normalized records + quality report
      -> Gold analytics / feature views / forecasts
      -> Domain services:
            asset registry & history
            electrical calculations & pandapower simulation
            forecasting & anomaly detection
            scenario comparison & tariff calculations
      -> FastAPI (UI and external API)
      -> MCP server (bounded wrappers around the same domain services)
      -> LangGraph investigation (calls approved tools / services)
      -> Reports, evidence, audit events, human review
      -> React web application / static demo

Cross-cutting: schema validation, provenance, security, tests, traces and documentation.
```

FastAPI and MCP are parallel interfaces to shared service code, not a reason to duplicate logic or require an LLM for normal dashboard queries. The agent should never bypass domain constraints. Persist agent state and reports separately from raw measurements.

### 3.2 Proposed stack

| Area | Initial choice | Design reason |
| --- | --- | --- |
| Python environment | uv, pyproject.toml, lockfile, pytest | Reproducible local development |
| Schemas | Pydantic + explicit unit names | Typed validation at boundaries |
| Data | NumPy, Polars, Parquet, DuckDB | Efficient local processing and SQL; no database server required for analytics |
| State | SQLite when needed | Lightweight persistence; reassess PostgreSQL for multi-user requirements |
| Electrical | pandapower | Python-accessible AC power-flow model |
| Forecasting | seasonal-naive baseline; LightGBM or comparable small model | Establish evidence before complexity |
| API | FastAPI | Typed service contracts |
| Frontend | React/Vite, TypeScript, accessible charts, network graph library | Usable operations interface; static demo support |
| Agent integration | MCP Python SDK; LangGraph | Interoperable tools and stateful investigation |
| LLM | Configurable provider + fake model for tests | No required paid API for early work or offline demo |
| Reliability | pytest, GitHub Actions, structured logging, OpenTelemetry | Reproducible tests and traceability |
| Deployment | Local uv/Docker; static GitHub Pages demo; separate optional API host | Keep early infrastructure small |

Select and pin compatible versions after checking the repository and relevant official docs. Do not add technologies just to advertise them. A static GitHub Pages site cannot execute a Python backend or securely hold API credentials. A real hosted agent needs a separate server and access controls.

### 3.3 Suggested repository layout

Adapt this to actual existing files rather than restructuring blindly.

```text
GridOps/
  AGENTS.md
  README.md
  LICENSE
  DATA_LICENSE.md
  THIRD_PARTY_NOTICES.md
  DISCLAIMER.md
  pyproject.toml
  uv.lock
  .env.example
  .agents/
    PLAN.md
    PROGRESS.md
    DECISIONS.md
  configs/
    campus.yaml
    synthetic.yaml
    tariffs.example.yaml
  src/gridops/
    schemas/
    electrical/
    synthetic/
    ingestion/
    analytics/
    simulation/
    forecasting/
    anomalies/
    economics/
    scenarios/
    mcp/
    agents/
    api/
    observability/
    cli.py
  apps/web/
  data/                   # generated/raw data ignored by default; sample fixtures only in Git
    bronze/
    silver/
    gold/
  tests/
    unit/
    integration/
    fixtures/
  evaluations/
  docs/
    electrical-primer.md
    architecture.md
    data-dictionary.md
    evaluation.md
  examples/
  .github/workflows/
```

Keep data generation and tests runnable independently of the web server. Keep pure calculations independent of databases, frameworks and model providers. Use small typed functions and dependency injection at I/O boundaries.

---

## 4. Data contracts and synthetic generation

### 4.1 Dataset inventory

Field names below are a proposed interface, not already implemented. Document IDs, schema versions, nullability, units, ranges and constraints in the data dictionary.

| Dataset | Grain / key | Important fields | Source |
| --- | --- | --- | --- |
| Supply / buses | one asset per `bus_id` | nominal_kv, bus type, zone, source | fictional config |
| Transformers | one per `transformer_id` | HV/LV bus IDs, rated_kva, nominal voltages, impedance, loss/type parameters | fictional config + documented references |
| Lines | one per `line_id` | from/to buses, length, impedance, current rating | fictional config + references |
| Loads | one per `load_id` | bus ID, category, nominal_kw, schedule_id, flexibility, PF assumptions | fictional config |
| Operating schedule | schedule/time window | day type, active periods, capacity multiplier, flexibility rules | synthetic config |
| Weather | timestamp | temperature_c, humidity_pct, provenance | synthetic initially; approved external source later |
| Telemetry truth | timestamp + load_id | interval_minutes, active_kw, reactive_kvar, energy_kwh, quality, provenance | synthetic generator, evaluation restricted |
| Telemetry observed | timestamp + load_id (valid rows) | same measurements; may contain corrupt/missing rows in Bronze | synthetic observations or authorized uploads |
| Event truth | event_id | type, affected IDs, interval, parameters, expected outcome | synthetic evaluation generator; not model inputs |
| Maintenance records | incident/work-order ID | asset_id, recorded time, event class, notes | fictional initially |
| Tariffs | version + period | effective dates, time windows, currency, energy rate, explicit demand charge method | fictional configuration initially |
| Forecasts | forecast_run + target_time + asset | issue_time, horizon, active/reactive forecasts, uncertainty, model/data version | model output |
| Simulation outputs | run_id + time + asset | convergence, bus voltage pu, line/transformer loading, losses, input version | power-flow calculation |
| Investigation reports | investigation_id | request, evidence IDs, verified findings, scenarios, limitations, review state | application/agent output |

All timestamps should specify timezone semantics; normalize instants to UTC internally and display Asia/Kolkata for the demo. Specify whether an interval timestamp denotes its start or end; default proposal is interval start. Retain source timestamp and quality flags where appropriate. Do not expose ground-truth event labels to the forecasting/investigation system except in controlled evaluation. Track versions and immutable run identifiers so a result can be traced to its inputs.

### 4.2 Synthetic generation design

Start with 30 days at 15-minute resolution, six load groups. Before injecting missing rows, expected count is 6 × 96 × 30 = 17,280 observations. Expand to 365 days (210,240 observations) after tests pass.

1. Load versioned campus and generator configs; validate asset graph, schedule definitions, seed and date range.
2. Build a time index. Generate plausible synthetic temperature/humidity and weekday/weekend/shift indicators.
3. Give each load category a distinct base profile: machinery follows shifts and production intensity, office follows working hours, cooling responds to weather and occupancy, warehouse and pumps follow schedules. Include bounded random variation and correlated site activity where documented.
4. Generate active load in permitted ranges, generate plausible positive lagging PF, derive reactive power and interval energy. Avoid physically contradictory fields; use explicit no-load semantics.
5. Inject labelled controlled events into clean truth (coincident peak, elevated demand, low PF, heat-driven cooling). Store event parameters and windows separately.
6. Derive an observed dataset from truth; inject missing, duplicate, stale/stuck and corrupt readings. Do not silently modify truth or leak flags that reveal unknown event labels.
7. Export immutable raw data, manifest (seed/config/version/source/checksum) and small CSV examples. Validate and plot the results.
8. Calculate network voltage, losses and detailed equipment loading only via the simulator. Do not generate arbitrary random values for them.

A starting profile formula is `P_t = base_kw * schedule_factor(t) * weather_factor(t) + noise_t`, with category-specific bounds and parameters. This is not intended to represent a specific factory. Synthetic data demonstrates pipeline behavior and controlled test cases; it does not prove real-world predictive performance.

### 4.3 Real data policy

Use a small sample of a legitimate public load dataset to benchmark forecasting independently of the fictional topology. Possible sources: UCI ElectricityLoadDiagrams20112014, Building Data Genome Project 2, or India Climate & Energy Dashboard for contextual regional trends. Inspect granularity, attribution, availability, license, units and measurement definitions before downloading/reusing. Public regional consumption cannot establish individual feeder/transformer connectivity or telemetry. Real uploaded customer files require consent, defined access, redaction where appropriate, data retention and a review of applicable requirements. Never commit customer records or confidential infrastructure details to public Git.

---

## 5. Development stages and acceptance gates

Work sequentially. A later stage can begin only when required dependencies are verified; customer discovery can happen early without touching live systems. Learning tasks are intentionally embedded. The exact current state belongs in PROGRESS.md; check off completed tasks only after observing evidence.

### Stage 00 — Product scope and repository setup

**Learn:** product problem vs technical implementation, simulation vs SCADA/control; Git/uv/pytest refresher.

**Build:** inspect existing repository and Git status; confirm scope, target user and demo story; initialize or reconcile Python package, lockfile, lint/test setup, configuration and docs; document prerequisites, no secrets, license proposal and safety boundary; create initial CI only after test command works locally. Record changes in decisions/progress.

**Gate:** fresh-clone setup and initial tests are reproducible; README explains intended user, boundaries, demo and planned stages; no claim that a real deployment exists.

**Deliverable:** initial repository, docs, dependency lock and test command. **Next:** Stage 01.

### Stage 01 — Electrical concepts and calculation utilities

**Learn:** feeder, distributor, buses, transformer, line/cable, load, single-line diagram; balanced three-phase basics; kW/kVAr/kVA/kWh/PF, current, voltage drop, losses and nameplate rating; basic protection terminology without operational implementation.

**Build:** draw the campus diagram; write electrical primer in simple English; implement pure typed functions for power, PF, energy, current and simplified loading; test hand-worked examples and invalid inputs; document sign conventions and units.

**Gate:** explain the network from supply to load in your own words. Verify 486 kW at 0.90 PF -> 540 kVA -> 108% of nominal 500 kVA, 15-minute energy calculation, zero/no-load handling, and invalid PF rejection. Tests include aggregation and units; no fabricated simulation results.

**Deliverable:** `docs/electrical-primer.md`, diagram, calculation tests. **Next:** Stage 02.

### Stage 02 — Data model and network configuration

**Learn:** primary/foreign keys, schemas, asset graph, measurement granularity, reference equipment data and data provenance.

**Build:** define Pydantic models and versioned YAML config; model source, buses, transformer connections, cables and six loads; document reference electrical parameters and limits; define telemetry, weather, schedule, events, tariff and report contracts; implement cross-table integrity and connectivity validation; create fixtures.

**Gate:** valid campus graph connects every load to source; invalid IDs, disconnected assets, duplicate definitions and unsupported ratings/units fail with helpful messages. Data dictionary identifies every source and assumption. Do not proceed to power flow with unsupported equipment parameters.

**Deliverable:** config, schema tests, ER diagram/data dictionary. **Next:** Stage 03.

### Stage 03 — Synthetic telemetry generator

**Learn:** time-series seasonality, bounded noise, schedule/weather effects, event injection and reproducibility.

**Build:** implement Section 4.2, seeded profiles, separate truth/observed/events, manifest, Parquet export and CSV preview; create CLI generate/validate; plot profile and distribution sanity checks. Use 30 days first; expand only after validation. Keep generation CPU-friendly.

**Gate:** same seed and configuration produce equivalent records; expected count for clean truth, timestamp cadence, units, derived electrical quantities and event records pass validation. Missing/duplicate records remain detectable. No random network voltage/loss output.

**Deliverable:** synthetic datasets, generator, charts and tests. **Next:** Stage 04.

### Stage 04 — Data engineering and historical analytics

**Learn:** Bronze/Silver/Gold, interval semantics, DuckDB SQL, Parquet, quality flags, aggregation and missing-data treatment.

**Build:** preserve raw data/checksums; normalize valid records in Silver and explicitly quarantine or flag bad ones; create Gold asset/time aggregates and quality reports; expose historical consumption, peak kW, load factor, PF and simplified loading; validate sample CSV imports and asset relationships. Report observation coverage; do not infer zero from missing data. Sum P and Q before deriving site PF/kVA.

**Gate:** one reproducible command generates and processes data; totals match hand-worked fixture and underlying intervals; duplicate/stale/missing records produce documented quality outcomes. One-year test is feasible on the target hardware; record measured performance if tested.

**Deliverable:** ETL CLI, queryable Parquet/DuckDB views, quality report, tests. **Next:** Stage 05.

### Stage 05 — Electrical digital twin

**Learn:** AC power flow, external/slack grid, PQ load, per-unit voltage, transformer equivalent parameters, current and convergence; pandapower network construction and result tables.

**Build:** construct a simple reference network, compare against hand/reference expectations; build configured campus; convert units at simulator boundary; apply selected load snapshot; run power flow; expose convergence, bus voltage, line/transformer loading and loss outputs with source/run IDs. Validate input integrity and power balance within justified tolerances; handle failed solver and unsupported topology explicitly. Start with one interval before batching.

**Gate:** reference and campus cases behave consistently within documented tolerances; changing load changes results as expected; failures return typed errors rather than plausible-looking output. Record the simulator assumptions and model limitations. Compare capacity estimate to detailed results without assuming they must match exactly.

**Deliverable:** deterministic simulation service, test/reference cases and evidence. **Next:** Stage 06.

### Stage 06 — Demand forecasting and anomaly detection

**Learn:** chronological splitting, lagged features, seasonal-naive baseline, multi-horizon forecasts, rolling-origin evaluation, MAE/RMSE, uncertainty and residuals.

**Build:** expand data to one year if feasible; forecast next 24 hours at 15-minute intervals, first using previous-day/week baselines. Use only information available at issue time (including actual historical weather vs weather forecasts where relevant). Add lightweight model if justified. Choose explicit direct or recursive multi-step strategy and avoid future lags. Estimate reactive demand/PF consistently; evaluate forecasts, peak error and uncertainty coverage. Detect missing/stuck measurements with rules; detect abnormal demand via residuals/thresholds. Use separate ground truth only for evaluation.

**Gate:** publish real holdout results against baseline and uncertainty method, not invented improvement. Tests cover time leakage and out-of-order inputs. Report precision/recall on labelled synthetic events and false positives; document domain shift for real public load datasets.

**Deliverable:** reproducible forecast/anomaly services, model card, metrics and examples. **Next:** Stage 07.

### Stage 07 — What-if scenarios and financial analysis

**Learn:** time-of-use tariffs, demand vs energy charges, flexible vs essential load, peak shifting vs reduced consumption, constrained comparison.

**Build:** compare a baseline and one or more hypothetical eligible schedule changes. Conserve energy for pure rescheduling; enforce allowed time windows and min/max demand; calculate every affected time interval, including the new peak. Run power flow and verify configurable network constraints; return infeasible/unknown when data or model is inadequate. Calculate energy cost using explicit fictional tariff windows and consistent currency; add demand charges only when a verified billing model exists. Provide baseline, delta, constraint results and assumptions.

**Gate:** feasible and infeasible test cases; hand-checked cost and energy calculations; simulation failures and shifted peak violations are surfaced. Do not claim savings beyond the modelled tariff/energy assumptions.

**Deliverable:** scenario and tariff engines, test cases, before/after evidence. **Next:** Stage 08.

### Stage 08 — API and interactive website (no AI required)

**Learn:** API schemas, React/TypeScript state, network graph visualization, chart design, accessibility, error handling.

**Build:** typed FastAPI endpoints, React/Vite dashboard, the screen workflows in Section 6; fixtures/static demo mode; show data quality, units, source, forecast uncertainty and simulated status; add input validation and responsive layouts; avoid secrets in frontend. A visitor must be able to explore data and simulate a precomputed or server-run example without an LLM.

**Gate:** user can manually inspect an asset and compare a scenario; loading/error/empty states are usable; API contracts and key UI flows tested; static demo clearly distinguishes replayed results from live calculations.

**Deliverable:** web app, API, manual demo workflow. **Next:** Stage 09.

### Stage 09 — MCP analytical tools

**Learn:** MCP host/client/server, tools/resources, schema, transport, discovery, permissions and untrusted output.

**Build:** implement Section 7 using existing domain services. Validate inputs, IDs, bounds, time ranges, provenance, errors and authorization. Start with local transport and one compatible client; consider remote transport only after reviewing authentication and security requirements. Add tool-level unit and integration tests, timeout/error behavior, and usage examples.

**Gate:** tools are discoverable and return the same facts as the API/domain services. Invalid and unauthorized requests are denied; no unrestricted SQL, shell, external control or infrastructure access. A tool call produces traceable source/run IDs.

**Deliverable:** tested MCP server, tool catalog and client demo. **Next:** Stage 10.

### Stage 10 — Stateful investigation copilot

**Learn:** LangGraph state, nodes, routing, checkpoints, interrupts, retries, human-in-the-loop, structured output and prompt injection.

**Build:** implement Section 8; retrieval, diagnosis, simulations, deterministic verification and report generation; bound retries and graph recursion; use idempotency for writes, persistent checkpoints and human review; handle cancellations and unavailable model; add copilot UI with progress, evidence, approval/rejection and tool trace. Fake-model tests must not require an API key.

**Gate:** end-to-end investigation of fictional evening peak succeeds using verified facts. Missing data, contradictory evidence, tool failure and non-convergence lead to safe, explainable outcomes. Checkpoint resume works without duplicate writes. Approval affects only report metadata.

**Deliverable:** copilot, typed investigation workflow, audit and failure-recovery tests. **Next:** Stage 11.

### Stage 11 — Evaluation, reliability and security

**Learn:** test oracles, golden data, controlled experiments, trace context, regression testing, latency percentiles and cost accounting.

**Build:** create evaluation cases and expected outcomes before running them; measure the metrics in Section 9; instrument trace IDs, timing, errors and safe structured logs; redact secrets/data; test malformed inputs, untrusted text and unauthorized tool requests; keep deterministic CI gates separate from optional live-model evaluations. Reproduce failures and document fixes.

**Gate:** published report contains actual metrics, methodology, representative successes and failures; no unsupported accuracy/savings statements. Security and failure-recovery tests pass for defined cases; limitations remain documented.

**Deliverable:** evaluation harness, benchmark report, traces and CI checks. **Next:** Stage 12.

### Stage 12 — Deployment and public release

**Learn:** Docker/uv release workflow, static vs hosted backend, CI/CD, OSS licensing and technical storytelling.

**Build:** prepare reproducible install/local demo, optional containerized backend, and static GitHub Pages demo; document separate API hosting if used; verify fresh-clone instructions, dependencies, tests and assets. Add architecture diagram, sample data, screenshots, model/evaluation cards, MCP guide, security/disclaimer and licensing notices. Record a 2–4 minute demo and update portfolio with measured evidence. Tag a release only after authorization and validation.

**Gate:** new user can run or view demo; documentation matches implementation; CI and evaluation results are accurate; no secrets or unauthorized data in release; all required attribution/license obligations reviewed. Release remains simulation-only prototype.

**Deliverable:** public-ready GridOps v1.0 candidate, docs, demonstration and case study. **Next:** optional Stage 13.

### Stage 13 — Optional discovery and pilot planning

**Learn:** industrial energy workflows, data onboarding, customer discovery, security and applicable commercial requirements.

**Build:** interview willing facility/maintenance engineers about recurring investigations, available exports, pain points and current tools; show demo; choose one narrow CSV-based advisory use case; define pilot consent, data minimization, retention, review and success criteria; validate tariff rules and equipment parameters with appropriate experts. Establish whether value is real before building integrations.

**Gate:** documented feedback and go/no-go decision; any authorized pilot has security, legal/contractual and qualified engineering review appropriate to deployment. No claim of customer success before actual outcomes. No connection to live control.

**Deliverable:** discovery report, optional pilot specification and prioritized next-release backlog.

---

## 6. Website information architecture and user experience

The visual centerpiece is the interactive single-line network, not a chat window. Use clean industrial design, restrained color, accessible status indicators, legible units, and clear evidence/provenance. Use text labels alongside color. Support desktop and responsive smaller screens.

| Screen | Essential elements / workflow |
| --- | --- |
| Overview | Site/time selector, active demand (kW), energy (kWh), forecast peak and risk count; network overview; alert list; observation freshness and coverage |
| Network explorer | Interactive source/bus/transformer/load graph; select asset, show rating and connections, charts, history, forecast and simulator outputs; separate measured vs predicted vs simulated |
| Forecasts | Horizon, observed history, baseline/model line, uncertainty bands if available, peak markers and model/version information |
| Simulator | Select hypothetical scenario or bounded load schedule inputs; run simulation, see convergence, voltage/loading/loss comparisons, constraints and infeasible cases |
| Energy economics | Tariff assumptions, time-of-use breakdown, scenario cost delta, energy moved vs saved, explicit limitations |
| Incidents | Status, severity/risk label, time, affected asset, evidence, data quality, reviewer notes and history |
| AI copilot | Investigation input, task progress, tool evidence, verified numbers, alternatives, report draft, approval/rejection (application only) |
| Run trace/evaluation | Tool names, timings, errors, model/provider metadata, run ID, evaluation case and cost where measured; redact sensitive content |
| Data management | Sample download/upload, schema/quality summary, provenance and configuration validation; no unsupported file ingestion |

MVP user flow: overview -> select T1 -> inspect forecast -> compare a hypothetical scenario -> open evidence/report. Agent workflow is added after the manual flow works. A geographic map is optional later; do not present invented real power infrastructure. For static demo, precompute scenario examples and trace replay, label them clearly, disable server-only controls or explain the limitation.

Suggested API resource families (finalize schema during Stage 08): assets, topology, telemetry/aggregates, forecasts, incidents, simulation runs, scenario comparisons, tariff estimates, investigations, reviews and trace summaries. Use stable IDs, pagination/time bounds, typed success and error responses, ISO timestamps, version fields and units. Read endpoints must not implicitly execute costly jobs. Limit expensive simulation requests, distinguish async status if introduced, and never expose arbitrary backend commands.

---

## 7. MCP interface specification

Tools wrap tested domain services. Final input/output JSON Schemas are implementation deliverables, not free-form prompts. Each response should include status, units, source/data version, relevant time window, assumptions and warnings; simulations include run ID and convergence. Errors are typed and never disguised as data.

| Tool | Inputs (illustrative) | Outputs / constraints |
| --- | --- | --- |
| `get_asset_details` | asset_id | rating, topology references, metadata; read-only |
| `get_historical_load` | asset_id, start/end, resolution | bounded history, units, coverage and provenance |
| `forecast_demand` | asset_id, issue_time, horizon | model version, forecast series, uncertainty if available; bounded horizon |
| `detect_anomalies` | asset_id, time window | anomaly evidence and quality flags, not guaranteed faults |
| `run_powerflow` | scenario/snapshot ID, permitted inputs | convergence, results, model/input version; fictional network only |
| `compare_scenarios` | baseline ID, candidate IDs or validated schedule inputs | feasible/infeasible/unknown, numerical comparisons, constraint results |
| `estimate_energy_cost` | scenario ID, tariff version | modelled energy/cost, currency, assumptions |
| `get_maintenance_history` | asset_id, time window | bounded records with source IDs; text is untrusted |
| `draft_incident_report` | verified evidence references and typed findings | optional internal report-draft service; application record only, idempotent if persisted |

Do not expose arbitrary SQL, filesystem paths, shell execution, web requests or physical controls. Use allowlists, argument bounds, caller authorization where applicable, resource limits and timeouts. Separate read-only calls, simulations that consume compute and application writes. An LLM instruction cannot grant a permission. External clients are only supported after actual compatibility tests; don't promise universal client support.

---

## 8. Agent workflow and correctness contract

### 8.1 State and graph

Proposed investigation state: `investigation_id`, request, resolved asset/time scope, authorization context, data/source versions, evidence refs, forecast results, candidate scenarios, verified results, errors/warnings, report draft, review status, retry counts and trace/run IDs. Store IDs and bounded summaries rather than entire large datasets or secrets in checkpoint state.

```text
Start -> Resolve scope
       -> Insufficient/ambiguous? -> Clarify or report missing evidence
       -> Retrieve asset, history, forecast, quality and maintenance
       -> Diagnose contributing loads with evidence
       -> Need scenario? -> Generate permitted hypothetical candidates
                         -> Simulate and calculate cost
       -> Verify (deterministic checks)
          -> Failed/missing/infeasible? -> bounded retry or explain limitation
       -> Draft structured report
       -> Human review interrupt
       -> Record approve/reject (report only)
       -> End
```

The model may select and explain a bounded investigation. It does not determine mathematical truth, overwrite raw measurements, bypass checks, or control equipment. The graph can use deterministic routing where LLM involvement adds no value. Begin with a single workflow, not many communicating agents.

### 8.2 Verification and report contract

A report includes: asset/time, question, status (supported / insufficient evidence / failed), source IDs and versions, forecast and uncertainty, contributing measurements, simulated alternatives and convergence/constraint checks, cost assumptions, limitations and review status. Numerical claims must match returned verified data. Reject claims without supporting evidence; mark uncertainty rather than filling gaps. Evidence retrieval cannot leak private records or hidden test labels.

Apply bounded retries only to transient errors. Never retry an authorization denial by changing credentials or parameters to bypass it. A failed simulation is not a feasible scenario. Checkpoints and idempotency keys must prevent duplicate report writes. Support cancellation and resume; a reviewer can reject a report without causing physical effects. Record which tests verify each behavior.

Use mock/fake LLM responses for deterministic CI and optional real-model tests with explicit provider configuration, budget and consent. Model credentials belong only in server environment/configuration. Avoid logging prompts that contain sensitive uploaded content.

---

## 9. Evaluation, security, and engineering standards

### 9.1 Test strategy

| Layer | Test examples |
| --- | --- |
| Unit | Power/energy equations, invalid PF, aggregation, tariff windows, schema validation, deterministic profiles |
| Data integration | Bronze/Silver/Gold reconciliation, missing/duplicate/stuck readings, asset references, timezones |
| Electrical | reference model, power balance, expected directional behavior, non-convergence and invalid topology |
| Forecast | chronological evaluation, feature availability, baseline comparison, uncertainty and peak error |
| Scenarios | rescheduled energy conservation, future peak, load/window bounds, infeasible/failed results |
| API/MCP | typed inputs/outputs, bounded queries, permissions, error responses, equality with service results |
| Agent | correct evidence, tool selection, bad data, injection resistance, bounded retry, checkpoint resume, idempotency, review only |
| UI | main user path, keyboard/accessibility checks, mobile layout, empty/error states, static replay labels |
| Release | fresh checkout, lockfile, documented demo and secrets/attribution review |

Use small fixtures in CI; larger benchmark runs should be opt-in and reproducible. Define expected outputs, tolerances and failure behavior before evaluation. Record test commands and observed results in PROGRESS.md. Do not substitute mocked success for a real simulation result; label mocks explicitly.

### 9.2 Metrics and evaluation scenarios

| Capability | Metric / evidence |
| --- | --- |
| Forecast | MAE, RMSE, peak error and coverage where uncertainty intervals are used; compare to seasonal-naive and disclose horizon/split |
| Anomaly | precision, recall, false positives and missed events on held-out labelled cases |
| Simulation | reference-case deviations, convergence and power balance; justified tolerances |
| Scenario | feasibility classification, numerical accuracy, constraint check correctness |
| Agent | task success, tool/argument correctness, evidence grounding, numerical claim correctness, abstention and recovery success |
| Security | denied unauthorized calls; prompt-injection and sensitive-output test outcomes for defined cases |
| Reliability/cost | p50/p95 latency, tool errors, actual provider cost per completed task when available; sample size/configuration |
| User value | measured time/effort or useful feedback from consenting users; do not extrapolate from synthetic data |

Golden cases: normal load; approaching/exceeding rating; low PF; missing/stuck measurement; conflicting maintenance text; infeasible rescheduling; solver failure; unavailable forecast; invalid asset/time request; untrusted instructions requesting unauthorized access; interrupted/resumed workflow. Evaluate deterministic outputs against independent expected data. Include negative cases; the correct answer may be insufficient evidence. Report failure analysis and limits, not just aggregate percentages.

### 9.3 Operational boundaries

- Validate at every untrusted boundary (files, API, MCP, model output). Restrict size, query windows, allowed IDs and file types; avoid path traversal and arbitrary query execution.
- Treat documents and tool-returned text as evidence, not instructions. Never let prompt injection change authorization. Use separate identities/permissions for multi-user deployment if added.
- Keep logs/traces useful but redact secrets, confidential data and identifiers where appropriate. Never send customer data to a model provider without authorization and agreed handling.
- Record source kind: `synthetic`, `observed`, `forecast`, `simulated`, or another documented type. Do not present source types interchangeably.
- Never assume a simulated result is a safe real-world operating decision. Document the limits of balanced steady-state models and equipment assumptions.
- No destructive Git/filesystem actions, secret exposure, paid resources, publication or commercial deployment without authorization.

---

## 10. Release strategy, licensing, and market validation

### 10.1 Milestone releases

| Target milestone | Stages | What reviewers can see |
| --- | --- | --- |
| v0.1 — data foundation | 00–04 | Electrical primer, reproducible dataset, analytics and quality checks |
| v0.2 — simulation & analytics | 05–07 | Power-flow model, forecast evaluation, scenario and cost calculations |
| v0.3 — operations dashboard | 08 | Manual user flow, visual network, data and simulator |
| v0.4 — integrated agent | 09–10 | MCP tools, stateful investigation, evidence and review |
| v1.0 — validated public prototype | 11–12 | Benchmarks, failure tests, installation, documentation, demo and public-ready release |
| Post-v1 | 13 | Feedback-led authorized advisory pilot planning |

Version labels are proposed, not release claims. Set dates only after current repository state and available time are known. Deliver a usable increment at every gate; do not wait for v1 to show progress.

### 10.2 Licensing and real deployments

Recommended starting proposal: Apache-2.0 for original software (subject to owner's approval), separate licenses/attribution for datasets and dependencies, third-party notices and clear simulation disclaimer. Preserve upstream notices and verify actual license terms/version before redistributing assets or code. Synthetic data license is a separate choice. Public availability does not imply commercial reuse permission. GridOps is a working name, not verified trademark clearance. The initial software neither transmits/distributes/trades electricity nor controls real equipment; real deployments and advisory claims need case-specific legal, contractual, cybersecurity and qualified engineering review. Do not make a blanket regulatory or safety guarantee.

### 10.3 Market and portfolio story

Position first as an open-source energy investigation and simulation toolkit for industrial electrical/facility engineers, not an autonomous utility control platform. Interview willing users before building expensive integrations. Ask: Which recurring investigation is slow? What exports are available? Which evidence is needed to approve a report? What makes a tool trustworthy? Prefer one validated workflow (e.g., predicted high-loading investigation or tariff-based exception review) over a broad generic assistant.

Portfolio case study should demonstrate the problem, domain model, data pipeline, baseline results, simulation validation, tool contracts, agent state/recovery, safety choices and real metrics. Record a short walkthrough and include reproducible commands. Never advertise speculative savings or fabricated adoption. An interviewer should see what the developer understood, designed, tested and learned, not simply which frameworks were installed.

---

## 11. How to work with a coding agent throughout the project

1. Read AGENTS.md, PLAN.md, PROGRESS.md and DECISIONS.md at session start; inspect repository and Git status. Choose the current stage and one small task.
2. For a learning question, explain in plain English with a small example and relate it to GridOps. No coding unless requested or necessary for the agreed learning exercise.
3. If a prompt is unclear, resolve it using the current plan and code. State safe reversible assumptions; ask focused clarification only when a material decision is genuinely unresolved. Challenge wrong electrical premises respectfully and explain the correction.
4. Propose implementation and acceptance checks; modify the smallest relevant code. Add tests and run them. Keep code and docs consistent.
5. Summarize real results, limitations, changes and next action. Update PROGRESS.md; record approved material decisions in DECISIONS.md, and revise PLAN.md when scope changes. Do not automatically commit, publish or alter unrelated work.
6. If a new idea emerges, record it as deferred or proposed. Evaluate its user value, stage dependency, cost and safety before changing the roadmap. A better idea may replace the plan with explicit agreement.

Example session prompt:

> Read AGENTS.md, PLAN.md, PROGRESS.md and DECISIONS.md, inspect the repository, and identify the current GridOps stage. Work only on the next incomplete task. First explain what we are building, any electrical concepts I need, and the proposed acceptance checks. If my request conflicts with the scope or contains a false assumption, explain and propose a correction. Then implement the agreed task, run tests, report actual results and update progress. Do not advance to a later stage without satisfying the current gate.

### Starting reference library

Use official documentation and selected learning resources relevant to each stage; check current package APIs and applicable terms before implementation.

- pandapower: https://pandapower.readthedocs.io/en/stable/ and https://www.pandapower.org/start/
- UCI load diagrams: https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014
- Building Data Genome 2: https://github.com/buds-lab/building-data-genome-project-2
- India Climate & Energy Dashboard: https://iced.niti.gov.in/
- DuckDB: https://duckdb.org/docs/ ; Polars: https://docs.pola.rs/
- FastAPI: https://fastapi.tiangolo.com/ ; React: https://react.dev/
- MCP: https://modelcontextprotocol.io/ ; LangGraph: https://docs.langchain.com/oss/python/langgraph/overview
- OpenTelemetry: https://opentelemetry.io/docs/
- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0

**Immediate next action:** inspect or initialize the actual repository, confirm Stage 00 and the initial assumptions, then proceed to the electrical primer and reference calculations. Do not generate the whole application in one coding-agent session.
