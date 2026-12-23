# Lesson 18: Security Contexts

## Goal

Run a container as a non-root user, limit its privileges, and compare writes to
a read-only root filesystem with writes to a separate writable volume.

## What Is a Security Context?

A security context defines security-related settings for a Pod or container.
It can control the user and group a process runs as, privilege escalation,
Linux capabilities, and whether the container's root filesystem is writable.

These settings help reduce a workload's privileges and limit what a compromised
container can do. They do not replace RBAC, network controls, or other layers
of security. Some settings apply to the Pod, while others apply to individual
containers.

Use a disposable single-node cluster. This exercise does not change the
node's settings. A read-only root filesystem does not make separately mounted
volumes read-only.

## Prerequisites

Use the disposable sandbox. This lesson creates and deletes its own namespace;
do not make these changes on a company cluster without following its procedures.

```sh
sudo kubectl get nodes
sudo kubectl get namespace security-context-lab --ignore-not-found
```

The node should be Ready. Stop if `security-context-lab` already exists:
cleanup deletes the namespace and everything inside it.

On your local computer, create `pod.yaml` in this lesson's directory. Define
a BusyBox Pod named `restricted-demo` in `security-context-lab` that runs
`sleep 3600` and includes:

- Pod security context: `runAsNonRoot: true`, `runAsUser: 10001`,
  `runAsGroup: 10001`, and `fsGroup: 10001`.
- Container security context: `allowPrivilegeEscalation: false`,
  `readOnlyRootFilesystem: true`, and all capabilities dropped.
- An `emptyDir` volume mounted at `/work`.
- `automountServiceAccountToken: false`, since this Pod does not need API
  access.

Make the manifest available in the environment configured to access your cluster.

## Create the Pod

```sh
sudo kubectl create namespace security-context-lab
sudo kubectl apply --dry-run=server -f lessons/18-security-contexts/pod.yaml
sudo kubectl apply -f lessons/18-security-contexts/pod.yaml
sudo kubectl wait --for=condition=Ready pod/restricted-demo -n security-context-lab --timeout=120s
sudo kubectl get pod restricted-demo -n security-context-lab -o wide
```

If the Pod is not Ready, inspect its Events before continuing:

```sh
sudo kubectl describe pod restricted-demo -n security-context-lab
```

## Inspect the Process

```sh
sudo kubectl exec -n security-context-lab restricted-demo -- id
sudo kubectl exec -n security-context-lab restricted-demo -- sh -c "grep -E '^(NoNewPrivs|CapEff):' /proc/1/status"
sudo kubectl exec -n security-context-lab restricted-demo -- sh -c 'test ! -e /var/run/secrets/kubernetes.io/serviceaccount/token && echo "No ServiceAccount token mounted"'
```

The user and primary group should both be `10001`. On this Linux runtime,
expect `NoNewPrivs: 1` and an all-zero `CapEff`, showing that privilege
escalation is disabled and the process has no effective Linux capabilities.
The last check confirms that the usual ServiceAccount token is not mounted.

## Compare Filesystem Writes

First, attempt to write to the container's root filesystem:

```sh
sudo kubectl exec -n security-context-lab restricted-demo -- sh -c 'echo blocked > /tmp/security-test'
```

This command should fail with a read-only filesystem error. Then write to the
separate volume:

```sh
sudo kubectl exec -n security-context-lab restricted-demo -- sh -c 'echo allowed > /work/security-test && cat /work/security-test'
```

This should print `allowed`. The `emptyDir` is writable and `fsGroup` gives
the non-root process group access to this supported volume. Its contents are
temporary and are deleted when the Pod is removed from the node.

## Cleanup

Delete only the namespace you created for this exercise. This also removes the
Pod and its temporary volume:

```sh
sudo kubectl delete namespace security-context-lab
sudo kubectl get namespace security-context-lab --ignore-not-found
```

If you did not create this namespace for the exercise, do not delete it.

## Questions

<details>
<summary>1. Why run a container as a non-root user?</summary>

It reduces the privileges available to a compromised process compared with
running as root, although it is not a complete security boundary by itself.

</details>

<details>
<summary>2. What does <code>allowPrivilegeEscalation: false</code> do?</summary>

It sets the Linux `no_new_privs` flag for the container, preventing processes
from gaining additional privileges through execution of a new program.

</details>

<details>
<summary>3. Why can the Pod write to <code>/work</code> but not <code>/tmp</code>?</summary>

`/tmp` is on the read-only container root filesystem; `/work` is a separately
mounted writable `emptyDir` volume with appropriate group access.

</details>

<details>
<summary>4. What is the purpose of dropping Linux capabilities?</summary>

It removes additional kernel privileges from the container process. A workload
should receive only capabilities it actually needs.

</details>

<details>
<summary>5. Why disable automatic ServiceAccount token mounting here?</summary>

This Pod does not need Kubernetes API access, so it does not need the default
mounted credential. This reduces unnecessary credential exposure.

</details>

## Official References

- [Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [emptyDir Volumes](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir)