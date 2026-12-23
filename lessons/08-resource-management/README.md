# Lesson 8: Resource Management

## Goal

Learn how Kubernetes schedules and limits workloads using CPU and memory
requests, limits, LimitRanges, and ResourceQuotas.

## Prerequisites

Create these files on your computer:

- `lessons/08-resource-management/limitrange.yaml`
- `lessons/08-resource-management/resource-quota.yaml`
- `lessons/08-resource-management/pod-with-resources.yaml`
- `lessons/08-resource-management/quota-test-pod.yaml`

Make the files available in the environment configured to access your cluster.

Run commands below from the repository root in that environment.

## Install Namespace Policies

The namespace from lesson 1 must exist:

```sh
sudo kubectl apply -f lessons/01-namespaces/namespace.yaml
```

Apply the defaults and quota:

```sh
sudo kubectl apply --dry-run=server -f lessons/08-resource-management/limitrange.yaml
sudo kubectl apply --dry-run=server -f lessons/08-resource-management/resource-quota.yaml
sudo kubectl apply -f lessons/08-resource-management/limitrange.yaml
sudo kubectl apply -f lessons/08-resource-management/resource-quota.yaml
```

Inspect the policies:

```sh
sudo kubectl get limitrange,resourcequota -n kube-by-hand
sudo kubectl describe limitrange kube-by-hand-limits -n kube-by-hand
sudo kubectl describe resourcequota kube-by-hand-quota -n kube-by-hand
```

## Observe Container Requests and Limits

Apply the sample Pod:

```sh
sudo kubectl apply --dry-run=server -f lessons/08-resource-management/pod-with-resources.yaml
sudo kubectl apply -f lessons/08-resource-management/pod-with-resources.yaml
sudo kubectl wait -n kube-by-hand --for=condition=Ready pod/resource-demo --timeout=120s
```

Inspect scheduler-relevant resource values:

```sh
sudo kubectl get pod resource-demo -n kube-by-hand -o wide
sudo kubectl describe pod resource-demo -n kube-by-hand
sudo kubectl get pod resource-demo -n kube-by-hand -o jsonpath='{range .spec.containers[*]}{.name}{" requests="}{.resources.requests}{" limits="}{.resources.limits}{"\n"}{end}'
```

The pod requests CPU and memory from the scheduler and is limited to the defined
container resource ceilings.

### Verify Node Capacity and Pod Scheduling

```sh
sudo kubectl describe node | sed -n '/Allocated resources:/,/Events:/p'
sudo kubectl get pod resource-demo -n kube-by-hand -o jsonpath='{.status.qosClass}{"\n"}'
sudo kubectl get pod resource-demo -n kube-by-hand -o yaml | grep -A8 'resources:'
```

- `describe node` shows allocatable CPU/memory and the requests and limits already
  reserved by scheduled Pods.
- The QoS output distinguishes the resource request/limit class. This Pod uses
  matching and explicit values, so it should be `Burstable` rather than
  `Guaranteed` or `BestEffort`.
- The YAML resource block confirms the exact container values used for scheduling
  and enforcement.

A request is used by the scheduler. A limit is enforced by the container runtime
and does not change the Pod's scheduler accounting.

### Verify LimitRange Defaulting

Create a small Pod without resource fields:

```sh
sudo kubectl run limitrange-test -n kube-by-hand --image=nginx:1.27-alpine
sudo kubectl get pod limitrange-test -n kube-by-hand -o jsonpath='{range .spec.containers[*]}{.name}{" requests="}{.resources.requests}{" limits="}{.resources.limits}{"\n"}{end}'
sudo kubectl describe pod limitrange-test -n kube-by-hand | sed -n '/Containers:/,/Conditions:/p'
```

The LimitRange should add the default request and limit values automatically.
This proves admission can mutate a Pod before the API server stores it.

Remove the test Pod:

```sh
sudo kubectl delete pod limitrange-test -n kube-by-hand
```

### Test ResourceQuota Usage

Apply the normal and quota-test Pods separately:

```sh
sudo kubectl apply -f lessons/08-resource-management/pod-with-resources.yaml
sudo kubectl describe resourcequota kube-by-hand-quota -n kube-by-hand
sudo kubectl apply --dry-run=server -f lessons/08-resource-management/quota-test-pod.yaml
sudo kubectl apply -f lessons/08-resource-management/quota-test-pod.yaml
```

The first `describe` shows usage after `resource-demo` exists. The server dry-run
validates the quota-test manifest, but it is not an admission test against
current usage. The real apply tests quota admission.

Check the result:

```sh
sudo kubectl get pod quota-test -n kube-by-hand
sudo kubectl describe resourcequota kube-by-hand-quota -n kube-by-hand
sudo kubectl get events -n kube-by-hand --sort-by='.lastTimestamp'
```

The quota should show CPU/memory request and limit usage after the normal Pod,
and the second Pod should be rejected if the aggregate requests or limits exceed
its hard limits.

## Test CPU and Memory Behavior

CPU and memory behave differently under pressure:

- CPU above the limit is throttled by the kernel; the container is not normally
  killed for CPU throttling.
- Memory above the limit can trigger an OOM kill, and the kubelet may restart
  the container according to its restart policy.

Inspect a running container's resources and status:

```sh
sudo kubectl get pod resource-demo -n kube-by-hand -o jsonpath='{range .status.containerStatuses[*]}{.name}{" ready="}{.ready}{" restarts="}{.restartCount}{" state="}{.state}{" lastState="}{.lastState}{"\n"}{end}'
sudo kubectl describe pod resource-demo -n kube-by-hand | grep -A8 -B2 'Limits:'
```

## Test the Quota

The `quota-test-pod.yaml` manifest requests resources that intentionally push
against or beyond the Namespace quota. Apply it after the normal
`pod-with-resources.yaml` Pod:

```sh
sudo kubectl apply --dry-run=server -f lessons/08-resource-management/quota-test-pod.yaml
sudo kubectl apply -f lessons/08-resource-management/quota-test-pod.yaml
```

Check whether the quota rejects or allows the Pod:

```sh
sudo kubectl get pod quota-test -n kube-by-hand
sudo kubectl describe resourcequota kube-by-hand-quota -n kube-by-hand
```

If the Namespace quota rejects creation, that is a successful resource-control
exercise. Use `kubectl describe` to view the current usage and rejection reason.

## Questions

<details>
<summary>1. What is the difference between a request and a limit?</summary>

A request is the amount Kubernetes uses for scheduling and guaranteed resource
accounting. A limit is the maximum resource usage the container runtime is
expected to enforce.

</details>

<details>
<summary>2. What happens when a container exceeds its CPU limit?</summary>

The container is throttled rather than immediately terminated just for CPU
pressure.

</details>

<details>
<summary>3. What happens when a container exceeds its memory limit?</summary>

The container can be terminated, normally by an out-of-memory event, and its
Pod may restart depending on the restart policy.

</details>

<details>
<summary>4. What is the purpose of a LimitRange?</summary>

A LimitRange applies namespace-level defaults and constraints to individual
containers or Pods, such as default CPU/memory requests and limits.

</details>

<details>
<summary>5. What is the purpose of a ResourceQuota?</summary>

A ResourceQuota limits total resource consumption or object counts in a
namespace, for example CPU, memory, Pods, Services, or PVCs.

</details>

## Official References

- [Managing Resources for Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
- [Limit Ranges](https://kubernetes.io/docs/concepts/policy/limit-range/)
- [Assign CPU Resources](https://kubernetes.io/docs/tasks/configure-pod-container/assign-cpu-resource/)
- [Assign Memory Resources](https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/)

## Cleanup

```sh
sudo kubectl delete pod resource-demo -n kube-by-hand --ignore-not-found
sudo kubectl delete pod quota-test -n kube-by-hand --ignore-not-found
sudo kubectl delete -f lessons/08-resource-management/quota-test-pod.yaml --ignore-not-found
sudo kubectl delete -f lessons/08-resource-management/resource-quota.yaml --ignore-not-found
sudo kubectl delete -f lessons/08-resource-management/limitrange.yaml --ignore-not-found
```
