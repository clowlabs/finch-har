# Finch HAR

Finch HAR is a patch-only setup for Finch and Fingerproxy. It extends the upstream reverse proxy and protocol inspection tools for local TLS and HTTP conformance testing.

The repository includes two patch files, pinned upstream revisions, and build and test instructions. The private HTTP Archive (HAR) conformance harness and captures aren't included. Clone the upstream source separately.

## Get started

Follow the [setup and build instructions](AGENTS.md) to clone the pinned upstream revisions into sibling directories, apply the patches, and build and verify Finch. The [setup manifest](setup-manifest.yaml) records the upstream revisions and patch paths.

See [Architecture](docs/architecture.md) for how the two projects fit together and what each of the six changes does.

## Capture setup

See [Capture setup](docs/capture.md) for how the private toolchain records HAR and DOM artifacts.

## Upstream credit

[Finch](https://github.com/0x4D31/finch) and [Fingerproxy](https://github.com/0x4D31/fingerproxy) are maintained by their respective upstream authors. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for Apache-2.0 terms and attribution.
