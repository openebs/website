---
id: troubleshootingrs
title: Troubleshooting - Replicated Storage
slug: /troubleshootingre
keywords:
  - OpenEBS
  - OpenEBS troubleshooting
description: This page contains a list of OpenEBS related troubleshooting which contains information like troubleshooting installation, troubleshooting uninstallation, and troubleshooting replicated storage.
---

# Troubleshooting - Replicated Storage (a.k.a Replicated Engine or Mayastor)

Installation permission errors and node-level issues that apply to every engine are covered in [Troubleshooting - Local Storage](./troubleshooting-local-storage.md#install-failed-user-rights).

## Logs

Before collecting anything by hand, run the supportability tool. It bundles the state and logs of every Replicated PV Mayastor component into a single archive, and it is what maintainers ask for when an issue is raised:

```
kubectl openebs dump system -n openebs -d <OUTPUT_DIRECTORY_PATH>
```

Refer to the [Supportability](../user-guides/supportability.md) documentation for the options it accepts and the information it collects.

The commands below are for narrowing down a single component once the bundle has been taken.

The correct set of log files to collect depends on the nature of the problem. If unsure, it is best to collect the logs of all Replicated Storage pods. In nearly every case, the logs of the control plane components will be needed.

Every component is deployed with the Helm release name as a prefix, so a release named `openebs` produces `openebs-agent-core`, `openebs-csi-node`, and so on. Each one also carries an `app` label, which is the more reliable way to select it:

| Component | `app` label | Role |
| :--- | :--- | :--- |
| `agent-core` | `agent-core` | Control plane |
| `agent-ha-node` | `agent-ha-node` | Control plane |
| `api-rest` | `api-rest` | Control plane |
| `csi-controller` | `csi-controller` | Control plane |
| `operator-diskpool` | `operator-diskpool` | Control plane |
| `csi-node` | `csi-node` | Node plugin |
| `io-engine` | `io-engine` | Data plane |

**List all Replicated Storage Pods**

```
kubectl -n openebs get pods -o wide
```

**Collect the Logs of Every Control Plane Component**

```
for component in agent-core agent-ha-node api-rest csi-controller operator-diskpool; do
  kubectl -n openebs logs -l app=$component --all-containers --tail=-1 > $component.log
done
```

### IO Engine Pod Log File

The IO engine containers form the data plane of a Replicated Storage deployment. A cluster schedules as many IO engine instances as storage nodes have been defined. This log file is most useful when troubleshooting I/O errors however, provisioning and management operations might also fail because of a problem on a storage node.

**Example obtaining the IO Engine Log**

```
kubectl -n openebs logs <IO_ENGINE_POD> io-engine
```

### CSI Node Pod Log File

If experiencing problems with (un)mounting a volume on an application node, this log file can be useful. Generally all worker nodes in the cluster will be configured to schedule a Replicated Storage CSI node pod, so it's good to know which specific node is experiencing the issue and inspect the log file only for that node.

**Example obtaining the CSI Node Log**

```
kubectl -n openebs logs <CSI_NODE_POD> csi-node
```

### CSI Sidecars

These containers implement the CSI spec for Kubernetes and run alongside the `csi-controller` and `csi-node` containers within the same pods. Whilst they are not part of Replicated Storage's code, they can contain useful information when a Replicated Storage CSI controller or node plugin fails to register with the Kubernetes cluster.

**Obtaining CSI Controller Sidecar Logs**

The `csi-controller` pod runs the `csi-provisioner`, `csi-attacher`, `csi-snapshotter`, `csi-snapshot-controller`, and `csi-resizer` sidecars:

```
kubectl -n openebs logs -l app=csi-controller -c csi-provisioner
kubectl -n openebs logs -l app=csi-controller -c csi-attacher
```

**Example obtaining CSI Node Container Log**

The `csi-node` pod runs the `csi-driver-registrar` sidecar:

```
kubectl -n openebs logs <CSI_NODE_POD> csi-driver-registrar
```

## Coredumps

A coredump is a snapshot of process memory saved to a file when a process panics. Reading one requires deep knowledge of program internals and is usually done by developers, but the stack (backtrace) alone often identifies the root cause, and users can retrieve it.

<details>
<summary>Obtaining a backtrace from an IO engine coredump</summary>

The steps below apply to Ubuntu; other distributions vary. They rely on `systemd-coredump`, the `coredumpctl` utility from the same package, and the `gdb` debugger.

**Install systemd-coredump and gdb**

```
sudo apt-get install -y systemd-coredump gdb lz4
```

If installed correctly, the global core pattern pipes all generated coredumps to the `systemd-coredump` binary.

**Verify Coredump Configuration**

```
cat /proc/sys/kernel/core_pattern
```

**Example Output**

```shell hideCopy
|/lib/systemd/systemd-coredump %P %u %g %s %t 9223372036854775808 %h
```

**List Coredumps**

```
coredumpctl list
```

**Example Output**

```shell hideCopy
TIME                            PID   UID   GID SIG COREFILE  EXE
Tue 2021-03-09 17:43:46 UTC  206366     0     0   6 present   /bin/io-engine
```

GDB needs the crashed binary and the shared libraries it was linked against in order to unwind the stack, so the relevant parts of the IO engine container's filesystem have to be copied to the host. On a node that uses Docker as its container runtime:

```
docker ps | grep openebs/mayastor-io-engine
docker cp <CONTAINER_ID>:/bin /tmp/rootdir
docker cp <CONTAINER_ID>:/nix /tmp/rootdir
```

On a node that uses containerd or CRI-O, use the equivalent commands for that runtime.

:::note
Do not use `coredumpctl` to start the debugger. It invokes GDB with an invalid path to the debugged binary, so stack unwinding fails for Rust functions.
:::

**Find Location of the Compressed Coredump**

```
coredumpctl info | grep Storage | awk '{ print $2 }'
```

**Example Output**

```shell hideCopy
/var/lib/systemd/coredump/core.io-engine.0.6a5e550e77ee4e77a19bd67436ce7a98.64074.1615374302000000000000.lz4
```

**Extract the Coredump**

```
sudo lz4cat <COREDUMP_PATH> > core
```

**Open the Coredump in GDB**

```
gdb -c core /tmp/rootdir$(readlink /tmp/rootdir/bin/io-engine)
```

**Set sysroot in GDB**

GDB needs a sysroot so that it can find the binary and libraries for the debugged program:

```
set auto-load safe-path /tmp/rootdir
set sysroot /tmp/rootdir
```

**Obtain Backtraces for all Threads in GDB**

```
thread apply all bt
```

**Example Output**

```shell hideCopy
Thread 1 (Thread 0x7f782559f040 (LWP 56)):
#0  0x00007fff849bcb37 in clock_gettime ()
#1  0x00007f78259af1d0 in clock_gettime@GLIBC_2.2.5 () from .../libc.so.6
#2  0x00005633ca23ebc5 in <tokio::park::either::Either<A,B> as tokio::park::Park>::park ()
#3  0x00005633ca2c86dd in io_engine::main ()
#4  0x00005633ca2000d6 in std::sys_common::backtrace::__rust_begin_short_backtrace ()
#5  0x00005633ca2cad5f in main ()
... (one block per thread)
```

Attach the full output to the issue you raise, along with the IO engine log for the same pod.

</details>

## DiskPool Behaviour

The below behaviour may be encountered while upgrading from older releases to Replicated Storage 2.4 release and above.

### Get Dsp

Running `kubectl get dsp -n openebs` could result in the error due to the `v1alpha1` or `v1beta1` schema in the discovery cache. To resolve this, run the command `kubectl get diskpools.openebs.io -n openebs`. After this kubectl discovery cache will be updated with `v1beta2` object for dsp.

### Create API

When creating a Disk Pool with `kubectl create -f dsp.yaml`, you might encounter an error related to `v1alpha1` or `v1beta1` CR definitions. To resolve this, ensure your CR definition is updated to `v1beta2` in the YAML file (for example, `apiVersion: openebs.io/v1beta2`).

:::note
You can validate the schema changes by executing `kubectl get crd diskpools.openebs.io`.
:::

## Known Limitations

### Volumes are "Highly Durable" but without multipathing are not "Highly Available"

Replicated Storage Volumes can be configured (or subsequently re-configured) to be composed of 2 or more "children" or "replicas"; causing synchronously mirrored copies of the volume's data to be maintained on more than one worker node and Disk Pool. This contributes additional "durability" at the persistence layer, ensuring that viable copies of a volume's data remain even if a Disk Pool device is lost.

A Replicated Storage volume is currently accessible to an application only via a single target instance (NVMe-oF) of a single Replicated Storage pod. However, if that Replicated Storage pod ceases to run (through the loss of the worker node on which it's scheduled, execution failure, crashloopbackoff etc.) the [HA switch-over module](../user-guides/replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/HA.md) detects the failure and moves the target to a healthy worker node to ensure I/O continuity.

## Installation Issues

### An IO engine pod restarts unexpectedly with exit code 132 whilst mounting a PVC

The Mayastor process has been sent the SIGILL signal as the result of attempting to execute an illegal instruction. This indicates that the host node's CPU does not satisfy the prerequisite instruction set level for Replicated Storage (SSE4.2 on x86-64).

### Deploying Replicated Storage on RKE and Fedora CoreOS

In addition to ensuring that the general prerequisites for installation are met, it is necessary to add the following directory mapping to the `services_kublet->extra_binds` section of the cluster's`cluster.yml file.`

```
/opt/rke/var/lib/kubelet/plugins:/var/lib/kubelet/plugins
```

If this is not done, CSI socket paths won't match expected values and the Replicated Storage CSI driver registration process will fail, resulting in the inability to provision Replicated Storage volumes on the cluster.

### MinIO pods for Loki fail to start with `ImagePullBackOff`

The MinIO pods that serve as Loki's object store cannot pull their images. OpenEBS v4.3.0 through v4.6.1 pull the `minio` and `mc` images from `quay.io/minio`, which can no longer be pulled anonymously.

**Workaround**

Upgrade to OpenEBS v4.6.2 or later, which uses the `docker.io/openebs/minio` and `docker.io/openebs/mc` mirrors with the same image tags.

If you cannot upgrade yet, point your existing release at the mirror. Find the chart version your release is on:

```
helm list -n openebs
```

Then pass that version to `helm upgrade`, so that only the image repositories change and the release stays on its current chart version:

```
helm upgrade openebs openebs/openebs --namespace openebs --reuse-values \
  --version <your-current-release-version> \
  --set loki.minio.image.repository=docker.io/openebs/minio \
  --set loki.minio.mcImage.repository=docker.io/openebs/mc
```

## Other Issues

### Replicated Storage pod may restart if a pool disk is inaccessible

If the disk device used by a Replicated Storage pool becomes inaccessible or enters the offline state, the hosting Replicated Storage pod may panic.  A fix for this behaviour is under investigation.

### Lengthy worker node reboot times

When rebooting a node that runs applications mounting Replicated Storage volumes, this can take tens of minutes. The reason is the long default NVMe controller timeout (`ctrl_loss_tmo`). The solution is to follow the best k8s practices and cordon the node ensuring there aren't any application pods running on it before the reboot. Setting `ioTimeout` storage class parameter can be used to fine-tune the timeout.

### Node restarts on scheduling an application

Deploying an application pod on a worker node which hosts Replicated Storage and Prometheus exporter causes that node to restart.
The issue originated because of a kernel bug. Once the nexus disconnects, the entries under `/host/sys/class/hwmon/` should get removed, which does not happen in this case(The issue was fixed via this [kernel patch](https://www.mail-archive.com/linux-kernel@vger.kernel.org/msg2413147.html)).

**Workaround**

Use kernel version 5.13 or later if deploying Replicated Storage in conjunction with the Prometheus metrics exporter.

### Unable to mount `xfs` File System

The volume is created, but `xfs` is failing to mount.

**Workaround**

If you are trying to use `xfs` volumes and the cluster node hosts are running a kernel version less than 5.10, you may encounter a mount failure of the filesystem. This is due to the incompatibility of newer `xfsprogs` options. In order to alleviate this issue, it is recommended to upgrade the host node kernel version to 5.10 or higher.

### io-engine Fails to Start Due to IOVA Allocation Error

When the io-engine fails to start with the error message `couldn't allocate memory due to IOVA exceeding limits of current DMA mask` it is likely that the host node has IOMMU enabled.

**Workaround**

Configure the io-engine to use physical address (PA) mode for DMA by setting the following Helm parameter during Replicated PV Mayastor installation:

```
--set mayastor.io_engine.envcontext=iova-mode=pa
```

## Eventing Issues

The issues in this section relate to the [Eventing Aggregator](../user-guides/replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/eventing-aggregator.md) and the `kubectl openebs mayastor get events` command.

### The eventing-aggregator pod remains in the Init state

The aggregator pod runs an init container that waits for NATS to become reachable before the main container starts. If the pod does not progress past initialization, NATS is either not running or not yet ready.

**Workaround**

Verify that the NATS pods are running in the namespace where OpenEBS is installed. Once NATS is ready, the init container completes and the aggregator starts without intervention.

```
kubectl get pods -n openebs
```

### No events are returned by `kubectl openebs mayastor get events -n <product-namespace>`

Events are only collected when both eventing and the aggregator are enabled. An empty result may also indicate that the requested time window contains no events, or that the applied filters are too specific.

**Workaround**

Confirm that `mayastor.eventing.enabled` and `mayastor.eventing.aggregator.enabled` are both set to `true`, and that the aggregator pod is running. Then widen the time window and remove all filters to establish whether any events exist:

```
kubectl openebs mayastor get events -n <product-namespace> --since 7d
```

When filters exclude every record, the plugin reports the number of events retrieved before filtering, which distinguishes an empty dataset from an over-specific filter.

### Events older than the requested time window are missing

When Loki is not deployed, only the events held on the aggregator's ephemeral volume are available. That volume is an `emptyDir`, so it is cleared whenever the aggregator pod restarts, and it retains a bounded number of events governed by `mayastor.eventing.aggregator.dirSizeLimit`.

**Workaround**

Deploy Loki for event history that survives pod restarts. Alternatively, increase the size of the on-disk buffer to retain a longer window:

```
--set mayastor.eventing.aggregator.dirSizeLimit=500Mi
```

### The command fails when an explicit `--loki-endpoint` is supplied

Supplying `--loki-endpoint` explicitly signals that Loki is expected to be used, so the plugin does not silently fall back to reading the aggregator's volume. An unreachable endpoint therefore produces an immediate error rather than a fallback.

**Workaround**

Confirm that the specified endpoint is reachable, or omit the flag entirely to allow the plugin to select its source automatically.

### Loki returns fewer events than the requested `--since` window

Loki enforces both a retention period and a maximum query range, the latter defaulting to 30 days. Requesting a window beyond either limit returns only the events that remain within it.

**Workaround**

Adjust `retention_period` and the maximum query range in the Loki `limits_config` as required. Setting the maximum query range to `0` removes the limit.

## See Also

- [Troubleshooting - Local Storage](./troubleshooting-local-storage.md)
- [FAQs](../faqs/faqs.md)
- [Release Notes](../releases.md)
- [OpenEBS Community](../community.md)
- [OpenEBS GitHub Repository](https://github.com/openebs/openebs/issues)
- [StackOverflow under OpenEBS Tag](https://stackoverflow.com/questions/tagged/openebs)