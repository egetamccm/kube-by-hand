# Lesson 25: Horizontal Pod Autoscaling

## Goal

Observe a HorizontalPodAutoscaler (HPA) use CPU metrics to adjust a Deployment's
replica count, and investigate why scaling might not occur.

## What Is an HPA?

An HPA adjusts a workload's desired replica count based on metrics. For CPU
utilization, the target is a percentage of the containers' CPU requests, not a
percentage of the whole node. The HPA needs resource metrics and appropriate
CPU requests to calculate this utilization.

This exercise uses the disposable sandbox. Load is limited to three minutes,
the HPA is capped at two replicas, and the load generator has a CPU limit.
Scaling is asynchronous and depends on metrics and available resources; a
particular replica count is not guaranteed. Multiple Pods on one node are not
host-level high availability.

## Check Prerequisites

Use only a disposable cluster. Stop if the namespace already exists; cleanup
deletes it and everything inside it. Check that the node is Ready and resource
metrics are available before creating the load generator:

```sh
sudo kubectl get nodes
sudo kubectl get namespace hpa-lab --ignore-not-found
sudo kubectl get apiservice v1beta1.metrics.k8s.io
sudo kubectl top nodes
```

If the metrics API is unavailable or `top` fails, stop and investigate Metrics
Server before running the load test. Metrics may take time to appear after a
cluster restart. Do not apply this exercise to a company cluster without its
change procedures.

## Create the Workload

Type these documents into `workload.yaml` in this lesson directory:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: hpa-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: hpa-lab
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
  namespace: hpa-lab
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 1
  maxReplicas: 2
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

Type this second manifest into `load.yaml`. The Pod's deadline bounds the test
even if you forget to stop it:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: load-generator
  namespace: hpa-lab
spec:
  restartPolicy: Never
  activeDeadlineSeconds: 180
  containers:
    - name: load
      image: busybox:1.36
      command:
        - sh
        - -c
        - while true; do wget -q -O /dev/null -T 2 http://web/ || true; done
      resources:
        requests:
          cpu: 25m
          memory: 16Mi
        limits:
          cpu: 150m
          memory: 64Mi
```

Make the manifests available in the environment configured to access your cluster.

```sh
sudo kubectl create namespace hpa-lab
sudo kubectl apply --dry-run=server -f lessons/25-horizontal-pod-autoscaling/workload.yaml
sudo kubectl apply -f lessons/25-horizontal-pod-autoscaling/workload.yaml
sudo kubectl rollout status deployment/web -n hpa-lab --timeout=120s
sudo kubectl get hpa,deploy,pods -n hpa-lab
sudo kubectl top pods -n hpa-lab
```

Wait for the web Pod's metrics to become available. If they remain missing,
inspect `sudo kubectl describe hpa web -n hpa-lab` and Metrics Server; do not
interpret an unknown metric as a successful scaling test.

## Check Traffic and Generate Load

First verify the Service is reachable, then remove the probe:

```sh
sudo kubectl run probe -n hpa-lab --image=busybox:1.36 --restart=Never -- sleep 3600
sudo kubectl wait --for=condition=Ready pod/probe -n hpa-lab --timeout=120s
sudo kubectl exec -n hpa-lab probe -- wget -qO- -T 5 http://web/
sudo kubectl delete pod probe -n hpa-lab
```

Stop and investigate if the request fails. Once traffic and metrics work:

```sh
sudo kubectl apply --dry-run=server -f lessons/25-horizontal-pod-autoscaling/load.yaml
sudo kubectl apply -f lessons/25-horizontal-pod-autoscaling/load.yaml
sudo kubectl get hpa,deploy,pods -n hpa-lab
sudo kubectl top pods -n hpa-lab
sudo kubectl describe hpa web -n hpa-lab
```

Repeat the last three checks over the next few minutes. Look for measured CPU,
the desired replica count, and scaling Events. If the HPA never scales, inspect
its conditions, target CPU, Pod metrics, load generator status, and Events;
the bounded load may not be sufficient on every environment.

## Stop Load and Cleanup

Stop load early if needed; the deadline also stops it automatically:

```sh
sudo kubectl delete pod load-generator -n hpa-lab --ignore-not-found
sudo kubectl get hpa,deploy,pods -n hpa-lab
```

Scale-down may take several minutes due to stabilization. Delete only the
namespace you created for this exercise:

```sh
sudo kubectl delete namespace hpa-lab
sudo kubectl get namespace hpa-lab --ignore-not-found
```

## Questions

<details>
<summary>1. What does the CPU utilization target refer to?</summary>

It is the average CPU usage as a percentage of the relevant container CPU
requests, not a percentage of node CPU.

</details>

<details>
<summary>2. Why check Metrics Server before generating load?</summary>

Without resource metrics, the HPA cannot calculate CPU utilization for this
exercise. A running workload alone does not establish that scaling works.

</details>

<details>
<summary>3. Why might scale-down not happen immediately?</summary>

The HPA can use stabilization and scaling policies to avoid rapid changes.

</details>

<details>
<summary>4. Does two replicas on one node provide host-level resilience?</summary>

No. Both replicas still depend on the same node and host.

</details>

## Official References

- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [HPA Walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)