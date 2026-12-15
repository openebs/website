---
id: observability
title: Observability
keywords:
 - Monitoring
 - Observability
 - Pool metrics
 - Prometheus
 - Grafana
description: This guide explains about monitoring your cluster.
---
# Observability

Monitoring your cluster is essential to ensure the health, efficiency, and reliability of your storage infrastructure. The following technologies are implemented to monitor your cluster:

- Prometheus to collect data
- Grafana to visualize your data

Prometheus and Grafana, together provide a robust solution for collecting metrics, visualizing data, and creating alerts.

## Monitoring Setup

OpenEBS provides a basic cloud-native monitoring stack built using Prometheus and Grafana, as an add-on Helm chart. This has pre-configured dashboards for visualization of metrics from the various OpenEBS storages. Grafana will be using Prometheus as a data source.

### Setup the Monitoring Helm Repository

Setup the Monitoring Helm Repository by using the following command:

```
helm repo add monitoring https://openebs.github.io/monitoring/
helm repo update
```

### Install the Helm Chart

The monitoring chart bundles its own Local PV Hostpath provisioner, which Grafana uses for persistent storage. The command to run depends on whether OpenEBS is already installed.

**If OpenEBS is already installed**, it has created the `openebs-hostpath` StorageClass. Disable the bundled provisioner so that both charts do not try to own the same StorageClass:

```
helm install monitoring monitoring/monitoring --namespace openebs --create-namespace \
  --set localpv-provisioner.enabled=false
```

:::warning
Omitting `--set localpv-provisioner.enabled=false` on a cluster that already runs OpenEBS makes the install fail with `StorageClass "openebs-hostpath" in namespace "" exists and cannot be imported into the current release`.
:::

**If OpenEBS is not installed**, or it was installed with `engines.local.hostpath.enabled=false`, install the chart as it is. It creates the provisioner and the StorageClass:

```
helm install monitoring monitoring/monitoring --namespace openebs --create-namespace
```

With this installation, Prometheus and Grafana pods will be deployed.

:::note
To run Grafana without persistent storage, add `--set kube-prometheus-stack.grafana.persistence.enabled=false`. Dashboards and login state are then reset whenever the Grafana pod restarts. To use a different StorageClass, set `kube-prometheus-stack.grafana.persistence.storageClassName`.
:::

### Accessing Grafana Dashboard

1. You can view the Grafana Pod by using the following command:

```
kubectl get pods -n openebs | grep -i grafana
```

2. You can access the Grafana dashboard using the NodeIP (Public IP) and NodePort (Grafana service port) of your Kubernetes cluster.

```
kubectl get nodes -o wide
```

```
kubectl get svc -n openebs | grep -i grafana
```

3. Visit `http://NodeIp:NodePort`. For example, if your Node IP address is `node-ip` and the `NodePort` assigned is 12345, you would access Grafana using `http://node-ip:12345`.

The default Grafana login credentials are:

- username: admin
- password: admin

:::warning
Change the password after the first login. To set a different password at install time, use `--set kube-prometheus-stack.grafana.adminPassword=<password>`.
:::

:::note
If public IP is not available, then you can access it via port-forwarding by using the following command and then visit `http://127.0.0.1:[grafana-forward-port]`.

```
kubectl port-forward --namespace openebs pods/[grafana-pod-name] [grafana-forward-port]:[grafana-cluster-port]
```
:::

### Pre-Configured Dashboards

After accessing Grafana in the default directory, you can view the following pre-configured dashboards for various OpenEBS storages:

#### Replicated PV Mayastor Dashboards

Replicated PV Mayastor ships three dashboards. Each one shows a single object at a time, chosen from the selector at the top of the dashboard.

<table>
<tbody>
  <tr>
    <th> Dashboard </th>
    <th> Panel </th>
    <th> Description </th>
  </tr>
  <tr>
    <td rowspan="7"> OpenEBS / Replicated PV / Mayastor / DiskPool </td>
    <td> DiskPool Status </td>
    <td> Current state of each DiskPool. Metrics: <code>diskpool_status</code>. </td>
  </tr>
  <tr>
    <td> DiskPool Total Size </td>
    <td> Total capacity of the pool, in GiB. Metrics: <code>diskpool_total_size_bytes</code>. </td>
  </tr>
  <tr>
    <td> DiskPool Used Size </td>
    <td> Capacity currently in use, in GiB. Metrics: <code>diskpool_used_size_bytes</code>. </td>
  </tr>
  <tr>
    <td> DiskPool Available Size </td>
    <td> Total capacity minus used capacity, in GiB. Metrics: <code>diskpool_total_size_bytes, diskpool_used_size_bytes</code>. </td>
  </tr>
  <tr>
    <td> IOPS </td>
    <td> Read and write operations per second. Metrics: <code>diskpool_num_read_ops, diskpool_num_write_ops</code>. </td>
  </tr>
  <tr>
    <td> Throughput </td>
    <td> Bytes read and written per second. Metrics: <code>diskpool_bytes_read, diskpool_bytes_written</code>. </td>
  </tr>
  <tr>
    <td> Latency </td>
    <td> Average time per read and per write, in seconds. Metrics: <code>diskpool_read_latency_us, diskpool_write_latency_us</code>. </td>
  </tr>
  <tr>
    <td rowspan="3"> OpenEBS / Replicated PV / Mayastor / Volume Replica </td>
    <td> IOPS </td>
    <td> Read and write operations per second for the selected replica. Metrics: <code>replica_num_read_ops, replica_num_write_ops</code>. </td>
  </tr>
  <tr>
    <td> Throughput </td>
    <td> Bytes read and written per second by the replica. Metrics: <code>replica_bytes_read, replica_bytes_written</code>. </td>
  </tr>
  <tr>
    <td> Latency </td>
    <td> Average time per read and per write for the replica, in seconds. Metrics: <code>replica_read_latency_us, replica_write_latency_us</code>. </td>
  </tr>
  <tr>
    <td rowspan="3"> OpenEBS / Replicated PV / Mayastor / Volume </td>
    <td> IOPS </td>
    <td> Read and write operations per second for the selected PersistentVolume. Metrics: <code>volume_num_read_ops, volume_num_write_ops</code>. </td>
  </tr>
  <tr>
    <td> Throughput </td>
    <td> Bytes read and written per second by the volume. Metrics: <code>volume_bytes_read, volume_bytes_written</code>. </td>
  </tr>
  <tr>
    <td> Latency </td>
    <td> Average time per read and per write for the volume, in seconds. Metrics: <code>volume_read_latency_us, volume_write_latency_us</code>. </td>
  </tr>
</tbody>
</table>

#### Local PV LVM Dashboard

The `LVM Pool` dashboard is organised into the following sections.

<table>
<tbody>
  <tr>
    <th> Section </th>
    <th> Panel </th>
    <th> Description </th>
  </tr>
  <tr>
    <td rowspan="9"> Volume group Stats </td>
    <td> Volume Group Capacity </td>
    <td> Total size of the volume group. Metrics: <code>lvm_vg_total_size_bytes</code>. </td>
  </tr>
  <tr>
    <td> Volume Group Metadata Capacity </td>
    <td> Size of the volume group metadata area. Metrics: <code>lvm_vg_mda_total_size_bytes</code>. </td>
  </tr>
  <tr>
    <td> Volume Group Permission </td>
    <td> Whether the volume group is read-only or read-write. Metrics: <code>lvm_vg_permission</code>. </td>
  </tr>
  <tr>
    <td> Volume Group Allocation Policy </td>
    <td> Extent allocation policy in effect for the volume group. Metrics: <code>lvm_vg_allocation_policy</code>. </td>
  </tr>
  <tr>
    <td> Volume Group volumes count </td>
    <td> Number of logical volumes in the volume group. Metrics: <code>lvm_vg_lv_count</code>. </td>
  </tr>
  <tr>
    <td> Volume Group pv count </td>
    <td> Number of physical volumes backing the volume group. Metrics: <code>lvm_vg_pv_count</code>. </td>
  </tr>
  <tr>
    <td> Volume Group metadata count </td>
    <td> Number of metadata areas in the volume group. Metrics: <code>lvm_vg_mda_count</code>. </td>
  </tr>
  <tr>
    <td> Volume Group snapshots count </td>
    <td> Number of snapshots in the volume group. Metrics: <code>lvm_vg_snap_count</code>. </td>
  </tr>
  <tr>
    <td> Volume Group Volumes </td>
    <td> Space used by each non-thin logical volume, as a percentage. Metrics: <code>lvm_lv_used_percent</code>. </td>
  </tr>
  <tr>
    <td rowspan="4"> Volume Group Performance Stats </td>
    <td> Volume Group IO Reads </td>
    <td> Read operations per second on the disks backing the volume group. Metrics: <code>node_disk_reads_completed_total</code>. </td>
  </tr>
  <tr>
    <td> Volume Group IO Writes </td>
    <td> Write operations per second on those disks. Metrics: <code>node_disk_writes_completed_total</code>. </td>
  </tr>
  <tr>
    <td> Volume Group R/W Data </td>
    <td> Bytes read and written per second on those disks. Metrics: <code>node_disk_read_bytes_total, node_disk_written_bytes_total</code>. </td>
  </tr>
  <tr>
    <td> Volume Group I/O Utilization </td>
    <td> Share of time those disks spend busy servicing I/O. Metrics: <code>node_disk_io_time_seconds_total</code>. </td>
  </tr>
  <tr>
    <td rowspan="7"> Thin Pool Stats </td>
    <td> Health Status </td>
    <td> Health of the thin pool. Metrics: <code>lvm_lv_health_status</code>. </td>
  </tr>
  <tr>
    <td> Behaviour when full </td>
    <td> What the thin pool does when it runs out of space. Metrics: <code>lvm_lv_when_full</code>. </td>
  </tr>
  <tr>
    <td> Pool Capacity </td>
    <td> Total size of the thin pool. Metrics: <code>lvm_lv_total_size_bytes</code>. </td>
  </tr>
  <tr>
    <td> Pool Metadata Capacity </td>
    <td> Size of the thin pool metadata area. Metrics: <code>lvm_lv_mda_total_size_bytes</code>. </td>
  </tr>
  <tr>
    <td> Pool Snapshot Full % </td>
    <td> How full the snapshot space of the pool is. Metrics: <code>lvm_lv_snap_percent</code>. </td>
  </tr>
  <tr>
    <td> Pool Permission </td>
    <td> Whether the thin pool is read-only or read-write. Metrics: <code>lvm_lv_permission</code>. </td>
  </tr>
  <tr>
    <td> Thin Volumes </td>
    <td> Space used by each thin volume, as a percentage. Metrics: <code>lvm_lv_used_percent</code>. </td>
  </tr>
  <tr>
    <td rowspan="4"> Thin Pool Performance Stats </td>
    <td> Thin Pool IO Reads </td>
    <td> Read operations per second on the disks backing the thin pool. Metrics: <code>node_disk_reads_completed_total</code>. </td>
  </tr>
  <tr>
    <td> Thin Pool IO Writes </td>
    <td> Write operations per second on those disks. Metrics: <code>node_disk_writes_completed_total</code>. </td>
  </tr>
  <tr>
    <td> Thin Pool R/W Data </td>
    <td> Bytes read and written per second on those disks. Metrics: <code>node_disk_read_bytes_total, node_disk_written_bytes_total</code>. </td>
  </tr>
  <tr>
    <td> Thin Pool Utilization </td>
    <td> Share of time those disks spend busy servicing I/O. Metrics: <code>node_disk_io_time_seconds_total</code>. </td>
  </tr>
  <tr>
    <td rowspan="1"> Volume Group PV Stats </td>
    <td> Volume Group PV </td>
    <td> Total size of each physical volume in the volume group. Metrics: <code>lvm_pv_total_size_bytes</code>. </td>
  </tr>
</tbody>
</table>

#### Local PV ZFS Dashboard

The `OpenEBS / ZFS-LocalPV` dashboard is organised into the following sections.

:::note
Three of these panels do not render on current OpenZFS.

`ZPOOL - Time` and `ZPOOL - Ops` are empty on OpenZFS 2.1 and later. Prometheus node-exporter derives `node_zfs_zpool_rtime`, `node_zfs_zpool_wtime`, `node_zfs_zpool_reads` and `node_zfs_zpool_writes` from the per-pool `io` kstat, which OpenZFS [removed in 2.1](https://github.com/openzfs/zfs/pull/12212). Tracked upstream in [prometheus/node_exporter#2068](https://github.com/prometheus/node_exporter/issues/2068).

`ARC L2 - Size` renders only its header-size series. The other two query `l2_asize` and `l2_size`, which are named `l2_psize` and `l2_lsize` in current OpenZFS.
:::

<table>
<tbody>
  <tr>
    <th> Section </th>
    <th> Panel </th>
    <th> Description </th>
  </tr>
  <tr>
    <td rowspan="1"> Volume Capacity </td>
    <td> Used Space </td>
    <td> Percentage of each volume's capacity that is in use. Metrics: <code>kubelet_volume_stats_used_bytes, kubelet_volume_stats_capacity_bytes</code>. </td>
  </tr>
  <tr>
    <td rowspan="2"> Pools </td>
    <td> ZPOOL - Time </td>
    <td> Rate of time the zpool spends on reads and on writes. Metrics: <code>node_zfs_zpool_rtime, node_zfs_zpool_wtime</code>. </td>
  </tr>
  <tr>
    <td> ZPOOL - Ops </td>
    <td> Rate of zpool read and write operations. Metrics: <code>node_zfs_zpool_reads, node_zfs_zpool_writes</code>. </td>
  </tr>
  <tr>
    <td rowspan="3"> ARC </td>
    <td> ARC - Hit % </td>
    <td> Share of demand data and metadata reads served from the ARC. Metrics: <code>node_zfs_arc_demand_data_hits, node_zfs_arc_demand_data_misses</code>. </td>
  </tr>
  <tr>
    <td> ARC - Hits, Misses </td>
    <td> Demand data and metadata hit and miss rates. Metrics: <code>node_zfs_arc_demand_data_hits, node_zfs_arc_demand_metadata_hits</code>. </td>
  </tr>
  <tr>
    <td> ARC - Size </td>
    <td> Size of the ARC, broken down by data, metadata, anon, hdr and other. Metrics: <code>node_zfs_arc_data_size, node_zfs_arc_metadata_size</code>. </td>
  </tr>
  <tr>
    <td rowspan="3"> ARC L2 </td>
    <td> ARC L2 - Hit % </td>
    <td> Share of L2ARC reads served from the second-level cache. Metrics: <code>node_zfs_arc_l2_hits, node_zfs_arc_l2_misses</code>. </td>
  </tr>
  <tr>
    <td> ARC L2 - Hits, Misses </td>
    <td> L2ARC hit and miss rates. Metrics: <code>node_zfs_arc_l2_hits, node_zfs_arc_l2_misses</code>. </td>
  </tr>
  <tr>
    <td> ARC L2 - Size </td>
    <td> Allocated, header and logical size of the L2ARC. Metrics: <code>node_zfs_arc_l2_asize, node_zfs_arc_l2_size</code>. </td>
  </tr>
</tbody>
</table>

## See Also

- [Monitoring](../user-guides/replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/monitoring.md)