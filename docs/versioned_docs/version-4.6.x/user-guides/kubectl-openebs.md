---
id: kubectl-openebs
title: Kubectl OpenEBS Plugin
keywords:
 - Kubectl
 - Plugin
 - Kubectl Plugin
 - Kubectl OpenEBS Plugin
description: A comprehensive guide to the kubectl-openebs plugin, enabling unified management of OpenEBS storages with enhanced features and improved usability.
---
# Kubectl OpenEBS Plugin

## Overview

The Kubectl OpenEBS Plugin is a plugin that allows you to interact with OpenEBS storages through a unified interface. This unified plugin is especially beneficial if you have installed a cluster using the OpenEBS Helm chart. The supported storages include:

- Local PV HostPath
- Local PV LVM
- Local PV ZFS
- Replicated PV Mayastor

This plugin integrates the current `kubectl-mayastor` functionality for Replicated PV Mayastor specific commands while introducing newly developed functionality for other storages, inspired by the existing `kubectl-openebs` plugin. The previous `kubectl-openebs` supported only Local PV storages whereas now it extends its capabilities to include Replicated PV Mayastor commands. Also, the plugin supports multiple output formats, such as YAML and JSON.

:::note
The storages are not covered to the same depth. Replicated PV Mayastor supports the full set of verbs listed under [Replicated PV Mayastor](#replicated-pv-mayastor). For Local PV HostPath, Local PV LVM and Local PV ZFS, the plugin is read-only: `get` is the only command available.
:::

## Install Kubectl Plugin

Download the archive for your platform from the [OpenEBS Releases](https://github.com/openebs/openebs/releases) page, choosing the release that matches the OpenEBS version installed in your cluster. Builds are published for:

| Platform | Archive |
|---|---|
| Linux, x86_64 | `kubectl-openebs-x86_64-linux-musl.tar.gz` |
| Linux, ARM64 | `kubectl-openebs-aarch64-linux-musl.tar.gz` |
| macOS, Intel | `kubectl-openebs-x86_64-apple-darwin.tar.gz` |
| macOS, Apple silicon | `kubectl-openebs-aarch64-apple-darwin.tar.gz` |
| Windows, x86_64 | `kubectl-openebs-x86_64-windows-gnu.tar.gz` |

:::note
The plugin is published from the same releases as OpenEBS and shares its version numbers, so plugin `v4.6.2` pairs with OpenEBS 4.6.2. Matching the two is recommended; running a mismatched pair is not.
:::

Extract the archive and place the `kubectl-openebs` binary somewhere on your `$PATH`. `kubectl` discovers it by name, which is what makes `kubectl openebs` work as a subcommand.

```
tar -xzf kubectl-openebs-x86_64-linux-musl.tar.gz
sudo install -m 0755 kubectl-openebs /usr/local/bin/kubectl-openebs
```

To verify the installation, run:

**Command**

```
kubectl openebs -V
```

**Sample Output**

```
Kubectl Plugin (kubectl-openebs) revision 67892ae0d5e1 (v4.6.2+0)
```

## Namespace Assumption

The `kubectl-mayastor` plugin previously assumed the namespace to be `mayastor` if unspecified. Now, if the namespace is not explicitly defined, the plugin reads it from the kubeconfig context's namespace (It is set to `default` by default). The kubeconfig path is configurable using `--kubeconfig` or the `KUBECONFIG` env, and the context with `--context`. Namespace can be set explicitly using the `--namespace` option.

To set the namespace in the current context, use:

```
kubectl config set-context --namespace=<namespace> --current
```

:::note
Changing the context namespace will also affect how other Kubernetes `kubectl` plugins fetch resources if not explicitly set.
:::

For example, if OpenEBS is installed on namespace "storage" then we can set the `ns` on current context using:

```
kubectl config set-context --namespace=storage --current
```

## Connecting to the Control Plane

Replicated PV Mayastor commands talk to the control plane's REST API. By default the plugin reaches it **through your kubeconfig**, so it works from outside the cluster without any network route to the service and without a manual `kubectl port-forward`. If a connection to the cluster works for `kubectl`, it works for the plugin.

Pass `--rest` only when you want to address the endpoint directly, for example from inside the cluster or through an ingress:

```
kubectl openebs mayastor get pools -n openebs --rest http://<RELEASE_NAME>-api-rest:8081
```

REST operations time out after **10 seconds** by default. On a large cluster a listing may need longer:

```
kubectl openebs mayastor get volumes -n openebs --timeout 60s
```

Where the REST API is secured, the plugin accepts a CA bundle, a client certificate and key for mTLS, and a bearer token: `--tls-ca-file`, `--tls-cert-file`, `--tls-key-file` and `--jwt`. These apply to the Replicated PV Mayastor commands only; the Local PV commands read the Kubernetes API directly and are unaffected.

## Command Overview

This section provides a detailed breakdown of the primary `kubectl-openebs` commands. This plugin serves as the central CLI for managing OpenEBS storage resources.

**Command**

```
kubectl openebs
```

**Sample Output**

```
Arguments specifying where openebs is installed

Usage: kubectl-openebs [OPTIONS] <COMMAND>

Commands:
  mayastor          Mayastor operations
  localpv-lvm       LocalPV lvm operations
  localpv-zfs       LocalPV zfs operations
  localpv-hostpath  LocalPV Hostpath operations
  upgrade           Upgrade OpenEBS
  dump              Supportability - collects state & log information of services and dumps it to a tar file
  help              Print this message or the help of the given subcommand(s)

Options:
  -n, --namespace <NAMESPACE>    Namespace where openebs is installed. If unset, defaults to the default namespace in the current context
  -k, --kubeconfig <KUBECONFIG>  Path to kubeconfig file
      --context <CONTEXT>        Kubernetes context to use. If unset, defaults to the current context
  -h, --help                     Print help
  -V, --version                  Print version
```

## Cluster-Wide Commands

### Collect a Support Bundle

`dump` gathers the state and logs of the OpenEBS services into an archive, which is what to attach when reporting a problem.

**Command**

```
kubectl openebs dump system -n <OPENEBS_NAMESPACE> -d <OUTPUT_DIRECTORY>
```

Refer to the [Supportability](./supportability.md) documentation for the collected contents and the available options.

### Upgrade

`upgrade` drives an OpenEBS upgrade and reports its progress. For a cluster installed with the OpenEBS Helm chart this is the command to use: it upgrades all storages, and it is the one the [Upgrade](./upgrades.md) documentation uses throughout.

**Sample Output**

```
Usage: kubectl-openebs upgrade [OPTIONS] [HELM_STORAGE_DRIVER] [COMMAND]

Commands:
  status  Fetch the status of an ongoing upgrade
  delete  Delete upgrade resources
  help    Print this message or the help of the given subcommand(s)
```

:::warning
`kubectl openebs mayastor upgrade` also exists, but it is **not** the recommended way to upgrade a cluster installed with the OpenEBS Helm chart. It corresponds to the standalone `mayastor/mayastor` chart, which is upgraded with the `kubectl mayastor` plugin as described in [Replicated PV Mayastor Upgrades](./replicated-storage-user-guide/replicated-pv-mayastor/additional-information/upgrade-re.md). It therefore does not accept the `--release-name` of the OpenEBS chart and has no `status` subcommand. Use `kubectl openebs upgrade` instead.

The two also differ in their short flags: `-r` is `--release-name` on `kubectl openebs upgrade` and `--rest` on `kubectl openebs mayastor upgrade`.
:::

Refer to the [Upgrade](./upgrades.md) documentation before running it.

## Storage-Specific Commands

### Local PV HostPath, Local PV LVM and Local PV ZFS

The three Local PV commands are read-only and share the same shape, differing only in the resources they return. `get` is the only command each supports.

**Command**

```
kubectl openebs localpv-zfs
```

**Sample Output**

```
Usage: kubectl-openebs localpv-zfs [OPTIONS] <COMMAND>

Commands:
  get   Gets localpv-zfs resources
  help  Print this message or the help of the given subcommand(s)

Options:
  -o, --output <OUTPUT>          The Output, viz yaml, json [default: none]
  -n, --namespace <NAMESPACE>    Namespace where openebs is installed. If unset, defaults to the default namespace in the current context
  -k, --kubeconfig <KUBECONFIG>  Path to kubeconfig file
      --context <CONTEXT>        Kubernetes context to use. If unset, defaults to the current context
  -h, --help                     Print help
```

Substitute `localpv-hostpath` or `localpv-lvm` for the same set of options.

### Replicated PV Mayastor

The Replicated PV Mayastor command enables you to perform advanced operations on Replicated PV Mayastor resources, such as scaling, resource management, and upgrades.

**Command**

```
kubectl openebs mayastor
```

**Sample Output**

```
Usage: kubectl-openebs mayastor [OPTIONS] <COMMAND>

Commands:
  drain         'Drain' resources
  label         'Label' resources
  get           'Get' resources
  expand        'Expand' resources
  scale         'Scale' resources
  set           'Set' resources
  clear-errors  `ClearError` resources
  cordon        'Cordon' resources
  uncordon      'Uncordon' resources
  dump          `Dump` resources
  upgrade       `Upgrade` the deployment
  delete        `Delete` resources
  help          Print this message or the help of the given subcommand(s)

Options:
  -n, --namespace <NAMESPACE>          Namespace where openebs is installed. If unset, defaults to the default namespace in the current context
  -k, --kubeconfig <KUBECONFIG>        Path to kubeconfig file
      --context <CONTEXT>              Kubernetes context to use. If unset, defaults to the current context
  -r, --rest <REST>                    The rest endpoint to connect to
      --tls-ca-file <TLS_CA_FILE>      Path to the TLS CA certificate bundle used to validate REST server certificates
      --tls-cert-file <TLS_CERT_FILE>  Path to the client TLS certificate chain file (PEM) for mTLS
      --tls-key-file <TLS_KEY_FILE>    Path to the client TLS private key file (PEM) for mTLS
      --jwt <JWT>                      Path to a file containing the JWT bearer token for REST authentication
  -o, --output <OUTPUT>                The Output, viz yaml, json [default: none]
  -j, --jaeger <JAEGER>                Trace rest requests to the Jaeger endpoint agent
  -t, --timeout <TIMEOUT>              Timeout for the REST operations [default: 10s]
  -h, --help                           Print help
```

**Command**

```
kubectl openebs mayastor get pools -n <OPENEBS_NAMESPACE>
```

**Sample Output**

```
ID       DISKS                                                     MANAGED  NODE                  STATUS  CAPACITY  ALLOCATED  AVAILABLE  COMMITTED
pool-22  aio:///dev/sdb?uuid=a321df8d-78ff-4d9d-a6a6-11a456131987  true     node-1                Online  30GiB     0 B        30GiB      0 B
pool-23  aio:///dev/sdb?uuid=f9dfa95a-1db4-42fb-b3f5-dbb4731d4a27  true     node-2                Online  30GiB     5GiB       25GiB      5GiB
```

Every command accepts `-o yaml` or `-o json` for machine-readable output:

```
kubectl openebs mayastor get pools -n <OPENEBS_NAMESPACE> -o json
```

Refer to the [Kubectl Plugin](./replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/kubectl-plugin.md) documentation for the resources `get` returns and further examples.

#### Deleting Resources

`delete` covers more than upgrade housekeeping. Several of its subcommands destroy data.

**Sample Output**

```
Commands:
  upgrade          Delete upgrade resources
  pool             Deletes the specified pool resource
  node             Deletes the specified node and all its resources (purge)
  volume           Deletes the specified volume resource
  volume-snapshot  Deletes the specified volume snapshot resource
  help             Print this message or the help of the given subcommand(s)
```

:::warning
`delete pool` and `delete node` can remove data that is still in use. Refer to [Delete Pools](./replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/delete-pools.md) and [Delete Nodes](./replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/delete-nodes.md) before running either, and review the impact first.
:::

## See Also

- [Supportability](./supportability.md)
- [Upgrade](./upgrades.md)
- [Observability](./observability.md)
- [Kubectl Plugin](./replicated-storage-user-guide/replicated-pv-mayastor/advanced-operations/kubectl-plugin.md)
