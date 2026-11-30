# 0003. Instrument the app and scrape with a ServiceMonitor

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

`app/src/main.py` defines three Prometheus collectors with `prometheus_client`: `http_requests_total` (labels `method`, `endpoint`, `status`), `http_request_duration_seconds` (label `endpoint`), and `http_errors_total` (label `endpoint`). An HTTP middleware times every call, records the count and latency, and increments the error counter when the wrapped handler raises. `GET /metrics` returns `generate_latest()` with `CONTENT_TYPE_LATEST`.

On the cluster side, `infra/k8s/service.yaml` exposes a named port `http` (80 to 8000) and carries the label `app: app`. `infra/k8s/servicemonitor.yaml` selects exactly that label, scrapes port `http` at path `/metrics` every 10 seconds, and carries `release: monitoring`, which matches the Helm release name given to `kube-prometheus-stack` in `bootstrap.sh`.

## Decision

Instrument the application itself and have Prometheus discover it through a ServiceMonitor, instead of deriving application health only from node-level or cluster-level metrics.

## Consequences

### Positive

- Request rate, latency, and error counts are available per HTTP endpoint and status code.
- Prometheus discovers the target through the same Service the application already uses; no sidecar or separate exporter is needed.
- The `/metrics` payload is the standard text exposition format, so existing dashboards and alerting rules can consume it.
- Because the ServiceMonitor selects a label rather than a hard-coded address, it follows the Service across pod restarts.

### Negative

- Label values come from `request.url.path`, so arbitrary paths (scanner traffic, generated URLs) create new time series; there is no route-template normalization.
- `http_errors_total` increments only when the handler raises, not when it returns a 4xx or 5xx response; the `status` label on `http_requests_total` is the reliable error signal.
- The middleware also wraps `/metrics`, so each scrape increments `http_requests_total` for that path and skews the request counts.
- Metrics are per process. The Dockerfile starts a single uvicorn worker, so this is adequate now, but adding workers or replicas requires aggregating with `sum by`.

### Neutral

- Retention, scraping, and alert routing are owned by `kube-prometheus-stack`, not by this repository.

## Alternatives considered

- **Node-level metrics only.** `node_exporter` shows CPU, memory, and disk, but not request rate, status codes, or per-endpoint latency, so a failing endpoint on a healthy node stays invisible.
- **A generic exporter or proxy in front of the app.** Shifts instrumentation to infrastructure, but loses application-internal distinctions such as endpoint identity.
- **OpenTelemetry with an OTLP pipeline.** Richer tracing, but a larger dependency and a collector to operate for a lab that only needs counters and a histogram.

## References

- `app/src/main.py`
- `app/Dockerfile`
- `infra/k8s/servicemonitor.yaml`
- `infra/k8s/service.yaml`
- `bootstrap.sh`
