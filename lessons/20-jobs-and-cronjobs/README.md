# Lesson 20: Jobs and CronJobs

## Goal

Run a one-off Job, inspect a failed Job and its retries, and observe a CronJob
create Jobs on a schedule.

## What Are Jobs and CronJobs?

A Job creates Pods to perform a task and tracks whether it completes
successfully. Unlike a Deployment, a Job is intended for work that finishes,
such as a report or a batch operation. A failed Job may retry according to its
configuration.

A CronJob creates Jobs on a repeating schedule. It is useful for tasks such as
periodic cleanup or reports. Scheduling is approximate: workloads should be
designed to handle missed or duplicate runs safely.

Use a disposable single-node cluster. The lesson creates only short,
non-destructive commands. Keep the cluster running while waiting for the
CronJob; a stopped cluster cannot run scheduled work.

## Prerequisites

Use only the disposable sandbox. This lesson creates and deletes its own
namespace; do not make these changes on a company cluster without following its
procedures.

```sh
sudo kubectl get nodes
sudo kubectl get namespace batch-lab --ignore-not-found
```

The node should be Ready. Stop if `batch-lab` already exists: cleanup deletes
the namespace and everything inside it.

On your local computer, create three manifests in this lesson's directory, all
in `batch-lab` and using `busybox:1.36`:

- `job.yaml`: a Job named `one-off` that prints a message and exits
  successfully. Set `restartPolicy: Never` and `backoffLimit: 1`.
- `failing-job.yaml`: a Job named `failing-demo` that prints a message and
  exits with status 1. Set `restartPolicy: Never` and `backoffLimit: 1`.
- `cronjob.yaml`: a CronJob named `scheduled-demo` that prints a message and
  UTC time every minute. Use `timeZone: Etc/UTC`, `concurrencyPolicy: Forbid`,
  a successful history limit of 2, and a failed history limit of 1. Label its
  Pod template `app: scheduled-demo`, and set the Pod's restart policy to
  `Never`.

Make the manifests available in the environment configured to access your cluster.

## Run a One-Off Job

```sh
sudo kubectl create namespace batch-lab
sudo kubectl apply --dry-run=server -f lessons/20-jobs-and-cronjobs/job.yaml
sudo kubectl apply -f lessons/20-jobs-and-cronjobs/job.yaml
sudo kubectl wait --for=condition=complete job/one-off -n batch-lab --timeout=120s
sudo kubectl get job,pod -n batch-lab
sudo kubectl logs job/one-off -n batch-lab
```

The Job should complete, and its log should contain the message. A completed
Pod is expected for a successful Job; it is not kept running like a Deployment.
If the wait times out, inspect `sudo kubectl describe job one-off -n batch-lab`
and the Pod Events.

## Observe a Failure and Retry

```sh
sudo kubectl apply --dry-run=server -f lessons/20-jobs-and-cronjobs/failing-job.yaml
sudo kubectl apply -f lessons/20-jobs-and-cronjobs/failing-job.yaml
sudo kubectl wait --for=condition=failed job/failing-demo -n batch-lab --timeout=120s
sudo kubectl get job,pod -n batch-lab
sudo kubectl describe job failing-demo -n batch-lab
sudo kubectl logs -n batch-lab -l batch.kubernetes.io/job-name=failing-demo --prefix --tail=10
```

This Job fails deliberately. Inspect its Pods, failure message, and Job
conditions; `backoffLimit: 1` bounds the retries. If the wait times out, inspect
the Job and Pod Events rather than assuming the retry completed.

## Observe Scheduled Jobs

```sh
sudo kubectl apply --dry-run=server -f lessons/20-jobs-and-cronjobs/cronjob.yaml
sudo kubectl apply -f lessons/20-jobs-and-cronjobs/cronjob.yaml
sudo kubectl get cronjob scheduled-demo -n batch-lab
sudo kubectl get jobs,pods -n batch-lab
```

Wait for the next minute, then repeat the `get` commands. A Job created by
`scheduled-demo` should appear, and the CronJob's last schedule should update.
Once its Pod completes, inspect the logs:

```sh
sudo kubectl logs -n batch-lab -l app=scheduled-demo --prefix --tail=10
sudo kubectl describe cronjob scheduled-demo -n batch-lab
```

If no Job appears, check the CronJob Events, node readiness, and whether the
VM remained running. The history limits may remove older Jobs and their Pods.

## Suspend and Cleanup

Suspend future scheduled runs when you finish observing them. Suspending does
not stop Jobs that already started:

```sh
sudo kubectl patch cronjob scheduled-demo -n batch-lab --type=merge -p '{"spec":{"suspend":true}}'
sudo kubectl get cronjob scheduled-demo -n batch-lab
```

Delete only the namespace you created for this exercise. This removes its
Jobs, CronJob, and Pods:

```sh
sudo kubectl delete namespace batch-lab
sudo kubectl get namespace batch-lab --ignore-not-found
```

If you did not create this namespace for the exercise, do not delete it.

## Questions

<details>
<summary>1. How is a Job different from a Deployment?</summary>

A Job tracks work intended to finish; a Deployment maintains the desired
number of running replicas for an ongoing workload.

</details>

<details>
<summary>2. What does <code>backoffLimit</code> control?</summary>

It limits the Job's retries after failures before the Job is marked failed.
The exact Pod and container behavior also depends on the restart policy.

</details>

<details>
<summary>3. What does a CronJob create?</summary>

A CronJob creates Jobs based on its schedule; each Job creates Pods to run
the configured work.

</details>

<details>
<summary>4. What does <code>concurrencyPolicy: Forbid</code> do?</summary>

It prevents the CronJob from starting a new scheduled Job while a previous Job
from that CronJob is still running. A scheduled occurrence may be skipped.

</details>

<details>
<summary>5. Does suspending a CronJob stop Jobs already running?</summary>

No. Suspension stops subsequent scheduled Jobs from being created; it does not
stop Jobs that have already started.

</details>

## Official References

- [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)