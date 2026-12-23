# Lesson 15: Network Policies

## Goal

Test Pod-to-Pod traffic, then apply a NetworkPolicy that allows ingress to a
web Pod from one client while blocking another.

## What Is a NetworkPolicy?

A NetworkPolicy is a Kubernetes resource that describes allowed network
traffic for selected Pods. Policies can control ingress, egress, or both,
using selectors, ports, and other supported rules.

They are useful for limiting communication between workloads. Creating a
policy alone does not guarantee enforcement: the cluster must have a network
plugin or policy controller that supports NetworkPolicies. This lesson tests
actual connections rather than assuming that enforcement works.

Policies are additive: traffic allowed by any applicable policy is allowed.
This exercise uses a new namespace so existing policies and workloads are not
intentionally changed. Use only the disposable sandbox, not a company cluster.

## Prerequisites

Check that the node is Ready and that the lesson namespace does not exist:

```sh
sudo kubectl get nodes
sudo kubectl get namespace network-policy-lab --ignore-not-found
```

Stop if `network-policy-lab` already exists. The cleanup deletes this namespace
and everything inside it, so do not use an existing namespace.

On your local computer, create `allow-web.yaml` in this lesson's directory.
Define a `networking.k8s.io/v1` NetworkPolicy named `allow-web` in the
`network-policy-lab` namespace. Select Pods labeled `app: web`, use an
`Ingress` policy type, and allow TCP port 80 from Pods in the same namespace
labeled `access: allowed`.

Make the manifest available in the environment configured to access your cluster.

## Create the Test Pods

Create the namespace and three Pods. The web Pod runs nginx; the two clients
use BusyBox and have different labels.

```sh
sudo kubectl create namespace network-policy-lab
sudo kubectl run web -n network-policy-lab --image=nginx --labels=app=web
sudo kubectl run client-allowed -n network-policy-lab --image=busybox:1.36 --labels=access=allowed -- sleep 3600
sudo kubectl run client-other -n network-policy-lab --image=busybox:1.36 --labels=access=other -- sleep 3600
sudo kubectl wait --for=condition=Ready pod --all -n network-policy-lab --timeout=120s
sudo kubectl get pods -n network-policy-lab -o wide --show-labels
```

If the Pods are not Ready, inspect their Events before continuing:

```sh
sudo kubectl describe pods -n network-policy-lab
```

## Test Before the Policy

Get the web Pod's IP and request its page from both clients:

```sh
WEB_IP=$(sudo kubectl get pod web -n network-policy-lab -o jsonpath='{.status.podIP}')
printf 'Web Pod IP: %s\n' "$WEB_IP"
sudo kubectl exec -n network-policy-lab client-allowed -- wget -qO- -T 5 "http://$WEB_IP/"
sudo kubectl exec -n network-policy-lab client-other -- wget -qO- -T 5 "http://$WEB_IP/"
```

Both requests should return the nginx page. Stop and troubleshoot if either
fails; a failing baseline cannot establish whether the policy blocked traffic.
These commands use the Pod IP to focus on traffic policy rather than DNS.

## Apply and Test the Policy

```sh
sudo kubectl apply --dry-run=server -f lessons/15-network-policies/allow-web.yaml
sudo kubectl apply -f lessons/15-network-policies/allow-web.yaml
sudo kubectl describe networkpolicy allow-web -n network-policy-lab
sudo kubectl exec -n network-policy-lab client-allowed -- wget -qO- -T 5 "http://$WEB_IP/"
sudo kubectl exec -n network-policy-lab client-other -- wget -qO- -T 5 "http://$WEB_IP/"
```

After the policy takes effect, the allowed client should still receive the
page; the other client's request should fail or time out. Policy propagation
can take a short time, so repeat the tests if both initially succeed.

If the allowed request fails, diagnose that failure before interpreting the
other result. If the disallowed request continues to succeed, inspect the
policy and other applicable policies, and check whether the cluster enforces
NetworkPolicies. A successfully created policy alone is not proof of
enforcement.

## Cleanup

Delete only the namespace you created for this exercise. Namespace deletion
also deletes the test Pods and policy inside it:

```sh
sudo kubectl delete namespace network-policy-lab
sudo kubectl get namespace network-policy-lab --ignore-not-found
```

If you did not create this namespace for the exercise, do not delete it.

## Questions

<details>
<summary>1. Which Pods does this policy protect?</summary>

Pods in `network-policy-lab` with the label `app: web`. Other Pods are not
selected by this policy.

</details>

<details>
<summary>2. Why can one client connect while the other cannot?</summary>

The ingress rule allows TCP port 80 from Pods labeled `access: allowed` in
the policy's namespace. The other client's label does not match that rule.

</details>

<details>
<summary>3. Does this policy restrict traffic leaving the web Pod?</summary>

No. It applies to ingress, not egress. An applicable egress policy would be
needed to restrict outbound traffic.

</details>

<details>
<summary>4. What if the blocked client's request still succeeds?</summary>

Check that the policy selects the intended Pod, that no other applicable
policy allows the traffic, and that the cluster's network implementation
enforces NetworkPolicies. Allow time for policy propagation and retest.

</details>

<details>
<summary>5. Why test connectivity before applying the policy?</summary>

A successful baseline establishes that the clients can reach the web Pod
before the policy is introduced, making the later comparison meaningful.

</details>

## Official References

- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [K3s Networking Services](https://docs.k3s.io/networking/networking-services)