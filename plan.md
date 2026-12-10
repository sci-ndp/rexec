# rexec TODO

## 1. Abuse Prevention

Enforcement layer: K8s limits vs. app-level throttling. Monitor egress traffic and pod CPU.

**Done** (details in [CHANGELOG](CHANGELOG.md)):

- a. Requirements injection: requirements ship as a mounted ConfigMap (`pip install -r`), direct URL refs rejected. [changelog](https://github.com/sci-ndp/rexec/blob/41b175afec8a3e1ea17416d27b4acafa8a7893bc/CHANGELOG.md?plain=1#L11)
- b. CPU / memory / ephemeral-storage requests + limits on every rexec-server pod. [changelog](https://github.com/sci-ndp/rexec/blob/41b175afec8a3e1ea17416d27b4acafa8a7893bc/CHANGELOG.md?plain=1#L20)
- c. Respawn with different requirements no longer silently "succeeds": `/spawn` now creates, no-ops, or returns 409 unless `force_reinstall=true`. [changelog](https://github.com/sci-ndp/rexec/blob/41b175afec8a3e1ea17416d27b4acafa8a7893bc/CHANGELOG.md?plain=1#L24)
- d. Broker control port binds to 127.0.0.1 and is no longer a NodePort (broker 0.0.9, Dec 10, 2026).

**Open:**

- e. Cache the broker's per-message token check (`broker.py` / `auth.py`). Every message makes an uncached, 10s-timeout HTTP call inside the single-threaded proxy loop; this is the flooding risk. Short-TTL cache first, move the check off the loop later.
- f. Grafana: confirm `container_cpu_usage_seconds_total{namespace=~"rexec-server-.*"}` is scraped, add a panel + one alert rule. No code change.

## 2. Reliability & Crash Handling

- Crash feedback: status endpoint / callback / error code, e.g. `client.rexec_server_status()` for health and crash status
- Systematic crash testing: broker crash, pod crash, network partition
- Client waits forever if the server dies mid-call: `ExecStream` calls `recv_multipart()` with no timeout (pod eviction, `force_reinstall` from another session, broker restart). Fix: server sends a heartbeat event every ~10s during a call; client polls with ~3× timeout and raises.

## 3. Security & Isolation

- Define the security model (trust boundaries, threat actors, scope)
- Define the isolation model (namespace, network, filesystem per pod); document promised vs. best-effort guarantees
- Show the mechanism: K8s namespaces, network policies, RBAC
- ? Access token legitimacy check
- Server impersonation (most serious open issue): the broker routes by a server identity the server declares itself (`REXEC_USER_ID`). User code in any server pod can connect to broker port 5560 as another user while that user's server is down or still starting, receive their function + args, and reply with a dill payload their client unpickles. Fix: deploy API issues a per-server secret (k8s Secret); broker routes only to servers that present it. NetworkPolicies alone don't fix it.
- No NetworkPolicy, securityContext or ResourceQuota on server namespaces; server pods run as root with full egress.
- Deploy API logs raw bearer tokens and full user info (`api/services/auth.py`, `print`s on lines 31, 69).
- Deploy API ClusterRole can delete any namespace in the cluster (RBAC can't scope to the `rexec-server-` prefix); only the API code limits it.

Refs:
[MITRE ATT&CK guide](https://www.eccouncil.org/cybersecurity-exchange/security-operation-center/mitre-attack-framework-guide/) ·
[NRP security tools](https://nrp.ai/documentation/admindocs/cluster/security-tools/) ·
[NRP network](https://nrp.ai/documentation/admindocs/participating/network/)

## 4. Performance Benchmarking

Decompose latency into 3 phases (core paper contribution):

- Cold start: pod spawn (Server Deploy API + K8s scheduling)
- Broker transit: ZeroMQ ROUTER/DEALER overhead
- Execution: pure remote Python runtime

Scenarios, 100 runs each, average:

0. local run
1. existing server, submit code
2. new server: spawn, then submit code
3. existing server, new requirements: respawn, then submit code

Also run on an HPC-coupled setup + staging for comparison. Limitation: requirements are predefined.

Before benchmarking: pin the server code. Server pods `git clone` SciDx-rexec-server `master` at startup, so every push ships to new pods immediately and the clone inflates cold start. Pin a tag (or bake an image per Python version).

Paper framing: same compute, so not faster (overhead); argue the use cases / why.

## 5. Server Lifecycle & Shutdown

DD: July 2, 2026

- Auto-shutdown for idle/completed servers. Note: servers keep heartbeating while idle, so detect idleness from each user's last *call* (broker), not last heartbeat; the broker's `server_last_seen` is written but never read.
- ~~User-controlled shutdown~~ done: `/terminate` + `terminate_environment()`
- Max-duration policy for long jobs (timeout, grace period, warning)
- ? Lifecycle state spec (pending → running → completed/failed/killed)

Scheduling & triggers:

- Scheduled (cron-like) and event-triggered function execution
- Consistent semantics across scheduled / triggered / on-demand jobs

## 6. Execution Output & Demo

- `@remote_func_demo` with detailed output capture
- Example: collect remote output → local `.txt`

## 7. Staging Integration

- Interact with data in DataSpaces
