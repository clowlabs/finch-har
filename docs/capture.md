# Capture setup (Clearcote-only)

The capture setup uses **Clearcote only** as its capture browser. Every capture
runs in a browser served by a standing Clearcote `serve` Chrome DevTools
Protocol (CDP) endpoint; no local Chrome is launched and no local Chrome profile
is created or touched.

## Browser and capture modes

Every CDP connection carries `?fingerprint=<seed>`, which selects a separate
Clearcote-hardened browser profile for that identity.

- **Fresh:** Each run gets a new seed and a temporary identity profile. The
  profile is removed on stop unless explicitly kept.
- **Regular:** Runs reuse one seed per target label and keep that label's
  identity profile, preserving cookies and session state for revisit captures.

## Recorders and platforms

Windows is the primary capture host. Two CDP recorders attach to the same
Clearcote browser:

- the v0.6 HAR recorder (`har_record_cdp.py`, Playwright `connect_over_cdp`),
  writing the HAR file;
- an optional DOM recorder (`dom_capture_cdp.py`), saving rendered HTML,
  structured field metadata and a viewport screenshot for each distinct page
  state under `dom/`, with a `dom/manifest.jsonl` index.

The macOS counterpart records HAR only (no DOM recorder).

## Proxy egress

Fresh runs can optionally use a randomly selected ISP-pool route or a residential
sticky-session route. A bundled loopback forwarder (`isp_proxy_forwarder.py`)
adds the upstream `Proxy-Authorization` header. The only proxy settings in the
CDP URL are the loopback proxy address and `geoip=true`; upstream credentials
stay out of CDP URLs, logs, and capture state.

## Output and repository boundary

The default Windows output is `HAR World\<target-label>\<run-id>\` under the
Desktop. Cloud-synced Desktop folders are refused unless explicitly allowed,
and junctions and other reparse-point targets are refused. Repository evidence
can use a flat `<artifacts-root>\<run-id>\` layout instead.

Raw HAR and DOM output can contain cookies, tokens, and form values. Treat it as
secret and never commit it. The capture toolchain, conformance harness, and raw
captures are private and are not redistributed in this repository.
