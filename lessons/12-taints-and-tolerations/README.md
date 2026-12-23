# Lesson 12: Taints and Tolerations

## Goal

Learn how a node taint can prevent Pods from being scheduled and how a
matching toleration allows a Pod to be considered for that node.

## What Are Taints and Tolerations?

A taint is a setting on a node that can keep Pods from scheduling there. A
toleration is a setting on a Pod that allows it to be considered for a node
with a matching taint. A toleration does not guarantee placement on that node.

They are used to keep ordinary workloads away from certain nodes, such as
nodes reserved for workloads with specialized hardware or operational needs.

Use a disposable single-node cluster for this exercise. A `NoSchedule` taint
does not evict existing Pods, but it can block any new Pod without a matching
toleration, including replacement system Pods. Remove the taint promptly when
you finish or if you need to stop early. Do not run this exercise on a company
cluster without following its maintenance procedures.

## Prerequisites

Complete the previous lesson's cleanup and verify the node is Ready and
schedulable. In a disposable single-node cluster, list the nodes and replace
the placeholder with the lab node's name. Keep the same shell for commands
that use `NODE`:

```sh
sudo kubectl get nodes
NODE='REPLACE_WITH_DISPOSABLE_NODE_NAME'
sudo kubectl get node "$NODE"
sudo kubectl describe node "$NODE"
```

The node should show `Ready`, not `SchedulingDisabled`. Check that it does not
already have a taint with the key `learning.kube-by-hand.dev/dedicated`.
Stop if it does; do not overwrite or remove an existing taint.

On your local computer, create two Pod manifests under this directory:

- `pod-without-toleration.yaml`: an nginx Pod named `no-toleration` in the
  `kube-by-hand` namespace, with no tolerations.
- `pod-with-toleration.yaml`: an nginx Pod named `with-toleration` in the same
  namespace, with an `Equal` toleration for key
  `learning.kube-by-hand.dev/dedicated`, value `training`, and effect
  `NoSchedule`.

Make the manifests available in the environment configured to access your
cluster. Do not set `spec.nodeName`; that bypasses normal scheduler placement.

## Add a Taint

```sh
sudo kubectl taint node "$NODE" learning.kube-by-hand.dev/dedicated=training:NoSchedule
sudo kubectl describe node "$NODE"
```

Find the taint in the node's `Taints` field. Existing Pods should continue
running; this effect only restricts new scheduling.

## Compare Pods

```sh
sudo kubectl apply --dry-run=server -f lessons/12-taints-and-tolerations/pod-without-toleration.yaml
sudo kubectl apply --dry-run=server -f lessons/12-taints-and-tolerations/pod-with-toleration.yaml
sudo kubectl apply -f lessons/12-taints-and-tolerations/pod-without-toleration.yaml
sudo kubectl apply -f lessons/12-taints-and-tolerations/pod-with-toleration.yaml
sudo kubectl get pods -n kube-by-hand -o wide
sudo kubectl describe pod no-toleration -n kube-by-hand
sudo kubectl describe pod with-toleration -n kube-by-hand
```

The Pod without the toleration should remain Pending. In its Events, look for
`FailedScheduling` and an untolerated taint. The Pod with the matching
toleration can be scheduled on the node. It may take time to become Running;
check its Events if it does not. A toleration permits placement but does not
guarantee it: other scheduling constraints can still prevent placement.

## Cleanup

Run this even if the exercise is interrupted. Only remove the taint you added
for this exercise:

```sh
sudo kubectl taint node "$NODE" learning.kube-by-hand.dev/dedicated:NoSchedule-
sudo kubectl delete -f lessons/12-taints-and-tolerations/pod-without-toleration.yaml --ignore-not-found
sudo kubectl delete -f lessons/12-taints-and-tolerations/pod-with-toleration.yaml --ignore-not-found
sudo kubectl describe node "$NODE"
sudo kubectl get pods -A
```

Confirm the training taint is gone and check that workloads recover. If you
did not add the taint yourself, do not remove it.

## Questions

<details>
<summary>1. What does a <code>NoSchedule</code> taint do?</summary>

It prevents the scheduler from placing new Pods on the node unless they have
a matching toleration. It does not evict Pods already running there.

</details>

<details>
<summary>2. Does a matching toleration guarantee a Pod runs on the node?</summary>

No. It removes that taint as a scheduling obstacle, but resource availability
and other scheduling rules still apply.

</details>

<details>
<summary>3. Where can you find why a Pod is Pending?</summary>

Inspect the Events in `kubectl describe pod`. A scheduler event may identify an
untolerated taint or another placement constraint.

</details>

<details>
<summary>4. How is <code>NoExecute</code> different from <code>NoSchedule</code>?</summary>

`NoExecute` can also evict existing Pods that do not tolerate the taint;
`NoSchedule` does not evict existing Pods.

</details>

<details>
<summary>5. Why remove the taint promptly on this sandbox?</summary>

It has only one node, so new Pods without the toleration have nowhere else to
schedule. This includes replacement Pods needed by other workloads.

</details>

## Official References

- [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)