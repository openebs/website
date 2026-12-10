---
id: lvm-monitoring
title: Monitoring
keywords:
 - OpenEBS Local PV LVM
 - Local PV LVM
 - Advanced Operations
 - Monitoring
 - Prometheus
 - Metrics
description: This section describes the Prometheus metrics that Local PV LVM exposes for volume groups, physical volumes and logical volumes, and how to configure scraping.
---

The Local PV LVM node plugin exposes Prometheus metrics for the LVM objects it finds on the node it runs on: volume groups, physical volumes and logical volumes. The metrics are collected on each scrape by querying LVM on the host, so they describe the node's actual LVM state rather than only the volumes that the driver provisioned.

## Enable the Metrics Endpoint

The metrics endpoint is served by the node plugin and is disabled unless a listen address is set. The Helm chart sets one by default, on port `9500`:

```yaml
lvm-localpv:
  lvmPlugin:
    metricsPort: 9500
```

Setting `metricsPort` to an empty value disables the endpoint and removes the Service that exposes it.

The node plugin accepts the following metrics-related flags, which the chart sets for you:

| Flag | Default | Description |
|---|---|---|
| `--listen-address` | empty | TCP address the metrics endpoint listens on, for example `:9500`. Empty disables the endpoint. |
| `--metrics-path` | `/metrics` | HTTP path the metrics are exposed on. |
| `--disable-exporter-metrics` | `true` | Excludes metrics about the exporter process itself (`process_*`, `go_*`). |

## Configure Prometheus Scraping

### Prometheus Operator (ServiceMonitor)

The chart can create a `ServiceMonitor` for the node plugin. It is disabled by default:

```bash
helm upgrade openebs openebs/openebs \
  --namespace openebs \
  --set lvm-localpv.lvmNode.serviceMonitor.enabled=true
```

If your Prometheus instance selects ServiceMonitors by label, add the labels it expects:

```yaml
lvm-localpv:
  lvmNode:
    serviceMonitor:
      enabled: true
      labels:
        release: prometheus
```

The `ServiceMonitor` is only rendered when the `monitoring.coreos.com/v1` API is present in the cluster, so installing the chart without the Prometheus Operator does not fail.

### Manual Scraping

Without the Prometheus Operator, add a scrape job that selects the node plugin pods directly:

```yaml
scrape_configs:
  - job_name: lvm-localpv
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names: [openebs]
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        regex: openebs-lvm-node
        action: keep
      - source_labels: [__address__]
        target_label: __address__
        replacement: $1:9500
```

### Identifying the Node

The metrics themselves carry no node label, because each node plugin reports only its own LVM state. To group or filter by node, copy the node name onto the series during relabeling:

```yaml
relabelings:
  - action: replace
    sourceLabels: [__meta_kubernetes_pod_node_name]
    targetLabel: node
```

## Metrics Reference

### Volume Group Metrics

All volume group metrics carry the label `name`, the name of the volume group.

| Metric | Description |
|---|---|
| `lvm_vg_total_size_bytes` | Total size of the volume group, in bytes |
| `lvm_vg_free_size_bytes` | Free size of the volume group, in bytes |
| `lvm_vg_lv_count` | Number of logical volumes in the volume group |
| `lvm_vg_pv_count` | Number of physical volumes in the volume group |
| `lvm_vg_max_lv_count` | Maximum number of logical volumes allowed in the volume group, or 0 if unlimited |
| `lvm_vg_max_pv_count` | Maximum number of physical volumes allowed in the volume group, or 0 if unlimited |
| `lvm_vg_snap_count` | Number of snapshots in the volume group |
| `lvm_vg_missing_pv_count` | Number of physical volumes in the volume group which are missing |
| `lvm_vg_mda_count` | Number of metadata areas on the volume group |
| `lvm_vg_mda_used_count` | Number of metadata areas in use on the volume group |
| `lvm_vg_mda_free_size_bytes` | Free metadata area space for the volume group, in bytes |
| `lvm_vg_mda_total_size_bytes` | Size of the smallest metadata area for the volume group, in bytes |
| `lvm_vg_permission` | Volume group permissions: `-1` undefined, `0` writeable, `1` read-only |
| `lvm_vg_allocation_policy` | Volume group allocation policy: `-1` undefined, `0` normal, `1` contiguous, `2` cling, `3` anywhere, `4` inherited |

### Physical Volume Metrics

All physical volume metrics carry the labels `name`, `vg`, `allocatable`, `missing` and `in_use`.

| Metric | Description |
|---|---|
| `lvm_pv_total_size_bytes` | Total size of the physical volume, in bytes |
| `lvm_pv_free_size_bytes` | Free size of the physical volume, in bytes |
| `lvm_pv_used_size_bytes` | Used size of the physical volume, in bytes |
| `lvm_pv_device_size_bytes` | Size of the underlying device, in bytes |
| `lvm_pv_mda_total_size_bytes` | Size of the smallest metadata area on the device, in bytes |
| `lvm_pv_mda_free_size_bytes` | Free metadata area space on the device, in bytes |

### Logical Volume Metrics

All logical volume metrics carry the labels `name`, `vg`, `path`, `dm_path`, `device`, `host`, `segtype`, `pool` and `active_status`. The `segtype` label distinguishes thin pools (`thin-pool`) from other segment types.

| Metric | Description |
|---|---|
| `lvm_lv_total_size_bytes` | Total size of the logical volume, in bytes |
| `lvm_lv_used_percent` | Used size of the logical volume, as a percentage |
| `lvm_lv_mda_total_size_bytes` | Metadata size of the logical volume, in bytes |
| `lvm_lv_mda_used_percent` | Used metadata size of the logical volume, as a percentage |
| `lvm_lv_snap_percent` | Used snapshot size of the logical volume, as a percentage |
| `lvm_lv_permission` | Logical volume permissions: `-1` undefined, `0` unknown, `1` writeable, `2` read-only, `3` read-only-override |
| `lvm_lv_health_status` | Logical volume health status: `-1` undefined, `0` no health issue reported, `1` partial, `2` refresh needed, `3` mismatches exist |
| `lvm_lv_when_full` | For thin pools, the behaviour when full: `-1` undefined, `0` error, `1` queue |
| `lvm_lv_raid_sync_action` | For RAID logical volumes, the synchronization action in progress: `-1` undefined, `0` idle, `1` frozen, `2` resync, `3` recover, `4` check, `5` repair |

### Volume Size and I/O Limit Metrics

The node plugin also exports five metrics under the `openebs_` prefix. They are emitted on every scrape, alongside the `lvm_` metrics above.

| Metric | Labels | Description |
|---|---|---|
| `openebs_size_of_volume` | `volumename`, `device` | Total size of the logical volume, in bytes. Reports the same value as `lvm_lv_total_size_bytes`, with a smaller label set |
| `openebs_lv_riops_limit` | same as the `lvm_lv_*` metrics | Read IOPS cgroup limit for the volume, `0` when no limit applies |
| `openebs_lv_wiops_limit` | same as the `lvm_lv_*` metrics | Write IOPS cgroup limit for the volume, `0` when no limit applies |
| `openebs_lv_rbps_limit` | same as the `lvm_lv_*` metrics | Read bandwidth cgroup limit for the volume, in bytes per second, `0` when no limit applies |
| `openebs_lv_wbps_limit` | same as the `lvm_lv_*` metrics | Write bandwidth cgroup limit for the volume, in bytes per second, `0` when no limit applies |

The four limit metrics report the limit the driver would apply, derived from the per-volume-group rate set through `lvmPlugin.ioLimits` multiplied by the size of the volume in GiB. They report `0` on volumes whose volume group has no rate configured, including every volume when `lvmPlugin.ioLimits.enabled` is `false`.

## Example PromQL Queries

**Volume groups with a missing physical volume:**

```promql
lvm_vg_missing_pv_count > 0
```

**Volume groups more than 90% full:**

```promql
((lvm_vg_total_size_bytes - lvm_vg_free_size_bytes) / lvm_vg_total_size_bytes) * 100 > 90
```

**Thin pools more than 90% full:**

```promql
lvm_lv_used_percent{segtype="thin-pool"} > 90
```

**Thin pool metadata more than 90% used:**

```promql
lvm_lv_mda_used_percent{segtype="thin-pool"} > 90
```

**Volumes with a read IOPS limit applied:**

```promql
openebs_lv_riops_limit > 0
```

**Free space per volume group, in GiB:**

```promql
lvm_vg_free_size_bytes / 1024^3
```

## Support

If you encounter issues or have a question, file a [Github issue](https://github.com/openebs/lvm-localpv/issues/new), or talk to us on the [#openebs channel on the Kubernetes Slack server](https://kubernetes.slack.com/messages/openebs/).

## See Also

- [Thin Provisioning](lvm-thin-provisioning.md)
- [Snapshot](lvm-snapshot.md)
- [Resize](lvm-resize.md)
