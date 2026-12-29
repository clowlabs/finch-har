# Finch HAR

Finch HAR is a local test bench for checking that an automated HTTP client looks
and behaves like a real browser on the wire.

It pairs two parts:

- a small Apache-2.0-licensed patch set on top of the open-source [Finch](https://github.com/0x4D31/finch)
  reverse proxy and [Fingerproxy](https://github.com/0x4D31/fingerproxy)
  fingerprinting library, turning them into a local, loopback-only TLS and
  HTTP/2 conformance oracle with host/header rule routing; and
- a Clearcote-only capture method that records a real browser session - a HAR
  request log plus an optional DOM snapshot trail (rendered HTML, field
  metadata, viewport screenshots) - for comparison.

The goal is a repeatable local check that a client reproduces a captured browser
flow - the same request sequence, headers and cookies, and the same TLS
(JA3/JA4) and HTTP/2 fingerprints - without sending replay traffic to the real
target.

## What this gives you

The fork applies six focused changes to Finch and Fingerproxy:

1. **Echo certificates** - `finch echo` accepts paired `--cert` and `--key` flags,
   so local tests use a certificate the test client trusts instead of a public
   fingerprint-echo service.
2. **Host-aware rules and logging** - `http_host` rules distinguish virtual hosts
   on one listener, and JSONL events record the request host.
3. **JA4 GREASE filtering** - GREASE values in the TLS signature algorithms
   extension are ignored, so reserved-value rotation does not change JA4.
4. **HTTP/1.1 reset handling** - interrupted header reads are counted and the
   listener exits gracefully instead of panicking.
5. **Per-stream HTTP/2 metadata** - concurrent HTTP/2 streams keep isolated
   captured metadata instead of overwriting each other's headers.
6. **Connection identifiers** - per-connection `conn_id` appears in `/fp/detail`
   and JSONL events, distinguishing fresh handshakes from reused connections.

See [docs/architecture.md](docs/architecture.md) for how the pieces fit and what
each change does.

## What you can do with it

- **Local TLS/HTTP2 fingerprint oracle:** point a client at `finch echo` on
  loopback and inspect the measured JA3/JA4/JA4H metadata with `/fp` and
  `/fp/detail`.
- **Loopback reverse-proxy router:** run `finch serve` with an HCL rule file
  that allows only the expected methods, hosts, paths and headers, forwards
  allowed requests to a mock upstream, and denies everything else.
- **Deterministic conformance evidence:** pair the reverse proxy with a scripted
  mock upstream and the JSONL access log to check request order, headers,
  cookies, connection reuse and negotiated HTTP/2 metadata without live egress.

Minimal rule example (synthetic host):

```hcl
rule "allow_entry" {
  action = "allow"
  when {
    http_method = ["=GET"]
    http_host   = ["=example.test"]
    http_path   = ["=/campaign"]
    http_header = {
      "user-agent" = ["=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"]
      "sec-ch-ua"  = ["=\"Google Chrome\";v=\"159\", \"Not/A)Brand\";v=\"8\", \"Chromium\";v=\"159\""]
    }
  }
}

rule "deny_unmatched" {
  action = "deny"
  when {}
}
```

Example commands after building (see [AGENTS.md](AGENTS.md) for the Windows
`finch.exe` and Unix `bin/finch` outputs):

```bash
# Echo/fingerprint oracle on loopback with a locally trusted certificate
./bin/finch echo --listen 127.0.0.1:443 --cert leaf.pem --key leaf-key.pem --access-log echo.jsonl

# Validate rules, then route loopback TLS traffic to a local mock upstream
./bin/finch validate --rules rules.hcl
./bin/finch serve --listen 127.0.0.1:443 --rules rules.hcl \
  --upstream http://127.0.0.1:8080 --access-log serve.jsonl \
  --cert leaf.pem --key leaf-key.pem
```

## What is in this repository

This public repository distributes the patches and setup documentation:

- **Patch files** - [changes/finch.patch](changes/finch.patch) and
  [changes/fingerproxy.patch](changes/fingerproxy.patch), pinned to upstream
  revisions, with [build and verification instructions](AGENTS.md) and a
  [setup manifest](setup-manifest.yaml).
- **Architecture notes** - [docs/architecture.md](docs/architecture.md): how
  Finch and Fingerproxy fit together and what each of the six changes does.
- **Capture setup notes** - [docs/capture.md](docs/capture.md): the Clearcote-only
  capture browser, fresh and regular identities, the HAR and DOM recorders,
  optional proxy egress and the output layout.

**Not included:** the private conformance harness, the capture toolchain
(including `har_record_cdp.py`, `dom_capture_cdp.py` and
`isp_proxy_forwarder.py`), and raw captures. Clone the upstream sources
separately to apply the patches.

## Get started

Follow the [setup and build instructions](AGENTS.md) to clone the pinned
upstream revisions into sibling directories, apply the patches, and build and
verify Finch. The [setup manifest](setup-manifest.yaml) records the upstream
revisions and patch paths.

## Capture setup

The capture setup is **Clearcote-only**: captures run in a browser served by a
standing Clearcote `serve` CDP endpoint with one fingerprint-seeded browser
identity per capture (fresh or regular) - no local Chrome launch or profile. On
Windows (primary host; macOS records HAR only), two CDP recorders attach for the
whole run: a v0.6 HAR recorder and an optional DOM snapshot recorder that saves
rendered HTML, structured field metadata and a viewport screenshot for each
distinct page state under `dom/` (indexed by `dom/manifest.jsonl`). Fresh runs
can optionally egress through a random ISP-pool route or a residential sticky
session via the private capture toolchain's loopback forwarder. See
[Capture setup](docs/capture.md) for the modes, recorder details, proxy egress
and output layout.

## Upstream credit

[Finch](https://github.com/0x4D31/finch) and
[Fingerproxy](https://github.com/0x4D31/fingerproxy) are maintained by their
respective upstream authors. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for
Apache-2.0 terms and attribution.
