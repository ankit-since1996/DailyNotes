# Kubernetes Exam & Interview Revision Notes

**Topics:** Scheduling Scenarios, Taints & Tolerations, Image & Restart Policies, Pod Lifecycle & States, and Container Probes.

## 1. Scheduling Scenario: 3 Identical Nodes vs. 4 Identical Pods

**Assumptions:** All 3 nodes have identical CPU/RAM capacity; all 4 pods have identical resource `requests`.

| Dimension                    | Automatic Scheduling (Default)                                                             | Hard Pod Anti-Affinity (`hostname`)                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| **Final Pod Layout**         | **2 - 1 - 1** (4 Running, 0 Pending)                                                       | **1 - 1 - 1** (3 Running, **1 Pending**)                                       |
| **Scheduler Phase**          | **Scoring** (`LeastAllocated` picks node with highest % free CPU/RAM; breaks tie on Pod 4) | **Filtering** (eliminates any node already running a matching pod)             |
| **What Happens to Pod 4?**   | Scheduled onto a node that already has 1 pod                                               | Stuck in `Pending` (`0/3 nodes are available`)                                 |
| **How to Fix / Alternative** | N/A (all 4 pods run)                                                                       | Add a 4th node OR switch to soft `preferredDuringScheduling...` (yields 2-1-1) |

**Follow-up Interview Check:** With `topologySpreadConstraints` (`maxSkew: 1`, `whenUnsatisfiable: DoNotSchedule`), all 4 pods schedule in a **2 - 1 - 1** layout because skew (2 - 1 = 1) is within limit.

## 2. Taints & Tolerations Effects

| Taint Effect       | New Pods (without Toleration)                       | Existing Running Pods (without Toleration)                                   | Key Exam / Interview Rule                                |
| ------------------ | --------------------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------- |
| `NoSchedule`       | **Blocked** (stays `Pending`)                       | **Unaffected** (continues running)                                           | Hard restriction at scheduling time only; zero eviction. |
| `PreferNoSchedule` | **Avoided** (placed only if no other node has room) | **Unaffected** (continues running)                                           | Soft scheduling preference; not a hard block.            |
| `NoExecute`        | **Blocked** (stays `Pending`)                       | **Evicted immediately** (unless tolerated or delayed by `tolerationSeconds`) | Controls both scheduling AND runtime eviction.           |

## 3. `imagePullPolicy` & `restartPolicy`

| Setting                         | Scope & Default                                                                                                          | Key Behavior & Exam Traps                                                                                                                                                                                                                        |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `imagePullPolicy: IfNotPresent` | <p>Container level.<br>Default for any explicit tag other than <code>:latest</code> (e.g., <code>nginx:1.25</code>).</p> | Pulls image only if missing from local node cache. **Trap:** Overwriting a mutable tag in the registry will not update nodes that already cached that tag. (`:latest` or no tag defaults to `Always`).                                           |
| `restartPolicy: Always`         | <p>Pod level.<br>Default for Pods, Deployments, ReplicaSets, DaemonSets.</p>                                             | Restarts terminated containers (whether exit `0` or non-zero) on the **exact same node** using exponential backoff (`10s → 20s → 40s ... 5m`). **Trap:** Deployments/DaemonSets only allow `Always` (`OnFailure`/`Never` are for Jobs/CronJobs). |

## 4. Pod Lifecycle Phases vs. Container States

| Pod Phases (`status.phase`)                                                                                                                                                                                                                                                                                                                                                                                                                               | Container States (`status.containerStatuses.state`)                                                                                                                                                                                                                                                                                                                                    |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <ul><li><code>Pending</code>: Accepted by cluster, waiting for scheduling, image pull, or PVC mount.</li><li><code>Running</code>: Bound to a node; at least one container is running or restarting.</li><li><code>Succeeded</code>: All containers exited with <code>0</code> (won't restart).</li><li><code>Failed</code>: All containers terminated; at least one exited non-zero.</li><li><code>Unknown</code>: Kubelet communication lost.</li></ul> | <ul><li><code>Waiting</code>: Not yet running (e.g., <code>ContainerCreating</code>, <code>ImagePullBackOff</code>, <code>CrashLoopBackOff</code>).</li><li><code>Running</code>: Executing normally.</li><li><code>Terminated</code>: Exited or killed (records <code>exitCode</code> &#x26; <code>reason</code> such as <code>Completed</code> or <code>OOMKilled</code>).</li></ul> |

| Status                 | Category                       | Root Cause                                                                                           | First Troubleshooting Step                                  |
| ---------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `Pending`              | Pod Phase                      | No feasible node (CPU/RAM full, unmatched affinity/nodeSelector, un-tolerated taint) or unbound PVC. | `kubectl describe pod <pod>` (check **Events**)             |
| `ImagePullBackOff`     | Container State (`Waiting`)    | Wrong image name/tag, missing `imagePullSecrets`, or registry unreachable.                           | `kubectl describe pod <pod>` (check image URI & pull error) |
| `CrashLoopBackOff`     | Container State (`Waiting`)    | App crashes repeatedly on start, bad `command/args`, or failing `livenessProbe`.                     | `kubectl logs <pod> --previous`                             |
| `OOMKilled` (Exit 137) | Container State (`Terminated`) | Container exceeded `resources.limits.memory`; Linux OOM killer sent `SIGKILL` (128+9).               | `kubectl describe pod <pod>` (verify `Reason: OOMKilled`)   |

## 5. Container Probes: Restarts vs. Traffic Removal

Probes are executed by **kubelet** on the node using `httpGet`, `tcpSocket`, `exec`, or `grpc`.

| Probe Type                                             | Question It Answers                            | Action When Probe Fails                                                                                                                              | Action When Probe Succeeds                                              |
| ------------------------------------------------------ | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| <p><code>livenessProbe</code><br>Triggers Restart</p>  | Is the app alive or stuck in a deadlock?       | **Kubelet kills & restarts the container** (subject to `restartPolicy`). Does _not_ directly remove Pod from Service endpoints until restart begins. | Container continues running normally.                                   |
| <p><code>readinessProbe</code><br>Controls Traffic</p> | Is the app ready to serve user requests?       | **Removes Pod IP from Service Endpoints** (stops receiving traffic). Does **NOT** restart the container.                                             | Adds Pod IP back to Service Endpoints so traffic resumes.               |
| <p><code>startupProbe</code><br>Protects Slow Boot</p> | Has a slow-starting app finished initializing? | **Kubelet kills & restarts the container** if `failureThreshold` is exceeded. Blocks `liveness` & `readiness` probes while running.                  | Hands over control permanently to `livenessProbe` and `readinessProbe`. |

### Key Timing Fields & Exam Traps

* **Core Fields:** `initialDelaySeconds` (wait before first check), `periodSeconds` (check interval, default 10s), `timeoutSeconds` (response deadline, default 1s), `failureThreshold` (consecutive failures before action, default 3), `successThreshold` (consecutive passes to recover, default 1).
* **Trap 1 — Deadlock loop without `startupProbe`:** If a legacy Java app takes 90s to boot and `livenessProbe` fails after 30s, kubelet will infinitely kill and restart it before it ever starts. Fix: Add a `startupProbe` (e.g., `failureThreshold: 30` × `periodSeconds: 5` = 150s max boot window).
* **Trap 2 — `readinessProbe` vs. `livenessProbe` during DB outage:** Do _not_ fail a `livenessProbe` when an external database goes down—restarting your app pods won't fix the DB and causes cascading restarts. Fail the `readinessProbe` instead so traffic pauses until the DB recovers.

```yaml
spec:
  containers:
  - name: web-app
    image: my-app:1.2
    startupProbe:
      httpGet: { path: /healthz, port: 8080 }
      failureThreshold: 30   # Up to 30 * 5s = 150s to start
      periodSeconds: 5
    livenessProbe:
      httpGet: { path: /healthz, port: 8080 }
      periodSeconds: 10
      failureThreshold: 3    # Restarts container after 3 failures
    readinessProbe:
      httpGet: { path: /ready, port: 8080 }
      periodSeconds: 5
      failureThreshold: 2    # Removes from Service endpoints after 2 failures
```
