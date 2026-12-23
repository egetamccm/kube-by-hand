# Lesson 17: Accessing the Kubernetes API from a Pod

## Goal

Use a Pod's ServiceAccount to authenticate to the Kubernetes API, then
observe RBAC allowing a Pod list and denying a Secret list.

## How Does a Pod Access the API?

Kubernetes can mount a projected ServiceAccount token and cluster CA
certificate into a Pod. The Pod presents the token to the API server over
HTTPS; the API server authenticates the identity and then checks whether it
is authorized to perform the requested action.

Unlike Lesson 16's impersonation checks, this exercise makes real API requests
using the Pod's own ServiceAccount. Projected tokens are short-lived and
rotated. Treat them as credentials: do not print, commit, or share them, and
do not enable shell tracing or verbose HTTP logging during this exercise.

## Prerequisites

Use the disposable sandbox. This lesson recreates the Lesson 16 namespace and
deletes it during cleanup. Do not run it on a company cluster without following
its procedures.

```sh
sudo kubectl get nodes
sudo kubectl get namespace rbac-lab --ignore-not-found
```

The node should be Ready. Stop if `rbac-lab` already exists; cleanup deletes
the namespace and everything inside it.

On your local computer, create `pod.yaml` in this lesson's directory. Define a
Pod named `api-client` in `rbac-lab`, set `serviceAccountName` to `pod-reader`,
and run the image `curlimages/curl:8.12.1` with the command `sleep 3600`.
Leave automatic ServiceAccount token mounting enabled. Make the manifest
available in the environment configured to access your cluster.

## Create the Workload

Reuse your Lesson 16 manifest, then create the client Pod:

```sh
sudo kubectl create namespace rbac-lab
sudo kubectl apply -f lessons/16-serviceaccounts-and-rbac/rbac.yaml
sudo kubectl apply --dry-run=server -f lessons/17-in-cluster-api-access/pod.yaml
sudo kubectl apply -f lessons/17-in-cluster-api-access/pod.yaml
sudo kubectl wait --for=condition=Ready pod/api-client -n rbac-lab --timeout=120s
sudo kubectl get pod api-client -n rbac-lab -o wide
```

If the Pod is not Ready, inspect its Events with
`sudo kubectl describe pod api-client -n rbac-lab` before continuing.

## Make API Requests

Define this helper in the shell where you run kubectl. It runs curl inside the Pod, verifies the
API server's certificate using the mounted CA, passes the token to curl on
standard input, discards the response body, and prints only the HTTP status.
Do not use `set -x` or curl's verbose options with this helper.

```sh
api_status() {
  sudo kubectl exec -n rbac-lab api-client -- sh -c '
    set -eu
    SERVICEACCOUNT=/var/run/secrets/kubernetes.io/serviceaccount
    printf "header = \"Authorization: Bearer %s\"\n" "$(cat "$SERVICEACCOUNT/token")" |
      curl -q --silent --show-error --connect-timeout 5 --max-time 10 \
        --cacert "$SERVICEACCOUNT/ca.crt" --config - --output /dev/null \
        --write-out "HTTP %{http_code}\n" \
        "https://${KUBERNETES_SERVICE_HOST}:${KUBERNETES_SERVICE_PORT}$1"
  ' -- "$1"
}
```

In the same shell, request the Pod and Secret lists:

```sh
api_status /api/v1/namespaces/rbac-lab/pods
api_status /api/v1/namespaces/rbac-lab/secrets
```

Expect `HTTP 200` for Pods and `HTTP 403` for Secrets. The Role allows only
listing Pods; an applicable additional grant could change the second result.
`HTTP 401` indicates authentication failed. A TLS error, connection error,
or `HTTP 000` is not an RBAC denial; troubleshoot the Pod and API connectivity.

## Remove the Grant

```sh
sudo kubectl delete rolebinding pod-reader -n rbac-lab
api_status /api/v1/namespaces/rbac-lab/pods
```

The Pod list should now return `HTTP 403`, assuming no other binding grants
access. The token can still authenticate the ServiceAccount; the authorization
grant has been removed. The Role and ServiceAccount still exist.

## Cleanup

Delete only the namespace you created for this exercise. Deleting it also
removes the Pod, ServiceAccount, Role, and any remaining RoleBinding:

```sh
sudo kubectl delete namespace rbac-lab
sudo kubectl get namespace rbac-lab --ignore-not-found
```

If you did not create this namespace for the exercise, do not delete it.

## Questions

<details>
<summary>1. What is the difference between authentication and authorization?</summary>

Authentication establishes the request's identity. Authorization decides
whether that identity may perform the requested action.

</details>

<details>
<summary>2. Why was the Pod list allowed but the Secret list denied?</summary>

The RoleBinding grants the ServiceAccount a Role that allows listing Pods,
but it does not grant permission to list Secrets.

</details>

<details>
<summary>3. What changed after deleting the RoleBinding?</summary>

The ServiceAccount lost the permissions granted by that binding. The Pod's
token can still authenticate, but it no longer has that grant.

</details>

<details>
<summary>4. Why does the helper use the mounted CA certificate?</summary>

It lets curl verify the API server's TLS certificate rather than disabling
certificate verification.

</details>

<details>
<summary>5. How does this differ from Lesson 16?</summary>

Lesson 16 used an administrator's impersonation request to check
authorization. This lesson makes API requests from the Pod using its mounted
ServiceAccount token.

</details>

## Official References

- [Access the API from a Pod](https://kubernetes.io/docs/tasks/run-application/access-api-from-pod/)
- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [ServiceAccount Token Volume Projection](https://kubernetes.io/docs/concepts/storage/projected-volumes/#serviceaccounttoken)