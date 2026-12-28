# Finch HAR architecture

## Upstream foundation

[Fingerproxy](https://github.com/0x4D31/fingerproxy) captures TLS ClientHello and HTTP/2 frame metadata and computes JA3, JA4, and JA4H fingerprints. [Finch](https://github.com/0x4D31/finch) wraps it in an HCL-configurable reverse proxy with JSONL event logging and an `/fp` fingerprint echo endpoint.

This repository distributes two unified diffs: [Finch](../changes/finch.patch) and [Fingerproxy](../changes/fingerproxy.patch). The Finch patch adds a Go module replacement pointing to the sibling `../fingerproxy` checkout. See the [setup manifest](../setup-manifest.yaml) for the exact revisions and the [setup guide](../AGENTS.md) for build and verification steps.

## Six patch changes

1. **Echo certificates.** `finch echo` accepts paired `--cert` and `--key` flags so local tests can use a certificate trusted by the test client. Invocations without these flags keep the upstream behavior.
2. **Host-aware rules and logging.** The `http_host` matcher distinguishes requests to different hosts that share a listener. Matching is case-insensitive and normalizes the default TLS port or the active listener port. JSONL events include the request host.
3. **JA4 GREASE filtering.** GREASE values in the TLS signature algorithms extension are ignored, so changes to these reserved values do not change the JA4 fingerprint.
4. **HTTP/1.1 reset handling.** Header-read errors from interrupted connections are counted. Unexpected server exits return gracefully rather than panicking.
5. **Per-stream HTTP/2 metadata.** Each stream gets its own metadata copy, so header frames from concurrent streams cannot overwrite each other's captured headers.
6. **Connection identifiers.** A `conn_id` assigned per accepted TLS connection is exposed in `/fp/detail` and JSONL events. It distinguishes separate handshakes from requests that reuse a connection.

## Local verification

The patches let local tests inspect handshake metadata, request headers, routing decisions, and connection reuse alongside application responses. Public verification uses the upstream and patch tests described in the setup guide. The private HAR harness and captures are outside the scope of this repository.

See [Capture setup](capture.md) for the Clearcote-only capture setup: a standing Clearcote `serve` CDP browser, fresh/regular identity profiles, a v0.6 HAR recorder and an optional DOM recorder.
