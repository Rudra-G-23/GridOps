# DECISIONS.md — Architecture and scope decision log

Purpose: prevent scope drift and repeated debates, preserve the reasons behind choices, and allow deliberate revisions. This log is not proof of implementation. Proposed items become accepted only after project-owner agreement. Never rewrite accepted history silently; supersede it with a new dated entry when it changes.

## Decision status

- **Proposed:** a recommended starting point; not yet approved.
- **Accepted:** explicitly agreed design or scope constraint.
- **Superseded:** replaced by a linked later decision.
- **Rejected / deferred:** considered but not selected, with rationale.

## Initial decisions to review

| ID | Decision | Status | Rationale / review trigger |
| --- | --- | --- | --- |
| D-001 | Start with a fictional industrial campus, not a real national grid. | Proposed | Reproducible, accessible scope; real feeder data and permissions are unavailable. Revisit if an authorized pilot provides suitable data. |
| D-002 | Simulation/advisory only; never operate electrical assets. | Accepted boundary for this plan | Prevent unsafe claims and physical actions. Real control is explicitly out of this project's scope. |
| D-003 | Initial balanced three-phase steady-state network; 11 kV supply, three nominal 500 kVA transformers, six load groups. | Proposed | Small enough to understand and test. Equipment impedance, ratings and tolerances need documented reference parameters. |
| D-004 | Separate deterministic analytical services from LLM orchestration. | Proposed | Calculations and constraints remain verifiable; LLM coordinates and explains rather than inventing numbers. |
| D-005 | Start local: uv, Python, Pydantic, Polars, Parquet, DuckDB; SQLite for application state where required. | Proposed | Fits WSL2 and 8 GB RAM. PostgreSQL or additional infrastructure only with a concrete multi-user or performance need. |
| D-006 | Use pandapower for AC power flow; build a reference case before campus model. | Proposed | Physical consistency and accessible Python API. Verify selected library version, license and model assumptions. |
| D-007 | Baseline first; add a small LightGBM or comparable model only when justified. | Proposed | Demonstrates measurable improvement without unnecessary GPU costs. |
| D-008 | FastAPI and React/Vite with a static demo option. | Proposed | Clear service boundary and GitHub Pages compatibility for static frontend only. Live APIs require separate hosting. |
| D-009 | MCP exposes bounded analytical tools; LangGraph manages investigation state and approvals. | Proposed | Interoperable integration and durable workflows; do not add orchestration before services are tested. |
| D-010 | Apache-2.0 for original code, separately licensed data and third-party notices. | Proposed | Permissive OSS with contributor patent provisions; verify dependency/data terms and owner's business model before publishing. |
| D-011 | GridOps is a provisional working name. | Proposed | Trademark/domain availability has not been checked; do not imply uniqueness or clearance. |
| D-012 | Use fictional tariff schedules initially, not claims about local utility tariffs. | Proposed | Keeps financial examples verifiable; customer tariff rules must be validated separately. |
| D-013 | No required paid APIs, GPUs, Kafka, Kubernetes or heavy observability cluster in early stages. | Proposed | Avoids overengineering and resource constraints; reconsider only with measured need and approval. |
| D-014 | Do not infer actual transformer-level data/topology from public regional demand data. | Accepted boundary for this plan | Source granularity and physical topology must be respected. Public profiles can benchmark forecasting, not prove a real campus network. |

## How to decide a change

1. State the new requirement and which existing decision or acceptance gate it affects.
2. Explain the smallest reasonable alternative, consequences, costs and safety/data implications.
3. For a material change, obtain owner agreement before implementation. A clearly stated reversible assumption can be used for low-risk details.
4. Add the decision below, update the relevant part of PLAN.md, and note implementation status in PROGRESS.md. Preserve prior decisions and link any superseded IDs.

## Decision entry template

### D-XXX — Short decision title

- **Date:** YYYY-MM-DD
- **Status:** Proposed / Accepted / Rejected / Deferred / Superseded
- **Context:** What problem or evidence triggered the decision?
- **Options considered:** A, B, C
- **Decision:** What will we do?
- **Rationale:** Why is this the simplest defensible choice?
- **Trade-offs / risks:** What does this introduce or leave unresolved?
- **Affected stages / files:**
- **Acceptance evidence:** Tests, measurements, documentation or explicit agreement.
- **Supersedes / related IDs:**
- **Revisit when:** A specific condition, not an arbitrary promise.

## Deferred ideas

These are possibilities, not current tasks. Evaluate individually after the core release is verified: real authorized CSV pilot; richer network geography; multi-site/multi-tenant access; additional real-data connectors; advanced constrained scheduling; demand-charge analysis tied to verified tariff rules; unbalanced network modelling; streaming telemetry; hosted observability. Live electrical switching/control, protection automation and unsafe operational advice remain out of scope.
