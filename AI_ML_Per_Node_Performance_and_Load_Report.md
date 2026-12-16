AI/ML Performance and Load Testing Report

Per-node timing table • 05 November 2026

# 1. Objective and scope

Measure every node and full lead-intelligence cascade against a 5,000 ms target, review provider timeouts, and assess a limited concurrent workload. AI/ML engineer scope; external integration and provider behavior are not claimed as tested.

# 2. Test setup

Local Python 3.13.18; sequential StateGraph shim (LangGraph-style, not the LangGraph library); provider disabled; heuristic summary and template outreach; in-memory repository; one sample lead and a 10-turn transcript. Five warm-ups followed by 100 sequential samples. Timings use monotonic perf_counter. Node timings are measured independently in a direct sequential node pass; cascade timings separately invoke the graph and include graph/state setup. Percentiles use nearest rank.

# 3. Per-node timing table

| Node / step                  | Mean ms | P50 ms | P95 ms | Max ms |
| ---------------------------- | ------- | ------ | ------ | ------ |
| load_lead                    | 0.024   | 0.022  | 0.034  | 0.064  |
| score_lead                   | 0.142   | 0.132  | 0.2    | 0.26   |
| summarise                    | 1.37    | 1.334  | 1.497  | 3.097  |
| next_best_action             | 0.286   | 0.271  | 0.365  | 0.43   |
| compose_outreach             | 0.004   | 0.004  | 0.005  | 0.006  |
| persist                      | 0.004   | 0.003  | 0.005  | 0.036  |
| Full cascade (separate runs) | 1.902   | 1.802  | 2.444  | 3.194  |

Node measurements include in-memory score/NBA saves where performed. The final persist node only sets a completion timestamp; it does not persist the full cascade. Timing rows are separately sampled and should not be added as a single-run trace.

# 4. Concurrent load test

120 requests submitted through 8 worker threads in one Python process. Elapsed 0.268 s; throughput 447.42 requests/s; per-request mean 15.975 ms, p95 41.060 ms, p99 47.822 ms and maximum 62.025 ms. These are execution times inside workers; queue wait before a worker starts is not included. This short local test is not a production capacity, sustained-soak or distributed-system test.

# 5. Provider timeout review

The current LLMClient defaults to a 4.0 s deadline per chat call, a 20 s HTTP timeout clamped to the remaining per-call budget, and up to two retries. These settings have been reviewed, not changed by this report. A cascade can call the provider once for summary and again for outreach, each with its own budget. HTTP client phase timeouts and synchronous execution do not prove a strict whole-call wall-clock bound. Therefore the 4 s setting does not guarantee the complete cascade stays below 5 s.

Recommended solution (not yet implemented): propagate a single monotonic end-to-end deadline across all nodes and provider calls, reserve time for fallback and persistence, cap each provider attempt to remaining time, and use enforceable cancellation. Agree per-provider allocations with Backend/Ops and validate with slow-response, retry, concurrent and live-provider tests. No separate provider configuration or live-provider test was established in this audit.

# 6. Results and decision

PASS for the observed offline samples only. Sequential maximum: 3.194 ms; concurrent maximum: 62.025 ms; target: under 5,000 ms. These observed maxima are not worst-case guarantees. Production end-to-end latency and provider timeout compliance remain NOT VERIFIED.

# 7. Reproduction and follow-up

- Run: python scripts/per_node_performance_report.py (requires python-docx).
- Evidence: data/artifacts/per_node_performance.json and scripts/per_node_performance_report.py.
- Next: implement a shared deadline and exercise actual provider and database under realistic concurrent load; report end-to-end and queueing latencies with agreed SLOs.