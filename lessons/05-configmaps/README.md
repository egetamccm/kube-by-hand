# Lesson 5: ConfigMaps

## Goal

Create a ConfigMap and inject its values into a Pod through environment
variables and a read-only volume. ConfigMaps are for non-confidential
configuration, not passwords or tokens.

## Prerequisites

Create these files on your computer:

- `lessons/05-configmaps/configmap.yaml`
- `lessons/05-configmaps/pod.yaml`

Make the files available in the environment configured to access your cluster.

Run the commands below from the repository root in that environment. The
`kube-by-hand` namespace must exist:

```sh
sudo kubectl apply -f lessons/01-namespaces/namespace.yaml
```

## Apply the Configuration

Validate both manifests:

```sh
sudo kubectl apply --dry-run=server -f lessons/05-configmaps/configmap.yaml
sudo kubectl apply --dry-run=server -f lessons/05-configmaps/pod.yaml
```

Apply them:

```sh
sudo kubectl apply -f lessons/05-configmaps/configmap.yaml
sudo kubectl apply -f lessons/05-configmaps/pod.yaml
sudo kubectl wait -n kube-by-hand --for=condition=Ready pod/configmap-demo --timeout=120s
```

A Pod that references a missing ConfigMap or key may fail to start.

## Inspect the ConfigMap

```sh
sudo kubectl get configmap app-config -n kube-by-hand
sudo kubectl describe configmap app-config -n kube-by-hand
sudo kubectl get configmap app-config -n kube-by-hand -o yaml
```

- `get` shows the object summary.
- `describe` shows the data keys and values.
- `get -o yaml` shows the complete API object, including `data`.

## Verify Environment Variables

```sh
sudo kubectl exec -n kube-by-hand configmap-demo -- printenv APP_MODE APP_MESSAGE
```

Environment variables are available to the container process. Changes to a
ConfigMap do not automatically change environment variables in a running Pod;
restart or recreate the Pod after changing them.

## Verify Mounted Files

```sh
sudo kubectl exec -n kube-by-hand configmap-demo -- ls -la /config
sudo kubectl exec -n kube-by-hand configmap-demo -- cat /config/message.txt
```

Mounted ConfigMap keys become files. The volume is mounted read-only in this
lesson.

## Questions

<details>
<summary>1. Why should a ConfigMap not store passwords or tokens?</summary>

A ConfigMap is intended for non-confidential configuration and does not provide
secrecy or encryption. Kubernetes Secrets are intended for confidential data;
they also require encryption at rest and least-privilege RBAC for secure use.

</details>

<details>
<summary>2. What is the difference between <code>env</code>, <code>envFrom</code>, and a volume?</summary>

`env` maps selected ConfigMap keys to named environment variables.
`envFrom` loads all valid keys from a ConfigMap into environment variables.
A volume mounts ConfigMap keys as files under a directory in the container.

</details>

<details>
<summary>3. Why must a ConfigMap and Pod normally be in the same namespace?</summary>

Pod references to namespaced ConfigMaps are namespace-scoped. A Pod can reference
only a ConfigMap in its own namespace.

</details>

<details>
<summary>4. How are mounted ConfigMap updates delivered?</summary>

Mounted ConfigMaps are updated eventually through the kubelet. Environment
variables sourced from ConfigMaps are fixed for a running container, so the Pod
must be restarted to receive changed values.

</details>

## Official References

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)

## Cleanup

```sh
sudo kubectl delete -f lessons/05-configmaps/pod.yaml
sudo kubectl delete -f lessons/05-configmaps/configmap.yaml
```
