# Lesson 2: Your First Pod

## Goal

Create an Nginx Pod, inspect its status and logs, and test the application from
inside its container. The manifest defines a standalone Pod, not a Deployment.

## Prerequisites

Run these commands from the repository root in an environment configured to
access your disposable cluster. The `kube-by-hand` namespace from lesson 1 must exist. To create it or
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

<details>
<summary>1. What is the difference between a Pod and a container?</summary>

A Pod is the smallest deployable Kubernetes object. It represents a logical
host containing one or more containers that share networking and storage
resources. Kubernetes manages the Pod; containers run inside it.

</details>

<details>
<summary>2. Which node is running the Pod?</summary>

The `NODE` column in `kubectl get pods -o wide` shows the assigned Node.

</details>

<details>
<summary>3. What do the <code>READY</code> and <code>STATUS</code> columns mean?</summary>

`READY` shows how many containers in the Pod are ready, for example `1/1`.
`STATUS` describes the Pod lifecycle state, such as `Running`, `Pending`, or
`CrashLoopBackOff`.

</details>

<details>
<summary>4. What different information do <code>describe</code> and <code>logs</code> provide?</summary>

`kubectl describe pod` shows the Pod specification, scheduling information,
container states, conditions, and Events. `kubectl logs` shows application
output from the container process itself.

</details>

## Official References

- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [`kubectl describe`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_describe/)
- [`kubectl logs`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)

## Cleanup

```sh
sudo kubectl delete -f lessons/02-pods/pod.yaml
```

This deletes only the Pod defined in the manifest. The namespace remains for
later lessons. A standalone Pod is not automatically recreated after deletion.

