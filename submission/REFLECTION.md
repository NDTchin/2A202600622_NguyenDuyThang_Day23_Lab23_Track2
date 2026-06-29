# Day 23 Lab Reflection

> Fill in each section. Grader reads the "What I'd change" paragraph closest.

**Student:** Nguyen Thang
**Submission date:** 2026-06-29
**Lab repo URL:** https://github.com/NDTchin/2A202600622_NguyenDuyThang_Day23_Lab23_Track2

---

## 1. Hardware + setup output

Paste output of `python3 00-setup/verify-docker.py`:

```text
Docker/Compose stack is healthy and `scripts/verify.py` passes 12/12. On Windows, after the stack starts the expected service ports are bound by design, so the pre-flight port check is only meaningful before `make up`.
```

---

## 2. Track 02 - Dashboards & Alerts

### 6 essential panels (screenshot)

Drop `submission/screenshots/dashboard-overview.png`.

### Burn-rate panel

Drop `submission/screenshots/slo-burn-rate.png`.

### Alert fire + resolve

| When | What | Evidence |
|---|---|---|
| T0 | killed `day23-app` | screenshot `alertmanager-firing.png` |
| T0+90s | `ServiceDown` fired | screenshot `slack-firing.png` |
| T1 | restored app | - |
| T1+60s | alert resolved | screenshot `slack-resolved.png` |

### One thing surprised me about Prometheus / Grafana

The most surprising part was how quickly the dashboards became useful once the metric names and labels were stable. The dashboard JSONs were already provisioned, but they only became trustworthy after the app metrics, scrape targets, and alerting stack all agreed on the same shape of telemetry.

---

## 3. Track 03 - Tracing & Logs

### One trace screenshot from Jaeger

Drop `submission/screenshots/jaeger-trace.png` showing `embed-text -> vector-search -> generate-tokens` spans.

### Log line correlated to trace

Paste the log line and the trace_id it links to:

```json
{"model": "llama3-mock", "input_tokens": 4, "output_tokens": 61, "quality": 0.708, "duration_seconds": 2.1572, "trace_id": "5d60c278875e1a867423073ace77b80f", "event": "prediction served", "level": "info", "timestamp": "2026-06-29T04:22:31.747988Z", "span_id": "fc9cadcbede90b0b"}
```

### Tail-sampling math

The collector policy keeps 100% of error traces, 100% of traces slower than 2 seconds, and 1% of healthy traces. If the service emits `N` traces per second and the traffic mix is approximately 1% errors, 1% slow-but-not-error, and 98% healthy, then the retained fraction is:

`N x (0.01 + 0.01 + 0.98 x 0.01) = N x 0.0298`

So the collector keeps about 2.98% of traces while still preserving the high-value failures and slow requests.

---

## 4. Track 04 - Drift Detection

### PSI scores

Paste `04-drift-detection/reports/drift-summary.json`:

```json
{
  "prompt_length": {
    "psi": 3.461,
    "kl": 1.7982,
    "ks_stat": 0.702,
    "ks_pvalue": 0.0,
    "drift": "yes"
  },
  "embedding_norm": {
    "psi": 0.0187,
    "kl": 0.0324,
    "ks_stat": 0.052,
    "ks_pvalue": 0.133853,
    "drift": "no"
  },
  "response_length": {
    "psi": 0.0162,
    "kl": 0.0178,
    "ks_stat": 0.056,
    "ks_pvalue": 0.086899,
    "drift": "no"
  },
  "response_quality": {
    "psi": 8.8486,
    "kl": 13.5011,
    "ks_stat": 0.941,
    "ks_pvalue": 0.0,
    "drift": "yes"
  }
}
```

### Which test fits which feature?

For `prompt_length`, I would use PSI in production because it is easy to explain to operators, robust for bucketed numeric traffic features, and the thresholds map well to alerting. For `embedding_norm`, I would prefer KS because it is a continuous numeric feature where I care about any change in the full distribution rather than just bucket movement.

For `response_length`, I would also choose KS because token-length outputs are continuous and can shift in subtle ways even when bucket summaries still look similar. For `response_quality`, I would use KL divergence or PSI depending on whether the quality score is modeled as a probability distribution or a stable bucketed KPI; if I had to choose one for alerting, PSI is easier operationally, while KL is more sensitive to large shape changes like the synthetic beta-distribution shift in this lab.

If I needed a multivariate drift detector across the whole embedding vector rather than a single scalar norm, I would move to MMD because PSI, KL, and KS are all fundamentally one-dimensional tests in this setup.

---

## 5. Track 05 - Cross-Day Integration

### Which prior-day metric was hardest to expose? Why?

The hardest prior-day metric to expose was Day 20 llama.cpp throughput because the serving process itself does not naturally present Prometheus metrics in the same clean shape as the Day 23 stack expects. I used a stub exporter for `day20_llamacpp_tokens_per_second` and scraped it through Prometheus so the cross-day dashboard could render the panel the same way a real sidecar or patched metrics endpoint would in production.

I also wired a Day 19 stub metric, `day19_qdrant_collections`, through Prometheus using `host.docker.internal`, which proved that the cross-day dashboard can ingest at least one prior-day source even without the original labs running.

---

## 6. The single change that mattered most

The single change that mattered most was making the telemetry paths agree on a small, stable set of metrics and trace fields instead of trying to add more signals. In practice, the stack only became useful once the FastAPI app, Prometheus scrape jobs, Grafana dashboards, and tracing pipeline all lined up around the same request model: request count, latency histogram, token counters, quality score, and a trace-correlated log line. That is what turned the lab from "a stack that runs" into "a stack that answers questions."

This maps directly to the deck's point that observability is not about collecting everything; it is about collecting the signals that preserve decision-making under pressure. The biggest improvement was not another panel or another exporter. It was reducing ambiguity by keeping labels low-cardinality, aligning names end-to-end, and correlating metrics, traces, and logs around the same inference path. Once that alignment was in place, every other part of the lab - burn-rate panels, trace inspection, and cross-day integration - became easier to trust and operate.
