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

## Logs

The correct set of log file to collect depends on the nature of the problem. If unsure, then it is best to collect log files for all Replicated Storage containers. In nearly every case, the logs of all of the control plane component pods will be needed.

* csi-controller
* core-agent
* rest
* msp-operator

**List all Replicated Storage Pods**

```
kubectl -n openebs get pods -o wide
```

**Example Output**

```
NAME                    READY   STATUS    RESTARTS   AGE   IP             NODE       NOMINATED NODE   READINESS GATES
mayastor-csi-7pg82      2/2     Running   0          15m   10.0.84.131    worker-2   <none>           <none>
mayastor-csi-gmpq6      2/2     Running   0          15m   10.0.239.174   worker-1   <none>           <none>
mayastor-csi-xrmxx      2/2     Running   0          15m   10.0.85.71     worker-0   <none>           <none>
mayastor-qgpw6          1/1     Running   0          14m   10.0.85.71     worker-0   <none>           <none>
mayastor-qr84q          1/1     Running   0          14m   10.0.239.174   worker-1   <none>           <none>
mayastor-xhmj5          1/1     Running   0          14m   10.0.84.131    worker-2   <none>           <none>
... etc (output truncated for brevity)
```

### Replicated Storage Pod Log File

Replicated Storage containers form the data plane of a Replicated Storage deployment. A cluster should schedule as many Replicated Storage container instances as required storage nodes have been defined. This log file is most useful when troubleshooting I/O errors however, provisioning and management operations might also fail because of a problem on a storage node.

**Example obtaining Replicated Storage's Log**

```
kubectl -n openebs logs mayastor-qgpw6 mayastor
```

### CSI Agent Pod Log File

If experiencing problems with (un)mounting a volume on an application node, this log file can be useful. Generally all worker nodes in the cluster will be configured to schedule a Replicated Storage CSI agent pod, so it's good to know which specific node is experiencing the issue and inspect the log file only for that node.

**Example obtaining Replicated Storage CSI driver's Log**

```
kubectl -n openebs logs mayastor-csi-7pg82 mayastor-csi
```

### CSI Sidecars

These containers implement the CSI spec for Kubernetes and run within the same pods as the csi-controller and mayastor-csi (node plugin) containers. Whilst they are not part of Replicated Storage's code, they can contain useful information when a Replicated Storage CSI controller/node plugin fails to register with k8s cluster.

**Obtaining CSI Control Containers Logs**

```
kubectl -n openebs logs $(kubectl -n openebs get pod -l app=moac -o jsonpath="{.items[0].metadata.name}") csi-attacher
kubectl -n openebs logs $(kubectl -n openebs get pod -l app=moac -o jsonpath="{.items[0].metadata.name}") csi-provisioner
```

**Example obtaining CSI Node Container Log**

```
kubectl -n openebs logs mayastor-csi-7pg82 csi-driver-registrar
```

## Coredumps

A coredump is a snapshot of process memory combined with auxiliary information (PID, state of registers, etc.) and saved to a file. It is used for post-mortem analysis and it is generated automatically by the operating system in case of a severe, unrecoverable error (i.e. memory corruption) causing the process to panic. Using a coredump for a problem analysis requires deep knowledge of program internals and is usually done only by developers. However, there is a very useful piece of information that users can retrieve from it and this information alone can often identify the root cause of the problem. That is the stack (backtrace) - a record of the last action that the program was performing at the time when it crashed. Here we describe how to get it. The steps as shown apply specifically to Ubuntu, other linux distros might employ variations.

We rely on systemd-coredump that saves and manages coredumps on the system, `coredumpctl` utility that is part of the same package and finally the `gdb` debugger.

**Install systemd-coredump and gdb**

```
sudo apt-get install -y systemd-coredump gdb lz4
```

If installed correctly then the global core pattern will be set so that all generated coredumps will be piped to the `systemd-coredump` binary.

**Verify Coredump Configuration**

```
cat /proc/sys/kernel/core_pattern
```

**Example Output**

```
|/lib/systemd/systemd-coredump %P %u %g %s %t 9223372036854775808 %h
```

**List Coredumps**

```
coredumpctl list
```

**Example Output**

```
TIME                            PID   UID   GID SIG COREFILE  EXE
Tue 2021-03-09 17:43:46 UTC  206366     0     0   6 present   /bin/mayastor
```

If there is a new coredump from the Replicated Storage container, the coredump alone cannot be that useful. GDB needs to access the binary of crashed process in order to be able to print at least some information in the backtrace. For that, we need to copy the contents of the container's filesystem to the host.

**Get ID of the Replicated Storage Container**

```
docker ps | grep mayadata/mayastor
```

**Example Output**

```
b3db4615d5e1        mayadata/mayastor                          "sleep 100000"           27 minutes ago      Up 27 minutes                           k8s_mayastor_mayastor-n682s_mayastor_51d26ee0-1a96-44c7-85ba-6e50767cd5ce_0
d72afea5bcc2        mayadata/mayastor-csi                      "/bin/mayastor-csi -…"   7 hours ago         Up 7 hours                              k8s_mayastor-csi_mayastor-csi-xrmxx_mayastor_d24017f2-5268-44a0-9fcd-84a593d7acb2_0
```

**Copy Relevant Parts of the Container's fs**
```bash
mkdir -p /tmp/rootdir
docker cp b3db4615d5e1:/bin /tmp/rootdir
docker cp b3db4615d5e1:/nix /tmp/rootdir
```

Now we can start GDB. _Don't_ use the `coredumpctl` command for starting the debugger. It invokes GDB with invalid path to the debugged binary hence stack unwinding fails for Rust functions. At first we extract the compressed coredump.

**Find Location of the Compressed Coredump**

```
coredumpctl info | grep Storage | awk '{ print $2 }'
```

**Example Output**

```
/var/lib/systemd/coredump/core.mayastor.0.6a5e550e77ee4e77a19bd67436ce7a98.64074.1615374302000000000000.lz4
```

**Extract the Coredump**

```
sudo lz4cat /var/lib/systemd/coredump/core.mayastor.0.6a5e550e77ee4e77a19bd67436ce7a98.64074.1615374302000000000000.lz4 >core
```

**Open Coredump in GDB**

```
gdb -c core /tmp/rootdir$(readlink /tmp/rootdir/bin/mayastor)
```

**Example Output**

```
GNU gdb (Ubuntu 9.2-0ubuntu1~20.04) 9.2
Copyright (C) 2020 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "x86_64-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word"...
[New LWP 13]
[New LWP 17]
[New LWP 14]
[New LWP 16]
[New LWP 18]
Core was generated by `/bin/mayastor -l0 -nnats'.
Program terminated with signal SIGABRT, Aborted.
#0  0x00007ffdad99fb37 in clock_gettime ()
[Current thread is 1 (LWP 13)]
```

Once in GDB we need to set a sysroot so that GDB knows where to find the binary for the debugged program.

**Set sysroot in GDB**

```
set auto-load safe-path /tmp/rootdir
set sysroot /tmp/rootdir
```

**Example Output**

```
Reading symbols from /tmp/rootdir/nix/store/f1gzfqq10dlha1qw10sqvgil34qh30af-systemd-246.6/lib/libudev.so.1...
(No debugging symbols found in /tmp/rootdir/nix/store/f1gzfqq10dlha1qw10sqvgil34qh30af-systemd-246.6/lib/libudev.so.1)
Reading symbols from /tmp/rootdir/nix/store/0kdiav729rrcdwbxws653zxz5kngx8aa-libspdk-dev-21.01/lib/libspdk.so...
Reading symbols from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libdl.so.2...
(No debugging symbols found in /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libdl.so.2)
Reading symbols from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libgcc_s.so.1...
(No debugging symbols found in /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libgcc_s.so.1)
Reading symbols from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libpthread.so.0...
...
```

After that we can print backtrace(s).

**Obtain Backtraces for all Threads in GDB**

```
thread apply all bt
```

**Example Output**

```
Thread 5 (Thread 0x7f78248bb640 (LWP 59)):
#0  0x00007f7825ac0582 in __lll_lock_wait () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libpthread.so.0
#1  0x00007f7825ab90c1 in pthread_mutex_lock () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libpthread.so.0
#2  0x00005633ca2e287e in async_io::driver::main_loop ()
#3  0x00005633ca2e27d9 in async_io::driver::UNPARKER::{{closure}}::{{closure}} ()
#4  0x00005633ca2e27c9 in std::sys_common::backtrace::__rust_begin_short_backtrace ()
#5  0x00005633ca2e27b9 in std::thread::Builder::spawn_unchecked::{{closure}}::{{closure}} ()
#6  0x00005633ca2e27a9 in <std::panic::AssertUnwindSafe<F> as core::ops::function::FnOnce<()>>::call_once ()
#7  0x00005633ca2e26b4 in core::ops::function::FnOnce::call_once{{vtable-shim}} ()
#8  0x00005633ca723cda in <alloc::boxed::Box<F,A> as core::ops::function::FnOnce<Args>>::call_once () at /rustc/d1206f950ffb76c76e1b74a19ae33c2b7d949454/library/alloc/src/boxed.rs:1546
#9  <alloc::boxed::Box<F,A> as core::ops::function::FnOnce<Args>>::call_once () at /rustc/d1206f950ffb76c76e1b74a19ae33c2b7d949454/library/alloc/src/boxed.rs:1546
#10 std::sys::unix::thread::Thread::new::thread_start () at /rustc/d1206f950ffb76c76e1b74a19ae33c2b7d949454//library/std/src/sys/unix/thread.rs:71
#11 0x00007f7825ab6e9e in start_thread () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libpthread.so.0
#12 0x00007f78259e566f in clone () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libc.so.6

Thread 4 (Thread 0x7f7824cbd640 (LWP 57)):
#0  0x00007f78259e598f in epoll_wait () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libc.so.6
#1  0x00005633ca2e414b in async_io::reactor::ReactorLock::react ()
#2  0x00005633ca583c11 in async_io::driver::block_on ()
#3  0x00005633ca5810dd in std::sys_common::backtrace::__rust_begin_short_backtrace ()
#4  0x00005633ca580e5c in core::ops::function::FnOnce::call_once{{vtable-shim}} ()
#5  0x00005633ca723cda in <alloc::boxed::Box<F,A> as core::ops::function::FnOnce<Args>>::call_once () at /rustc/d1206f950ffb76c76e1b74a19ae33c2b7d949454/library/alloc/src/boxed.rs:1546
#6  <alloc::boxed::Box<F,A> as core::ops::function::FnOnce<Args>>::call_once () at /rustc/d1206f950ffb76c76e1b74a19ae33c2b7d949454/library/alloc/src/boxed.rs:1546
#7  std::sys::unix::thread::Thread::new::thread_start () at /rustc/d1206f950ffb76c76e1b74a19ae33c2b7d949454//library/std/src/sys/unix/thread.rs:71
#8  0x00007f7825ab6e9e in start_thread () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libpthread.so.0
#9  0x00007f78259e566f in clone () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libc.so.6

Thread 3 (Thread 0x7f78177fe640 (LWP 61)):
#0  0x00007f7825ac08b7 in accept () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libpthread.so.0
#1  0x00007f7825c930bb in socket_listener () from /tmp/rootdir/nix/store/0kdiav729rrcdwbxws653zxz5kngx8aa-libspdk-dev-21.01/lib/libspdk.so
#2  0x00007f7825ab6e9e in start_thread () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libpthread.so.0
#3  0x00007f78259e566f in clone () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libc.so.6

Thread 2 (Thread 0x7f7817fff640 (LWP 60)):
#0  0x00007f78259e598f in epoll_wait () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libc.so.6
#1  0x00007f7825c7f174 in eal_intr_thread_main () from /tmp/rootdir/nix/store/0kdiav729rrcdwbxws653zxz5kngx8aa-libspdk-dev-21.01/lib/libspdk.so
#2  0x00007f7825ab6e9e in start_thread () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libpthread.so.0
#3  0x00007f78259e566f in clone () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libc.so.6

Thread 1 (Thread 0x7f782559f040 (LWP 56)):
#0  0x00007fff849bcb37 in clock_gettime ()
#1  0x00007f78259af1d0 in clock_gettime@GLIBC_2.2.5 () from /tmp/rootdir/nix/store/a6rnjp15qgp8a699dlffqj94hzy1nldg-glibc-2.32/lib/libc.so.6
#2  0x00005633ca23ebc5 in <tokio::park::either::Either<A,B> as tokio::park::Park>::park ()
#3  0x00005633ca2c86dd in mayastor::main ()
#4  0x00005633ca2000d6 in std::sys_common::backtrace::__rust_begin_short_backtrace ()
#5  0x00005633ca2cad5f in main ()
```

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

### api-rest pod restarts with `OOMKilled`

The `api-rest` pod restarts repeatedly and its last state shows `Reason: OOMKilled`. While it restarts, `kubectl openebs mayastor` commands can fail with HTTP 503 errors, and volume operations such as attach can fail.

api-rest starts one worker thread per physical CPU core of the node it runs on, up to 8. It counts the node's cores, not its CPU limit, so on a node with 8 or more physical cores it starts 8 workers. Each worker uses about 7 MiB, so the pod uses about 57 MiB when idle, close to its default memory limit of 64Mi, and a burst of requests takes it over the limit.

**Check the Restart Reason**

```
kubectl -n openebs get pods -l app=api-rest
kubectl -n openebs describe pods -l app=api-rest | grep -A3 "Last State"
```

**Workaround**

Raise the api-rest memory limit to 128Mi. Find the chart version your release is on:

```
helm list -n openebs
```

Then pass that version to `helm upgrade`, so that only the memory limit changes:

```
helm upgrade openebs openebs/openebs --namespace openebs --reuse-values \
  --version <your-current-release-version> \
  --set mayastor.apis.rest.resources.limits.memory=128Mi
```

Alternatively, run api-rest with a single worker, which uses about 10 MiB when idle. At the default CPU limit of 100m, one worker serves requests as fast as eight. The chart has no value for it, so patch the Deployment:

```
kubectl -n openebs patch deployment openebs-api-rest --type json \
  -p '[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--workers=1"}]'
```

:::note
`helm upgrade` removes the `--workers=1` argument again. To keep the fix across upgrades, raise the memory limit with Helm instead.
:::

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

- [FAQs](../faqs/faqs.md)
- [Release Notes](../releases.md)
- [OpenEBS Community](../community.md)
- [OpenEBS GitHub Repository](https://github.com/openebs/openebs/issues)
- [StackOverflow under OpenEBS Tag](https://stackoverflow.com/questions/tagged/openebs)