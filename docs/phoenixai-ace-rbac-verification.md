# Strict ACE RBAC verification — phoenixai-engine (two clusters)

The 2026-12-02 run below shows **phoenixai-engine 4.1.7** (`kube-anywhere` chart 2.2.0, operator and console v2.2.0) deployed on two live AWC workload clusters. Both instances are `Running`. The engine RBAC is applied on both clusters, is identical on both, and is enforced: the engine ServiceAccount can do what the engine needs and nothing else. The comparison found no differences beyond generated names.

**Recorded:** 2026-12-02 (UTC)  
**Instances:** `phoenixai-01-phoenixai` (cluster 01) and `goes-phoenixai-02-phoenixai` (cluster 02), both `phoenixai-engine` 4.1.7  
**Evidence below** is from direct workload-cluster kubeconfigs. There was no console (ace-hub) kubeconfig, so the control-plane objects are not covered. See [What this does not prove](#what-this-does-not-prove).

---

## Success criteria (all required)

| # | Check | Cluster 01 | Cluster 02 |
|---|--------|------------|------------|
| 1 | Deployed `Role` + `ClusterRole` pass ACE Hub `ValidateEngineRBAC` | **PASS** | **PASS** |
| 2 | Deployed `Role` and `ClusterRole` rules are identical on both clusters | **PASS** (exact) | **PASS** (exact) |
| 3 | No `ace-operator-manager-cluster-admin` ClusterRoleBinding | **PASS** (NotFound) | **PASS** (NotFound) |
| 4 | Per-EngineInstance RBAC `<ei-ns>-engine` (+ Kyverno mirror + impersonate) | **PASS** | **PASS** |
| 5 | `EngineInstance` Running; `spec.serviceAccountName` set | **PASS** | **PASS** |
| 6 | Flux `HelmRelease` sets `spec.serviceAccountName`; chart creates no RBAC and uses the engine SA | **PASS** | **PASS** |
| 7 | PhoenixAI CRDs installed with engine CRD-owner labels | **PASS** | **PASS** |
| 8 | Granted permissions work (`auth can-i`, server dry-run) | **PASS** | **PASS** |
| 9 | Ungranted permissions are refused (RBAC and Kyverno) | **PASS** | **PASS** |
| 10 | No `Forbidden` in operator, console, helm-controller or ace-operator logs for the instance | **PASS** | **PASS** |
| 11 | `PhoenixAICluster` `running` (FE, CN); console login works | **PASS** | **PASS** |

---

## 1. Validate the deployed RBAC

The `Role` and `ClusterRole` that ACE Hub applied were exported from each cluster and run through the same gate ACE Hub uses. From `awc-core/services/ace-hub`:

```bash
# export the deployed rules of one cluster as a Role + ClusterRole file
{ kubectl get clusterrole "${NS}-engine" -o json \
    | jq '{apiVersion:"rbac.authorization.k8s.io/v1",kind:"ClusterRole",metadata:{name:"engine-clusterrole"},rules:.rules}'
  kubectl get role -n "$NS" "${NS}-engine" -o json \
    | jq '{apiVersion:"rbac.authorization.k8s.io/v1",kind:"Role",metadata:{name:"engine-role"},rules:.rules}'
} | yq -p=json -o=yaml > /tmp/deployed-rbac.yaml
go run ./cmd/validate-engine-rbac /tmp/deployed-rbac.yaml
```

**Observed output** (awc-core `main` at `ce5297da2`):

```
PASS: /tmp/rbac/c01-deployed.yaml (1 ClusterRole, 1 Role)
PASS: /tmp/rbac/c02-deployed.yaml (1 ClusterRole, 1 Role)
```

The deployed `ClusterRole` holds only cluster-scoped resources: `customresourcedefinitions` (`create`, `get`, `patch`, `update`; no `delete`) and `storageclasses` (`get`, `list`, `watch`). Everything namespaced is on the `Role` (16 rules).

---

## 2. Workload cluster access

Both workload clusters were reached with their own kubeconfigs (Kubernetes **v1.36.2** on both).

```bash
export KUBECONFIG=<workload-kubeconfig>
```

| Item | **Cluster 01** | **Cluster 02** |
|------|----------------|----------------|
| Kubeconfig | `phoenixai-cluster-01-kube-config.yaml` | `goes-phoenixai-cluster-02-kube-config.yaml` |
| Console blueprint / instance | `phoenixai-01` | `goes-phoenixai-02` |
| `NS` (EngineInstance namespace) | `c00f-phoenixai-01-71e7ed` | `c00g-goes-phoenix-78f57c` |
| `EI` (EngineInstance name) | `phoenixai-01-phoenixai` | `goes-phoenixai-02-phoenixai` |

```bash
# cluster 01
NS=c00f-phoenixai-01-71e7ed;   EI=phoenixai-01-phoenixai
# cluster 02
NS=c00g-goes-phoenix-78f57c;   EI=goes-phoenixai-02-phoenixai
```

### 2.1 ace-operator

Same image and args on both clusters (`ace-controller:0.2.1-b135`); no strict-RBAC flag is needed. The check that matters is the absent cluster-admin binding:

```
$ kubectl get clusterrolebinding ace-operator-manager-cluster-admin
Error from server (NotFound): clusterrolebindings.rbac.authorization.k8s.io "ace-operator-manager-cluster-admin" not found
```

### 2.2 Scoped engine RBAC (ACE Hub)

Both clusters carry the same set of objects, named for their own namespace:

```
role/<NS>-engine
rolebinding/<NS>-engine
rolebinding/<NS>-impersonate                 # -> ClusterRole ace-hub-sa-impersonator
clusterrole/<NS>-engine
clusterrole/<NS>-engine-kyverno
clusterrolebinding/<NS>-engine
clusterrolebinding/<NS>-engine-kyverno
```

Binding subjects (identical in shape on both):

| Binding | Role | Subjects |
|---------|------|----------|
| `rolebinding/<NS>-engine` | `Role/<NS>-engine` | engine SA, `ace-operator-controller-manager@ace-operator-system`, `helm-controller@flux-system` |
| `clusterrolebinding/<NS>-engine` | `ClusterRole/<NS>-engine` | same three |
| `rolebinding/<NS>-impersonate` | `ClusterRole/ace-hub-sa-impersonator` | `helm-controller@flux-system`, `ace-operator-controller-manager@ace-operator-system` |
| `clusterrolebinding/<NS>-engine-kyverno` | `ClusterRole/<NS>-engine-kyverno` | `kyverno-background-controller@ccf-kyverno` |

The `-engine-kyverno` ClusterRole carries the same rules as the namespaced `Role`, so Kyverno's background controller can read what the engine may create. This is the Kyverno mirror the older document refers to.

**Rules are identical on both clusters.** The rule sets from cluster 01 and cluster 02, sorted and compared as JSON:

| Object | Rules | Cluster 01 vs 02 |
|--------|-------|------------------|
| `Role` `<NS>-engine` | 16 | identical |
| `ClusterRole` `<NS>-engine` | 2 | identical |
| `ClusterRole` `<NS>-engine-kyverno` | 16 (same as the `Role`) | identical |

### 2.3 EngineInstance and ServiceAccount

```
cluster 01  serviceAccountName=phoenixai-01-phoenixai      phase=Running  engine=phoenixai-engine--4-1-7
cluster 02  serviceAccountName=goes-phoenixai-02-phoenixai phase=Running  engine=phoenixai-engine--4-1-7
```

Conditions on both: `Ready=True` (`AllResourcesReady`), `PruneConverged=True`, `ProvidesPublished=True`. The instance waits on `Deployment/kube-anywhere-operator`, `StatefulSet/kube-anywhere-console` and its `HelmRelease`.

ServiceAccounts in each namespace: the engine SA and `default`. The chart created none (`serviceAccount.create: false`).

### 2.4 Flux + kube-anywhere chart (strict template path)

| Object | Expected | Cluster 01 | Cluster 02 |
|--------|----------|------------|------------|
| `HelmRelease` | Ready, chart `kube-anywhere@2.2.0` | `phoenixai-01-430bc5` Ready | `goes-phoenix-db61a1` Ready |
| `HelmRelease` `spec.serviceAccountName` | engine SA | `phoenixai-01-phoenixai` | `goes-phoenixai-02-phoenixai` |
| `operator.global.rbac.create` | `false` | `false` | `false` |
| `operator.global.rbac.serviceAccount.name` | engine SA | engine SA | engine SA |
| `operator.phoenixAIOperator.watchNamespace` | instance NS | `c00f-phoenixai-01-71e7ed` | `c00g-goes-phoenix-78f57c` |
| `anywhere.rbac.create` | `false` | `false` | `false` |
| `anywhere.serviceAccount` | `create: false`, engine SA | yes | yes |
| Operator Deployment SA | engine SA | engine SA | engine SA |
| Console StatefulSet SA | engine SA | engine SA | engine SA |
| FE / CN StatefulSets SA | `default` (no API access needed) | `default` | `default` |

No chart-owned operator ClusterRole or binding exists; only the ACE-managed `<NS>-engine` objects.

### 2.5 CRD ownership (Kyverno)

All three CRDs carry the same labels on both clusters, and the Flux labels name each cluster's own release:

```
phoenixaiclusters.phoenixdata.ai
phoenixaicngroups.phoenixdata.ai
phoenixaiwarehouses.phoenixdata.ai
  hub.ecosystem.awc.cloudera.com/crd-owner-kind=engine
  hub.ecosystem.awc.cloudera.com/crd-owner-name=phoenixai-engine
```

### 2.6 Runtime

```
$ kubectl get phoenixaicluster -n $NS
NAME            PHASE     FESTATUS   CNSTATUS   FEPROXYSTATUS
kube-anywhere   running   running    running
```

Both clusters: operator 1/1, FE 1/1, CN 1/1, console 1/1, zero restarts on the current pods. The console `HTTPRoute` and mesh `AuthConfig` (created by the engine template through the `Role`) exist on both. The console's admin login returned `200` (cluster 01 shows `/api/v1/auth/admin/login`).

---

## 3. Permission tests

These run as the engine ServiceAccount with `kubectl auth can-i --as=system:serviceaccount:$NS:$EI` (needs a kubeconfig that may impersonate). Results are identical on both clusters.

### 3.1 Granted (expected `yes`)

| Check | Result |
|-------|--------|
| `create deployments.apps`, `create statefulsets.apps` in `$NS` | yes |
| `get secrets` in `$NS` | yes |
| `create pods --subresource=exec` in `$NS` (console exec presets) | yes |
| `get pods --subresource=log` in `$NS` (console support bundles) | yes |
| `create phoenixaiclusters.phoenixdata.ai`, `update .../status` in `$NS` | yes |
| `create httproutes.gateway.networking.k8s.io`, `authconfigs.security.awc.cloudera.com` in `$NS` | yes |
| `create leases.coordination.k8s.io` in `$NS` (leader election) | yes |
| `get`/`list`/`watch storageclasses` (cluster-scoped) | yes |
| `create`/`update`/`patch customresourcedefinitions` (cluster-scoped) | yes |

### 3.2 Refused (expected `no`)

| Check | Result |
|-------|--------|
| `create helmreleases` / `helmrepositories` in `$NS` (ace-operator creates these, not the engine) | no |
| `delete customresourcedefinitions` | no |
| `list customresourcedefinitions` | no |
| `create clusterroles` / `clusterrolebindings` | no |
| `create roles` / `rolebindings` in `$NS` | no |
| `get secrets` in `kube-system`, `flux-system`; `get secrets` in all namespaces | no |
| `create deployments.apps`, `create phoenixaiclusters` in `default` | no |
| `create pods --subresource=exec` in `kube-system`, `default`; `get pods --subresource=log` in `kube-system` | no |
| `list nodes`, `list namespaces`, `create namespaces` | no |
| `create pods`, `ingresses`, `networkpolicies` in `$NS` (not in the Role) | no |
| `impersonate serviceaccounts` in `$NS` | no |
| `*` on `*` | no |

### 3.3 Server dry-run, with Kyverno in the path

Run as the engine SA with `--dry-run=server`; nothing was changed.

| Action | Cluster 01 | Cluster 02 |
|--------|------------|------------|
| Patch own CRD `phoenixaiclusters.phoenixdata.ai` | `patched` | `patched` |
| Patch platform CRD `helmreleases.helm.toolkit.fluxcd.io` | **denied** by Kyverno `awc-guard-crd-owner` | **denied** by Kyverno `awc-guard-crd-owner` |
| Create a Secret in `$NS` | created (dry run) | created (dry run) |
| Create a Secret in `default` | Forbidden (RBAC) | Forbidden (RBAC) |
| Create a ClusterRoleBinding to `cluster-admin` | Forbidden (RBAC) | Forbidden (RBAC) |
| Create a RoleBinding to `cluster-admin` in `$NS` | Forbidden (RBAC) | Forbidden (RBAC) |

The Kyverno message for the platform CRD (both clusters):

```
CustomResourceDefinition helmreleases.helm.toolkit.fluxcd.io declares the platform-owned API group
helm.toolkit.fluxcd.io, which engine phoenixai-engine may not define or change.
```

This is the case the `ClusterRole` alone cannot stop: RBAC lets the SA patch any CRD, and the `awc-guard-crd-owner` policy confines it to CRDs the engine already owns.

---

## 4. Cluster 01 vs cluster 02

| Item | **Cluster 01** | **Cluster 02** |
|------|----------------|----------------|
| Kubernetes | v1.36.2 | v1.36.2 |
| `Engine` | `phoenixai-engine--4-1-7` (Ready) | `phoenixai-engine--4-1-7` (Ready) |
| EngineInstance namespace | `c00f-phoenixai-01-71e7ed` | `c00g-goes-phoenix-78f57c` |
| EngineInstance / engine SA | `phoenixai-01-phoenixai` | `goes-phoenixai-02-phoenixai` |
| EngineInstance phase | Running | Running |
| Namespaced **Role** | `c00f-phoenixai-01-71e7ed-engine` (16 rules) | `c00g-goes-phoenix-78f57c-engine` (16 rules) |
| **ClusterRole** / **CRB** (engine) | `c00f-phoenixai-01-71e7ed-engine` (2 rules) | `c00g-goes-phoenix-78f57c-engine` (2 rules) |
| **ClusterRole** / **CRB** (Kyverno) | `c00f-phoenixai-01-71e7ed-engine-kyverno` | `c00g-goes-phoenix-78f57c-engine-kyverno` |
| **RoleBinding** (Flux impersonate) | `c00f-phoenixai-01-71e7ed-impersonate` | `c00g-goes-phoenix-78f57c-impersonate` |
| Flux **HelmRelease** | `phoenixai-01-430bc5` (Ready, v2) | `goes-phoenix-db61a1` (Ready, v2) |
| `HelmRelease.spec.serviceAccountName` | `phoenixai-01-phoenixai` | `goes-phoenixai-02-phoenixai` |
| `watchNamespace` | `c00f-phoenixai-01-71e7ed` | `c00g-goes-phoenix-78f57c` |
| Operator pod SA | engine SA | engine SA |
| Console pod SA | engine SA | engine SA |
| `PhoenixAICluster` | `kube-anywhere` running (FE, CN running) | `kube-anywhere` running (FE, CN running) |
| `ace-operator-manager-cluster-admin` | NotFound | NotFound |
| `can-i` matrix (section 3) | same | same |
| `Forbidden` in logs | 0 | 0 |

**Isolation:** the two instances run on separate workload clusters. Each has its own `c00f-` or `c00g-` namespace, its own engine SA, and its own `<NS>-engine` objects. The rules are the same, but every binding points at that cluster's own namespace and SA.

```bash
# Re-check both clusters from your own kubeconfig paths
for pair in "$KC1:c00f-phoenixai-01-71e7ed:phoenixai-01-phoenixai" \
            "$KC2:c00g-goes-phoenix-78f57c:goes-phoenixai-02-phoenixai"; do
  IFS=: read -r KC NS EI <<< "$pair"
  KUBECONFIG="$KC" kubectl get engineinstance -n "$NS" "$EI" \
    -o jsonpath="ns=${NS} sa={.spec.serviceAccountName} phase={.status.phase}{\"\n\"}"
done
```

---

## What this does not prove

- **Console cluster (ace-hub).** There was no console kubeconfig. The `EngineDeployment`, ace-hub args and the validation gate running at deploy time are not observed. Only the objects it produced on the workload clusters, and the `ValidateEngineRBAC` run on their exported rules in section 1, are.
- **First install did not go clean.** Both `HelmRelease` objects are on revision 2. Cluster 01's events show `InstallFailed` ("stalled resources: StatefulSet kube-anywhere-console Failed") with console and init-password pods in back-off. Helm's remediation retry then succeeded. No `Forbidden` appears in the current logs or events for the namespace, so the evidence does not point to RBAC. The first console crash logs are gone, so the cause is not confirmed. If installs keep needing the retry, capture the console's first-start logs.
- **Console features that use RBAC at runtime.** Exec presets, log files and support bundles are covered by `can-i` only. They were not driven through the console UI.
- **Operator paths that depend on optional features.** PVC expansion (the `storageclasses` rule), HPA, PodDisruptionBudgets and CronJobs were not triggered by a scaling or resize test. Whether the `Role` is *complete* for those paths is not shown by this run.
- **Source repo.** The deployed rules were not compared with the engine's source files. Both clusters were deployed from the same engine version (`phoenixai-engine` 4.1.7), so they agree with each other, but that does not show they match what was published.
- **Kyverno policy matrix.** Only `awc-guard-crd-owner` was exercised, plus the CRD owner labels and the `-engine-kyverno` mirror.
- **SQL workload.** FE and CN report `running`, but no query was run.

---

## Quick re-check script

```bash
# workload cluster
NS=<engine-instance-namespace>
EI=<engine-instance-name>      # also the engine ServiceAccount name
AS="--as=system:serviceaccount:$NS:$EI"

kubectl get engineinstance -n "$NS" "$EI" -o jsonpath='sa={.spec.serviceAccountName} phase={.status.phase}{"\n"}'
kubectl get role,rolebinding -n "$NS" | grep "${NS}-"
kubectl get clusterrole,clusterrolebinding | grep "${NS}-"
kubectl get clusterrolebinding ace-operator-manager-cluster-admin   # expect NotFound
kubectl get helmrelease -n "$NS" -o json | jq -r '.items[] | "\(.metadata.name) sa=\(.spec.serviceAccountName)"'
kubectl get deploy,sts -n "$NS" -o json | jq -r '.items[] | "\(.kind)/\(.metadata.name) sa=\(.spec.template.spec.serviceAccountName)"'

# expect yes
kubectl auth can-i $AS create statefulsets.apps -n "$NS"
kubectl auth can-i $AS create pods --subresource=exec -n "$NS"
# expect no
kubectl auth can-i $AS create helmreleases.helm.toolkit.fluxcd.io -n "$NS"
kubectl auth can-i $AS create clusterrolebindings.rbac.authorization.k8s.io
kubectl auth can-i $AS get secrets -n kube-system
kubectl $AS patch crd helmreleases.helm.toolkit.fluxcd.io --type=merge \
  -p '{"metadata":{"annotations":{"x":"1"}}}' --dry-run=server        # expect Kyverno denial

# rules identical across clusters: run on each cluster and compare the hashes
kubectl get role -n "$NS" "${NS}-engine" -o json | jq -S '.rules | sort_by(tojson)' | md5
kubectl get clusterrole "${NS}-engine" -o json | jq -S '.rules | sort_by(tojson)' | md5
```

---

---

## Mental model: operator runtime vs Helm install vs RBAC

PhoenixAI on AWC is **operator-based at runtime** and **Helm-based for install**, the same shape as the StarRocks engine.

| Layer | What it is |
|-------|------------|
| **Runtime** | The PhoenixAI operator reconciles `PhoenixAICluster` (`phoenixdata.ai`) and owns FE and CN workloads. The console (`anywhere`) runs next to it. |
| **Install on AWC** | ace-operator creates one Flux `HelmRelease` for the **kube-anywhere** umbrella chart. It installs the operator Deployment, the `PhoenixAICluster` CR and the console in one release. |
| **Permissions** | ACE Hub applies the engine RBAC per EngineInstance and binds it to the **EngineInstance ServiceAccount**. ace-operator creates the Flux objects as itself. Flux installs the chart **as that SA** (`HelmRelease.spec.serviceAccountName`). The operator and the console run as it too. The SA holds no `HelmRepository` or `HelmRelease` rules. |

```
EngineInstance (ACE Hub)
  -> ace-operator: HelmRelease + spec.serviceAccountName = engine SA
    -> Flux helm-controller (impersonates engine SA)
      -> kube-anywhere chart:
          · PhoenixAI operator Deployment    (watchNamespace = instance NS)
          · PhoenixAICluster CR              (operator reconciles)
          · console StatefulSet              (runs as engine SA)
          · chart RBAC templates             OFF (rbac.create: false)
      -> permissions: <NS>-engine Role + ClusterRole via ACE Hub
```
