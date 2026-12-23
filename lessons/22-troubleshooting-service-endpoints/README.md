# Lesson 22: Troubleshooting Service Endpoints

## Goal

Diagnose a Service that has no endpoints because its selector does not match
the application Pod, then repair it and verify traffic.

## What Are Service Endpoints?

A Service provides a stable way to reach matching Pods. Kubernetes records
eligible backends in EndpointSlices. A Service can exist even when its selector
matches no Pods; in that case, traffic has no backend to reach.

This exercise uses a disposable, isolated namespace. Do not apply it to a
company cluster. It deliberately contains a broken selector.

## Create the Manifests

Type the following two documents into `workload.yaml` in this lesson directory:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: svc-debug-lab
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.27
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: svc-debug-lab
spec:
  selector:
    app: wrong
  ports:
    - port: 80
      targetPort: 80
```

Make the manifest available in the environment configured to access your
cluster. Before creating the namespace, confirm it does not already exist. Stop
if it does: cleanup deletes the namespace and everything in it.

```sh
sudo kubectl get nodes
sudo kubectl get namespace svc-debug-lab --ignore-not-found
sudo kubectl create namespace svc-debug-lab
sudo kubectl apply --dry-run=server -f lessons/22-troubleshooting-service-endpoints/workload.yaml
sudo kubectl apply -f lessons/22-troubleshooting-service-endpoints/workload.yaml
sudo kubectl run probe -n svc-debug-lab --image=busybox:1.36 --restart=Never -- sleep 3600
sudo kubectl wait --for=condition=Ready pod --all -n svc-debug-lab --timeout=120s
```

If the Pods are not Ready, inspect their Events before continuing.

## Diagnose

```sh
sudo kubectl get pods -n svc-debug-lab --show-labels -o wide
sudo kubectl describe service web -n svc-debug-lab
sudo kubectl get endpointslices -n svc-debug-lab -l kubernetes.io/service-name=web -o wide
sudo kubectl exec -n svc-debug-lab probe -- wget -qO- -T 5 http://web/
```

The Service request should fail and the Service should have no usable
endpoints. Compare the Service selector with the web Pod's labels. To separate
the application from the Service, test the Pod directly:

```sh
WEB_IP=$(sudo kubectl get pod web -n svc-debug-lab -o jsonpath='{.status.podIP}')
sudo kubectl exec -n svc-debug-lab probe -- wget -qO- -T 5 "http://$WEB_IP/"
```

The direct request should return the nginx page. If it does not, inspect the
web Pod and networking before attributing the problem to the selector.

## Repair and Verify

```sh
sudo kubectl patch service web -n svc-debug-lab --type=merge -p '{"spec":{"selector":{"app":"web"}}}'
sudo kubectl describe service web -n svc-debug-lab
sudo kubectl get endpointslices -n svc-debug-lab -l kubernetes.io/service-name=web -o wide
sudo kubectl exec -n svc-debug-lab probe -- wget -qO- -T 5 http://web/
```

The endpoint should appear and the Service request should return the nginx
page. Endpoint reconciliation can take a short time; repeat the checks if
needed. This patch changes the live Service, not the broken source manifest.
In a real system, correct and review the source of truth as well.

## Cleanup

Delete only the namespace you created for this exercise:

```sh
sudo kubectl delete namespace svc-debug-lab
sudo kubectl get namespace svc-debug-lab --ignore-not-found
```

## Questions

<details>
<summary>1. Why did the Service have no usable endpoints?</summary>

Its selector did not match the application Pod's labels.

</details>

<details>
<summary>2. Why test the Pod IP directly?</summary>

It helps separate application or network failures from Service selection and
routing problems. It does not by itself prove every network path works.

</details>

<details>
<summary>3. What else can make endpoints unavailable?</summary>

Pods can be absent, not Ready, or otherwise unsuitable as Service backends;
inspect the Service, Pod conditions, EndpointSlices, and Events.

</details>

## Official References

- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)