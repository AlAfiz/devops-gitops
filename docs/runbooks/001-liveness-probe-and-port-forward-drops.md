# Runbook: RB-001 — `devops-api` Liveness Probe Failures & Connection Drops

## Metadata

| Field                  | Value                                                     |
| :--------------------- | :-------------------------------------------------------- |
| **Runbook ID**         | RB-001                                                    |
| **Service**            | `devops-api`                                              |
| **Scope / Namespaces** | `dev`, `prod`                                             |
| **Related Incident**   | [INC-001](../postmortems/001-gunicorn-liveness-outage.md) |
| **Owner**              | @AlAfiz                                                   |
| **Last Verified Date** | 2026-12-06                                                |

---

## Triggers / Symptoms

Open this runbook if you observe **any** of the following signals on `devops-api` in `dev` or `prod`:

- `RESTARTS` counter is climbing on one or more `devops-api` pods.
- Pod status enters `CrashLoopBackOff`, `Error`, or `ImagePullBackOff`.
- `kubectl describe pod` Events show `Warning Unhealthy` with `Liveness probe failed` (e.g., `context deadline exceeded` on `/healthz`).
- Client traffic or `kubectl port-forward` sessions drop abruptly with `connection reset by peer` or `error: lost connection to pod`.
- Argo CD reports `devops-api-dev` or `devops-api-prod` as `Degraded` or stuck in `Progressing`.

---

## Read-Only Triage & Decision Matrix

Run these commands in order to collect evidence without mutating cluster state. Set `NS=dev` if triaging the development environment.

### 1. Diagnostic Commands (Read-Only)

```bash
# 1. Check pod readiness, status, and restart counts
NS=prod
kubectl get pods -n "$NS" -l app=devops-api -o wide

# 2. Check Argo CD sync and health state for recent rollouts or stuck syncs
kubectl get applications -n argocd

# 3. Inspect termination reason, Last State, and kubelet Events on a failing pod
POD=<failing-pod-name>
kubectl describe pod "$POD" -n "$NS"

# 4. Pull logs from the previously terminated container instance
kubectl logs "$POD" -n "$NS" --previous --tail=100
```

### 2. Failure Mode Decision Matrix

Match the `Last State`, `Events`, and log output from the commands above to select the right mitigation path:

| Observed Signal (`describe` / `logs`)                                                                                         | Likely Root Cause                                                                                                                                                     | Immediate Mitigation Path                                                                                                                                   |
| :---------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`Exit Code: 0` (`SIGTERM`)** + Events show `Warning Unhealthy` / `Liveness probe failed` (`context deadline exceeded`)      | Gunicorn worker saturation, CPU CFS throttling (`250m` limit), or overly tight `timeoutSeconds` causing kubelet to kill a busy pod after `failureThreshold` failures. | **Path A (Fast Rollback)** if triggered immediately after a release; otherwise **Path B (Targeted Fix)** to tune workers, CPU limits, or probe timeouts.    |
| **`Exit Code: 137`** + `Reason: OOMKilled`                                                                                    | Container exceeded its Kubernetes memory `limits`, causing the Linux kernel OOMKiller (`SIGKILL`) to terminate the process.                                           | **Path A (Fast Rollback)** if a new release introduced a memory leak; otherwise **Path B (Targeted Fix)** to raise memory limits or fix memory consumption. |
| **`Exit Code: 1`** / `CrashLoopBackOff` / `ImagePullBackOff` (Python traceback in `--previous` logs, or pull error in Events) | Broken application build, unhandled startup exception/bad config, or an invalid GHCR `@sha256` digest / registry authentication failure.                              | **Path A (Fast Rollback)** immediately to restore the last known-good digest in `prod`, then debug and fix forward in `dev`.                                |

---

## GitOps-Safe Mitigation Paths (Strict No-Hack Policy)

> **DO NOT run `kubectl edit`, `kubectl patch`, `kubectl apply`, or manual `kubectl scale` against `prod` (or `dev`).**
>
> Argo CD is configured with `selfHeal: true` and continuously reconciles the cluster back to `AlAfiz/devops-gitops:main`. Any manual mutation creates cluster drift that Argo CD will automatically revert—causing unpredictable flapping during an outage and bypassing PR review and Git auditability. Every change must go through Git.

### Path A — Fast Rollback (Bad Release)

Use this path when a recent image promotion or manifest change triggered the failure. Because `main` is protected by the `protect-main` ruleset, **do not push directly to `main`**—always revert via a branch and Pull Request.

```bash
cd ~/devops-lab/devops-gitops
git checkout main && git pull

# 1. Identify the bad merge or promotion commit SHA
git log -n 5 --oneline

# 2. Create a revert branch off main
git checkout -b revert/prod-incident-rollback

# 3. Revert the offending commit
# Use -m 1 when reverting a PR merge commit; omit -m 1 for a single non-merge commit
git revert -m 1 <bad-merge-commit-sha>

# 4. Push the revert branch and open a PR into main
git push -u origin revert/prod-incident-rollback
gh pr create --base main --title "revert(prod): rollback devops-api incident" --body "Emergency GitOps rollback per RB-001."
```

Review and merge the revert PR into `AlAfiz/devops-gitops:main`. Argo CD will detect the updated Git commit and roll `prod` back to the last known-good `@sha256` image digest.

### Path B — Targeted Fix (Probe / Worker / Resource Tuning)

Use this path when rollback does not resolve the failure (e.g., Gunicorn concurrency limits, CPU/memory sizing, or probe thresholds require tuning). To prevent simultaneous `dev` + `prod` blast radius (see [INC-001](../postmortems/001-gunicorn-liveness-outage.md)), **never edit `base/deployment.yaml` directly before validating in `dev`**, and **never pin image digests in `base/`**.

1. **Stage the fix in `dev` only via PR:**
   - _Application/runtime change (e.g., Gunicorn flags or code fix):_ Open and merge a PR in `AlAfiz/devops-application`. CI runs linting, unit tests, and Trivy scanning, pushes a new immutable `@sha256` digest to GHCR, and automatically opens a `dev` promotion PR updating `overlays/dev/kustomization.yaml` in `AlAfiz/devops-gitops`.
   - _Manifest/probe/resource change:_ Open a PR in `AlAfiz/devops-gitops` adding a Kustomize patch strictly inside `overlays/dev/` so `prod` remains completely untouched during testing.
2. **Validate in `dev` first:** Merge the `dev` PR, wait for `devops-api-dev` to report `Synced` and `Healthy` in Argo CD, and confirm `0` restarts and steady `HTTP/1.1 200 OK` `/healthz` responses in the `dev` namespace.
3. **Promote the verified fix to `prod` via gated PR:**
   - _For image promotions:_ In `AlAfiz/devops-gitops`, navigate to **Actions → `CD build and push for prod` (`promote-prod.yml`) → Run workflow** on branch **`main`**, then review and merge the generated `chore(prod): promote devops-api to sha256:...` PR.
   - _For verified probe/resource tuning:_ Open a second PR in `AlAfiz/devops-gitops` promoting the proven settings into `base/deployment.yaml` (removing the temporary `overlays/dev/` patch so both environments stay aligned) or into `overlays/prod/` if the tuning is production-specific, then merge after review so Argo CD rolls `prod`.

---

## Recovery Verification (Exit Criteria)

Do **not** declare the incident resolved immediately after merging a PR. All four checks below must pass on the target environment (`NS=prod` or `NS=dev`):

### 1. Verification Commands

```bash
NS=prod

# 1. Confirm Argo CD has synced the new commit and reports Healthy
kubectl get applications -n argocd

# 2. Confirm all replicas are READY with 0 restarts on the new pods
# Wait ~30 seconds (2–3 probe cycles) and re-run to ensure restarts stay at 0
kubectl get pods -n "$NS" -l app=devops-api

# 3. Verify the running container image matches the expected @sha256 digest
kubectl get pod -n "$NS" -l app=devops-api -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'

# 4. Confirm live /healthz responds 200 OK without dropping the connection
kubectl port-forward svc/devops-api -n "$NS" 8081:80 >/dev/null 2>&1 &
PF_PID=$!
sleep 2
curl -i http://127.0.0.1:8081/healthz
kill "$PF_PID"
```

### 2. Required Passing Outputs

| Check                        | Expected Healthy State                                                                                                                                   |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Argo CD Status**           | `devops-api-prod` (and `devops-api-dev`) show `SYNC STATUS: Synced` and `HEALTH STATUS: Healthy`.                                                        |
| **Pod Readiness & Restarts** | All replicas show `READY 1/1`, `STATUS Running`, and `RESTARTS 0` (`3` replicas in `prod`, `1` in `dev`), holding steady across 2–3 probe cycles (~30s). |
| **Running Digest**           | Every pod reports the expected immutable `ghcr.io/alafiz/devops-api@sha256:...` digest from `overlays/<env>/kustomization.yaml`.                         |
| **Live `/healthz` Probe**    | `curl -i` returns `HTTP/1.1 200 OK` cleanly with no `connection reset by peer` or `lost connection to pod`.                                              |

---

## Post-Incident Follow-Up

Once service is stable and exit criteria are met:

- [ ] **Preserve Evidence:** Record exact UTC timestamps (detection, mitigation PR merge, recovery verified) and save relevant `kubectl describe pod` and `kubectl logs --previous` snippets before pods are garbage-collected.
- [ ] **Open a Blameless Post-Mortem (SEV-1 / SEV-2):** Create a GitHub Issue and draft a post-mortem in `docs/postmortems/` (matching the `INC-001` template) within 24–48 hours.
- [ ] **Track Action Items:** Convert every concrete Prevent / Detect / Mitigate follow-up into a real GitHub Issue—no `Issue #TBD` placeholders.
- [ ] **Keep This Runbook Fresh:** Update `Last Verified Date` in the Metadata block (and adjust any commands or thresholds that changed during the incident).
