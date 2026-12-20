# Lesson 1: Namespaces

## Goal

Create a namespace and understand how it organizes Kubernetes resources.

## Commands

Run these commands from the repository root.

### Validate the manifest

```sh
sudo kubectl apply --dry-run=server -f lessons/01-namespaces/namespace.yaml
```

The API server checks the manifest without creating the namespace.

### Create the namespace

```sh
sudo kubectl apply -f lessons/01-namespaces/namespace.yaml
```

This creates the namespace or updates it if it already exists.

### List namespaces

```sh
sudo kubectl get namespaces
```

This shows the namespaces and their status.

### Inspect the namespace

```sh
sudo kubectl describe namespace kube-by-hand
```

This shows details such as its status, labels, and resource quotas.

### List Pods in the namespace

```sh
sudo kubectl get pods -n kube-by-hand
```

A new namespace has no Pods until we create them.

## Questions

<details>
<summary>1. What is a namespace?</summary>

A namespace provides isolation and a scope for names within one Kubernetes
cluster. Most namespaced resources, such as Pods, Services, and Deployments,
must have unique names within a namespace.

</details>

<details>
<summary>2. Why use the <code>-n</code> or <code>--namespace</code> flag?</summary>

It tells `kubectl` which namespace to query or modify. The namespace can also be
set for a current context, but the flag makes the intended scope explicit.

</details>

<details>
<summary>3. What resources are not namespaced?</summary>

Cluster-wide resources are not namespaced. Examples include Nodes and
PersistentVolumes. Pod, Service, and Deployment objects are namespaced.

</details>

## Official References

- [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Using `kubectl` to manage resources](https://kubernetes.io/docs/concepts/overview/working-with-objects/object-management/)
