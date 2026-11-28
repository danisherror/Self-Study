# Phase 5: Self-Test Questions

**R** = recall · **E** = explain · **T** = troubleshoot · **D** = design

---

## Telemetry

**1. (E)** SNMP polling vs gNMI streaming telemetry: why the shift?
<details><summary>Answer</summary>
SNMP is pull-based. Polling every 1–5 minutes misses micro-bursts, its MIBs are awkward, and it scales poorly. gNMI is push-based over gRPC with YANG/OpenConfig paths. It streams at second-level intervals or on change, using structured, efficient encodings.
</details>

**2. (R)** What are the gNMI subscription modes?
<details><summary>Answer</summary>
**ONCE**, **POLL** and **STREAM**. STREAM has three sub-modes: **SAMPLE** (fixed interval, for counters), **ON_CHANGE** (sent only when the value changes, for state like oper-status or BGP state) and **TARGET_DEFINED** (the device picks).
</details>

**3. (E)** Counter vs gauge? Why do you wrap counters in `rate()`?
<details><summary>Answer</summary>
A counter only goes up (bytes, errors) and resets on reboot. A gauge goes up and down (temperature, queue depth). A counter's raw value is meaningless on its own. `rate()` gives the per-second increase and handles counter resets.
</details>

**4. (R)** `rate` vs `irate` vs `increase`? What does `histogram_quantile` do?
<details><summary>Answer</summary>

- `rate`: average per-second increase over the window. Smooth; use it for alerts.
- `irate`: based on the last two samples. Spiky; use it for zoomed-in graphs.
- `increase`: the total increase over the window.
- `histogram_quantile(0.99, ...)`: estimates a percentile from histogram buckets.
</details>

**5. (T)** Prometheus memory explodes after you add a label. Why?
<details><summary>Answer</summary>
**Cardinality.** Every unique combination of label values is a new series. Labels like flow 5-tuples, user IDs or timestamps create millions of series. Keep labels to bounded sets (device, interface, role).
</details>

## Statistics

**6. (E)** Why look at p99 rather than the mean? Can you average percentiles?
<details><summary>Answer</summary>
The mean hides the tail. A few very slow requests barely move it, yet they dominate user pain, and in AI training they set the job time. You **can't** average percentiles across devices or time windows. Merge the underlying histograms or raw data instead.
</details>

**7. (E)** What are seasonality and a baseline? Why use a robust z-score (median/MAD)?
<details><summary>Answer</summary>
Seasonality is a repeating pattern (daily or weekly). A baseline is the expected value at that time, e.g. the same hour last week. Anomalies are deviations from the baseline, not from a global average. The median and MAD aren't dragged around by the outliers you're trying to find, while the mean and standard deviation are.
</details>

**8. (E)** What is the intuition behind isolation forest?
<details><summary>Answer</summary>
Random trees split the data on random features at random thresholds. Anomalies are few and different, so they get **isolated in fewer splits**: a shorter average path length means a higher anomaly score.
</details>

**9. (E)** What are precision and recall in alerting? Which failure causes alert fatigue?
<details><summary>Answer</summary>
Precision is the share of alerts that were real problems. Recall is the share of real problems that were alerted on. **Low precision** (many false positives) causes alert fatigue: operators start ignoring alerts. In practice you tune for precision on paging alerts and accept lower recall on dashboards.
</details>

**10. (R)** What is change-point detection? Give one method.
<details><summary>Answer</summary>
It finds the moments when a series' statistical properties shift (mean, variance), such as latency stepping up after a change. Methods: **CUSUM** (cumulative sum of deviations, crossing a threshold), or PELT and binary segmentation (e.g. the `ruptures` library).
</details>

## LLMs, RAG, agents

**11. (R)** What are tokens, embeddings and a context window?
<details><summary>Answer</summary>
Tokens are the sub-word units a model reads and writes. Embeddings are vectors where similar meanings sit close together, used for search. The context window is the maximum number of tokens the model can consider at once: prompt plus documents plus output.
</details>

**12. (E)** Walk through a RAG pipeline. What are its three common failure modes?
<details><summary>Answer</summary>
Chunk the docs → embed the chunks → store them in a vector index → embed the query → retrieve the top-k chunks (optionally rerank) → put them in the prompt → answer with citations.

Failures:
1. **Bad chunking:** the answer is split across chunks, or chunks are too big.
2. **Retrieval miss:** the right chunk isn't in the top-k (fix with hybrid keyword + vector search, reranking, or query rewriting).
3. **Stale or contradictory sources.**

Always measure with an eval set.
</details>

**13. (E)** How does an agent's tool-calling loop work?
<details><summary>Answer</summary>
The model receives the task and the tool definitions. It decides to call a tool with arguments. Your code runs the tool and returns the result. The model reasons over the result and calls more tools, or answers. The loop repeats until it is done or hits a step or time limit.
</details>

**14. (R)** What is MCP?
<details><summary>Answer</summary>
The **Model Context Protocol**: an open protocol for exposing **tools, resources and prompts** to LLM applications. An MCP *server* wraps a system (your fabric, NetBox, Prometheus). Any MCP *client* (an assistant or IDE) can use it, over stdio or HTTP transports. You write the integration once and use it from any client.
</details>

**15. (E)** How can prompt injection reach a NetOps agent, and how do you defend against it?
<details><summary>Answer</summary>
Through any text the agent reads: interface descriptions, syslog, tickets, docs, BGP communities in text form. Defenses:
- **Read-only tools by default.**
- Least-privilege, narrowly scoped tools (no "run any CLI").
- **Human approval** for any write, plus commit-confirmed.
- Treat tool output as data, not instructions.
- Allowlists and argument validation.
- Audit logs.
- Limits on blast radius (one device, dry-run first).
</details>

**16. (D)** How do you evaluate a NetOps assistant before trusting it?
<details><summary>Answer</summary>
Build a fixed eval set of realistic questions and fault scenarios with known correct answers. Score retrieval, answer correctness, tool-call correctness and **refusals or abstentions when unsure**. Run it on every change to the prompt, model or tools. Track hallucination rate, since a confident wrong answer about a network is the most expensive failure.
</details>
