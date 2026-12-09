---
id: uninstall
title: OpenEBS Uninstallation
keywords:
 - OpenEBS Uninstallation
 - Uninstalling OpenEBS
 - Uninstall OpenEBS
 - Uninstallation
description: This section describes the graceful deletion/uninstallation of your OpenEBS cluster.
---

This document describes the graceful deletion/uninstallation of your OpenEBS cluster.

## Prerequisites

It is expected that the following prerequisites are met before uninstalling OpenEBS, in this order:

1. **Volumes and snapshots are cleaned up.** Delete the applications that consume OpenEBS volumes, then delete their VolumeSnapshots and PersistentVolumeClaims. Deleting a PersistentVolumeClaim is what releases the underlying storage; uninstalling OpenEBS first does not. Storage left behind this way has to be reclaimed by hand on each node.
2. **Retained volumes and snapshots are removed.** A StorageClass with `reclaimPolicy: Retain`, or a VolumeSnapshotClass with `deletionPolicy: Retain`, leaves the underlying volume or snapshot in place after its PersistentVolumeClaim or VolumeSnapshot is deleted. For Replicated PV Mayastor, confirm that none remain:

   ```
   kubectl mayastor get volumes
   kubectl mayastor get volume-snapshots
   ```

   Delete any volume that is still listed with `kubectl mayastor delete volume <VOLUME_ID>`. A retained snapshot is removed by setting the `deletionPolicy` of its VolumeSnapshotContent to `Delete` and then deleting that object. Refer to the [Kubectl Mayastor Plugin](./replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/kubectl-plugin.md) documentation for more details.
3. **Pools are cleaned up.** For Replicated PV Mayastor, delete the DiskPools once no volumes remain. Refer to the [Delete Pools](./replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/delete-pools.md) documentation for more details.

:::warning
If the prerequisites are not met, there might be some troubles/errors while uninstalling OpenEBS as the finalizers and other protection rules are imposed by the engine.

If a resource is already stuck in the `Terminating` state, the controller responsible for clearing its finalizer has usually been removed along with the release.
:::

## Uninstalling OpenEBS using Helm

Find the release name:

```
helm list -n <OPENEBS_NAMESPACE>
```

Run the following command to uninstall OpenEBS:

```
helm uninstall <RELEASE_NAME> -n <OPENEBS_NAMESPACE>
```

## Removing the Remaining Resources

Uninstalling the Helm release does not remove everything. Complete the cleanup with the following steps.

### PersistentVolumeClaims Created by StatefulSets

The bundled etcd and MinIO StatefulSets create their PersistentVolumeClaims from `volumeClaimTemplates`. Kubernetes creates these claims, not Helm, so they are not removed when the release is uninstalled:

```
kubectl get pvc -n <OPENEBS_NAMESPACE>
```

The etcd claims hold the Replicated PV Mayastor control plane state. If they are left in place and OpenEBS is later reinstalled into the same namespace, the new control plane adopts the old volume and pool records, which may no longer reflect the cluster. Delete the claims once you are sure the data is no longer needed:

```
kubectl delete pvc -n <OPENEBS_NAMESPACE> --all
```

### Data on the Nodes

If the PersistentVolumeClaims were deleted before uninstalling, as described in the prerequisites, the provisioners have already reclaimed the underlying storage and there is nothing to do here.

Storage is left on the nodes in two cases: the OpenEBS release was removed while PersistentVolumeClaims still existed, or the StorageClass used `reclaimPolicy: Retain`. The provisioners are no longer running at that point, so the cleanup has to be done by hand on each node:

| Component | What remains | Location |
| --- | --- | --- |
| Local PV Hostpath | Volume directories | `/var/openebs/local` |
| Local PV Rawfile | Backing files, and the loop devices attached to them | `/var/csi/rawfile` |
| Local PV LVM | Logical volumes | The volume group named in the StorageClass |
| Local PV ZFS | Datasets | The pool named in the StorageClass |
| Bundled etcd, Loki, and MinIO | Volume directories | `/var/local/<RELEASE_NAME>/localpv-hostpath/` |

Remove logical volumes with `lvremove` and datasets with `zfs destroy`. Their `LVMVolume` and `ZFSVolume` resources hold the `lvm.openebs.io/finalizer` and `zfs.openebs.io/finalizer` finalizers, and the node agents that would clear them are gone, so remove the finalizers before deleting the CustomResourceDefinitions below.

### Namespace

The namespace is not removed by `helm uninstall`, even when it was created by `--create-namespace`:

```
kubectl delete namespace <OPENEBS_NAMESPACE>
```

### CustomResourceDefinitions

Uninstalling the Helm chart does not remove the CustomResourceDefinitions (CRDs). The following CRDs belong to OpenEBS and can be deleted once no OpenEBS resources remain:

```
diskpools.openebs.io
lvmnodes.local.openebs.io
lvmsnapshots.local.openebs.io
lvmvolumes.local.openebs.io
zfsbackups.zfs.openebs.io
zfsnodes.zfs.openebs.io
zfsrestores.zfs.openebs.io
zfssnapshots.zfs.openebs.io
zfsvolumes.zfs.openebs.io
```

```
kubectl delete crd <CRD_NAME>
```

:::warning
OpenEBS also installs the Kubernetes volume snapshot CRDs:

```
volumesnapshotclasses.snapshot.storage.k8s.io
volumesnapshotcontents.snapshot.storage.k8s.io
volumesnapshots.snapshot.storage.k8s.io
```

These are shared by every CSI driver in the cluster and are not owned by OpenEBS. Deleting them removes the VolumeSnapshot API, and every existing snapshot object, for all storage providers on the cluster. Leave them in place unless OpenEBS is the only CSI driver installed and you intend to remove snapshot support entirely.
:::

## Verifying the Uninstallation

```
kubectl get all -n <OPENEBS_NAMESPACE>
kubectl get pvc -n <OPENEBS_NAMESPACE>
kubectl get crd | grep openebs
```

## See Also

- [Installation](../quickstart-guide/installation.md)
- [Deployment](../quickstart-guide/deploy-a-test-application.md)
- [Release Notes](../releases.md)
- [Troubleshooting](../troubleshooting/troubleshooting-local-storage.md)
- [Join our Community](../community.md)
- [FAQs](../faqs/faqs.md)
