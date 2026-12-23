# Lesson 6: Secrets

## Goal

Create a Kubernetes Secret, verify that it is separate from a ConfigMap, and
consume a dummy learning value through environment variables and a read-only
volume. Do not use real credentials in this exercise or commit Secret data.

## Prerequisites

Create these files on your computer:

- `lessons/06-secrets/secret.yaml`
- `lessons/06-secrets/pod.yaml`

Make the files available in the environment configured to access your cluster.

Run the commands below from the repository root in that environment:

```sh
sudo kubectl apply -f lessons/01-namespaces/namespace.yaml
```

## Create a Learning Secret

Create the Secret from the manifest instead of placing a real password in the
repository:

```sh
sudo kubectl apply --dry-run=server -f lessons/06-secrets/secret.yaml
sudo kubectl apply -f lessons/06-secrets/secret.yaml
```

The server-side dry run validates the object. The second command creates or
updates the Secret.

## Inspect the Secret Safely

```sh
sudo kubectl get secret app-secret -n kube-by-hand
sudo kubectl describe secret app-secret -n kube-by-hand
sudo kubectl get secret app-secret -n kube-by-hand -o jsonpath='{.data}'
```

`get` and `describe` do not display Secret values by default. The final command
reads the API object's base64-encoded `data` field. Base64 encoding obscures
values; it is not encryption.

Do not use `kubectl get secret -o yaml` in a shared terminal if a Secret contains
real confidential data.

## Apply the Pod

```sh
sudo kubectl apply --dry-run=server -f lessons/06-secrets/pod.yaml
sudo kubectl apply -f lessons/06-secrets/pod.yaml
sudo kubectl wait -n kube-by-hand --for=condition=Ready pod/secret-demo --timeout=120s
```

The Pod reads one key through `secretKeyRef` and mounts the Secret as a
read-only volume.

## Verify Environment Variables

```sh
sudo kubectl exec -n kube-by-hand secret-demo -- printenv APP_SECRET
```

A process environment variable proves the Pod received the value. Environment
variables do not update automatically if the Secret changes; recreate or restart
the Pod to observe an updated value.

## Verify the Secret Volume

```sh
sudo kubectl exec -n kube-by-hand secret-demo -- ls -l /secret
sudo kubectl exec -n kube-by-hand secret-demo -- cat /secret/learning-value
```

The mounted file contains the Secret key's decoded value. Restrict volume access
only to containers that require it.

## Questions

<details>
<summary>1. What is the difference between a ConfigMap and a Secret?</summary>

A ConfigMap stores non-confidential configuration. A Secret stores sensitive
data and gives Kubernetes and applications additional options for handling that
data. Kubernetes does not make every Secret protected by default: base64 encoding
is not encryption.

</details>

<details>
<summary>2. Why is base64 not encryption?</summary>

Base64 is a reversible text representation. Anyone who can read the API object or
manifest can decode the value. Secrets require encryption at rest, RBAC, and
additional storage and access controls for confidentiality.

</details>

<details>
<summary>3. Why avoid committing Secret manifests?</summary>

A Secret manifest with literal or base64 `data` can expose its value to everyone
with repository access and in Git history. Use placeholders, local secret creation,
and an external Secret provider or approved secret-management workflow for real
credentials.

</details>

<details>
<summary>4. How can a Pod consume a Secret?</summary>

A Pod can reference individual keys as environment variables with
`secretKeyRef`, load a collection as environment variables with `envFrom`, or
mount the Secret as a read-only volume. Mounted Secret changes are eventually
propagated; subPath mounts do not receive automatic updates.

</details>

<details>
<summary>5. Which Kubernetes security controls reduce Secret risk?</summary>

At cluster level: encryption at rest, least-privilege RBAC, namespace isolation,
limited access to etcd, and audited access. At application level: restrict access
to required containers, avoid logging or transmitting the value, and prefer
short-lived or externally managed credentials.

</details>

## Official References

- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Managing Secrets using kubectl](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl/)
- [Distribute Credentials Securely Using Secrets](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/)
- [Good practices for Kubernetes Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)

## Cleanup

```sh
sudo kubectl delete -f lessons/06-secrets/pod.yaml
sudo kubectl delete -f lessons/06-secrets/secret.yaml
```
