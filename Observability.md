# Observability

Mistify exposes Prometheus text format at `GET /metrics`. The endpoint is
private when enabled: configure `METRICS_BEARER_TOKEN` and require every scrape
to provide `Authorization: Bearer <token>`. Missing or invalid credentials
receive `401`. When the token is unconfigured, `/metrics` returns `404` while
the HTTP and gRPC application remains available. The credential is never
emitted in the response.

The central `gaulatti/prometheus` deployment owns the private scrape job,
storage, dashboards, and alerts. It must reach Mistify through the managed
private service network and receive the bearer token through its secret store.

## Signal families

| Area | Metrics | Bounded labels |
|---|---|---|
| Build | `mistify_build_info` | `service`, `version` |
| HTTP | `mistify_http_requests_total`, duration, in-progress, exceptions | method, templated route, status, normalized failure |
| gRPC | `mistify_grpc_requests_total`, duration | declared method, outcome |
| Queue | `mistify_operation_queue_events_total`, `mistify_operation_queue_depth` | normalized operation and transition |
| Worker | `mistify_operation_jobs_total`, duration | normalized operation, outcome |
| Callback dependency | `mistify_callback_requests_total`, duration, retry counter | channel, outcome, normalized operation |
| Models and domain | model operation, phase, availability, item and batch metrics | controlled operation, phase, model, endpoint, outcome |
| Runtime | process RSS/threads, Torch backend availability, aggregate GPU memory/utilization | controlled device backend only |

The queue depth is read directly from Redis on each authenticated scrape. GPU
memory is aggregated across visible devices and utilization reports the maximum,
so no raw device identifier becomes a label.

## Cardinality and privacy contract

Allowed dimensions come from declared HTTP routes, RPC methods, operation
types, model names, phases, result classes, status codes, callback channels, and
device backends. Unknown RPC or operation values normalize to `unknown`.

Never label user or tenant IDs, tokens, callback targets or headers, URLs,
content, request or response bodies, raw external IDs, device identifiers, or
free-form exceptions. Correlation details belong only in protected logs.

## Verification

The observability regression suite exercises disabled metrics plus missing,
incorrect, and valid scrape credentials; parses the real Prometheus exposition;
checks success and failure results across gRPC and worker paths; verifies
callback retry and dependency signals; and rejects private values and
unauthorized label keys.
