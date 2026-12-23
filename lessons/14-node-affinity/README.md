# Lesson 14: Node Affinity

## Goal

Compare required and preferred node affinity, and observe how each affects Pod
scheduling when a node label is missing.

## What Is Node Affinity?

Node affinity is a set of label-based rules a Pod uses to influence which
nodes the scheduler chooses. It is more expressive than `nodeSelector`: for
example, affinity supports operators such as `In`, and can express preferences
as well as requirements.

A required rule must match for a node to be eligible. A preferred rule gives
matching nodes a scheduling preference, but an otherwise eligible node can
still be selected if it does not match. Other constraints, including taints
and resource availability, also affect scheduling.

Use a disposable single-node cluster. This exercise demonstrates a
missing required label and a nonmatching preference, but cannot compare the
scheduler's choices between multiple nodes.

## Prerequisites

Complete Lesson 13's cleanup. Check that the node is Ready and schedulable,
that the Lesson 12 training taint is gone, and that this lesson's label is
absent. In a disposable single-node cluster, list the nodes and replace the
placeholder with the lab node's name. Keep the same shell for commands that
use `NODE`:

```sh
sudo kubectl get nodes
NODE='REPLACE_WITH_DISPOSABLE_NODE_NAME'
sudo kubectl get node "$NODE" --show-labels
sudo kubectl describe node "$NODE"
```

The node should show `Ready`, not `SchedulingDisabled`. Stop if it already
has the label key `learning.kube-by-hand.dev/affinity`; do not overwrite or
remove an existing label. Do not make these changes on a company cluster
without following its procedures.

On your local computer, create two nginx Pod manifests in this directory,
both in the `kube-by-hand` namespace:

- `pod-required.yaml`: name `affinity-required`; require a node whose label
  `learning.kube-by-hand.dev/affinity` has the value `training` using `In`.
- `pod-preferred.yaml`: name `affinity-preferred`; prefer the same label and
  value using `In` and a weight of `50`.

Use `requiredDuringSchedulingIgnoredDuringExecution` for the required rule
and `preferredDuringSchedulingIgnoredDuringExecution` for the preference.
Do not set `spec.nodeName`, which bypasses normal scheduler placement.
Make the manifests available in the environment configured to access your cluster.

## Compare the Rules

```sh
sudo kubectl apply --dry-run=server -f lessons/14-node-affinity/pod-required.yaml
sudo kubectl apply --dry-run=server -f lessons/14-node-affinity/pod-preferred.yaml
sudo kubectl apply -f lessons/14-node-affinity/pod-required.yaml
sudo kubectl apply -f lessons/14-node-affinity/pod-preferred.yaml
sudo kubectl get pods -n kube-by-hand -o wide
sudo kubectl describe pod affinity-required -n kube-by-hand
sudo kubectl describe pod affinity-preferred -n kube-by-hand
```

With the label absent, `affinity-required` should remain Pending. Look for a
`FailedScheduling` event mentioning node affinity or selector mismatch.
`affinity-preferred` can still be scheduled on the node despite its unmet
preference. Check its Events if it does not become Running; container startup
and scheduling are separate steps.

## Satisfy the Required Rule

```sh
sudo kubectl label node "$NODE" learning.kube-by-hand.dev/affinity=training
sudo kubectl get node "$NODE" --show-labels
sudo kubectl wait --for=condition=Ready pod/affinity-required -n kube-by-hand --timeout=120s
sudo kubectl get pods -n kube-by-hand -o wide
```

The required Pod can now be scheduled on the matching node. If it does not
become Ready, inspect its Events for other scheduling or startup problems.

## Cleanup

Remove the Pods and the label added for this exercise, even if you stop early.
Only remove the label if you added it yourself:

```sh
sudo kubectl delete -f lessons/14-node-affinity/pod-required.yaml --ignore-not-found
sudo kubectl delete -f lessons/14-node-affinity/pod-preferred.yaml --ignore-not-found
sudo kubectl label node "$NODE" learning.kube-by-hand.dev/affinity-
sudo kubectl get node "$NODE" --show-labels
```

Confirm the training label is gone. Changing the label does not evict an
already-running Pod that used `IgnoredDuringExecution` affinity.

## Questions

<details>
<summary>1. What is the difference between required and preferred affinity?</summary>

A required rule must match for a node to be eligible. A preferred rule adds
weight to matching nodes but does not prevent scheduling on a nonmatching node.

</details>

<details>
<summary>2. Why was the required Pod Pending?</summary>

The only node lacked the required label. Its scheduling Events report that the
node did not match the Pod's affinity or selector.

</details>

<details>
<summary>3. What does the preference weight do?</summary>

It contributes to the scheduler's score for nodes that match the preference.
It does not turn the preference into a requirement or guarantee placement.

</details>

<details>
<summary>4. What does <code>IgnoredDuringExecution</code> mean?</summary>

If the node's labels change after scheduling, that change alone does not evict
the running Pod for no longer matching this affinity rule.

</details>

<details>
<summary>5. Does a matching affinity rule guarantee that the Pod runs?</summary>

No. Other constraints can prevent scheduling, and containers can fail after
the scheduler selects a node.

</details>

## Official References

- [Node Affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity)
- [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)