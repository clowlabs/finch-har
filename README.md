# Finch Fork & Loopback HAR Conformance Architecture

Evaluating whether an HTTP client reproduces a browser's wire behavior requires more than checking response status codes or JSON payloads. Modern TLS and HTTP/2 stacks expose fine-grained protocol surfaces—cipher suites, TLS extension ordering, GREASE handling, ALPN negotiation, HTTP/2 SETTINGS frames, pseudo-header order, and per-header ordering—alongside application-level state transitions. When any layer drifts, server behavior or telemetry diverges in subtle, hard-to-diagnose ways.

To test protocol conformance deterministically without touching live production infrastructure, I maintain a minimal six-patch delta on top of [0x4D31/finch](https://github.com/0x4D31/finch) and [0x4D31/fingerproxy](https://github.com/0x4D31/fingerproxy) (both Apache-2.0), paired with a private reference HAR conformance harness. Upstream Finch and Fingerproxy belong solely to their respective authors; this work contributes only targeted patches for local verification and high-concurrency stability, with no claim of upstream authorship or endorsement.

---

## 1. Upstream Foundation

[Fingerproxy](https://github.com/0x4D31/fingerproxy) (`v1.2.6-finch`, pinned at `69308e3d6d1cda7325506961a5bd0ffe83553e90`) provides the TLS ClientHello capture, JA3/JA4/JA4H computation, and HTTP/2 frame inspection layer. [Finch](https://github.com/0x4D31/finch) (pinned at `dab1338816b8277f08c538d21258e656c69f142b`) wraps Fingerproxy in an HCL-configurable reverse proxy with structured JSONL event logging and an `/fp` fingerprint echo server.

Rather than maintaining a full source fork, all modifications are stored as two minimal unified diffs (`changes/finch.patch` and `changes/fingerproxy.patch`) built via `replace github.com/0x4D31/fingerproxy => ../fingerproxy` in `finch/go.mod`.

---

## 2. The Six Fork Patches

Each patch addresses a concrete gap uncovered while running local loopback conformance checks under strict TLS verification and multiplexed HTTP/2 load.

### Patch 1 — `finch echo --cert` / `--key`
Upstream `finch echo` binds a listener without exposing explicit `--cert` (`-C`, `FINCH_CERT`) and `--key` (`-K`, `FINCH_KEY`) CLI flags. In an automated loopback harness using an ephemeral local test CA and trusted leaf certificate, `curl`-based clients refuse untrusted self-signed certificates unless `finch echo` serves the harness-minted leaf pair. Adding `buildEchoConfig` in `cmd/finch/main.go` validates that `--cert` and `--key` are paired, resolves paths relative to the working directory via `loader.AbsFromCWD`, and attaches `TLSConfig` to the echo listener while keeping flag-free invocation unchanged (`cmd/finch/cli_test.go`).

### Patch 2 — `http_host` HCL Matcher and `Event.Host`
Multi-origin flows route traffic to distinct hostnames resolved to `127.0.0.1` during loopback testing. Without host-level matching, an `http_path` rule for `/submit` on origin A could inadvertently allow `/submit` on origin B. This patch adds `Host` and `ListenerPort` to `fingerprint.RequestCtx`, exposes `Host` in JSONL `logger.Event` (`internal/logger/jsonl.go`, `request.go`), and implements `compileHostCond` in `internal/rules/hcl.go`. Host matching is case-insensitive and strips `:443` or the active listener port (e.g., `:18443`) while rejecting stray non-listener ports (`TestLoadHCLHttpHostMatch`, `TestRuleHandlerHostPortNormalization`).

### Patch 3 — JA4 GREASE Signature-Algorithm Filtering
RFC 8701 GREASE codepoints appear inside `SignatureAlgorithmsExtension` in modern TLS ClientHellos. Upstream `pkg/ja4/ja4.go` filtered GREASE cipher suites and extensions but appended GREASE values inside `unmarshalSignatureAlgorithm`, causing identical browser profiles to emit rotating JA4 hashes across handshakes. Skipping `isGREASEUint16` entries stabilizes the computed JA4 digest across arbitrary GREASE injections (`TestSignatureAlgorithmGREASESkipped`).

### Patch 4 — HTTP/1.1 RST Counting and Graceful Return
Under Windows (`wsarecv`) and abrupt client teardowns, an aborted HTTP/1.1 connection during header reading surfaced from `hack.NewHTTP1HeaderListener` could cause `serveHTTP1` in `fingerproxy/pkg/proxyserver/proxyserver.go` to reach `panic(err)` and terminate the entire reverse-proxy process. Wrapping the listener in `countingHTTP1Listener`, incrementing an atomic `http1ErrorCount` metric (`HTTP1ErrorCount()`), and returning gracefully on unexpected server exits prevents client-side resets from crashing long-running verification sessions (`TestHTTP1RSTCountAndSurvival`).

### Patch 5 — Per-Stream HTTP/2 `Metadata` Isolation
Upstream `pkg/http2/server.go` mutated `md.HTTP2Frames.Headers` directly on `sc.baseCtx` inside `processFrame`. Under multiplexed HTTP/2 connections—such as concurrent asset fetches alongside an `/fp/detail` probe—a later stream's `HEADERS` frame could overwrite an earlier stream's captured frame headers before the handler read them. Moving header capture into `newWriterAndRequest` on a shallow copy of `*md` (cloning `Headers`, `Settings`, and `Priorities` slices into `st.ctx`) isolates every HTTP/2 stream cleanly (`TestConcurrentH2StreamMetadataIsolation`).

### Patch 6 — Per-Connection `conn_id` Tracking
Proving fingerprint stability requires verifying that multiple *independent* TLS connections—not just reused streams on a single connection—produce identical fingerprints. Patch 6 assigns an atomic monotonic `conn-<N>` identifier per accepted TLS connection in `fingerproxy/pkg/proxyserver/proxyserver.go`, carries it across both HTTP/2 and HTTP/1.1 metadata paths (`pkg/metadata/metadata.go`, `pkg/hack/tls_clienthello_conn.go`), and exposes it as top-level `conn_id` in `/fp/detail` (`internal/proxy/echo.go`) and `conn_id,omitempty` in JSONL events. Verification tests confirm distinct connections yield distinct `conn_id` values while connection reuse preserves the same `conn_id` (`TestConnectionIDPerConnectionH2AndH1`, `TestEchoDetailIncludesTopLevelConnID`).

---

## 3. Private-Reference HAR Conformance Harness

While the six Finch/Fingerproxy patches are public-ready via minimal diffs, the Python conformance harness (`status: private-reference`) remains in a private repository. It comprises 16 Python modules, 3 core test suites, and 3 synthetic reference fixtures (`demo_site`, `android_site`, `ios_site`). Its design is summarized here at the architectural level.

### Four Simultaneous Agreements
A client run passes conformance only when it satisfies four checks simultaneously against a captured baseline:

1. **Structural Fidelity**: Exact request sequence, HTTP methods, templated paths and query parameters, header sets/order/values (`literal`, `grammar`, or `derived`), body field classifications (with explicit `forbidden_fields` and rationale-backed `waived_omissions[]`), and RFC 6265 state scoping.
2. **Fresh Issuance**: The loopback mock server mints fresh server-side and external-challenge values per run. Every consumed issuance family must satisfy both `observed == fresh` and `observed != captured`, proving the client consumes live state rather than replaying recorded strings.
3. **Client-Derived Predicates**: Values computed client-side—such as timestamp-nonce pairs, dwell timings, and multipart boundaries—are re-derived and validated against the run's inputs.
4. **Protocol Fingerprints**: Full `ja4`, `ja4h`, Akamai HTTP/2 fingerprint, `ja3n`, pseudo-header order, ALPN, and User-Agent / client-hint coherence are verified against the declared target profile.

### Differential Two-Capture Intake and Closed Vocabularies
Single captures cannot distinguish static literals from session-scoped values. Intake therefore enforces a **two-capture differential model** using two distinct synthetic personas; single captures fail closed with `HAR_SINGLE_CAPTURE`.

Every structural leaf is governed by a committed `authority.json` manifest labeling provenance (`producer:<id> | derived:<rule> | human`) and closed vocabularies:
- **Origin** (4 values): `site_issued`, `client_generated`, `persona_input`, `solver_issued`.
- **Field Class** (8 values): `static`, `derived_from_response`, `clock`, `nonce`, `random_boundary`, `session_token`, `persona_field`, `solver_token`.

If a cross-capture difference cannot be resolved positively through the classification ladder, it falls to `UNCLASSIFIED` and blocks HCL rule generation.

### Zero-Egress Loopback Topology
During verification, zero external traffic leaves the host:
1. All declared origins resolve strictly to loopback (`127.0.0.1`), and a fail-closed host allowlist aborts any undeclared destination before socket creation.
2. Port `443` time-shares sequentially between the **echo probe phase** (`finch echo` with the local leaf cert/key) and the **serve phase** (`finch serve` enforcing the generated `expectations.hcl` with most-specific rules first and a trailing `deny_unmatched` catch-all).
3. Upstream requests terminate at a local `ThreadingHTTPServer` state-machine mock that records ordered wire headers into `mock_receipts` and refuses unexpected requests with HTTP `599`.

### 9-Axis Verdict Lattice and Deterministic Hashing
Verification evaluates nine axes in strict order, starting with `harness_integrity` (process ownership, negative-SNI check, zero mid-run restarts, 1:1 bijection between `action=allow` `serve.jsonl` events and mock receipts, zero `599` refusals, and echo-vs-serve fingerprint match), followed by `request_target`, `sequence`, `headers`, `body_field_classes`, `cookie_ceremony`, `fresh_issuance`, `predicates`, and `fingerprint`.

Rollup precedence is strict: `FAIL -> UNVERIFIED -> AMBER -> PASS`, mapped to deterministic exit codes (`0` PASS, `1` FAIL, `2` UNVERIFIED, `3` AMBER, `4` HAR_INSUFFICIENT, `5` FIXTURE_DRIFT, `6` HARNESS_PRECONDITION). Twelve catalog gate codes partition refusals across capture sufficiency (6 codes), runtime preconditions (4 codes), and committed fixture drift (2 codes). Each verdict emits a canonical-JSON `verdict_sha256` and a POSIX-normalized `reverify.command` so re-running verification produces byte-identical digests across Windows and POSIX hosts.

### Desktop vs. Mobile Capture Contracts
Protocol evidence differs across platforms. Desktop captures can prove wire order where `order_source` is explicitly recorded, whereas mobile captures over Android Debug Bridge or iOS captures intentionally omit fabricated wire-order claims (`order_source: unknown`, `order_claim: none`) while still verifying TLS/HTTP/2 fingerprints, header values, and target-family identity (`chrome_android`, `safari_ios`, `desktop`). Any attempt to synthesize wire-order claims on a mobile capture fails closed at intake (`PHONE_ORDER_CLAIM_SYNTHESIZED`).

### Falsifiable Acceptance Gate
To ensure the verifier cannot silently pass broken clients, the private suite pairs synthetic fixtures with **48 flow/wire mutants (`M01`–`M48`)** and **26 negative gate fixtures (`G01`–`G26`)**, each pinned to an explicit oracle (`verdict_axis`, `unit_test`, or `start_gate`).

---

## 4. Reproducible Build & Public Boundary

To build the six-patch Finch binary cleanly from upstream:
1. Follow [AGENTS.md](AGENTS.md) to clone `0x4D31/finch@dab1338` and `0x4D31/fingerproxy@69308e3` into sibling directories (`finch/` and `fingerproxy/`).
2. Apply `changes/finch.patch` and `changes/fingerproxy.patch`.
3. Run `go vet ./...` and `go test ./...`, then compile with `CGO_ENABLED=0 go build ./cmd/finch`.

All upstream code remains governed by Apache-2.0 (`LICENSE` and `NOTICE`), and only the delta patches and synthetic architecture notes are intended for public sharing. Private captures, certificates, target configurations, and the private reference harness remain offline.
