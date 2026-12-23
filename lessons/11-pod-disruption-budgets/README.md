# Lesson 11: Pod Disruption Budgets

## Goal

Protect replicated workloads during voluntary disruptions. This lesson shows
how a PodDisruptionBudget (PDB) affects eviction and `kubectl drain` behavior.

This exercise assumes a disposable single-node cluster. It demonstrates PDB
status and eviction accounting, but cannot demonstrate cross-node high
availability or replacement of evicted Pods onto another node.

## Prerequisites

Use a disposable single-node cluster. Draining a node affects workloads across
namespaces; do not use a production or shared cluster for this exercise. List
the nodes, then replace the placeholder with your lab node's name. Keep the
same shell for the commands that use `NODE`:

```sh
sudo kubectl get nodes
NODE='REPLACE_WITH_DISPOSABLE_NODE_NAME'
sudo kubectl get node "$NODE"
```

On the local computer, create and type:

```text
lessons/11-pod-disruption-budgets/pdb.yaml
```

Make it available in the environment configured to access your cluster.

Before applying the PDB, scale `nginx-web` to two replicas:

```sh
sudo kubectl scale deployment nginx-web -n kube-by-hand --replicas=2
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
sudo kubectl get deployment,pod -n kube-by-hand -l app=nginx-web
```

Both replicas run on the single node. A PDB does not add replicas or add nodes;
it only limits API-initiated voluntary evictions.

## Apply the PDB

```sh
sudo kubectl apply --dry-run=server -f lessons/11-pod-disruption-budgets/pdb.yaml
sudo kubectl apply -f lessons/11-pod-disruption-budgets/pdb.yaml
```

Inspect the PDB:

```sh
sudo kubectl get poddisruptionbudget nginx-web-pdb -n kube-by-hand
sudo kubectl describe poddisruptionbudget nginx-web-pdb -n kube-by-hand
sudo kubectl get poddisruptionbudget nginx-web-pdb -n kube-by-hand -o yaml
```

A healthy two-Pod Deployment with `minAvailable: 1` should show:

- `EXPECTED PODS: 2`
- `CURRENT HEALTHY: 2`
- `ALLOWED DISRUPTIONS: 1`

The last value means one matching Pod can be voluntarily evicted while keeping
at least one healthy Pod available.

## Test PDB Admission

Use node drain for a real PDB exercise. `kubectl drain` uses API-initiated
 eviction and respects the PDB:

Drain the only node:

```sh
sudo kubectl drain "$NODE" \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --timeout=60s
```

If the standalone `kube-by-hand/configmap-demo` Pod from an earlier lesson is
listed as blocking the drain, inspect it first. Delete it only if you created
it for that lesson and no longer need it:

```sh
sudo kubectl get pod configmap-demo -n kube-by-hand -o wide
sudo kubectl delete pod configmap-demo -n kube-by-hand
sudo kubectl uncordon "$NODE"
sudo kubectl drain "$NODE" \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --timeout=60s
```

A standalone Pod has no controller to recreate it after deletion. Do not use
`--force` for this PDB exercise; delete the standalone Pod explicitly instead.

Observe the node, Pods, and PDB:

```sh
sudo kubectl get node -o wide
sudo kubectl get pod -n kube-by-hand -l app=nginx-web -o wide
sudo kubectl get poddisruptionbudget nginx-web-pdb -n kube-by-hand
sudo kubectl describe poddisruptionbudget nginx-web-pdb -n kube-by-hand
```

On a one-node cluster, replacements cannot move to another Node. The node is
cordoned, so replacement Pods may remain Pending. The PDB still controls which
voluntary evictions are allowed.

Restore the node:

```sh
sudo kubectl uncordon "$NODE"
sudo kubectl get node,pod -n kube-by-hand
```

## Questions

<details>
<summary>1. What does a PodDisruptionBudget protect against?</summary>

It protects against API-initiated voluntary disruptions such as node drains.
It does not prevent involuntary disruptions, direct Pod deletion, or workload
rollout behavior.

</details>

<details>
<summary>2. What does <code>ALLOWED DISRUPTIONS</code> represent?</summary>

It is the number of matching Pod evictions that the disruption controller allows
under the current PDB status and healthy Pod count.

</details>

<details>
<summary>3. Why is cross-node availability not demonstrated here?</summary>

On a single-node cluster, replacements cannot be scheduled on another node, so
the exercise demonstrates PDB accounting and eviction control rather than
fault tolerance across multiple nodes.

</details>

<details>
<summary>4. What happens if <code>minAvailable: 1</code> and two Pods are healthy?</summary>

One matching Pod can be disrupted voluntarily while the PDB keeps at least one
healthy Pod available.

</details>

<details>
<summary>5. What happens if <code>minAvailable</code> equals the replica count?</summary>

The PDB allows zero voluntary disruptions for that workload. For example,
`kubectl drain` can block until the PDB or workload scale changes.

</details>

<details>
<summary>6. Why should PDB selectors match workload labels carefully?</summary>

The PDB protects all Pods selected by its selector. It should select exactly the
application Pods you intend to protect, and it should not overlap another PDB
as an ongoing configuration.

</details>

## Official References

- [PodDisruptionBudgets](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
- [Pod Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Safely Drain a Node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)

## Cleanup

```sh
sudo kubectl uncordon "$NODE"
sudo kubectl delete -f lessons/11-pod-disruption-budgets/pdb.yaml
sudo kubectl scale deployment nginx-web -n kube-by-hand --replicas=1
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```
