# Lesson 19: Pod Security Admission

## Goal

Apply the Restricted Pod Security Standard to a namespace and observe the API
server reject a noncompliant Pod while accepting a compliant one.

## What Is Pod Security Admission?

Pod Security Admission is a Kubernetes admission controller that checks Pods
against Pod Security Standards. Namespace labels select a standard and an
action: `enforce` rejects violations, `warn` reports them, and `audit` records
them in audit events when auditing is configured.

The standards are `privileged`, `baseline`, and `restricted`. Restricted is
the most restrictive of the three. Unlike a security context, which configures
an individual workload, admission can require workloads in a namespace to meet
a standard before they are created. It is not a substitute for RBAC or other
security controls.

This lesson uses the disposable Kubernetes 1.37 sandbox and pins the policy
version to `v1.37`. A pinned version keeps the checks stable across upgrades;
review the policy version deliberately when upgrading a cluster.

## Prerequisites

Use only the disposable sandbox. This lesson creates and deletes its own
namespace; do not make these changes on a company cluster without following its
procedures.

```sh
sudo kubectl get nodes
sudo kubectl version
sudo kubectl get namespace pod-security-lab --ignore-not-found
```

The node should be Ready and the server should support the `v1.37` policy.
Stop if `pod-security-lab` already exists: cleanup deletes the namespace and
everything inside it.

On your local computer, create two BusyBox Pod manifests in this directory,
both in `pod-security-lab` and running `sleep 3600`:

- `pod-unrestricted.yaml`: name `unrestricted-demo`, without security context
  settings. Use it only for the server-side dry run below.
- `pod-restricted.yaml`: name `restricted-demo`, running as non-root UID
  `10001`, with `RuntimeDefault` seccomp, privilege escalation disabled, and
  all Linux capabilities dropped. Disable automatic ServiceAccount token
  mounting because the Pod does not need API access.

Make the manifests available in the environment configured to access your cluster.

## Enforce the Restricted Standard

```sh
sudo kubectl create namespace pod-security-lab
sudo kubectl label namespace pod-security-lab pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=v1.37
sudo kubectl get namespace pod-security-lab --show-labels
```

The labels apply to the namespace created for this lesson. Do not apply them
to an existing namespace without assessing its workloads and change procedures.

## Test a Noncompliant Pod

```sh
sudo kubectl apply --dry-run=server -f lessons/19-pod-security-admission/pod-unrestricted.yaml
```

Expect a `Forbidden` error explaining that the Pod violates the Restricted
standard and listing missing settings. A server-side dry run performs admission
checks but does not persist the Pod. If the command succeeds, stop: do not
assume enforcement is active. Check for admission exemptions or configuration
and troubleshoot before continuing.

## Test a Compliant Pod

```sh
sudo kubectl apply --dry-run=server -f lessons/19-pod-security-admission/pod-restricted.yaml
sudo kubectl apply -f lessons/19-pod-security-admission/pod-restricted.yaml
sudo kubectl wait --for=condition=Ready pod/restricted-demo -n pod-security-lab --timeout=120s
sudo kubectl exec -n pod-security-lab restricted-demo -- id
```

The dry run and apply should succeed, and `id` should show UID `10001`. Passing
admission does not guarantee a container starts: if it is not Ready, inspect
its Events with `sudo kubectl describe pod restricted-demo -n pod-security-lab`.

## Cleanup

Delete only the namespace you created for this exercise. This also removes the
Pod and the namespace's security labels:

```sh
sudo kubectl delete namespace pod-security-lab
sudo kubectl get namespace pod-security-lab --ignore-not-found
```

If you did not create this namespace for the exercise, do not delete it.

## Questions

<details>
<summary>1. What is the difference between a security context and Pod Security Admission?</summary>

A security context configures a Pod or container. Pod Security Admission checks
workloads against a selected standard when they are admitted.

</details>

<details>
<summary>2. What does <code>enforce=restricted</code> do?</summary>

For requests subject to Pod Security Admission, it rejects Pods that violate
the Restricted standard. Exemptions and cluster configuration can affect which
requests are checked.

</details>

<details>
<summary>3. What is the difference between enforce, warn, and audit?</summary>

Enforce rejects violations, warn returns warnings, and audit records violations
in audit events when auditing is configured.

</details>

<details>
<summary>4. Why use a server-side dry run?</summary>

It asks the API server to perform validation and admission without persisting
the Pod, so the rejection can be tested without creating the workload.

</details>

<details>
<summary>5. Does applying an enforce label evict existing Pods?</summary>

No. Enforcement affects subsequent admission requests; it does not evict Pods
already running in the namespace.

</details>

## Official References

- [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Enforce Pod Security Standards with Namespace Labels](https://kubernetes.io/docs/tasks/configure-pod-container/enforce-standards-namespace-labels/)