# Lesson 2: Your First Pod

## Goal

Create an Nginx Pod, inspect its status and logs, and test the application from
inside its container. The manifest defines a standalone Pod, not a Deployment.

## Prerequisites

Connect to the sandbox and run these commands from the repository root in the
VM. The `kube-by-hand` namespace from lesson 1 must exist. To create it or
confirm its desired state without an `AlreadyExists` error, run:

```sh
sudo kubectl apply -f lessons/01-namespaces/namespace.yaml
```

## Apply the Pod

```sh
sudo kubectl apply --dry-run=server -f lessons/02-pods/pod.yaml
```

The API server validates the manifest without creating the Pod.

```sh
sudo kubectl apply -f lessons/02-pods/pod.yaml
```

This creates `nginx-basics` in the namespace named in the manifest, or updates
it where Kubernetes permits changes to a standalone Pod.

## Inspect and Verify

```sh
sudo kubectl get pods -n kube-by-hand -o wide --show-labels
```

This lists Pods in the namespace, including their readiness, status, node, IP,
and labels. A healthy Pod should eventually show `1/1` and `Running`.

```sh
sudo kubectl wait -n kube-by-hand --for=condition=Ready pod/nginx-basics --timeout=120s
```

This waits for Kubernetes to report the Pod as ready, or fails after two minutes.

```sh
sudo kubectl describe pod nginx-basics -n kube-by-hand
```

This shows Pod details and events, which are useful when scheduling or startup
fails.

```sh
sudo kubectl logs nginx-basics -n kube-by-hand
```

This displays the container's logs.

```sh
sudo kubectl exec -n kube-by-hand nginx-basics -- wget -qO- http://127.0.0.1/
```

This runs `wget` inside the container and requests Nginx on its own loopback
address. The output should include the Nginx welcome page; it does not test
access from outside the Pod.

## Questions

1. What is the difference between a Pod and a container?
2. Which node is running the Pod?
3. What do the `READY` and `STATUS` columns mean?
4. What different information do `describe` and `logs` provide?

## Cleanup

```sh
sudo kubectl delete -f lessons/02-pods/pod.yaml
```

This deletes only the Pod defined in the manifest. The namespace remains for
later lessons. A standalone Pod is not automatically recreated after deletion.

