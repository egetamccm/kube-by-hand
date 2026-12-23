# Lesson 23: Troubleshooting Kubernetes DNS

## Goal

Diagnose a failed Service DNS lookup, distinguish a missing name from a DNS
server failure, and verify the correct Service name.

## What Is Kubernetes DNS?

Cluster DNS publishes names for Services so workloads can discover them without
hard-coding IP addresses. A DNS response and working application traffic are
different checks: a name can resolve even when a Service has no ready backends.

This exercise uses the disposable sandbox. It deliberately queries a nonexistent
name; it does not change CoreDNS or cluster-wide configuration.

## Create the Workload

Type these documents into `workload.yaml` in this lesson directory:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: dns-debug-lab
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
  namespace: dns-debug-lab
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

Make the manifest available in the environment configured to access your
cluster. Use only a disposable cluster. Stop if the namespace already exists;
cleanup deletes it and all its contents.

```sh
sudo kubectl get nodes
sudo kubectl get namespace dns-debug-lab --ignore-not-found
sudo kubectl create namespace dns-debug-lab
sudo kubectl apply --dry-run=server -f lessons/23-troubleshooting-dns/workload.yaml
sudo kubectl apply -f lessons/23-troubleshooting-dns/workload.yaml
sudo kubectl run probe -n dns-debug-lab --image=busybox:1.36 --restart=Never -- sleep 3600
sudo kubectl wait --for=condition=Ready pod --all -n dns-debug-lab --timeout=120s
```

If the Pods are not Ready, inspect their Events before continuing.

## Diagnose the Name

```sh
sudo kubectl exec -n dns-debug-lab probe -- nslookup website.dns-debug-lab.svc.cluster.local
sudo kubectl get services -n dns-debug-lab
sudo kubectl exec -n dns-debug-lab probe -- cat /etc/resolv.conf
sudo kubectl get pods -n kube-system -l k8s-app=kube-dns
```

The first lookup should return a name-not-found response: the Service is named
`web`, not `website`. A DNS timeout or missing CoreDNS Pods indicates a
different issue; inspect DNS health before attributing it to a typo. The fully
qualified name above assumes the `cluster.local` domain; adjust it if your
cluster uses a different domain.

## Verify the Correct Name and Traffic

```sh
sudo kubectl exec -n dns-debug-lab probe -- nslookup web.dns-debug-lab.svc.cluster.local
sudo kubectl describe service web -n dns-debug-lab
sudo kubectl get endpointslices -n dns-debug-lab -l kubernetes.io/service-name=web -o wide
sudo kubectl exec -n dns-debug-lab probe -- wget -qO- -T 5 http://web/
```

The correct lookup should resolve and the request should return the nginx page.
If DNS resolves but the request fails, inspect the Service's endpoints and the
application rather than assuming DNS is broken.

## Cleanup

Delete only the namespace you created for this exercise:

```sh
sudo kubectl delete namespace dns-debug-lab
sudo kubectl get namespace dns-debug-lab --ignore-not-found
```

## Questions

<details>
<summary>1. What does a name-not-found response tell you?</summary>

The DNS server responded that the queried name does not exist. Check the name
and namespace; a timeout instead suggests a different DNS or network problem.

</details>

<details>
<summary>2. Does a successful lookup prove the application is healthy?</summary>

No. DNS resolution, Service endpoints, and application connectivity must be
checked separately.

</details>

<details>
<summary>3. Why did the short name <code>web</code> work from the probe?</summary>

The probe and Service share a namespace, and the Pod's DNS search configuration
can expand the short name to the Service's namespace-qualified name.

</details>

## Official References

- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Debugging DNS Resolution](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/)