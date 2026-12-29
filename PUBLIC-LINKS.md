# Public Links & Intentional Omissions

This file records the exact public URLs included in the published setup package and profile documentation, and the private materials intentionally omitted.

## Included Public Links (Allowlisted)

| Resource | URL | Purpose |
| --- | --- | --- |
| GitHub Profile | https://github.com/clowlabs | GitHub user profile root |
| Profile Repository | https://github.com/clowlabs/clowlabs | Profile README repository (`README.md`) |
| Setup Package | https://github.com/clowlabs/finch-har | Apache-2.0 patches for the Finch + Fingerproxy local TLS/HTTP2 fingerprint oracle and router, with Clearcote-only capture setup notes |
| Setup Manifest | [setup-manifest.yaml](setup-manifest.yaml) | Upstream pins and patch metadata |
| Public Repo | https://github.com/clowlabs/synth-persona-engine | Deterministic US synthetic persona generator and public-domain address/name ETL |
| Public Repo | https://github.com/clowlabs/openchamber-skill-bundles | OpenChamber extension + CLI for managing skill bundles |
| Upstream Finch | https://github.com/0x4D31/finch | Fingerprint-aware TLS reverse proxy (`Apache-2.0`, pinned at `dab1338816b8277f08c538d21258e656c69f142b`) |
| Upstream Fingerproxy | https://github.com/0x4D31/fingerproxy | Underlying TLS/HTTP/2 fingerprinting engine (`Apache-2.0`, pinned at `69308e3d6d1cda7325506961a5bd0ffe83553e90`, tag `v1.2.6-finch`) |

## Intentionally Omitted (Private-Only)

The following categories are excluded from public repositories, manifests, and patch artifacts:

1. **Private Conformance Harness**: Harness source, tests, and fixtures.
2. **Real-Target Fixtures, Captures & Session Artifacts**: Private target names, target URLs, raw HTTP Archive (HAR) recordings, DOM snapshots, session state, auth headers, certificates, and private signing keys.
3. **Network & Workstation Environment Details**: Private infrastructure and workstation details, and prebuilt binaries.
4. **Full Upstream Source Mirrors**: Upstream Finch and Fingerproxy repositories are referenced by URL and pinned commit SHA rather than reuploaded in full.
