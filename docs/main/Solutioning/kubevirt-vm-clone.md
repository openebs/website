---
id: kubevirt-vm-clone
title: KubeVirt VM Cloning using Replicated PV Mayastor
keywords:
  - KubeVirt
  - VM Clone
  - VirtualMachineClone
  - Golden Image
  - VolumeSnapshot
  - Replicated PV Mayastor
description: Learn how to clone KubeVirt Virtual Machines with the KubeVirt Clone API, backed by Replicated PV Mayastor snapshots and thin clones.
---

## Overview

The KubeVirt Clone API (`VirtualMachineClone`) creates a new Virtual Machine (VM) from an existing VM or from a VM snapshot. KubeVirt takes a snapshot of the source VM's disks and restores it into new PersistentVolumeClaims (PVCs) for the target VM.

With Replicated PV Mayastor, each cloned disk is a thin clone of a Mayastor volume snapshot. A clone is created in seconds and only uses pool capacity for the blocks it changes.

This document covers three workflows:

- **Clone a VM**: copy an existing VM, running or stopped, into a new VM.
- **Golden image from a VM**: prepare a VM once, take a VM snapshot, and create any number of VMs from that snapshot.
- **Golden image with CDI**: import an image on a schedule with a `DataImportCron`, store it as a snapshot, and create VM disks from it.

Refer to the [KubeVirt Clone API documentation](https://kubevirt.io/user-guide/storage/clone_api/) for the complete API reference.

## Validated Environment

The procedures in this document were validated using the following software versions:

| Component | Version |
| :--- | :--- |
| KubeVirt | v1.10.0 |
| Containerized Data Importer (CDI) | v1.67.0 |
| Kubernetes | v1.35 |
| OpenEBS | 4.7 or later |

## Requirements

- OpenEBS 4.7 or later. From 4.7 the chart deploys the `CSIDriver` object for `io.openebs.csi-mayastor`. CDI looks for a `CSIDriver` named after the StorageClass provisioner; without one it disables volume populators and smart cloning for Replicated PV Mayastor.
- CDI v1.67.0 or later. From v1.67.0 CDI has built-in StorageProfile defaults for `io.openebs.csi-mayastor`, so access mode and volume mode can be left out of DataVolumes.
- OpenEBS Replicated PV Mayastor is installed and healthy, with a DiskPool on each node that will host a replica. Refer to the [OpenEBS Installation Documentation](../quickstart-guide/installation.md).
- The VolumeSnapshot CRDs and a snapshot controller are available. The OpenEBS chart installs the CRDs by default, and the Replicated PV Mayastor CSI controller includes the snapshot controller.
- KubeVirt and CDI are installed. Refer to [KubeVirt VM Live Migration (Block)](kubevirt.md) for the installation steps.
- `virtctl` is installed.

:::note
The Clone API uses the KubeVirt Snapshot API. On KubeVirt v1.10.0 no feature gate is required. On older KubeVirt versions, add `Snapshot` to `spec.configuration.developerConfiguration.featureGates` in the KubeVirt custom resource.
:::

## Create a StorageClass

Snapshots and clones in Replicated PV Mayastor are thin. A thin-provisioned StorageClass keeps pool commitment predictable when many clones are created.

1. Create a file named `StorageClass.yaml`.

   ```yaml
   apiVersion: storage.k8s.io/v1
   kind: StorageClass
   metadata:
     name: mayastor-vm
   parameters:
     protocol: nvmf
     repl: "2"
     thin: "true"
   provisioner: io.openebs.csi-mayastor
   reclaimPolicy: Delete
   volumeBindingMode: Immediate
   allowVolumeExpansion: true
   ```

2. Apply the configuration.

   ```bash
   kubectl create -f StorageClass.yaml
   ```

Use the same StorageClass for the source VM and its clones. By default (`snapshotRestorePolicy: strict`), a clone cannot have more replicas than the source snapshot has healthy replica snapshots. With `snapshotRestorePolicy: bestEffort`, the clone needs only one usable replica snapshot and the remaining replicas are rebuilt. Refer to [Volume Restore from Snapshot](../user-guides/replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/snapshot-restore.md) for details.

## Create a VolumeSnapshotClass

KubeVirt uses the VolumeSnapshotClass whose `driver` matches the provisioner of the VM's StorageClass.

1. Create a file named `VolumeSnapshotClass.yaml`.

   ```yaml
   apiVersion: snapshot.storage.k8s.io/v1
   kind: VolumeSnapshotClass
   metadata:
     name: csi-mayastor-snapshotclass
     annotations:
       snapshot.storage.kubernetes.io/is-default-class: "true"
   driver: io.openebs.csi-mayastor
   deletionPolicy: Delete
   ```

2. Apply the configuration.

   ```bash
   kubectl create -f VolumeSnapshotClass.yaml
   ```

## Create the Source VM

1. Create a file named `vm-source.yaml`. The root disk is imported by CDI into a Replicated PV Mayastor volume.

   ```yaml
   apiVersion: kubevirt.io/v1
   kind: VirtualMachine
   metadata:
     name: vm-source
     labels:
       app: vm-source
   spec:
     runStrategy: Always
     dataVolumeTemplates:
       - metadata:
           name: vm-source-disk
         spec:
           source:
             registry:
               url: docker://quay.io/containerdisks/fedora:40
           storage:
             storageClassName: mayastor-vm
             resources:
               requests:
                 storage: 10Gi
     template:
       metadata:
         labels:
           app: vm-source
       spec:
         domain:
           cpu:
             cores: 1
           memory:
             guest: 1Gi
           devices:
             disks:
               - name: rootdisk
                 disk:
                   bus: virtio
               - name: cloudinit
                 disk:
                   bus: virtio
             interfaces:
               - name: default
                 masquerade: {}
         networks:
           - name: default
             pod: {}
         volumes:
           - name: rootdisk
             dataVolume:
               name: vm-source-disk
           - name: cloudinit
             cloudInitNoCloud:
               userData: |
                 #cloud-config
                 user: fedora
                 password: fedora
                 chpasswd: { expire: false }
   ```

   The access mode and volume mode are not set: CDI takes them from the StorageProfile of `mayastor-vm` (`ReadWriteOnce`, `Block`).

2. Apply the configuration and wait for the VM to be ready.

   ```bash
   kubectl create -f vm-source.yaml
   kubectl wait vm vm-source --for condition=Ready --timeout=600s
   ```

3. (Optional) Write a marker file in the guest, to check later which data a clone contains.

   ```bash
   virtctl console vm-source
   echo "written-in-source" | sudo tee /var/lib/clone-marker
   ```

## Clone a VM

The source VM can be running or stopped. When the source is running and the QEMU guest agent is connected, KubeVirt freezes the guest filesystems while the snapshot is taken.

1. Create a file named `clone-from-vm.yaml`.

   ```yaml
   apiVersion: clone.kubevirt.io/v1beta1
   kind: VirtualMachineClone
   metadata:
     name: clone-from-vm
   spec:
     source:
       apiGroup: kubevirt.io
       kind: VirtualMachine
       name: vm-source
     target:
       apiGroup: kubevirt.io
       kind: VirtualMachine
       name: vm-clone-1
   ```

2. Create the clone and wait for it to complete.

   **Command**

   ```bash
   kubectl create -f clone-from-vm.yaml
   kubectl wait vmclone clone-from-vm --for condition=Ready --timeout=300s
   kubectl get vmclone clone-from-vm
   ```

   **Sample Output**

   ```text hideCopy=true
   virtualmachineclone.clone.kubevirt.io/clone-from-vm created
   virtualmachineclone.clone.kubevirt.io/clone-from-vm condition met
   NAME            PHASE       SOURCEVIRTUALMACHINE   TARGETVIRTUALMACHINE
   clone-from-vm   Succeeded   vm-source              vm-clone-1
   ```

   The clone moves through the phases `SnapshotInProgress`, `CreatingTargetVM`, `RestoreInProgress` and `Succeeded`. KubeVirt deletes the intermediate VM snapshot when the clone completes.

3. The target VM is created stopped (`runStrategy: Halted`). Start it.

   ```bash
   virtctl start vm-clone-1
   ```

4. Verify the cloned disk in Replicated PV Mayastor. The clone's volume has `SOURCE` set to `Snapshot` and allocates only the blocks written after the clone.

   **Command**

   ```bash
   kubectl openebs mayastor get volumes -n openebs
   ```

   **Sample Output**

   ```text hideCopy=true
    ID                                    REPLICAS  TARGET-NODE   ACCESSIBILITY  STATUS  SIZE    THIN-PROVISIONED  ALLOCATED  SNAPSHOTS  SOURCE    CLEAN-SHUTDOWN  ENCRYPTED
    15009bde-769b-4186-91c1-40a592a8eb75  2         <none>        <none>         Online  10 GiB  true              0 B        0          Snapshot  <none>          false
    2e54c2c0-b199-4076-af97-482580b2c700  2         node-0        nvmf           Online  10 GiB  true              5 GiB      0          <none>    false           false
   ```

### What the Clone Changes

The target VM gets the source's disk contents, with a new identity:

| Property | Behavior |
| :--- | :--- |
| Disk data | Copied from the source at the time of the snapshot. |
| MAC addresses | Removed, so new ones are assigned. Set `spec.newMacAddresses` to choose them. |
| SMBIOS serial | Generated. Set `spec.newSMBiosSerial` to choose it. |
| Firmware UUID | Generated. |
| Labels and annotations | Copied. Filter them with `spec.labelFilters`, `spec.annotationFilters` and `spec.template.labelFilters`. |
| PVC names | Random (`restore-<uid>-<volume>`). Set `spec.volumeNamePolicy: PrefixTargetName` to get `<target-vm>-<volume>`. |

## Create VMs from a Golden Image

A golden image is a prepared VM captured in a `VirtualMachineSnapshot`. Each clone from the snapshot is a thin Mayastor clone of the same point in time.

1. Prepare the source VM (packages, users, configuration), then create a file named `vm-golden-snapshot.yaml`.

   ```yaml
   apiVersion: snapshot.kubevirt.io/v1beta1
   kind: VirtualMachineSnapshot
   metadata:
     name: vm-source-golden
   spec:
     source:
       apiGroup: kubevirt.io
       kind: VirtualMachine
       name: vm-source
   ```

2. Create the snapshot and wait for it to be ready.

   **Command**

   ```bash
   kubectl create -f vm-golden-snapshot.yaml
   kubectl wait vmsnapshot vm-source-golden --for condition=Ready --timeout=300s
   kubectl openebs mayastor get volume-snapshots -n openebs
   ```

   **Sample Output**

   ```text hideCopy=true
   virtualmachinesnapshot.snapshot.kubevirt.io/vm-source-golden created
   virtualmachinesnapshot.snapshot.kubevirt.io/vm-source-golden condition met
    ID                                    TIMESTAMP             SOURCE-SIZE  ALLOCATED-SIZE  TOTAL-ALLOCATED-SIZE  SOURCE-VOL                            RESTORES  REPLICAS
    29ed77b7-df46-4a49-9e49-91980979f81d  2026-12-17T09:42:50Z  10 GiB       44 MiB          5.1 GiB               2e54c2c0-b199-4076-af97-482580b2c700  0         2
   ```

3. (Optional) Delete the source VM. The snapshot keeps the VM definition and its disk data, so it can still be cloned after the source VM and its volume are gone.

   ```bash
   kubectl delete vm vm-source
   ```

4. Create a file named `clone-from-snapshot.yaml`. This example also drops the `app` label, sets the SMBIOS serial, and names the new PVC after the target VM.

   ```yaml
   apiVersion: clone.kubevirt.io/v1beta1
   kind: VirtualMachineClone
   metadata:
     name: clone-from-snapshot
   spec:
     source:
       apiGroup: snapshot.kubevirt.io
       kind: VirtualMachineSnapshot
       name: vm-source-golden
     target:
       apiGroup: kubevirt.io
       kind: VirtualMachine
       name: vm-clone-2
     labelFilters:
       - "*"
       - "!app"
     newSMBiosSerial: vm-clone-2-serial
     volumeNamePolicy: PrefixTargetName
   ```

5. Create the clone, wait for it, and start the new VM.

   ```bash
   kubectl create -f clone-from-snapshot.yaml
   kubectl wait vmclone clone-from-snapshot --for condition=Ready --timeout=300s
   virtctl start vm-clone-2
   ```

6. Verify the new PVC and the snapshot's restore count.

   **Command**

   ```bash
   kubectl get pvc vm-clone-2-rootdisk
   kubectl openebs mayastor get volume-snapshots -n openebs
   ```

   **Sample Output**

   ```text hideCopy=true
   NAME                  STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
   vm-clone-2-rootdisk   Bound    pvc-dadd4fb6-8685-44b4-bbae-2d564a091772   10Gi       RWO            mayastor-vm    <unset>                 10s
    ID                                    TIMESTAMP             SOURCE-SIZE  ALLOCATED-SIZE  TOTAL-ALLOCATED-SIZE  SOURCE-VOL                            RESTORES  REPLICAS
    29ed77b7-df46-4a49-9e49-91980979f81d  2026-12-17T09:42:50Z  10 GiB       44 MiB          5.1 GiB               2e54c2c0-b199-4076-af97-482580b2c700  1         2
   ```

Repeat steps 4 and 5 with a new clone and target name for each additional VM.

## Golden Images with CDI

CDI can also keep a golden image up to date and create VM disks from it. A `DataImportCron` imports an image on a schedule and publishes the latest import through a `DataSource`. VMs reference the `DataSource` in `dataVolumeTemplates`.

With Replicated PV Mayastor, store the golden image as a VolumeSnapshot. Each new VM disk is then a thin clone of that snapshot.

1. Set the snapshot format on the StorageProfile of the StorageClass.

   ```bash
   kubectl patch storageprofile mayastor-vm --type=merge -p '{"spec":{"dataImportCronSourceFormat":"snapshot"}}'
   ```

2. Create a file named `dataimportcron.yaml`.

   ```yaml
   apiVersion: cdi.kubevirt.io/v1beta1
   kind: DataImportCron
   metadata:
     name: fedora-image-cron
   spec:
     template:
       spec:
         source:
           registry:
             url: docker://quay.io/containerdisks/fedora:40
         storage:
           storageClassName: mayastor-vm
           resources:
             requests:
               storage: 10Gi
     schedule: "0 */12 * * *"
     garbageCollect: Outdated
     importsToKeep: 2
     managedDataSource: fedora
   ```

3. Apply the configuration and wait for the first import. CDI imports the image, takes a snapshot, deletes the import PVC and points the `fedora` DataSource at the snapshot.

   **Command**

   ```bash
   kubectl create -f dataimportcron.yaml
   kubectl wait dataimportcron fedora-image-cron --for condition=UpToDate --timeout=600s
   kubectl get datasource fedora -o jsonpath='{.spec.source}'
   ```

   **Sample Output**

   ```text hideCopy=true
   dataimportcron.cdi.kubevirt.io/fedora-image-cron created
   dataimportcron.cdi.kubevirt.io/fedora-image-cron condition met
   {"snapshot":{"name":"fedora-71e9c7133ef0","namespace":"default"}}
   ```

4. Reference the DataSource from a VM's `dataVolumeTemplates`.

   ```yaml
   dataVolumeTemplates:
     - metadata:
         name: vm-golden-1-disk
       spec:
         sourceRef:
           kind: DataSource
           name: fedora
         storage:
           storageClassName: mayastor-vm
           resources:
             requests:
               storage: 10Gi
   ```

   The DataVolume is cloned from the snapshot (annotation `cdi.kubevirt.io/cloneType: snapshot`), and the volume shows `SOURCE` set to `Snapshot` in `kubectl openebs mayastor get volumes`. A larger size than the golden image can be requested: the clone is created at the snapshot size and then expanded, which requires `allowVolumeExpansion: true` on the StorageClass.

## Considerations

- **Point in time**: a clone from a `VirtualMachineSnapshot` contains the data at the time of the snapshot, not the current state of the source VM.
- **Deleting the golden snapshot**: deleting the `VirtualMachineSnapshot` does not affect VMs already cloned from it. Pool space used by the snapshot is released only after all clones that depend on it are deleted.
- **Capacity**: clones are thin. Monitor pool usage and the thin-provisioning commitment limits. Refer to [Volume Snapshots](../user-guides/replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/snapshot.md).
- **Replica count**: with the default `snapshotRestorePolicy: strict`, a clone cannot have more replicas than the source snapshot has healthy replica snapshots. With `bestEffort`, missing replicas are created by a full rebuild rather than as thin clones.
- **DataVolume clones**: Replicated PV Mayastor creates new volumes only from snapshots, not directly from another volume. CDI clones DataVolumes from snapshots only when a VolumeSnapshotClass for `io.openebs.csi-mayastor` exists and the `CSIDriver` object is present. Otherwise it falls back to a host-assisted copy, which is slower and allocates the full volume size.
- **Namespace**: the source and target of a `VirtualMachineClone` must be in the same namespace.
- **Networking**: some CNIs store network configuration in VM annotations. Use `spec.template.annotationFilters` so the clone does not reuse the source's network settings.

## Clean Up

```bash
kubectl delete vm vm-clone-1 vm-clone-2
kubectl delete vmclone clone-from-vm clone-from-snapshot
kubectl delete vmsnapshot vm-source-golden
```

## See Also

- [KubeVirt VM Live Migration (Block)](kubevirt.md)
- [Volume Snapshots](../user-guides/replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/snapshot.md)
- [Volume Restore from Snapshot](../user-guides/replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/snapshot-restore.md)
- [OpenEBS Installation](../quickstart-guide/installation.md)
