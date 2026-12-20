# Lesson 4: Services

## Goal

Expose the `nginx-web` Deployment through a stable ClusterIP Service and
verify how labels connect Services to Pods.

## Prerequisites

Lesson 3 must be active. Write `lessons/04-services/service.yaml` on your
computer, then commit and push it with this README. Pull the changes into the
VM's existing checkout.

Confirm the Deployment is ready:

```sh
sudo kubectl get deployment nginx-web -n kube-by-hand
sudo kubectl get pods -n kube-by-hand -l app=nginx-web
```

## Apply the Service

```sh
sudo kubectl apply --dry-run=server -f lessons/04-services/service.yaml
```

The API server validates the manifest without creating the Service.

```sh
sudo kubectl apply -f lessons/04-services/service.yaml
sudo kubectl rollout status deployment/nginx-web -n kube-by-hand --timeout=120s
```

The rollout command remains useful because the Deployment must be ready before
an end-to-end Service test is meaningful.

## Inspect the Service

```sh
sudo kubectl get service nginx-web -n kube-by-hand -o wide
sudo kubectl describe service nginx-web -n kube-by-hand
sudo kubectl get endpointslice -n kube-by-hand -l kubernetes.io/service-name=nginx-web
```

The first command shows the stable ClusterIP and ports. `describe` shows the
selector and the resolved Pod endpoints. EndpointSlices are the current objects
that track which Pods are ready behind the Service.

## Test DNS and Connectivity

Test the Service with a temporary Pod inside the cluster:

```sh
sudo kubectl run service-test -n kube-by-hand --image=nginx:1.27-alpine --restart=Never -- sleep 3600
sudo kubectl wait -n kube-by-hand --for=condition=Ready pod/service-test --timeout=120s
sudo kubectl exec -n kube-by-hand service-test -- wget -qO- http://nginx-web/
```

The short Service name `nginx-web` is resolved through Kubernetes DNS to the
Service inside the `kube-by-hand` namespace. It does not point to one Pod; the
Service load balances across ready matching Pods.

Test from another namespace:

```sh
sudo kubectl exec -n kube-by-hand service-test -- wget -qO- http://nginx-web.kube-by-hand/
```

The namespace-qualified name works from the namespace itself and remains useful
from other namespaces.

## Questions

<details>
<summary>1. What does a ClusterIP provide that a Pod IP does not?</summary>

A Pod IP identifies one Pod and can change when the Pod is recreated. A ClusterIP is a stable virtual IP that remains available while the Service exists.

</details>

<details>
<summary>2. How does the Service find the selected Pods?</summary>

The Service selector matches Pod labels. Kubernetes places matching ready Pods in an EndpointSlice, and the Service routes traffic to those Pod addresses.

</details>

<details>
<summary>3. Why does the Service continue working when a Pod is deleted and replaced?</summary>

The Service keeps a stable IP and discovers replacement Pods through its selector and EndpointSlices. Clients continue using the Service instead of a Pod IP.

</details>

<details>
<summary>4. What is the relationship among <code>port</code>, <code>targetPort</code>, and <code>containerPort</code>?</summary>

Clients connect to the Service's `port`. Kubernetes forwards that traffic to `targetPort`, which is the port the container listens on and usually matches `containerPort`.

</details>

## Cleanup

```sh
sudo kubectl delete pod service-test -n kube-by-hand
sudo kubectl delete -f lessons/04-services/service.yaml
```

The test Pod and Service are removed, but the Deployment remains in place.
