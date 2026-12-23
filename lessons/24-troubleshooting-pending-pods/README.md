# Lesson 24: Troubleshooting Pending Pods

## Goal

Use scheduler Events to diagnose a Pod that cannot be placed, then repair the
Deployment and verify the rollout.

## What Does Pending Mean?

`Pending` means a Pod has been accepted but is not yet running. It can be
waiting for scheduling, image download, or other setup. The status alone does
not identify the cause; inspect the Pod's conditions and Events.

This exercise deliberately requests a node label that does not exist in the
disposable cluster. It does not modify any node labels.

## Create the Workload

Type this manifest into `deployment.yaml` in this lesson directory:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pending-demo
  namespace: pending-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pending-demo
  template:
    metadata:
      labels:
        app: pending-demo
    spec:
      nodeSelector:
        learning.kube-by-hand.dev/placement: nonexistent
      containers:
        - name: app
          image: busybox:1.36
          command: ["sleep", "3600"]
```

Make the manifest available in the environment configured to access your
cluster. Use only a disposable cluster. Stop if the namespace already exists;
cleanup deletes it and all its contents. Check that no node has the requested
key and value before continuing.

```sh
sudo kubectl get nodes --show-labels
sudo kubectl get namespace pending-lab --ignore-not-found
sudo kubectl create namespace pending-lab
sudo kubectl apply --dry-run=server -f lessons/24-troubleshooting-pending-pods/deployment.yaml
sudo kubectl apply -f lessons/24-troubleshooting-pending-pods/deployment.yaml
sudo kubectl get deployment,pods -n pending-lab -o wide
```

## Diagnose

```sh
POD=$(sudo kubectl get pods -n pending-lab -l app=pending-demo -o jsonpath='{.items[0].metadata.name}')
printf 'Pod: %s\n' "$POD"
sudo kubectl describe pod "$POD" -n pending-lab
sudo kubectl get events -n pending-lab --sort-by=.lastTimestamp
```

The Pod should remain Pending. Look for `FailedScheduling` and a node selector
or affinity mismatch. If no Pod exists yet, inspect the Deployment and its
ReplicaSet first. Different Events indicate a different issue to investigate.

## Repair and Verify

Remove the intentionally incorrect selector from the live Deployment:

```sh
sudo kubectl patch deployment pending-demo -n pending-lab --type=merge -p '{"spec":{"template":{"spec":{"nodeSelector":null}}}}'
sudo kubectl rollout status deployment/pending-demo -n pending-lab --timeout=120s
sudo kubectl get deployment,pods -n pending-lab -o wide
```

The new Pod should schedule and become Ready. This changes only the live
Deployment. In a real system, correct the source of truth as well; reapplying
the intentionally broken manifest would restore the selector.

## Cleanup

Delete only the namespace you created for this exercise:

```sh
sudo kubectl delete namespace pending-lab
sudo kubectl get namespace pending-lab --ignore-not-found
```

## Questions

<details>
<summary>1. Does Pending always mean a scheduling problem?</summary>

No. Pending can include scheduling, image pulling, and other setup. Pod
conditions and Events help distinguish the cause.

</details>

<details>
<summary>2. Why was this Pod unschedulable?</summary>

No node matched the Pod's required label selector.

</details>

<details>
<summary>3. What other constraints can prevent scheduling?</summary>

Insufficient resources, taints without tolerations, affinity rules, and other
placement requirements can prevent a node from being eligible.

</details>

## Official References

- [Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)