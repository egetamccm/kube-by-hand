# Deploy `nginx-basics` Pod

This guide covers creating the namespace, applying the Pod manifest, and verifying the deployment using the `k` (`kubectl`) alias.

## Apply and Verify Commands

Run the following block to create the namespace, deploy the Pod, and verify its status:

```bash
k create namespace kube-by-hand
k apply -f nginx-pod.yaml
k get pods -n kube-by-hand --show-labels
```

## What Each Command Does

* **`k create namespace kube-by-hand`**: Creates an isolated logical namespace named `kube-by-hand` in your cluster to organize your resources. *(Note: This will return an `AlreadyExists` error if the namespace was previously created).*
* **`k apply -f nginx-pod.yaml`**: Reads the `nginx-pod.yaml` manifest file and instructs Kubernetes to create (or update) the `nginx-basics` Pod inside the specified namespace.
* **`k get pods -n kube-by-hand --show-labels`**: Lists all Pods running in the `kube-by-hand` namespace, displaying their readiness status (`1/1`), current state (`Running`), and attached metadata labels (`app=nginx-basics`).

