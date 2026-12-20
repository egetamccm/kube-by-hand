# Lesson 3: Deployments

## Goal

Create an Nginx Deployment and observe how a Deployment, ReplicaSet, and Pods
work together to maintain the desired number of replicas.

## Prerequisites

Write `lessons/03-deployments/deployment.yaml` on your computer, then commit
and push it with this README. Pull the changes into the VM's existing checkout.
Run the Kubernetes commands below from the repository root in the VM.

The namespace from lesson 1 must exist:

```sh
sudo kubectl apply -f lessons/01-namespaces/namespace.yaml
```

## Apply the Deployment

```sh
sudo kubectl apply --dry-run=server -f lessons/03-deployments/deployment.yaml
```

The API server validates the manifest without creating the Deployment.

```sh
sudo kubectl apply -f lessons/03-deployments/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

These commands create or update the Deployment and wait for its rollout to
complete. A timeout means it did not become ready in two minutes; inspect the
resources and events below to find out why.

## Inspect the Resources

```sh
sudo kubectl get deployments,replicasets,pods -n kube-by-hand
```

This shows the Deployment, its ReplicaSet, and the Pods in the namespace. The
Deployment manages a ReplicaSet, which maintains its desired Pod count.

```sh
sudo kubectl describe deployment nginx-web -n kube-by-hand
sudo kubectl get pods -n kube-by-hand -l app=nginx-web -o wide --show-labels
```

The first command shows the Deployment's configuration, status, and events.
The second filters Pods by label and displays their node, IP, and labels.

## Observe Reconciliation

Choose the name of the Deployment-managed Pod from the filtered list above.
Replace `YOUR_POD_NAME` with that exact name before running:

```sh
sudo kubectl delete pod YOUR_POD_NAME -n kube-by-hand
sudo kubectl get pods -n kube-by-hand -l app=nginx-web -w
```

The ReplicaSet should create a replacement to restore the desired replica
count. The watch may begin after the replacement is already running. Press
`Ctrl+C` to stop watching; this does not stop the Pod.

## Questions

<details>
<summary>1. What are the roles of the Deployment, ReplicaSet, and Pod?</summary>

A Deployment declares the desired application state and manages rollouts. Its
ReplicaSet creates and maintains the desired Pods. Pods are the running workload
units that contain the containers.

</details>

<details>
<summary>2. What happened after you deleted the Pod, and why?</summary>

The ReplicaSet observed that the actual Pod count was below its desired count
and created a replacement. This follows the workload's reconciliation behavior.

</details>

<details>
<summary>3. Why must the selector match the Pod template's labels?</summary>

The Deployment selector identifies the Pods controlled by its ReplicaSet, while
the Pod template supplies the labels attached to newly created Pods. In the
`apps/v1` API they must match, and the selector is immutable after creation.

</details>

## Official References

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)

## Cleanup

```sh
sudo kubectl delete -f lessons/03-deployments/deployment.yaml
```

This deletes the Deployment and its managed ReplicaSet and Pods. It leaves the
namespace and unrelated workloads in place.