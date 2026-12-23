# Hands-On Learning Roadmap

## Purpose

Build practical skills for operating, securing, and troubleshooting systems.
Each topic should include a short definition, a hands-on exercise, commands to
verify the result, questions with answers, and cleanup. Type manifests and
configuration by hand when practical, then explain the observed behavior.

This is a flexible plan, not a fixed schedule. Adjust the order and depth as
new questions and work situations arise.

## Learning Order

The foundational order is Linux, Docker, Kubernetes, then infrastructure as
code. We started Kubernetes first and have practiced the core labs. The current
plan is to study Linux, then Docker, followed by Terraform, and revisit the
deferred Kubernetes work later.

## Kubernetes: Practiced and Deferred

Lessons 1-25 cover foundational workloads, configuration, storage,
scheduling, availability, access control, and container security. Lesson 15
introduced NetworkPolicies, but enforcement could not be demonstrated on the
InstaBox sandbox because its kernel lacks the required NFLOG support. Repeat
that traffic test on a compatible cluster before considering it verified.

Recent troubleshooting and autoscaling labs:

1. [Crash-loop troubleshooting](lessons/21-troubleshooting-crashloops/README.md).
2. [Service endpoints](lessons/22-troubleshooting-service-endpoints/README.md).
3. [DNS troubleshooting](lessons/23-troubleshooting-dns/README.md).
4. [Pending Pods](lessons/24-troubleshooting-pending-pods/README.md).
5. [Horizontal Pod Autoscaling](lessons/25-horizontal-pod-autoscaling/README.md).

Lessons 21-25 have been practiced; Lesson 25 demonstrated HPA scale-up. Helm
and GitOps, and cluster operations such as upgrades and recovery, are deferred
for later planning.

Use a multi-node or otherwise compatible cluster when a lesson needs it;
multiple nodes on one host do not provide host-level high availability. A
future capstone can deploy an application, secure it, diagnose an introduced
failure, and document verification and cleanup.

## Current: Linux

Use the separate `linux-by-hand` repository. Work in a disposable Linux
environment and cover:

- Files, directories, permissions, ownership, users, and groups.
- Shell commands, pipelines, scripts, environment variables, and exit codes.
- Processes, signals, resource usage, systemd services, and logs.
- Networking, DNS, HTTP, SSH, firewalls, and troubleshooting.
- Disks, filesystems, mounts, backups, and recovery.

## After Linux: Docker

Use the separate `docker-by-hand` repository and cover:

- Images, containers, registries, Dockerfiles, and image build practices.
- Container processes, logs, inspection, and troubleshooting.
- Networks, port publishing, volumes, and persistent data.
- Compose, service dependencies, configuration, and health checks.
- Non-root containers, secrets handling, and image security.

## After Docker: Terraform

Use the separate `terraform-by-hand` repository and cover:

- Providers, resources, variables, outputs, and the plan/apply lifecycle.
- State, drift, imports, dependencies, and safe change review.
- Modules, validation, testing, and environment configuration.
- Remote state, locking, least-privilege credentials, and recovery.
- A small infrastructure project with documented teardown.

Start with low-cost or local exercises where practical. Review cloud costs and
plans before applying changes; clean up only resources created for the lab.
Do not commit credentials, secrets, Terraform state, or state backups.

## Working Approach

- Keep each repository focused and use disposable environments for destructive
  or disruptive exercises.
- Verify behavior rather than assuming a command's success proves the goal.
- Record environment limitations and repeat blocked exercises elsewhere.
- Finish each lesson with cleanup and a short explanation of what happened.