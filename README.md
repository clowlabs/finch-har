# Finch HAR

Finch HAR is a local test bench for checking that an automated HTTP client looks and behaves like a real browser on the wire.

It pairs two parts:

- a small Apache-2.0-licensed patch set on top of the open-source [Finch](https://github.com/0x4D31/finch) reverse proxy and [Fingerproxy](https://github.com/0x4D31/fingerproxy) fingerprinting library, so they can be used as a local, loopback-only TLS and HTTP/2 conformance oracle; and
- a Clearcote-only capture setup that records a real browser session — a HAR request log plus an optional DOM snapshot trail (rendered HTML, field metadata, viewport screenshots) — for comparison.

The goal is a repeatable local check that a client reproduces a captured browser flow — the same request sequence, headers and cookies, and the same TLS (JA3/JA4) and HTTP/2 fingerprints — without sending replay traffic to the real target.

## What is in this repository

This public repository distributes the patches and setup documentation:

- **Patch files** — [changes/finch.patch](changes/finch.patch) and [changes/fingerproxy.patch](changes/fingerproxy.patch), pinned to upstream revisions, with [build and verification instructions](AGENTS.md) and a [setup manifest](setup-manifest.yaml).
- **Architecture notes** — [docs/architecture.md](docs/architecture.md): how Finch and Fingerproxy fit together and what each of the six changes does.
- **Capture setup notes** — [docs/capture.md](docs/capture.md): the Clearcote-only capture browser, fresh and regular identities, the HAR and DOM recorders, optional proxy egress and the output layout.

Not included: the private conformance harness, the capture toolchain, and raw captures. Clone the upstream sources separately to apply the patches.

## Get started

Follow the [setup and build instructions](AGENTS.md) to clone the pinned upstream revisions into sibling directories, apply the patches, and build and verify Finch. The [setup manifest](setup-manifest.yaml) records the upstream revisions and patch paths.

## Capture setup

The capture setup is **Clearcote-only**: captures run in a browser served by a standing Clearcote `serve` CDP endpoint with one fingerprint-seeded browser identity per capture (fresh or regular) — no local Chrome launch or profile. On Windows (primary host; macOS records HAR only), two CDP recorders attach for the whole run: a v0.6 HAR recorder and an optional DOM snapshot recorder that saves rendered HTML, structured field metadata and a viewport screenshot for each distinct page state under `dom/` (indexed by `dom/manifest.jsonl`). Fresh runs can optionally egress through a random ISP-pool route or a residential sticky session via a bundled loopback forwarder. See [Capture setup](docs/capture.md) for the modes, recorder details, proxy egress and output layout.

## Upstream credit

[Finch](https://github.com/0x4D31/finch) and [Fingerproxy](https://github.com/0x4D31/fingerproxy) are maintained by their respective upstream authors. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for Apache-2.0 terms and attribution.
