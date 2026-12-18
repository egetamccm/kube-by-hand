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
