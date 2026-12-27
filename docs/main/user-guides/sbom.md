---
id: sbom
title: Software Bill of Materials (SBOM)
keywords:
 - SBOM
 - Software Bill of Materials
 - Supply Chain Security
 - CycloneDX
 - SPDX
 - Cosign
 - Attestation
description: This guide explains how to obtain and verify the Software Bill of Materials (SBOM) of the OpenEBS container images and kubectl plugin.
---

OpenEBS publishes a Software Bill of Materials (SBOM) for its container images and for the `kubectl openebs` plugin. An SBOM is an inventory of the packages and libraries an artifact is built from, and can be fed into vulnerability scanners and compliance tooling.

The SBOMs are available in two places:

- **On each container image**, as a signed attestation attached to the image in the registry.
- **On the GitHub release**, as a single archive containing the SBOMs of every image the OpenEBS Helm chart deploys and of the kubectl plugin.

The SBOMs produced by OpenEBS are in the [CycloneDX](https://cyclonedx.org/) JSON format.

## SBOM Attestations on Container Images

Every OpenEBS container image is built for `linux/amd64` and `linux/arm64`. Each architecture's image carries its own CycloneDX SBOM, attached as an [in-toto](https://in-toto.io/) attestation and signed keylessly with [Sigstore Cosign](https://docs.sigstore.dev/cosign/) by the OpenEBS GitHub Actions workflow which built it. The image itself is signed in the same way.

The signature and the attestations are stored as [OCI 1.1 referrers](https://github.com/opencontainers/distribution-spec/blob/main/spec.md#listing-referrers) of the image, so they are copied along with the image by tools that support referrers, such as `oras cp --recursive`.

### Verifying the Image Signature

```bash
cosign verify --experimental-oci11 \
  --certificate-identity-regexp '^https://github\.com/openebs/[^/]+/\.github/workflows/[^/@]+\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  docker.io/openebs/mayastor-io-engine:<tag>
```

### Verifying and Extracting the SBOM

Each SBOM describes a single architecture, so it is attached to that architecture's image rather than to the multi-architecture image index the tag points to. First, resolve the digest of the architecture's image:

```bash
crane digest --platform linux/amd64 docker.io/openebs/mayastor-io-engine:<tag>
```

The digests can also be listed with `docker buildx imagetools inspect docker.io/openebs/mayastor-io-engine:<tag>`.

Then verify the SBOM attestation of that digest and write the SBOM to `io-engine.cdx.json`:

```bash
set -o pipefail
cosign verify-attestation --type cyclonedx \
  --certificate-identity-regexp '^https://github\.com/openebs/[^/]+/\.github/workflows/[^/@]+\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  docker.io/openebs/mayastor-io-engine@<digest> \
  | jq -r '.payload' | base64 -d | jq '.predicate' > io-engine.cdx.json
```

:::note
The commands above are for Cosign v3. With Cosign v2, add `--new-bundle-format` to `cosign verify-attestation`.
:::

The image tags deployed by a given chart version are listed in the `helm.sh/images` annotation of the chart:

```bash
helm show chart openebs/openebs --version <version>
```

## SBOM Bundle on GitHub Releases

Starting with OpenEBS v4.7, each [OpenEBS release](https://github.com/openebs/openebs/releases) includes an asset named `sboms-<tag>.tar.gz`, for example `sboms-v4.7.0.tar.gz`. Earlier releases have no SBOM assets. The bundle collects the SBOMs of everything the OpenEBS Helm chart of that release deploys, including the third-party images it depends on, and of the kubectl plugin binaries.

The bundle is published even when some SBOMs could not be found or verified, so it is not guaranteed to be complete. Check the [summary files](#summary-files) for entries whose `result` is `missing`, `FAIL` or `error`.

### Release Assets

Alongside the SBOM bundle, each release has the kubectl plugin archives, along with an SBOM for each plugin binary:

| Asset | Description |
| :--- | :--- |
| `sboms-<tag>.tar.gz` | The SBOM bundle described below. |
| `kubectl-openebs-<arch>-<target>.tar.gz` | The kubectl plugin binary for one platform, for example `kubectl-openebs-x86_64-linux-musl.tar.gz`. |
| `kubectl-openebs-<arch>-<target>.cdx.json` | The CycloneDX SBOM of the plugin binary in the matching archive. |

The SBOM bundle and the plugin archives all carry build provenance attestations, so each can be verified with `gh attestation verify`, as shown below for the bundle. The plugin archives are attested by a different workflow, so pass `--signer-workflow openebs/openebs/.github/workflows/release-binaries.yml` when verifying them.

### Downloading and Verifying the Bundle

The bundle carries a GitHub [build provenance attestation](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds), which proves that it was produced by the OpenEBS release workflow:

```bash
gh release download <tag> --repo openebs/openebs --pattern 'sboms-*.tar.gz'
gh attestation verify sboms-<tag>.tar.gz --repo openebs/openebs \
  --signer-workflow openebs/openebs/.github/workflows/release.yml
```

```bash
mkdir sboms && tar -xzf sboms-<tag>.tar.gz -C sboms
```

### Bundle Layout

The SBOMs are organized by kind of artifact, and then by platform. The container images are covered for `linux/amd64` and `linux/arm64`; the kubectl plugin has a directory for each platform it is built for.

```text
containers/
  summary.json
  linux-amd64/
    summary.json
    sboms/
      mayastor-io-engine.cdx.json
      ...
  linux-arm64/
    summary.json
    sboms/
      mayastor-io-engine.cdx.json
      ...
plugins/
  summary.json
  linux-amd64/
    summary.json
    sboms/
      kubectl-openebs-*.cdx.json
  linux-arm64/
  darwin-amd64/
  darwin-arm64/
  windows-amd64/
```

The file extension follows the format of the document: `.cdx.json` for CycloneDX and `.spdx.json` for SPDX. OpenEBS publishes CycloneDX; some third-party images publish their own SBOMs in SPDX.

The documents in the bundle are the plain SBOMs, without the attestation envelope, so the provenance attestation of the bundle is the only signature that covers them directly. For an artifact whose `result` is `ok`, you can also check a bundle document against the signed attestation in the registry. Extract the attested SBOM as described [above](#verifying-and-extracting-the-sbom), then compare it with the bundle file for the same platform:

```bash
diff <(jq -S . io-engine.cdx.json) \
     <(jq -S . sboms/containers/linux-amd64/sboms/mayastor-io-engine.cdx.json)
```

No output means the two documents are identical. This check only applies when the publisher supplies a signed attestation; `unsigned` and `generated` documents have nothing in the registry to compare against.

### Summary Files

Each `summary.json` lists every artifact covered in its directory: `containers/summary.json` and `plugins/summary.json` cover all platforms, and each platform directory's `summary.json` covers that platform only. Each entry has the following fields:

| Field | Description |
| :--- | :--- |
| `name` | The name of the artifact. |
| `artefact` | The image or OCI artifact reference. |
| `platform` | The platform the SBOM describes, for example `linux/amd64`. |
| `sbom` | Where the SBOM came from. See below. |
| `result` | The verification result. See below. |
| `signer` | For a verified SBOM, the identity which signed the image or OCI artifact. Otherwise, a note on why there is no verified signer. See below. |
| `components` | The number of components listed in the SBOM. |

| `sbom` | `result` | Meaning |
| :--- | :--- | :--- |
| `cosign` | `ok` | A signed SBOM attestation was found and verified against the OpenEBS signing identity. |
| `buildx` | `unsigned` | The publisher attached an SBOM to the image, but it is not signed. |
| `syft` | `generated` | The publisher did not attach an SBOM to the image, so one was generated by scanning the image with [Syft](https://github.com/anchore/syft) during the release. It describes the contents of the image, but is not vouched for by the image publisher. |
| `none` | `missing` | No SBOM was found for the artifact. |
| `legacy`, `none` | `FAIL` | An attestation was found, but it did not verify against the expected signing identity. |
| `error` | `error` | The registry or the transparency log could not be reached, so the artifact was not checked. |

For a `cosign` entry, `signer` is the certificate subject of the image or OCI artifact signature, which is the GitHub Actions workflow that signed it. It is not read from the SBOM attestation itself, which is verified separately against the OpenEBS signing identity. It is `-` when the signer could not be read. For the other entries, `signer` holds one of these notes rather than an identity:

| `signer` | Meaning |
| :--- | :--- |
| `unsigned (buildx)` | The SBOM attached by the publisher is not signed. |
| `generated by this run` | The SBOM was generated during the release. |
| `unverified (legacy tag)` | An attestation was found in Cosign's legacy tag format, but it did not verify. |
| `attested, but not by an accepted identity` | An attestation was found, but it is signed by someone other than the expected identity. |
| `not checked: registry or Rekor error` | The registry or the Rekor transparency log could not be reached. |

The Replicated PV Mayastor images are expected to have the `ok` result. The remaining OpenEBS images are currently reported as `unsigned`, where the build attaches an SBOM without signing it, or as `generated`, where the build attaches none and one is scanned during the release. Third-party images that do not publish signed SBOMs are reported the same way. A result other than `ok` does not by itself indicate a problem with the image; the `summary.json` of a given release is the authority on what was covered and how.

To list the artifacts whose SBOM is not verified:

```bash
jq -r '.[] | select(.result != "ok") | "\(.platform)\t\(.result)\t\(.artefact)"' sboms/containers/summary.json
```

### Scanning for Vulnerabilities

The SBOMs can be scanned directly with tools such as [Grype](https://github.com/anchore/grype) or [Trivy](https://trivy.dev/):

```bash
grype sbom:sboms/containers/linux-amd64/sboms/mayastor-io-engine.cdx.json
```

```bash
trivy sbom sboms/containers/linux-amd64/sboms/mayastor-io-engine.cdx.json
```

## See Also

- [Kubectl OpenEBS Plugin](kubectl-openebs.md)
- [Upgrades](upgrades.md)
