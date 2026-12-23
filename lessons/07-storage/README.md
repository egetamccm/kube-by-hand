# Lesson 7: Storage

## Goal

Understand the difference between ephemeral Pod storage and durable storage:

1. Containers get ephemeral filesystems.
2. An `emptyDir` volume lives for the lifetime of a Pod and can be shared by
   containers in that Pod.
3. A PersistentVolumeClaim requests durable storage through a StorageClass.

## Prerequisites

Create these files on your computer:

- `lessons/07-storage/emptydir-pod.yaml`
- `lessons/07-storage/pvc.yaml`
- `lessons/07-storage/pvc-pod.yaml`

Make the files available in the environment configured to access your cluster.

Run commands below from the repository root in that environment.

## Part A: Container Filesystem and `emptyDir`

Apply the Pod:

```sh
sudo kubectl apply --dry-run=server -f lessons/07-storage/emptydir-pod.yaml
sudo kubectl apply -f lessons/07-storage/emptydir-pod.yaml
sudo kubectl wait -n kube-by-hand --for=condition=Ready pod/storage-demo --timeout=120s
```

The pod has two containers that share one `emptyDir` volume.

Write a file through the writer container:

```sh
sudo kubectl exec -n kube-by-hand storage-demo -c writer -- sh -c 'echo lesson-seven > /data/message.txt'
```

Read it through the reader container:

```sh
sudo kubectl exec -n kube-by-hand storage-demo -c reader -- cat /data/message.txt
```

The containers share the volume even though they have separate container
filesystems.

Delete the containers' process or restart the container to test container-only
ephemeral storage:

```sh
sudo kubectl exec -n kube-by-hand storage-demo -c writer -- sh -c 'echo container-only > /tmp/container-file.txt'
sudo kubectl exec -n kube-by-hand storage-demo -c writer -- sh -c 'cat /tmp/container-file.txt'
```

The `/tmp` file is container filesystem data. Container restarts begin from the
container image and lose such writes.

Delete the Pod:

```sh
sudo kubectl delete -f lessons/07-storage/emptydir-pod.yaml
```

The `emptyDir` volume and its files are deleted with the Pod. The file is not
expected to survive recreation.

## Part B: PersistentVolumeClaim

Available StorageClasses depend on your cluster. Check them before requesting
a claim:

```sh
sudo kubectl get storageclass
sudo kubectl get pvc -n kube-by-hand
```

Apply the claim:

```sh
sudo kubectl apply --dry-run=server -f lessons/07-storage/pvc.yaml
sudo kubectl apply -f lessons/07-storage/pvc.yaml
sudo kubectl get pvc -n kube-by-hand
sudo kubectl describe pvc lesson-data -n kube-by-hand
```

A healthy claim should become `Bound`. If it remains `Pending`, inspect
`describe` output and check the StorageClass and provisioner.

Apply the Pod:

```sh
sudo kubectl apply --dry-run=server -f lessons/07-storage/pvc-pod.yaml
sudo kubectl apply -f lessons/07-storage/pvc-pod.yaml
sudo kubectl wait -n kube-by-hand --for=condition=Ready pod/pvc-demo --timeout=120s
```

Write durable data:

```sh
sudo kubectl exec -n kube-by-hand pvc-demo -- sh -c 'echo persistent-data > /data/message.txt'
sudo kubectl exec -n kube-by-hand pvc-demo -- cat /data/message.txt
```

Delete and recreate the Pod:

```sh
sudo kubectl delete pod pvc-demo -n kube-by-hand
sudo kubectl apply -f lessons/07-storage/pvc-pod.yaml
sudo kubectl wait -n kube-by-hand --for=condition=Ready pod/pvc-demo --timeout=120s
sudo kubectl exec -n kube-by-hand pvc-demo -- cat /data/message.txt
```

The file should remain because the PVC, PV, and backing storage are independent
of the Pod lifecycle.

## Inspect Storage Objects

```sh
sudo kubectl get pv,pvc -n kube-by-hand
sudo kubectl describe pvc lesson-data -n kube-by-hand
sudo kubectl get pod pvc-demo -n kube-by-hand -o yaml
```

`kubectl get pv,pvc -n` scopes namespaced objects, but PV is cluster-wide. Use
`sudo kubectl get pv` separately if the combined command is unclear.

## Questions

<details>
<summary>1. What is the lifetime of an <code>emptyDir</code> volume?</summary>

It lasts for the lifetime of the Pod. Container restarts keep the `emptyDir`,
but deleting the Pod normally deletes that volume and its data.

</details>

<details>
<summary>2. What is the purpose of a PersistentVolume?</summary>

A PV represents provisioned cluster storage and has a lifecycle independent of
an individual Pod.

</details>

<details>
<summary>3. What does a PersistentVolumeClaim represent?</summary>

A PVC is a namespaced storage request. It asks for size, access modes, and
optionally a StorageClass, and is bound to a suitable PV.

</details>

<details>
<summary>4. What happens to a PVC after its Pod is deleted?</summary>

Deleting a Pod does not normally delete the PVC. The claim and backing volume
remain until the PVC is deleted or reclaimed according to policy.

</details>

<details>
<summary>5. Why does a Pod use a PVC rather than a PV directly?</summary>

A Pod consumes storage through the PVC abstraction. The PVC is namespaced,
portable, and can bind to a dynamically or statically provisioned PV without
exposing implementation details to the workload.

</details>

## Official References

- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Ephemeral Volumes](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)

## Cleanup

```sh
sudo kubectl delete pod pvc-demo -n kube-by-hand
sudo kubectl delete -f lessons/07-storage/pvc.yaml
sudo kubectl delete -f lessons/07-storage/emptydir-pod.yaml
```

Deleting the PVC may delete the dynamically provisioned backing volume according
to the StorageClass reclaim policy.
