# kube-by-hand

Hands-on Kubernetes lessons for learning how workloads, networking, scheduling,
security, and cluster behavior work. Each lesson combines an explanation with
commands to run, observations to verify, questions, and cleanup.

## Getting Started

Use a disposable Kubernetes cluster and read the complete lesson before running
its commands. Type the manifests yourself, inspect the results, and delete
only resources you created for the exercise. Some labs deliberately break
workloads or disrupt a node; do not run them on a company or production
cluster without the appropriate authorization and procedures.

The examples were developed using a remote single-node K3s sandbox. Commands
in the lessons use `sudo kubectl` inside that VM; adapt the access method to
your own cluster. A single node cannot demonstrate resilience across hosts.
Some exercises require additional capabilities, such as a working metrics
API or a network plugin that enforces NetworkPolicies.

## Lessons

1. [Namespaces](lessons/01-namespaces/README.md)
2. [Pods](lessons/02-pods/README.md)
3. [Deployments](lessons/03-deployments/README.md)
4. [Services](lessons/04-services/README.md)
5. [ConfigMaps](lessons/05-configmaps/README.md)
6. [Secrets](lessons/06-secrets/README.md)
7. [Storage](lessons/07-storage/README.md)
8. [Resource Management](lessons/08-resource-management/README.md)
9. [Rollouts](lessons/09-rollouts/README.md)
10. [Probes](lessons/10-probes/README.md)
11. [Pod Disruption Budgets](lessons/11-pod-disruption-budgets/README.md)
12. [Taints and Tolerations](lessons/12-taints-and-tolerations/README.md)
13. [Node Selectors](lessons/13-node-selectors/README.md)
14. [Node Affinity](lessons/14-node-affinity/README.md)
15. [Network Policies](lessons/15-network-policies/README.md)
16. [ServiceAccounts and RBAC](lessons/16-serviceaccounts-and-rbac/README.md)
17. [Accessing the API from a Pod](lessons/17-in-cluster-api-access/README.md)
18. [Security Contexts](lessons/18-security-contexts/README.md)
19. [Pod Security Admission](lessons/19-pod-security-admission/README.md)
20. [Jobs and CronJobs](lessons/20-jobs-and-cronjobs/README.md)
21. [Troubleshooting Crash Loops](lessons/21-troubleshooting-crashloops/README.md)
22. [Troubleshooting Service Endpoints](lessons/22-troubleshooting-service-endpoints/README.md)
23. [Troubleshooting DNS](lessons/23-troubleshooting-dns/README.md)
24. [Troubleshooting Pending Pods](lessons/24-troubleshooting-pending-pods/README.md)
25. [Horizontal Pod Autoscaling](lessons/25-horizontal-pod-autoscaling/README.md)

## Learning Roadmap

See the [learning roadmap](ROADMAP.md) for deferred Kubernetes work and the
Linux, Docker, and Terraform learning paths. In particular, the NetworkPolicy
lab needs to be repeated on a cluster that can enforce its policies: the
original sandbox could not demonstrate enforcement.

Never commit kubeconfigs, credentials, or other sensitive cluster data.
