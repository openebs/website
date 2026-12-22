---
title: "aio, uring or pcie? Choosing a DiskPool Backend for OpenEBS Mayastor"
author: Krishna Gajabi
author_info: Krishna is a Technical Customer Engineer specializing in storage, Kubernetes, and Linux.
date: 16-12-2026
tags: OpenEBS, Mayastor, NVMe, NVMe-oF, Performance
excerpt: We benchmarked the three DiskPool backends of OpenEBS Mayastor on a fast NVMe drive to see where each one helps, what it costs in CPU, and which settings matter.
not_has_feature_image: true
---

When you create a DiskPool for Replicated PV Mayastor, the URI you give the disk decides how the IO
engine talks to it:

- **`aio://`** uses Linux asynchronous I/O through the kernel NVMe driver.
- **`uring://`** uses io_uring through the same kernel driver.
- **`pcie://`** hands the whole NVMe controller to the IO engine, which drives it from user space with
  no kernel driver in the path.

We wanted to know how much the choice matters in practice, so we benchmarked all three on the same
drive, and measured latency, throughput, tail latency, and how much IO engine CPU each one needs.

## How we tested

- **Drive:** one Intel Optane P4800X (PCIe Gen3 x4) in a two-socket Xeon server, Ubuntu 24.04, kernel 6.8.
- **Volume:** a single-replica block volume on the same node, reached over NVMe-oF with RDMA. A
  Mayastor volume is always published over NVMe-oF, even when the application and its replica share a node.
- **IO engine:** four dedicated, isolated cores, with the default settings unless we say otherwise.
- **Load:** fio with io_uring, 4K random reads and writes, from 1 to 512 outstanding I/Os.
  Each point ran 30 seconds after a 10-second warm-up (2 minutes at one outstanding I/O), three times; we report the median.
- **Reference:** the same drive tested directly, with no Mayastor in the path.

An Optane drive is unusually fast at low queue depth, which makes software overheads easy to see.
On slower drives the differences between backends will be smaller.

## Latency at queue depth 1

![Mean latency at queue depth 1 for the raw drive, a RAM-disk pool, and the three backends](/images/blog/aio-uring-or-pcie-choosing-a-diskpool-backend-for-openebs-mayastor-qd1-latency.png)

With one I/O at a time, **`pcie://` is the fastest backend**: 25.4 µs for a read, against 30.2 µs on
`aio://` and 32.1 µs on `uring://`. Writes show the same order.

The grey bars help explain where the time goes. The raw drive, with no Mayastor at all, answers in
11.2 µs. To see Mayastor's own cost without any drive, we also created a pool on a small RAM disk:
a read still took 17.4 µs. So most of the extra latency is the NVMe-oF path and the storage stack, and
`pcie://` adds roughly the drive's own access time on top.

## Throughput as outstanding I/O grows

![4K random read IOPS for the three backends as outstanding I/O grows, with the raw drive for reference](/images/blog/aio-uring-or-pcie-choosing-a-diskpool-backend-for-openebs-mayastor-iops-vs-outstanding.png)

At low concurrency `pcie://` stays ahead: with 16 outstanding I/Os it delivers 472K IOPS, while
`aio://` and `uring://` sit close together at 382K and 387K. Once there are 64 or more outstanding
I/Os, all three reach the drive's own limit of 586K IOPS, as does the raw drive. At that point the
drive is the bottleneck, not the backend.

## What one IO engine core can carry

The IO engine polls continuously, so its cores always look 100% busy. To see what each backend really
costs in CPU, we ran the IO engine on a **single core** and pushed until IOPS stopped rising.

![4K random read IOPS with the IO engine on one core, for each backend](/images/blog/aio-uring-or-pcie-choosing-a-diskpool-backend-for-openebs-mayastor-one-core-capacity.png)

- **`pcie://`** reached the drive's full 586K IOPS on one core, so the core still had room to spare.
- **`uring://`** topped out at about 345K reads (371K writes) per core.
- **`aio://`** topped out at about 245K reads (262K writes) per core.

For a drive this fast, that means one IO engine core is enough with `pcie://`, about two with
`uring://`, and about three with `aio://`. Interestingly, the CPU ranking of `aio://` and `uring://`
is the reverse of their latency ranking: `aio://` has slightly lower latency at queue depth 1, but
costs the most CPU per I/O.

## Tail latency and queue depth

Applications that keep many I/Os outstanding from a few threads can fill the NVMe-oF queues between
the host and the IO engine. When that happens, I/Os wait for a free slot and the slowest ones wait much
longer than the rest.

![p99.9 read latency at 128, 256 and 512 outstanding I/Os with queue depth 32 and 128](/images/blog/aio-uring-or-pcie-choosing-a-diskpool-backend-for-openebs-mayastor-tail-queue-depth.png)

The Helm value `io_engine.nvme.tcp.maxQueueDepth` sets the depth of each NVMe-oF queue. Despite its
name, it applies to RDMA as well as TCP. Raising it from the default 32 to 128 halved the p99.9 latency
at 256 and 512 outstanding I/Os, with no loss of throughput.

## Where your application runs matters too

On a two-socket server, we saw a clear effect from where the application ran. With the same IO
engine core serving the I/O in both runs, moving the benchmark from the CPU socket away from the network
card to the socket the card is attached to cut queue-depth-1 read latency from 25.4 µs to 21.0 µs. For
latency-sensitive workloads, place the application on the same socket as the NIC that carries NVMe-oF
traffic.

## What we'd recommend

- **For latency-sensitive workloads with few outstanding I/Os, use `pcie://`.** It has the lowest latency
  and the lowest CPU cost per I/O. The trade-off is that the device is dedicated to the IO engine and
  must be bound to a user-space driver such as `vfio-pci`.
- **Between `aio://` and `uring://`**, `aio://` has slightly lower latency at queue depth 1, while
  `uring://` needs noticeably less IO engine CPU per I/O.
- **For throughput at high queue depth**, all three backends can reach the drive's limit if the IO engine
  has enough cores. Plan cores by backend: `aio://` needs the most, then `uring://`, then `pcie://`.
- **For deep-queue applications**, consider raising `io_engine.nvme.tcp.maxQueueDepth`.

## Benchmark your own setup

These results come from one fast drive, one server and an RDMA network. Your drives, CPUs, network and
IO engine configuration will shift the numbers, so treat this as a starting point. To compare backends
on your hardware:

1. Use the same disk for each backend, with a single-replica volume in block mode and the test pod on the same node.
2. Change one thing at a time, and repeat each test at least three times.
3. Test at the queue depths your application actually uses: at least one outstanding I/O for latency,
   and many outstanding I/Os across several jobs for throughput.
4. If IOPS stops rising below the disk's own limit, the IO engine's cores are probably the limit.
5. Look at tail latency (p99.9) as well as the average.

The [DiskPool Backend Selection](https://openebs.io/docs/user-guides/replicated-storage-user-guide/replicated-pv-mayastor/performance/diskpool-backend-selection)
page in the documentation has the details and example fio commands.
