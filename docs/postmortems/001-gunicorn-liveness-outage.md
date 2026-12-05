# Post-Mortem: INC-001 — `devops-api` Production Pod Terminations Under Concurrent Probes

## Metadata

| Field                              | Value                                                                        |
| :--------------------------------- | :--------------------------------------------------------------------------- |
| **Incident ID**                    | INC-001                                                                      |
| **Date**                           | 2026-12-02                                                                   |
| **Severity**                       | SEV-2                                                                        |
| **Affected Service & Environment** | `devops-api` / `prod`                                                        |
| **Duration**                       | ~35m _(est., observable impact window; exact onset unknown without metrics)_ |
| **TTD (Time to Detect)**           | Manual _(no automated alerting; surfaced during live validation)_            |
| **TTR (Time to Resolve)**          | ~35m _(est., `22:45` → `23:20` UTC)_                                         |
| **Status**                         | Resolved                                                                     |
| **Author**                         | @AlAfiz                                                                      |

---

## Executive Summary

On December 2, 2026, `devops-api` pods in the `prod` namespace suffered unexpected container terminations and dropped active TCP connections during live validation. The disruption was caused by the interaction between Gunicorn's default single synchronous worker, container CPU throttling at a `250m` limit, and Kubernetes' default `livenessProbe` thresholds (`timeoutSeconds: 1`, `failureThreshold: 3`), which caused kubelet to treat temporarily saturated workers as dead and terminate them with `SIGTERM`. Service was restored through GitOps pull requests updating the container entrypoint to `--workers 2 --threads 2` and explicitly setting `timeoutSeconds: 3` on both `livenessProbe` and `readinessProbe`. Following Argo CD reconciliation, all `prod` replicas stabilized with `0` restarts and consistent `HTTP/1.1 200 OK` responses.

---

## Impact

### Observable Symptoms

- **Client Connection Drops:** Local validation traffic routed via `kubectl port-forward svc/devops-api -n prod 8081:80` failed mid-session with `connection reset by peer` and `error: lost connection to pod`.
- **Unexpected Container Restarts:** Pod `devops-api-6fcffbcf5-2hw9c` terminated cleanly on signal (`SIGTERM`, `Exit Code: 0`) and restarted after failing consecutive kubelet liveness probes on `/healthz`.
- **Blast Radius:** Limited to individual pod instances inside the `prod` namespace (3 replicas configured) during local verification; no external customer traffic or persistent data loss occurred.

### Observability Blind Spots

- **Unquantified Error Rate & Latency:** `devops-api` does not yet expose a `/metrics` endpoint, and the cluster currently lacks Prometheus scraping, Grafana dashboards, and structured log aggregation (Loki). As a result, exact HTTP error rate (%), total dropped TCP connections, and p99 request/probe latency during the event could not be measured.
- **Manual Detection Only:** With no Alertmanager rules monitoring `kube_pod_container_status_restarts_total` or probe failures, detection relied entirely on manual `kubectl port-forward` and `curl` checks rather than automated alerting.

---

## Timeline (UTC)

| Time (UTC)                   | Phase                       | Event                                                                                                                                                                                                                                                                                  |
| :--------------------------- | :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `2026-12-02 ~22:45` _(est.)_ | **Detection**               | Live validation against `prod` via `kubectl port-forward svc/devops-api -n prod 8081:80` abruptly failed with `connection reset by peer` and `error: lost connection to pod`.                                                                                                          |
| `2026-12-02 ~22:50` _(est.)_ | **Diagnostics**             | Ran `kubectl describe pod -n prod` on `devops-api-6fcffbcf5-2hw9c`, observing an incremented restart count, last termination state `Exit Code: 0` (`SIGTERM`), and kubelet event warnings for `/healthz` liveness probe timeouts.                                                      |
| `2026-12-02 ~22:58` _(est.)_ | **Root Cause Confirmation** | Correlated the `Dockerfile` entrypoint (single Gunicorn `sync` worker), `250m` CPU limit, and omitted `timeoutSeconds` (defaulting to `1s`) in `base/deployment.yaml` as the trigger for false-positive kubelet kills.                                                                 |
| `2026-12-02 23:03`           | **Fix Authored (App)**      | Committed `80214cf` on `fix/gunicorn-workers` in `AlAfiz/devops-application` (`fix: configure multi-worker threaded gunicorn for concurrent probes`).                                                                                                                                  |
| `2026-12-02 23:09`           | **Fix Merged (App CI)**     | Merged PR #4 (`3ea1bf0`) into `AlAfiz/devops-application:main`, triggering CI lint/test, Trivy scan, and immutable GHCR image push.                                                                                                                                                    |
| `2026-12-02 23:14`           | **Fix Authored (GitOps)**   | Committed `9ebb362` on `fix/probe-timeout-and-digest` in `AlAfiz/devops-gitops` (`fix: bump probe timeoutSeconds to 3 and update api digest`), updating `base/deployment.yaml` from `@sha256:0fccb604...` to the hardened image digest and setting `timeoutSeconds: 3` on both probes. |
| `2026-12-02 23:16`           | **Fix Deployed (GitOps)**   | Merged PR #5 (`25a8328`) into `AlAfiz/devops-gitops:main`, triggering Argo CD reconciliation across `dev` and `prod`.                                                                                                                                                                  |
| `2026-12-02 ~23:20` _(est.)_ | **Recovery Verification**   | Argo CD reconciled `devops-api-prod` to `Synced` / `Healthy`. Verified steady `HTTP/1.1 200 OK` responses via `curl -i` and confirmed `Restart Count: 0` via `kubectl describe pod -n prod`.                                                                                           |

---

## Root Cause Analysis

### Causal Chain (5 Whys)

1. **Why did active client connections drop with `connection reset by peer`?**  
   Because pod `devops-api-6fcffbcf5-2hw9c` received `SIGTERM` from kubelet and shut down, severing active TCP streams and terminating the `kubectl port-forward` tunnel.
2. **Why did kubelet send `SIGTERM` to a running container?**  
   Because the container exhausted Kubernetes' default `livenessProbe` failure threshold (`failureThreshold: 3`) against `/healthz`—kubelet did not kill the pod on a single transient blip, but terminated it after 3 consecutive failed probe cycles (`periodSeconds: 10`), causing Gunicorn to catch `SIGTERM` and exit cleanly (`Exit Code: 0`).
3. **Why did `/healthz` fail 3 consecutive times on a healthy Flask process?**  
   Because `base/deployment.yaml` omitted `timeoutSeconds`, causing kubelet to enforce its `1s` default timeout on each check while the application worker repeatedly took longer than 1 second to reply under load.
4. **Why could the application not answer a lightweight `/healthz` check within 1 second?**  
   Because the container ran Gunicorn with a single synchronous (`sync`) worker while constrained to a `250m` CPU limit. Whenever an active client request occupied the lone worker and Linux Completely Fair Scheduler (CFS) quota throttling added scheduling latency, incoming `/healthz` probes queued behind the active connection past the `1s` cutoff across consecutive probe intervals.
5. **Why did this configuration reach `prod` undetected?**  
   Because there was no pre-promotion concurrency/probe verification in `dev`, no manifest policy flagging omitted probe timeouts, and no metrics or restart alerts in place.

### Why the Resolution Worked

- **Concurrent Request Capacity (`--workers 2 --threads 2`):** Expanding Gunicorn from 1 synchronous slot to 4 concurrent execution slots (2 worker processes × 2 threads) prevents a single client connection or health check from blocking `/healthz` responses.
- **Resilient Probe Threshold (`timeoutSeconds: 3`):** Explicitly setting a 3-second timeout on both `livenessProbe` and `readinessProbe` provides enough headroom to absorb brief `250m` CFS CPU throttling spikes without accumulating consecutive probe failures, while still catching genuinely hung processes promptly.

---

## Lessons Learned

### What Went Well

- **Auditable GitOps Rollout:** Both the application runtime change (`3ea1bf0`) and manifest remediation (`25a8328`) shipped through versioned PRs with CI/Trivy verification and automatic Argo CD reconciliation—no manual `kubectl edit` drift occurred.
- **Clear Kubernetes Forensics:** `kubectl describe pod` surfaced the exact `Exit Code: 0` (`SIGTERM`) and kubelet probe-timeout event sequence immediately once inspected.

### What Went Poorly

- **Simultaneous Multi-Environment Blast Radius via `base/`:** At the time of the incident, the image digest was pinned inside `base/deployment.yaml`. Mutating `base/deployment.yaml` in PR #5 rolled both the probe change and the new image digest to `dev` and `prod` simultaneously, bypassing environment isolation and a staged `dev` → `prod` promotion gate. Image digests must remain strictly scoped to `overlays/<env>/kustomization.yaml`, never `base/`.
- **Zero Telemetry or Alerting:** Lack of Prometheus metrics, dashboards, and pod-restart alerts prevented automated detection and made it impossible to quantify exact error rates or tail latency.
- **Unverified Concurrency Defaults:** Relying on Gunicorn's default single `sync` worker and Kubernetes' implicit `1s` probe timeout created a fragile coupling under a `250m` CPU cap.
- **No Real-Time Incident Logging:** Diagnostic timestamps and command outputs were not recorded in an active incident log during triage, requiring partial reconstruction from Git history afterward.

### Where We Got Lucky

- **Replica Redundancy:** `prod` was configured with 3 replicas, reducing the likelihood of total service unavailability while an individual pod restarted.
- **Local Lab Traffic Profile:** The failure occurred during Sprint 1 validation with zero external users and before stateful workloads or dependent microservices were introduced.

---

## Action Items

| Action Item                                                                                                                                            | Category | Owner   | Status / Tracking                     |
| :----------------------------------------------------------------------------------------------------------------------------------------------------- | :------- | :------ | :------------------------------------ |
| Decouple image digests out of `base/deployment.yaml` into `overlays/<env>/kustomization.yaml` with gated `dev` → `prod` promotion (`promote-prod.yml`) | Prevent  | @AlAfiz | Completed (PR #6, PR #8)              |
| Enforce branch protection and `CODEOWNERS` review path on `AlAfiz/devops-gitops` `main`                                                                | Prevent  | @AlAfiz | Completed (`88ab7ea`, PR #13)         |
| Add a lightweight concurrency + `/healthz` probe check in `dev` before triggering `prod` promotion                                                     | Prevent  | @AlAfiz | Open (`#17`)                          |
| Instrument `devops-api` with a Prometheus `/metrics` endpoint                                                                                          | Detect   | @AlAfiz | Open (`AlAfiz/devops-application#18`) |
| Deploy Prometheus, Grafana, and Alertmanager (Project 2) with pod-restart and HTTP 5xx alerts                                                          | Detect   | @AlAfiz | Planned (Project 2)                   |
| Create `docs/runbooks/001-liveness-probe-and-port-forward-drops.md` with triage and mitigation commands                                                | Mitigate | @AlAfiz | Open (`#15`)                          |
| Execute a timed GitOps `git revert` rollback drill in `prod` and record MTTR                                                                           | Mitigate | @AlAfiz | Open (`#16`)                          |
