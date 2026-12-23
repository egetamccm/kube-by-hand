# Lesson 16: ServiceAccounts and RBAC

## Goal

Give a ServiceAccount permission to list Pods in one namespace, verify what it
can and cannot do, and observe what happens when the RoleBinding is removed.

## What Are ServiceAccounts and RBAC?

A ServiceAccount is a Kubernetes identity commonly used by a workload to
access the Kubernetes API. Role-Based Access Control (RBAC) grants permissions
to identities through roles and bindings.

A Role defines permissions within a namespace. A RoleBinding grants a Role's
permissions to subjects such as ServiceAccounts in the RoleBinding's
namespace. A ClusterRole can describe cluster-scoped permissions or reusable
permissions; a ClusterRoleBinding grants its permissions cluster-wide.

RBAC helps apply least privilege: grant only the actions and resources a
workload needs. Permissions from applicable bindings are additive, so another
binding may grant more access than the Role in this exercise.

## Prerequisites

Use the disposable sandbox. This exercise creates and deletes its own namespace;
do not make these changes in a company cluster without following its procedures.

```sh
sudo kubectl get nodes
sudo kubectl get namespace rbac-lab --ignore-not-found
```

The node should be Ready. Stop if `rbac-lab` already exists: cleanup deletes
the namespace and everything inside it.

On your local computer, create `rbac.yaml` in this lesson's directory with
three YAML documents:

- A ServiceAccount named `pod-reader` in `rbac-lab`.
- A Role named `pod-reader` in `rbac-lab` that allows only `list` on core
  API group `pods`.
- A RoleBinding named `pod-reader` in `rbac-lab` that binds the Role to the
  `pod-reader` ServiceAccount.

Make the manifest available in the environment configured to access your cluster.

## Check Before Granting Access

Create the namespace and set a shell variable for the ServiceAccount identity:

```sh
sudo kubectl create namespace rbac-lab
SA=system:serviceaccount:rbac-lab:pod-reader
sudo kubectl auth can-i list pods -n rbac-lab --as="$SA" --as-group=system:serviceaccounts --as-group=system:serviceaccounts:rbac-lab --as-group=system:authenticated
```

The answer should be `no` before the RoleBinding is created. This command
impersonates an identity; it can check the name before the ServiceAccount
exists. A `no` answer returns a nonzero exit status. If it says `yes`, stop
and investigate other applicable grants before continuing.

## Apply the RBAC Resources

```sh
sudo kubectl apply --dry-run=server -f lessons/16-serviceaccounts-and-rbac/rbac.yaml
sudo kubectl apply -f lessons/16-serviceaccounts-and-rbac/rbac.yaml
sudo kubectl get serviceaccount,role,rolebinding -n rbac-lab
sudo kubectl describe role pod-reader -n rbac-lab
sudo kubectl describe rolebinding pod-reader -n rbac-lab
```

## Verify Permissions

Run these commands in the same shell where you set `SA`:

```sh
sudo kubectl auth can-i list pods -n rbac-lab --as="$SA" --as-group=system:serviceaccounts --as-group=system:serviceaccounts:rbac-lab --as-group=system:authenticated
sudo kubectl auth can-i get pods -n rbac-lab --as="$SA" --as-group=system:serviceaccounts --as-group=system:serviceaccounts:rbac-lab --as-group=system:authenticated
sudo kubectl auth can-i list secrets -n rbac-lab --as="$SA" --as-group=system:serviceaccounts --as-group=system:serviceaccounts:rbac-lab --as-group=system:authenticated
sudo kubectl auth can-i list pods -n kube-by-hand --as="$SA" --as-group=system:serviceaccounts --as-group=system:serviceaccounts:rbac-lab --as-group=system:authenticated
sudo kubectl get pods -n rbac-lab --as="$SA" --as-group=system:serviceaccounts --as-group=system:serviceaccounts:rbac-lab --as-group=system:authenticated
```

In order, expect `yes`, `no`, `no`, and `no`. The final command should be
authorized and may report that no Pods exist. Listing and getting individual
Pods are different verbs; the Role grants only `list`. If a negative check
returns `yes`, inspect other applicable bindings before drawing conclusions.

These commands impersonate the ServiceAccount and its standard groups to test
authorization. They require the caller to have impersonation permission and
do not test a Pod authenticating with a ServiceAccount token.

## Remove the Grant

```sh
sudo kubectl delete rolebinding pod-reader -n rbac-lab
sudo kubectl auth can-i list pods -n rbac-lab --as="$SA" --as-group=system:serviceaccounts --as-group=system:serviceaccounts:rbac-lab --as-group=system:authenticated
```

The answer should return to `no` if no other binding grants that permission.
The ServiceAccount and Role still exist, but this binding no longer connects
them.

## Cleanup

Delete only the namespace you created for this exercise. This also deletes
the ServiceAccount, Role, and any remaining RoleBinding in it:

```sh
sudo kubectl delete namespace rbac-lab
sudo kubectl get namespace rbac-lab --ignore-not-found
```

If you did not create this namespace for the exercise, do not delete it.

## Questions

<details>
<summary>1. What does a ServiceAccount represent?</summary>

It is a Kubernetes identity commonly used by a workload when interacting with
the API. Permissions are granted separately through authorization mechanisms
such as RBAC.

</details>

<details>
<summary>2. What is the difference between a Role and a RoleBinding?</summary>

A Role defines permissions. A RoleBinding grants the referenced role's
permissions to its subjects within the binding's namespace.

</details>

<details>
<summary>3. Why is listing Pods allowed but getting a Pod denied?</summary>

`list` and `get` are separate API verbs. The exercise Role grants only `list`.

</details>

<details>
<summary>4. Why does the RoleBinding not grant Pod access in another namespace?</summary>

A RoleBinding grants its permissions within its own namespace. A separate
applicable grant would be needed for another namespace.

</details>

<details>
<summary>5. Does impersonation verify a workload's token authentication?</summary>

No. It checks authorization for the impersonated user and specified groups;
it does not authenticate using the ServiceAccount's token.

</details>

## Official References

- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [User Impersonation](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#user-impersonation)