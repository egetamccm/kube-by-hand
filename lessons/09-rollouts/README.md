# Lesson 9: Deployment Rollouts and Rollbacks

## Goal

Learn how a Deployment updates Pods through ReplicaSets, how to observe a
RollingUpdate, how to recognize a failed rollout, and how to restore a known
good revision.

## Prerequisites

Create `lessons/09-rollouts/deployment.yaml` and make it available in the
environment configured to access your cluster.

The namespace and `nginx-web` Service from earlier lessons must exist.

## Baseline Deployment

Apply the baseline Deployment:

```sh
sudo kubectl apply --dry-run=server -f lessons/09-rollouts/deployment.yaml
sudo kubectl apply -f lessons/09-rollouts/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

Verify the baseline rollout:

```sh
sudo kubectl get deployment nginx-web -n kube-by-hand
sudo kubectl get replicaset -n kube-by-hand -l app=nginx-web
sudo kubectl get pods -n kube-by-hand -l app=nginx-web -o wide
sudo kubectl rollout history deployment/nginx-web -n kube-by-hand
```

## Inspect Revision 1

```sh
sudo kubectl rollout history deployment/nginx-web -n kube-by-hand --revision=1
sudo kubectl describe deployment nginx-web -n kube-by-hand
```

These commands show the original Pod template and the ReplicaSet created for the
baseline revision.

## Perform a Successful Update

Change only the container image in `deployment.yaml` from
`nginx:1.27-alpine` to `nginx:1.28-alpine`, then apply it:

```sh
sudo kubectl apply -f lessons/09-rollouts/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

Observe the old and new ReplicaSets:

```sh
sudo kubectl get replicaset -n kube-by-hand -l app=nginx-web
sudo kubectl get pods -n kube-by-hand -l app=nginx-web --show-labels
sudo kubectl rollout history deployment/nginx-web -n kube-by-hand
```

A successful RollingUpdate creates a new ReplicaSet for the changed Pod template.
The Deployment gradually scales the new ReplicaSet up and the old one down.

## Observe a Stuck Update

Change the container image to a guaranteed non-existent tag, for example
`nginx:does-not-exist`, and apply the manifest:

```sh
sudo kubectl apply -f lessons/09-rollouts/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=60s
```

The rollout status command will time out. That is expected for this exercise.
Inspect the failure:

```sh
sudo kubectl get deployment nginx-web -n kube-by-hand
sudo kubectl get replicaset,pods -n kube-by-hand -l app=nginx-web
sudo kubectl describe deployment nginx-web -n kube-by-hand
sudo kubectl describe pod -n kube-by-hand -l app=nginx-web
sudo kubectl get events -n kube-by-hand --sort-by='.lastTimestamp'
```

Look for `ErrImagePull`, `ImagePullBackOff`, unavailable replicas, and the
old versus new ReplicaSets.

## Roll Back

Restore the last stable Deployment revision:

```sh
sudo kubectl rollout undo deployment/nginx-web -n kube-by-hand
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

Verify the recovery:

```sh
sudo kubectl get deployment nginx-web -n kube-by-hand
sudo kubectl get replicaset,pods -n kube-by-hand -l app=nginx-web
sudo kubectl rollout history deployment/nginx-web -n kube-by-hand
sudo kubectl rollout history deployment/nginx-web -n kube-by-hand --revision=2
```

## Roll Back to a Specific Revision

Only use a specific revision after identifying it with rollout history:

```sh
sudo kubectl rollout undo deployment/nginx-web -n kube-by-hand --to-revision=1
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

This resets the Pod template to revision 1. A rollback creates a new Deployment
revision rather than deleting rollout history.

## Questions

<details>
<summary>1. What creates a new Deployment revision?</summary>

A change to the Pod template, such as a container image or Pod label update,
can trigger a new rollout and ReplicaSet revision. Scaling or changing rollout
metadata does not require a new Pod template revision.

</details>

<details>
<summary>2. What is the relationship between a Deployment and ReplicaSet?</summary>

The Deployment declares the desired workload state and manages rollouts. Each
Revision creates a ReplicaSet, and the ReplicaSet maintains the desired number
of matching Pods.

</details>

<details>
<summary>3. What do <code>maxUnavailable</code> and <code>maxSurge</code> control?</summary>

`maxUnavailable` limits how many old Pods may be unavailable during a rollout.
`maxSurge` limits how many extra Pods may be created above the desired replica
count. Both reduce or control update risk.

</details>

<details>
<summary>4. What happens during a failed image pull?</summary>

The Deployment retains old available Pods while the new ReplicaSet cannot start
its new Pods. The rollout remains unavailable or progressing until the bad
template is fixed or rolled back.

</details>

<details>
<summary>5. Does <code>rollout undo</code> return to an exact copy of the old manifest?</summary>

It restores the previous Pod template recorded by Deployment rollout history.
It creates a new revision for that restored template rather than erasing the
failed revision from history.

</details>

## Official References

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [`kubectl rollout`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Pod Disruption](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)

## Cleanup

```sh
sudo kubectl apply -f lessons/03-deployments/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

This resets the practice Deployment to its original baseline manifest.
