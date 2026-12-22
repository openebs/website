---
id: troubleshooting
title: Troubleshooting - Local Storage
slug: /troubleshooting
keywords:
  - OpenEBS
  - OpenEBS troubleshooting
description: This page contains a list of troubleshooting entries for OpenEBS Local Storage, covering volume provisioning and filesystem mount failures.
---

## Persistent Volume Claim (PVC) in Pending state {#pvc-in-pending-state}

Created a PVC using localpv-hostpath storage class. But the PV is not created and PVC in Pending state.

**Troubleshooting**

The default localpv storage classes from openebs have `volumeBindingMode: WaitForFirstConsumer`. This means that only when the application pod that uses the PVC is scheduled to a node, the provisioner will receive the volume provision request and will create the volume.

:::note
If you select to use `WaitForFirstConsumer`, do not use nodeName in the Pod spec to specify node affinity. If `nodeName` is used in this case, the scheduler will be bypassed and PVC will remain in pending state.
Instead, you can use node selector for kubernetes.io/hostname.
:::

**Resolution**

Deploy an application that uses the PVC and the PV will be created and application will start using the PV.

## Installation fails with a Forbidden error {#install-failed-user-rights}

Installation fails while creating the ClusterRole, with an error of this form:

```shell hideCopy
Error from server (Forbidden): error when creating "openebs-operator.yaml":
clusterroles.rbac.authorization.k8s.io "openebs-maya-operator" is forbidden:
attempt to grant extra privileges: [...] ruleResolutionErrors=[]
```

**Troubleshooting**

OpenEBS installs ClusterRoles, ServiceAccounts, and CustomResourceDefinitions, so the account performing the installation needs cluster-admin rights. This error means RBAC is enabled on the cluster and the account does not hold them.

It is most often seen on managed platforms, including AKS and GKE, where the account that created the cluster is not automatically bound to `cluster-admin`.

**Resolution**

Bind the account to `cluster-admin` from a console that already holds the rights:

```
kubectl create clusterrolebinding <CLUSTER_NAME>-admin-binding \
  --clusterrole=cluster-admin \
  --user=<USER_REGISTERED_EMAIL_WITH_THE_PROVIDER>
```

Refer to the [Prerequisites](../quickstart-guide/prerequisites.md) documentation for more details.

## A multipath.conf file claims all SCSI devices in OpenShift {#multipath-conf-claims-all-scsi-devices-openshift}

A multipath.conf file without either find_multipaths or a manual blacklist claims all SCSI devices.

**Workaround**

1. Add the `find_multipaths` line to `/etc/multipath.conf`, similar to the following snippet.

   ```
   defaults {
       user_friendly_names yes
       find_multipaths yes
   }
   ```

2. Run `multipath -w /dev/sdc` command (replace the devname with your persistent devname).

## Set Cluster-admin User Context {#set-cluster-admin-user-context}

For installation of OpenEBS, cluster-admin user context is a must. OpenEBS installs service accounts and custom resource definitions that are only allowed for cluster administrators.

Use the `kubectl auth can-i` commands to verify that you have the cluster-admin context. You can use the following commands to verify if you have access:

```
kubectl auth can-i 'create' 'namespace' -A
kubectl auth can-i 'create' 'crd' -A
kubectl auth can-i 'create' 'sa' -A
kubectl auth can-i 'create' 'clusterrole' -A
```

If there is no cluster-admin user context already present, create one and use it. Use the following command to create the new context.

```
kubectl config set-context NAME [--cluster=cluster_nickname] [--user=user_nickname] [--namespace=namespace]
```

Example:

```
kubectl config set-context admin-ctx --cluster=gke_strong-eon-153112_us-central1-a_rocket-test2 --user=cluster-admin
```

Set the existing cluster-admin user context or the newly created context by using the following command.

Example:

```
kubectl config use-context admin-ctx
```

## Application and OpenEBS pods terminate/restart under heavy I/O load {#Pods-restart-terminate-when-heavy-load}

This is caused due to lack of resources on the Kubernetes nodes, which causes the pods to evict under loaded conditions as the node becomes _unresponsive_. The pods transition from _Running_ state to _unknown_ state followed by _Terminating_ before restarting again.

**Troubleshooting**

The above cause can be confirmed from the `kubectl describe pod` which displays the termination reason as _NodeControllerEviction_. You can get more information from the kube-controller-manager.log on the Kubernetes master.

**Workaround**

You can resolve this issue by upgrading the Kubernetes cluster infrastructure resources (Memory, CPU).

## Nodes in the cluster reboots frequently almost everyday in openSUSE CaaS {#reboot-cluster-nodes}

Setup the cluster using RKE with openSUSE CaaS MicroOS using CNI Plugin Cilium. Install OpenEBS, create a PVC and allocate to a fio job/busybox. Run FIO test on the same. Observed nodes in the cluster getting restarted on a schedule basis.

**Troubleshooting**

Check journalctl logs of each node and check if similar logs are observed. In the following log snippets, showing the corresponding logs of 3 nodes.

Node1:

```shell hideCopy
Apr 12 00:21:01 mos2 transactional-update[7302]: /.snapshots/8/snapshot/root/.bash_history
Apr 12 00:21:01 mos2 transactional-update[7302]: /.snapshots/8/snapshot/var/run/reboot-needed
Apr 12 00:21:01 mos2 transactional-update[7302]: transactional-update finished - rebooting machine
Apr 12 00:21:01 mos2 systemd-logind[1045]: System is rebooting.
Apr 12 00:21:01 mos2 systemd[1]: transactional-update.service: Succeeded.
Apr 12 00:21:01 mos2 systemd[1]: Stopped Update the system.
```

Node2:

```shell hideCopy
01:44:19 mos3 transactional-update[17442]: other mounts and will not be visible to the system:
Apr 12 01:44:19 mos3 transactional-update[17442]: /.snapshots/8/snapshot/root/.bash_history
Apr 12 01:44:19 mos3 transactional-update[17442]: /.snapshots/8/snapshot/var/run/reboot-needed
Apr 12 01:44:19 mos3 transactional-update[17442]: transactional-update finished - rebooting machine
Apr 12 01:44:20 mos3 systemd-logind[1056]: System is rebooting.
Apr 12 01:44:20 mos3 systemd[1]: transactional-update.service: Succeeded.
Apr 12 01:44:20 mos3 systemd[1]: Stopped Update the system.
```

Node3:

```shell hideCopy
Apr 12 03:00:13 mos4 systemd[1]: snapper-timeline.service: Succeeded.
Apr 12 03:30:00 mos4 rebootmgrd[1612]: rebootmgr: reboot triggered now!
Apr 12 03:30:00 mos4 systemd[1]: rebootmgr.service: Succeeded.
Apr 12 03:30:00 mos4 systemd-logind[1064]: System is rebooting.
Apr 12 03:30:00 mos4 systemd[1]: Stopping open-vm-tools: vmtoolsd service for virtual machines hosted on VMware...
Apr 12 03:30:00 mos4 systemd[1]: Stopped target Timers.
Apr 12 03:30:00 mos4 systemd[1]: btrfs-scrub.timer: Succeeded.
Apr 12 03:30:00 mos4 systemd[1]: Stopped Scrub btrfs filesystem, verify block checksums.
Apr 12 03:30:00 mos4 systemd[1]: transactional-update.timer: Succeeded.
```

You can get more details to see if the cause of reboot is due to transactional update using below command outputs.

```
systemctl status rebootmgr
systemctl status transactional-update.timer
cat /etc/rebootmgr.conf
cat /usr/lib/systemd/system/transactional-update.timer
cat /usr/etc/transactional-update.conf
```

**Workaround**

There are 2 possible solutions.

Approach1:

Do the following on each node to stop the transactional update.

```
systemctl disable --now rebootmgr.service
systemctl disable --now transactional-update.timer
```

This is the preferred approach.

Approach2:

Set the reboot timer schedule at different times i.e. staggered at various intervals of the day, so that only one node gets rebooted at a time.

## How to fetch the OpenEBS Dynamic Local Provisioner logs? {#how-to-fetch-the-openebs-dynamic-local-provisioner-logs}

**Workaround**

Review the logs of the OpenEBS Local PV provisioner. OpenEBS Dynamic Local Provisioner logs can be fetched using:

```
kubectl logs -n openebs -l openebs.io/component-name=openebs-localpv-provisioner
```

## Unable to mount `xfs` File System {#unable-to-mount-xfs-file-system}

The volume is created, but `xfs` fails to mount and the application pod stays in `ContainerCreating` with an event like this:

```shell hideCopy
MountVolume.SetUp failed for volume "pvc-0ac51f5a-ad2e-4540-afde-955ece4d46f4" :
rpc error: code = Internal desc = failed to format and mount the volume error:
mount failed: exit status 32
Output: mount: ... wrong fs type, bad option, bad superblock on
/dev/mapper/lvmvg-pvc--0ac51f5a--ad2e--4540--afde--955ece4d46f4 ...
```

**Troubleshooting**

`mkfs.xfs` enables new on-disk features as it gets newer, and each feature needs a minimum kernel version to mount. When the `mkfs.xfs` inside the driver image is newer than the kernel of your nodes, the volume is formatted successfully and then cannot be mounted. The kernel log of the node names the feature:

```shell hideCopy
$ dmesg | tail -3
XFS (dm-10): Superblock has unknown incompatible features (0x20) enabled.
XFS (dm-10): Filesystem cannot be safely mounted by this kernel.
XFS (dm-10): SB validate failed with error -22.
```

| Feature   | Enabled by default from | Minimum kernel |
| :-------- | :---------------------- | :------------- |
| `bigtime`, `inobtcount` | `mkfs.xfs` 5.15 | 5.10 |
| `nrext64` (`0x20`) | `mkfs.xfs` 6.5 | 5.19 |

**Resolution**

Upgrading the nodes to a kernel that supports the feature is the preferred fix. If that is not possible, tell the driver to format `xfs` volumes without the feature.

To apply it to every `xfs` volume in the cluster, set the default format options of the node component at install or upgrade time. For Local PV LVM:

```
helm upgrade --install lvm-localpv openebs/lvm-localpv -n openebs --create-namespace \
  --set-string 'lvmNode.defaultFormatOptions.xfs=-i nrext64=0'
```

For Local PV ZFS:

```
helm upgrade --install zfs-localpv openebs/zfs-localpv -n openebs --create-namespace \
  --set-string 'zfsNode.defaultFormatOptions.xfs=-i nrext64=0'
```

On a node whose kernel is older than 5.10, disable the earlier features as well:

```
--set-string 'lvmNode.defaultFormatOptions.xfs=-m bigtime=0,inobtcount=0 -i nrext64=0'
```

To apply it to a single StorageClass instead, use the `formatOptions` parameter:

```yaml
parameters:
  fsType: "xfs"
  formatOptions: "-i nrext64=0"
```

:::note
Format options are applied only while a volume is being formatted, which happens the first time it is mounted. A volume that has already been formatted with an unsupported feature cannot be mounted on that node and has to be recreated.
:::

For more details, refer to the [Node-Level Default Format Options for Local PV LVM](../user-guides/local-storage-user-guide/local-pv-lvm/configuration/lvm-storageclass-parameters.md#node-level-default-format-options) and [Node-Level Default Format Options for Local PV ZFS](../user-guides/local-storage-user-guide/local-pv-zfs/configuration/zfs-storageclass-parameters.md#node-level-default-format-options).

## See Also

- [Troubleshooting - Replicated Storage](./troubleshooting-replicated-storage.md)
- [FAQs](../faqs/faqs.md)
- [Release Notes](../releases.md)
- [OpenEBS Community](../community.md)
- [OpenEBS GitHub Repository](https://github.com/openebs/openebs/issues)
- [StackOverflow under OpenEBS Tag](https://stackoverflow.com/questions/tagged/openebs)
