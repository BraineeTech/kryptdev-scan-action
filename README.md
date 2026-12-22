# KryptDev scan action

Inventory the cryptography in a repository and write a CycloneDX 1.6 CBOM (cryptographic bill of
materials). Optionally upload it to your KryptDev workspace.

The scanner runs in your CI, in a signed container:

- the image is pinned by digest, and its keyless Sigstore signature is verified before it runs;
- the container has no network, a read-only view of the code, a read-only root filesystem and no
  capabilities;
- only the CBOM is uploaded, and only when you pass an ingest token. Your source never leaves the
  runner.

## Usage

The KryptDev app's **Ingest** screen gives you this workflow with the current scanner image and
action commit filled in. Copy it from there.

```yaml
name: KryptDev
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  cbom:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@<commit> # pin by commit
        with:
          persist-credentials: false
      - uses: BraineeTech/kryptdev-scan-action@<commit> # pin by commit
        with:
          image: ghcr.io/braineetech/kryptdev-engine@sha256:<digest>
          api-token: ${{ secrets.KRYPTDEV_INGEST_TOKEN }}
```

Pin this action by its full commit SHA, and the image by its digest. A tag can be moved; a commit
and a digest cannot.

Without `api-token`, the action only writes the CBOM to the workspace, and nothing leaves the
runner.

## Inputs

| Input | Default | |
|---|---|---|
| `image` | (required) | Scanner image pinned by digest. |
| `path` | `.` | Directory to scan, relative to the workspace. |
| `format` | `cyclonedx` | `cyclonedx`, `json`, `findings` or `csv`. |
| `output` | `kryptdev.cdx.json` | Output file, relative to the workspace. |
| `strict` | `false` | Fail when coverage is partial (skipped, unparsable or unreached files). |
| `timeout` | `10m` | Wall-clock limit for the scan. |
| `verify` | `true` | Verify the image's signature before running it. |
| `certificate-identity` | KryptDev's release workflow | Signing identity the image must carry. |
| `api-token` | (empty) | KryptDev ingest token (`kdi_…`), from a secret. Uploads the CBOM. |
| `api-url` | `https://api.kryptdev.com` | KryptDev API base URL. |

Outputs: `output` (the written file) and `ingest-id` (the stored upload, when `api-token` is set).

The action runs on Linux runners with Docker.

## Verify the image yourself

```bash
cosign verify "ghcr.io/braineetech/kryptdev-engine@sha256:<digest>" \
  --certificate-identity https://github.com/BraineeTech/kryptdev/.github/workflows/release-engine.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Each release also carries a CycloneDX SBOM and SLSA v1 provenance, signed by the same identity
(`cosign verify-attestation --type cyclonedx` and `--type slsaprovenance1`).

## About this repository

This action is developed in KryptDev's private repository and published here unchanged, so
customers can use it. Pull requests are not accepted here; report problems from the **Support**
page in the KryptDev app, and vulnerabilities as described in [SECURITY.md](SECURITY.md).

Licensed under the [MIT License](LICENSE).
