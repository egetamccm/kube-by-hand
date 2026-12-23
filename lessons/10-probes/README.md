# Lesson 10: Probes and Pod Health

## Goal

Understand how startup, liveness, and readiness probes give Kubernetes
different health signals:

- A startup probe protects slow-starting containers.
- A liveness probe detects an unhealthy container and triggers a restart.
- A readiness probe determines whether the Pod should receive Service traffic.

## Prerequisites

Create `lessons/10-probes/deployment.yaml` and make it available in the
environment configured to access your cluster.

Confirm the existing Deployment and Service:

```sh
sudo kubectl get deployment nginx-web -n kube-by-hand
sudo kubectl get service nginx-web -n kube-by-hand
sudo kubectl get pod -n kube-by-hand -l app=nginx-web
```

## Apply the Probe Configuration

```sh
sudo kubectl apply --dry-run=server -f lessons/10-probes/deployment.yaml
sudo kubectl apply -f lessons/10-probes/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

Verify the probes and traffic endpoint:

```sh
sudo kubectl get pod -n kube-by-hand -l app=nginx-web -o wide
sudo kubectl describe pod -n kube-by-hand -l app=nginx-web
sudo kubectl get endpointslice -n kube-by-hand -l kubernetes.io/service-name=nginx-web -o yaml
```

## Test Readiness Failure

Edit only the readiness probe path from `/` to `/not-ready`, then apply:

```sh
sudo kubectl apply -f lessons/10-probes/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

Observe Pod readiness and EndpointSlice state:

```sh
sudo kubectl get pod -n kube-by-hand -l app=nginx-web
sudo kubectl describe pod -n kube-by-hand -l app=nginx-web
sudo kubectl get endpointslice -n kube-by-hand -l kubernetes.io/service-name=nginx-web -o yaml
```

A readiness failure makes the Pod unready and removes or excludes it from normal
matching Service traffic. The container should remain running.

Restore the readiness path to `/`, then apply again:

```sh
sudo kubectl apply -f lessons/10-probes/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

## Test Liveness Failure

Edit only the liveness probe path from `/` to `/not-live`, then apply:

```sh
sudo kubectl apply -f lessons/10-probes/deployment.yaml
sudo kubectl get pods -n kube-by-hand -l app=nginx-web -w
```

Press `Ctrl+C` after observing a restart, then inspect the result:

```sh
sudo kubectl get pods -n kube-by-hand -l app=nginx-web
sudo kubectl describe pod -n kube-by-hand -l app=nginx-web
sudo kubectl get events -n kube-by-hand --sort-by='.lastTimestamp'
```

A liveness failure should cause the kubelet to restart the container and increase
its restart count.

Restore the liveness path to `/`, then apply again:

```sh
sudo kubectl apply -f lessons/10-probes/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

## Test Startup Failure

Edit only the startup probe path from `/` to `/not-started`, then apply:

```sh
sudo kubectl apply -f lessons/10-probes/deployment.yaml
sudo kubectl get pods -n kube-by-hand -l app=nginx-web -w
```

Press `Ctrl+C` after observing waiting or restart behavior, then inspect:

```sh
sudo kubectl get pods -n kube-by-hand -l app=nginx-web
sudo kubectl describe pod -n kube-by-hand -l app=nginx-web
sudo kubectl get events -n kube-by-hand --sort-by='.lastTimestamp'
```

While a startup probe is failing, Kubernetes does not execute liveness or
readiness probe actions for the container. After the startup failure threshold
is reached, the container is killed and restarted.

Restore the startup path to `/`, then apply the final manifest:

```sh
sudo kubectl apply -f lessons/10-probes/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

## Questions

<details>
<summary>1. What is the purpose of a startup probe?</summary>

A startup probe protects a slow-starting container. Until it succeeds,
liveness and readiness probes are delayed.

</details>

<details>
<summary>2. What does a liveness probe control?</summary>

A liveness probe detects whether the container should be restarted. Too many
failed liveness checks cause the kubelet to restart the container.

</details>

<details>
<summary>3. What does a readiness probe control?</summary>

A readiness probe determines whether the Pod should receive Service traffic.
Failure does not automatically restart the container.

</details>

<details>
<summary>4. What happens to traffic during readiness failure?</summary>

Matching Services stop using that Pod as a ready endpoint. The Pod can remain
running while traffic goes to other ready endpoints.

</details>

<details>
<summary>5. Why can startup, liveness, and readiness have different endpoints?</summary>

Each probe represents a different operational state. Startup verifies initialization,
liveness detects container recovery needs, and readiness verifies whether the
application can receive traffic at that moment.

</details>

## Official References

- [Container Probes](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#container-probes)
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

## Cleanup

```sh
sudo kubectl apply -f lessons/09-rollouts/deployment.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```
