---
id: diskpool-backend-selection
title: DiskPool Backend Selection
keywords:
 - DiskPool
 - aio
 - io_uring
 - PCIe
 - SPDK
description: Choosing between the aio, uring and pcie backends for a DiskPool disk.
---
# DiskPool Backend Selection

The URI scheme in a DiskPool's `spec.disks` decides how the IO engine reaches the disk. Three
schemes suit production pools:

| Scheme | Path to the disk | Disk stays visible to the host | Example |
| :--- | :--- | :--- | :--- |
| `aio://` | Linux asynchronous I/O through the kernel NVMe/SCSI driver | Yes | `aio:///dev/disk/by-id/<id>` |
| `uring://` | io\_uring through the kernel driver | Yes | `uring:///dev/disk/by-id/<id>` |
| `pcie://` | SPDK user-space NVMe driver, bypassing the kernel | No | `pcie:///0000:89:00.0` |

A disk given with no scheme, such as `/dev/disk/by-id/<id>`, is treated as `aio://`.

## Use a Persistent Device Path

For `aio://` and `uring://`, the path must be a persistent link: `/dev/disk/by-id/`, `by-path/`,
`by-uuid/`, `by-label/`, `by-partuuid/`, `by-partlabel/`, `/dev/mapper/` or `/dev/zvol/`. A kernel
name such as `/dev/nvme0n1` can change across reboots, and pool creation rejects it:

```
SvcError :: InvalidDevlink: Invalid devlink, use a persistent devlink for pool creation
```

The check is a literal match, so a stray slash fails it too: `aio:///dev//disk/by-id/<id>` is
rejected even though the kernel resolves it. `pcie://` addresses are not checked, as they are not
device paths.

To find the links for a node's disks:

**Command**

```
kubectl openebs mayastor get block-devices <node-name> -n openebs
```

:::note
The check can be turned off with the Helm value `agents.core.allowNonPersistentDevlink=true`. Do
this only for test setups.
:::

## aio

The default, and the safe choice. It works on any kernel and any block device, including SATA,
SAS and virtual disks. Each I/O passes through a system call into the kernel.

## uring

Same kernel path as `aio://`, with io\_uring in place of Linux AIO. It needs a kernel with
io\_uring enabled. Some distributions and hardened kernels disable it. The IO engine logs whether
the running kernel supports it at startup:

**Command**

```
kubectl logs -n openebs <io-engine-pod> -c io-engine | grep io_uring
```

**Example Output**

```
INFO io_engine:io-engine.rs:371] kernel io_uring support: yes
```

## pcie

The IO engine drives the NVMe controller directly from user space, with no kernel driver in the
path. This works for NVMe devices only, and the whole controller is handed to the IO engine:

- The device must be unbound from the kernel `nvme` driver and bound to a user-space I/O driver
  before the pool is created. This page uses `vfio-pci`. SPDK can also use `uio_pci_generic`, which
  is not covered here. Once rebound, the device no longer appears as `/dev/nvme*` on the host.
- The binding must survive reboots. A binding set through `driver_override` alone is lost on
  reboot, and the device returns to the kernel driver.
- Polling the device runs on the IO engine's cores, which already poll at 100%. No extra cores
  are needed, but put the device on the same NUMA node as those cores. See
  [NUMA Alignment](numa-alignment.md).

List the NVMe controllers on a node, with their PCI addresses and the driver each one uses:

**Command**

```
lspci -D -k -d ::0108
```

**Example Output**

```
0000:89:00.0 Non-Volatile memory controller: Intel Corporation NVMe Datacenter SSD [Optane]
	Kernel driver in use: nvme
```

To find the PCI address behind a particular block device before you rebind it, replace
`<nvme-device>` with its name, such as `nvme0n1`:

**Command**

```
basename "$(readlink -f /sys/block/<nvme-device>/device/device)"
```

**Example Output**

```
0000:89:00.0
```

## Choosing a Backend

These are general recommendations from testing on a fast NVMe drive over NVMe-oF with RDMA.
Your results depend on your drives, CPUs, network and IO engine configuration, so treat them as a
starting point and [benchmark in your environment](#benchmark-in-your-environment) before you decide.

- **Latency-sensitive workloads with few outstanding I/Os:** `pcie://` gives the lowest latency
  and uses the least IO engine CPU per I/O.
- **`aio://` or `uring://`:** both use the kernel path. `aio://` has slightly lower latency at low
  queue depth; `uring://` uses less IO engine CPU per I/O.
- **Throughput at high queue depth:** all three backends can reach the drive's own limit, provided
  the IO engine has enough cores. CPU cost per I/O is highest for `aio://`, then `uring://`, then
  `pcie://`, so a busy drive on `aio://` may need more IO engine cores.

### Benchmark in Your Environment

Compare backends on your own hardware before choosing one:

1. Use the same disk for each backend. Create the pool, then a single-replica volume in block mode
   on the same node, and run the test from a pod on that node.
2. Change one thing at a time (backend, IO engine cores, queue depth), and repeat each test at
   least three times. Treat differences smaller than the variation between runs as noise.
3. Test at the queue depths your application uses, at least:
   - one outstanding I/O, for latency;
   - many outstanding I/Os across several jobs, for throughput.
4. Watch for IOPS that stop rising below the disk's own limit. That usually means the IO engine's
   cores are the limit: add cores or choose a backend with lower CPU cost per I/O.
5. Look at tail latency (p99.9) as well as the average.

**Example: latency at one outstanding I/O**

```
fio --name=lat --filename=/dev/<volume-device> --direct=1 --ioengine=io_uring \
    --rw=randread --bs=4k --iodepth=1 --numjobs=1 \
    --time_based --runtime=60 --ramp_time=10 \
    --percentile_list=50:99:99.9 --group_reporting
```

**Example: throughput with many outstanding I/Os**

```
fio --name=tput --filename=/dev/<volume-device> --direct=1 --ioengine=io_uring \
    --rw=randread --bs=4k --iodepth=32 --numjobs=4 \
    --time_based --runtime=60 --ramp_time=10 \
    --percentile_list=50:99:99.9 --group_reporting
```

Replace `<volume-device>` with the block device the pod sees for the volume. Use `--rw=randwrite`
for writes. Write tests overwrite the volume, so run them only on a volume with no data you need.

## See Also

- [NUMA Alignment](numa-alignment.md)
- [CPU Isolation](performance-tips.md)
- [I/O Path Description](i-o-path-description.md)
- [Create DiskPool(s)](../configuration/rs-create-diskpool.md)
