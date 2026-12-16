AI/ML Gap Audit and Planning Report

Cascade • Schemas • Known AI defects • Prioritised gap list

Audit date: 05 November 2026 | Scope: AI/ML engineer-owned work and cross-team handoffs

# 1. Executive summary

The AI layer has a runnable scoring → optional summarisation → next-best-action → outreach cascade, with deterministic fallbacks and published sample contracts. This audit identifies important gaps between that implementation and an integration-ready, reliable workflow. The highest priorities are preserving contact suppression through the entire cascade, connecting summary outputs to downstream decisions and persistence, and preventing unsupported dates or owners from becoming trusted CRM tasks.

Recommendation: treat this as a gap and planning baseline, not production sign-off. Resolve and retest the high-priority gaps; agree integration contracts and run real-user and live-provider evaluations before approving release.

# 2. Scope, method and evidence limits

Reviewed the current AI agent, scoring, recommendation, summarisation, LLM client, Pydantic schemas, repository, exported contracts, tests and earlier Milestone 4 defect register. Ran one local no-provider cascade probe. The preceding Milestone 4 run recorded 96 passing tests; this audit did not independently rerun the full suite. No live LLM, PostgreSQL, CRM, production dataset or end-user UAT was exercised here.

Severity below is a proposed planning priority, not a measured failure rate. Confirm product policy and acceptance thresholds with stakeholders.

# 3. Cascade review

| Stage            | Current behavior                                                                      | Audit observation                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Load             | Validates lead/context and checks matching IDs.                                       | Useful boundary; numeric and temporal constraints are incomplete.                                    |
| Score            | Computes four subscores, weighted score, band and probability; saves score.           | Current tuned metrics are based on synthetic data; NBA computes the score again.                     |
| Summarise        | Optional transcript is parsed and summarised.                                         | Result is returned in state, but is not consumed by NBA or saved by the agent.                       |
| Recommend        | Builds priority, timing, cadence, content and suppression flags; saves NBA.           | Quiet hours are warnings; suppression is not carried into the database row or respected by outreach. |
| Outreach         | LLM generates copy when available; otherwise deterministic template.                  | Still generates a draft for suppressed recommendations; generated copy is not robustly validated.    |
| Persist / return | Score and NBA are written during their nodes; final node sets a completion timestamp. | Not an atomic workflow; summary and outreach are not persisted by this agent.                        |

Probe evidence: a single local run produced the trace load_lead → score_lead → summarise → next_best_action → compose_outreach → persist. It used heuristic summary and template outreach, generated two action items, and left one score, one NBA and zero summaries in the in-memory repository. This demonstrates the tested path only, not real CRM write-back.

# 4. Prioritised gap list

## G-01 | P0 | Contact suppression not end-to-end

Evidence / risk: NBA sets suppress for DNC/frequency, but node_outreach still generates a draft; Postgres save_nba omits suppress and suppress_reason. Consumers may lose the restriction.

Proposed action: Enforce suppression at orchestration and consumer boundary; persist/expose reason; agree whether draft creation is allowed.

AI/ML owner and collaborators: AI/ML engineer; Backend / QA

## G-02 | P0 | Summary disconnected from cascade

Evidence / risk: node_summarise sets state.summary; node_nba reads lead/context only, and agent does not call save_summary.

Proposed action: Define approved summary-to-NBA mapping; wire and persist explicitly with tests and traceable provenance.

AI/ML owner and collaborators: AI/ML engineer; Backend / CRM

## G-03 | P1 | Quiet hours / frequency planning

Evidence / risk: Quiet hours produce a risk flag rather than enforcement; cadence is built independently of the 14-day cap. History filtering includes future-dated records.

Proposed action: Agree policy, validate timestamps, enforce eligible send times and rolling cap for every proposed touch; test timezones and boundaries.

AI/ML owner and collaborators: AI/ML engineer; Backend / QA

## G-04 | P1 | Schema validation and identity

Evidence / risk: LeadFeatures accepts unrestricted numeric ranges; priority_score, confidence and talk ratio lack range constraints; direct recommend does not check matching IDs.

Proposed action: Add bounded, finite numeric and ID validation and explicit timestamp conventions; test malformed, missing and extreme inputs.

AI/ML owner and collaborators: AI/ML engineer; Backend

## G-05 | P1 | Owner and date extraction

Evidence / risk: Heuristic infers speaker roles and supplies a default due date when no date is found. Ambiguous owner and relative-date resolution can be misleading.

Proposed action: Preserve unknown dates/owners, distinguish inferred from explicit, and require review for low-confidence actions; test multilingual, multi-speaker and date edge cases.

AI/ML owner and collaborators: AI/ML engineer; QA / CRM

## G-06 | P1 | Durability and data consistency

Evidence / risk: No database URL or failed Postgres initialization uses memory; agent writes score and NBA separately. Summary upsert updates only a subset of columns and replaces action items.

Proposed action: Expose storage mode and fail policy; define transactional/idempotent persistence and safe upsert semantics with backend; integration-test against Postgres.

AI/ML owner and collaborators: AI/ML engineer; Backend / DB

## G-07 | P1 | LLM output safety and resilience

Evidence / risk: Outreach accepts arbitrary JSON fields; malformed JSON structure can trigger unexpected errors; prompt rules are not output validation.

Proposed action: Validate JSON against strict schemas; bound content, verify claims, handle malformed types, and add prompt-injection and fallback tests.

AI/ML owner and collaborators: AI/ML engineer; QA / Security

## G-08 | P1 | Real-world model and summary quality

Evidence / risk: Scoring metrics were obtained using generated data; confidence is a completeness/signal heuristic, not measured probability. Human UAT satisfaction is not captured.

Proposed action: Evaluate on representative consented, labeled holdout data; measure calibration, subgroup performance and extraction accuracy; complete UAT.

AI/ML owner and collaborators: AI/ML engineer; QA / domain SMEs

## G-09 | P1 | End-to-end latency not demonstrated

Evidence / risk: Prior local benchmarks cover offline AI paths, not a live provider or complete network/persistence path. Each LLM call has its own deadline; HTTP phase timeouts alone do not prove a strict wall-clock bound.

Proposed action: Measure live provider and full workflow p50/p95/p99 and outage behavior; implement and verify a true shared end-to-end deadline.

AI/ML owner and collaborators: AI/ML engineer; Backend / QA

## G-10 | P2 | Contract versioning and integration proof

Evidence / risk: Four sample payloads and stability tests exist, but samples are not proof of compatibility with deployed consumers. Storage and API representations differ.

Proposed action: Agree canonical versioned contracts, ownership, compatibility policy and consumer-driven integration tests.

AI/ML owner and collaborators: AI/ML engineer; Frontend / Backend / CRM

## G-11 | P2 | Traceability and monitoring

Evidence / risk: Agent returns node names and some errors, but no complete durable provenance, decision audit or production quality dashboard was verified.

Proposed action: Define run IDs, versions, safe telemetry, fallback counters and quality/drift alerts; exclude sensitive transcript data from logs.

AI/ML owner and collaborators: AI/ML engineer; Backend / Ops

## G-12 | P2 | Privacy and external data handling

Evidence / risk: Transcript and prospect fields can be sent to the LLM provider; repository alone does not establish consent, retention or access controls.

Proposed action: Agree approved data classification, minimisation, redaction and provider handling before live use; test controls at handoff.

AI/ML owner and collaborators: AI/ML engineer; Security / Backend

# 5. Schema and interface review

| Contract / source                | What exists                                                                          | Gap to resolve                                                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| LeadFeatures / LeadContext       | Pydantic models forbid extra fields; agent compares lead IDs.                        | Validate ranges, local_hour, history chronology, nonempty IDs and timezone semantics.                                        |
| LeadScore / NextBestAction       | Typed score, explanation, cadence and suppression fields.                            | Bound numeric fields and verify consistent score reuse; preserve suppression through storage and consumers.                  |
| ConversationSummary / ActionItem | Structured owner, owner_side, due date, quote and engine fields.                     | Track explicit vs inferred provenance; validate ranges; avoid implying heuristic confidence is calibrated.                   |
| Exported JSON contracts          | Four sample contract artefacts and eight stability tests in tests/test_contracts.py. | Agree canonical schema/version with consumers and verify live integration; samples are not a complete operational guarantee. |

# 6. Known defects and status

| ID      | Earlier recorded defect                             | Current audit assessment                                                                                                                                   |
| ------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D-M4-01 | Retry loop could greatly exceed latency budget.     | Earlier report records a 4-second per-call deadline fix and regression tests. Revalidate true wall-clock behavior and end-to-end chain; G-09 remains open. |
| D-M4-02 | Initial 6-second deadline exceeded 5-second target. | Earlier report records reduction to 4 seconds. This is not a live-provider end-to-end performance result.                                                  |
| D-M4-03 | Contract tests depended on the machine clock.       | Earlier report records a pinned reference date. Confirm during normal regression; no new failure established in this audit.                                |

Correction to earlier Milestone 4 language: a validated payload shape or an available save helper does not establish that the agent wrote CRM records. Similarly, quiet-hour warning logic and offline timing do not establish enforced send-time policy or live end-to-end latency.

# 7. Recommended solutions and verification

The following are proposed solutions, not completed fixes. Agree the cross-team decisions before implementation.

## G-01 — Enforce suppression

Solution: At the start of node_outreach, check nba.suppress and return a clearly marked non-sendable result without making an LLM call. Add suppress and suppress_reason to the persisted recommendation and canonical consumer contract. Backend must independently enforce the same flag immediately before any send; decide together whether a non-sendable draft is permitted.

Verification: Test DNC and frequency-cap cases through the agent, persistence and consumer boundary; assert no provider call and no executable send. Test schema migration and legacy records.

## G-02 — Connect and store summaries

Solution: Introduce an explicit, versioned mapping from approved summary fields to recommendation inputs. Pass that mapped context into node_nba; do not let raw LLM output override safety rules. Add an explicit persistence setting and save the summary and action items when enabled, returning the write outcome.

Verification: Use the same lead with and without a relevant transcript and assert only agreed fields affect NBA. Verify summary and action items survive a repository round-trip; test no-transcript and persistence-disabled paths.

## G-03 — Enforce scheduling guardrails

Solution: Validate history timestamps and use a bounded look-back window. Compute each planned touch against existing and already-planned contacts under the agreed rolling cap. Represent eligible send times with timezone-aware timestamps; if a time cannot be guaranteed, mark the recommendation as requiring scheduler validation.

Verification: Test future events, boundary timestamps, daylight-saving changes, missing timezones, quiet-hour edges and multiple planned touches. Backend and QA verify actual send-time enforcement.

## G-04 — Strengthen contracts

Solution: Add Pydantic validators for nonempty IDs, finite and nonnegative counts, bounded ratios and scores, valid hours and consistent lead IDs at each public entry point. Specify missing-value semantics and timezone policy; version any breaking contract changes.

Verification: Add positive, negative, boundary, NaN/infinity and ID-mismatch tests. Run existing contract and regression tests and verify consumer compatibility before release.

## G-05 — Make action extraction reviewable

Solution: Return null for absent or unparseable due dates instead of silently inventing one; keep a separately labelled suggested date if the product needs a default. Add evidence and explicit/inferred provenance for owner and due date; keep uncertain owners unassigned and route uncertain tasks to review.

Verification: Create a labeled set of multi-speaker transcripts covering unknown owners, ambiguous dates and relative dates. Measure owner/date accuracy and confirm unreviewed inferred tasks are not automatically treated as facts.

## G-06 — Make persistence reliable

Solution: Make storage mode and degraded status explicit in the response and logs. Agree a production fail-closed policy; implement idempotent run identifiers and transactional writes where supported. Update all intended summary fields on conflict and preserve action item state instead of deleting it blindly.

Verification: Use a real test PostgreSQL instance to test retries, duplicate requests, rollback, partial failures, summary updates and existing action status. Confirm no successful durable-write claim is returned when only memory was used.

## G-07 — Validate LLM results

Solution: Define strict Pydantic output models for outreach and summaries, validate JSON object types and field lengths, and reject or safely repair malformed content. Apply policy checks to generated claims and separate untrusted transcript or prospect data from instructions. On validation failure use a labelled safe fallback.

Verification: Mock malformed JSON, arrays instead of objects, missing fields, long text, injected instructions and unsupported claims. Assert fallback works and unsafe content is not marked approved.

## G-08 — Validate with real data

Solution: Create consented, representative and time-separated train/validation/test datasets. Evaluate ranking, precision/recall, calibration and subgroup performance for scoring, plus groundedness and owner/date accuracy for summaries. Label heuristic confidence as a signal until empirically calibrated; run UAT with QA.

Verification: Document dataset provenance, sample sizes, agreed thresholds and confidence intervals. Review failure examples with sales SMEs and record UAT results and follow-up defects.

## G-09 — Measure and bound latency

Solution: Propagate one monotonic end-to-end deadline through summary, outreach, retries and persistence, reserving time for fallback. Use a cancellation-capable mechanism that enforces the whole deadline rather than relying only on per-phase HTTP timeouts. Instrument each stage and exercise a live provider under an approved test plan.

Verification: Measure p50/p95/p99 across realistic payloads and concurrency, including slow responses, retry and outage scenarios. Compare the full workflow against an agreed target and report offline and live-provider results separately.

## G-10 — Govern integration contracts

Solution: Publish versioned machine-readable schemas with required fields, enums, nullability, examples and ownership. Map each to the database representation and agree a compatibility and deprecation policy with consumers.

Verification: Run consumer-driven contract tests for score, follow-up, interaction and outreach payloads, including suppression and error paths. Obtain Frontend, Backend and CRM acknowledgements.

## G-11 — Add traceability

Solution: Generate a correlation ID per run and record node outcomes, model and prompt versions, scoring configuration version, fallback reason, storage status and safe latency measurements. Define retention and redact personal data from telemetry.

Verification: Trace a complete success, fallback and failure path without logging raw transcripts or credentials. Check counters, alert thresholds and access controls with Backend and Ops.

## G-12 — Protect sensitive data

Solution: Agree consent, permitted purposes, provider and data residency with the responsible security owners. Minimise and redact inputs before external calls where feasible; specify retention, encryption and access controls at the relevant boundaries.

Verification: Review data-flow diagrams and provider terms; test redaction on representative sensitive inputs. Obtain documented Security and product approval before live transcript processing.

# 8. Proposed delivery plan

| Order                | AI/ML engineer work                                                                            | Collaboration / exit evidence                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 1 — Contain          | Fix G-01 and agree safe suppression behavior; prevent unsafe contact handoffs.                 | Backend confirms enforcement boundary; QA verifies DNC, frequency and storage round-trips.         |
| 2 — Connect          | Address G-02, G-04 and G-06; agree summary usage, write semantics and validation.              | Backend / CRM agree contracts; integration tests prove summary-to-NBA behavior and durable writes. |
| 3 — Improve quality  | Address G-03, G-05 and G-07; add safety, date/owner and output validation.                     | QA and domain SMEs evaluate adversarial, timezone and multi-speaker cases.                         |
| 4 — Validate release | Address G-08–G-12; run representative quality, provider latency, contract and privacy reviews. | QA captures UAT; Frontend/Backend verify interfaces; Security approves data handling.              |

The order is proposed, not a commitment to dates. Estimate effort after agreeing policy, data access and dependencies. Record owners, due dates and status in the team tracker.

# 9. Acceptance criteria and open decisions

- No DNC or cap-suppressed action is sent or surfaced as executable; suppression and reason survive every agreed interface and storage round-trip.
- A transcript produces a persisted, reviewable summary when persistence is requested, and its influence on NBA is explicit, tested and traceable.
- Unknown or inferred action owners/dates are clearly labelled; stakeholders approve the human-review policy.
- All schema, regression and cross-team contract tests pass; live-provider error and full-path latency targets are agreed and measured.
- Representative holdout and UAT results meet agreed quality thresholds; privacy and release owners approve data handling.

Decisions needed: may a suppressed contact have a non-sendable draft? Which summary signals may change priority? What are acceptable precision/recall, calibration and latency targets? Should production fail closed when storage is unavailable? Who approves inferred CRM tasks?

# 10. Evidence index

- sales_intel/ai/agents/lead_agent.py — cascade, state and node behavior
- sales_intel/schemas.py — Pydantic input and output models
- sales_intel/ai/nba/engine.py; sales_intel/config.py — guardrails and timing
- sales_intel/ai/summarization/engine.py — attribution, dates and summary processing
- sales_intel/ai/llm/client.py; sales_intel/ai/prompts/registry.py — provider calls and prompts
- sales_intel/db/repository.py — persistence and fallback behavior
- data/artifacts/contracts/ and tests/test_contracts.py — payload examples and stability checks
- Milestone_4_Test_Report.docx and scripts/make_milestone4_report.py — previously recorded test and defect status