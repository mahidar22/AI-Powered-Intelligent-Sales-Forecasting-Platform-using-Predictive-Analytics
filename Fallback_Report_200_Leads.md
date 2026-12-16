# Integration and Failure Handling — Bulk Fallback Report

**Report date:** 05 November 2026  
**Scope:** AI/ML engineer — bulk cascade, disabled-provider fallback, and observable output-quality checks  
**Status:** Offline fallback execution completed; Gemini integration and live-outage behavior not verified.

## 1. Objective

Run 200 leads through the lead-intelligence cascade with the configured LLM client disabled; measure processing and fallback-node times; and assess observable fallback output quality. Identify gaps requiring cross-team work.

## 2. Test setup

- **Data:** 200 distinct synthetic leads from `data/sample/leads_labelled.json`; labels removed before processing. 3 sample transcripts were rotated across the leads. These are not 200 unique conversations or production records.
- **Cascade:** local sequential StateGraph shim: load lead → score → summarise → next-best action → outreach → final timestamp. This is LangGraph-style orchestration, not the LangGraph library.
- **Provider:** the local LLM client was explicitly set to `enabled=False`; no provider network calls were made. The code uses an OpenAI-compatible client; **no Gemini-specific integration was identified**. Therefore this checks provider-disabled fallback, not a Gemini outage or Gemini adapter.
- **Persistence:** explicitly forced in-memory repository, not Postgres or CRM. The final `persist` node sets a timestamp; the test does not prove durable full-cascade persistence.
- **Workload:** sequential, single-process test; no warm-up removed. Monotonic `perf_counter` timing; end-to-end cascade includes graph creation and node execution but excludes input preparation and post-run quality checks. Per-node values come from the same instrumented execution. Whole-run wall time includes data preparation and checks.
- **Safety:** no outbound provider requests; no actual user data used.

## 3. Bulk execution results

| Measure | Result |
|---|---:|
| Leads attempted | 200 |
| Cascade outputs completed and schema-validated | 200 |
| Exceptions | 0 |
| Heuristic summary + template outreach | 200 |
| Cascade times below 5,000 ms | 200 / 200 |
| Reported agent error entries | 0 |
| Whole-run wall time | 529.452 ms |

## 4. Fallback timing

| Step | Mean (ms) | P50 (ms) | P95 (ms) | P99 (ms) | Max (ms) |
|---|---:|---:|---:|---:|---:|
| load_lead | 0.033 | 0.023 | 0.073 | 0.111 | 0.159 |
| score_lead | 0.191 | 0.141 | 0.383 | 0.516 | 0.551 |
| summarise | 1.937 | 1.330 | 3.519 | 3.703 | 21.321 |
| next_best_action | 0.333 | 0.251 | 0.650 | 0.813 | 0.924 |
| compose_outreach | 0.005 | 0.004 | 0.006 | 0.021 | 0.027 |
| persist | 0.005 | 0.003 | 0.009 | 0.022 | 0.052 |
| Full cascade | 2.516 | 1.759 | 4.532 | 4.866 | 22.581 |

The `summarise` and `compose_outreach` rows include the respective fallback paths. They do **not** include time spent waiting for a failed provider: the provider was disabled before execution. Observed maxima do not establish a worst-case guarantee. Percentiles use nearest rank.

## 5. Fallback output-quality checks

| Proxy check | Observed | Interpretation |
|---|---:|---|
| Matching lead IDs across score, recommendation and summary | 200 / 200 | Integration consistency, not factual correctness |
| Score and probability within schema bounds | 200 / 200 | Structural validity, not predictive accuracy |
| Driver contributions sum to score within 0.03 | 200 / 200 | Explainability consistency |
| Nonempty summary | 200 / 200 | Presence only; not summary quality |
| Nonempty template subject and body | 200 / 200 | Presence only; not suitability or safety |
| Action items with nonempty source quote | 733 / 733 | Evidence field populated |
| Action-item quotes appearing in supplied transcript | 733 / 733 | Substring-based grounding proxy; does not prove the action is valid |
| Action items marked unassigned | 0 / 733 | Indicates cases requiring owner review; not by itself an error |

**Quality limitation:** No human-labeled ground truth, semantic correctness, owner/date accuracy, hallucination rate, security review, sales effectiveness or comparison to Gemini was measured. Reusing a small number of transcripts makes these counts correlated and unsuitable as a general-quality estimate. Default/inferred due dates and owners need human review.

## 6. Failure-handling assessment

| Scenario | Status | Evidence / gap |
|---|---|---|
| Provider disabled before run | TESTED | 200 runs used heuristic summary and template outreach. |
| Gemini disabled specifically | NOT VERIFIED | No Gemini-specific client or adapter identified. |
| Live provider timeout / outage | NOT TESTED | Disabled client skips provider latency; no connection errors, retries or cancellation were injected. |
| Long-running cascade under 5 seconds | NOT VERIFIED | Prior review found a per-call deadline, not an enforced shared cascade deadline; live network and DB are unmeasured. |
| Database outage or CRM write | NOT TESTED | In-memory persistence only. |
| Concurrent/sustained load | NOT TESTED | This was a sequential 200-lead batch, not 200 simultaneous users. |

## 7. Recommended next steps and collaboration

1. **AI/ML + Backend:** confirm whether Gemini is the intended provider; implement or supply its adapter and simulate disabled, timeout, malformed-response and rate-limit cases without exposing real data.
2. **AI/ML + Backend / QA:** enforce a single shared end-to-end deadline and verify slow-provider fallback, including retries and database latency, against an agreed 5-second SLO.
3. **AI/ML + QA / sales SMEs:** create a labeled evaluation set of distinct real-world-like transcripts and measure summary groundedness, action precision/recall, owner/date accuracy and outreach usefulness; define thresholds.
4. **AI/ML + Backend / CRM:** test durable summary, score and recommendation writes, failure recovery and idempotency against a test database.
5. **AI/ML + QA:** run a separate concurrent and sustained-load test with queue-inclusive latency and realistic provider quotas.

## 8. Evidence and reproduction

- Script: `scripts/test_bulk_fallback.py`
- Machine-readable aggregate and per-lead timings: `data/artifacts/bulk_fallback_200.json`
- Run from the project root: `python scripts/test_bulk_fallback.py`
- The script explicitly disables the local LLM client and removes the database URL in its process. It overwrites the JSON artifact and this report with fresh measurements.

**Conclusion:** The measured offline disabled-provider path processed 200 of 200 synthetic leads, with a maximum observed cascade execution time of 22.581 ms. Structural quality checks are documented above. Gemini-specific behavior, real outage latency, semantic quality and production readiness remain open.
