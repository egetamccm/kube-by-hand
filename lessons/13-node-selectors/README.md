# Lesson 13: Node Labels and Selectors

## Goal

Use a node label and a Pod's `nodeSelector` to control where the scheduler may
place the Pod. Diagnose a Pending Pod when no node matches its selector.

## What Are Node Labels and Selectors?

A node label is a key-value pair attached to a node. A `nodeSelector` is a
setting on a Pod that requires a node to have all the specified labels before
the scheduler can place the Pod there.

Selectors are useful when workloads need particular nodes, such as nodes with
specialized hardware. A matching label does not guarantee scheduling: the node
must also satisfy resource, taint, and other scheduling requirements.

Unlike a taint, which can repel Pods without a matching toleration, a selector
restricts the nodes eligible for the Pod that declares it. Use a disposable
single-node cluster; this lesson does not demonstrate placement across nodes.

## Prerequisites

Complete Lesson 12's cleanup. Check that the node is Ready and schedulable,
that the training taint is gone, and that the label key used below is absent.
In a disposable single-node cluster, list the nodes and replace the placeholder
with the lab node's name. Keep the same shell for commands that use `NODE`:

```sh
sudo kubectl get nodes
NODE='REPLACE_WITH_DISPOSABLE_NODE_NAME'
sudo kubectl get node "$NODE" --show-labels
sudo kubectl describe node "$NODE"
```

The node should show `Ready`, not `SchedulingDisabled`. Stop if it already
has the label key `learning.kube-by-hand.dev/pool`; do not overwrite or remove
an existing label. Do not apply these changes to a company cluster without
following its procedures.

On your local computer, create `pod-node-selector.yaml` in this lesson's
directory. It should define an nginx Pod named `selector-demo` in the
`kube-by-hand` namespace, with a `nodeSelector` requiring the label
`learning.kube-by-hand.dev/pool: training`. Do not set `spec.nodeName`, which
bypasses normal scheduler placement.

Make the manifest available in the environment configured to access your cluster.

## Observe a Pending Pod

```sh
sudo kubectl apply --dry-run=server -f lessons/13-node-selectors/pod-node-selector.yaml
sudo kubectl apply -f lessons/13-node-selectors/pod-node-selector.yaml
sudo kubectl get pod selector-demo -n kube-by-hand -o wide
sudo kubectl describe pod selector-demo -n kube-by-hand
```

The Pod should stay Pending because the node does not have the requested
label. In Events, look for `FailedScheduling` and a message about node
affinity or selector mismatch. The API can accept a valid Pod manifest even
when no node can currently run it.

## Label the Node

```sh
sudo kubectl label node "$NODE" learning.kube-by-hand.dev/pool=training
sudo kubectl get node "$NODE" --show-labels
sudo kubectl wait --for=condition=Ready pod/selector-demo -n kube-by-hand --timeout=120s
sudo kubectl get pod selector-demo -n kube-by-hand -o wide
```

The scheduler can now place the Pod on the matching node. If it does not become
Ready, inspect its Events again; scheduling and container startup are separate
steps, and other constraints can still prevent success.

## Cleanup

Remove the Pod and the label added for this exercise, even if you stop early.
Only remove the label if you added it yourself:

```sh
sudo kubectl delete -f lessons/13-node-selectors/pod-node-selector.yaml --ignore-not-found
sudo kubectl label node "$NODE" learning.kube-by-hand.dev/pool-
sudo kubectl get node "$NODE" --show-labels
```

Confirm the training label is gone. Removing a label does not evict an
already-running Pod that matched it during scheduling.

## Questions

<details>
<summary>1. What does a <code>nodeSelector</code> require?</summary>

The scheduler considers only nodes with every label specified by the Pod's
selector, along with any other applicable scheduling requirements.

</details>

<details>
<summary>2. Why was the Pod Pending before the node was labeled?</summary>

The only node did not have the label required by the Pod's selector. The
scheduler could not find a matching node.

</details>

<details>
<summary>3. What is the difference between a selector and a toleration?</summary>

A selector requires matching node labels. A toleration allows a Pod to be
considered for a node with a matching taint, but does not require that node.

</details>

<details>
<summary>4. Does removing a matching node label evict the running Pod?</summary>

No. The selector is checked when scheduling; changing the label afterward does
not evict that Pod.

</details>

<details>
<summary>5. Does a matching label guarantee the Pod will run?</summary>

No. Other constraints, including taints and available resources, can prevent
scheduling. Container startup can also fail after the Pod is scheduled.

</details>

## Official References

- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)