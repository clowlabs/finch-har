# Capture setup

## Browser and capture modes

The capture browser runs as a standing Clearcote `serve` endpoint for the
Chrome DevTools Protocol (CDP). Every CDP connection carries
`?fingerprint=<seed>`, which selects a separate Clearcote-hardened browser
profile for that identity. The setup does not create or touch a local Chrome
profile.

- **Fresh:** Each run gets a new seed and a temporary profile. The profile is
  removed on stop unless explicitly kept.
- **Regular:** Runs reuse the seed and persistent profile for a given label,
  preserving cookies and session state for revisit captures.

## Recorders and platforms

Windows is the primary capture host. The v0.6 HAR recorder
(`har_record_cdp.py`) attaches using Playwright's `connect_over_cdp`. An optional
DOM recorder (`dom_capture_cdp.py`) saves rendered HTML, structured field metadata,
and a viewport screenshot for each distinct page state under `dom/`, with a
`dom/manifest.jsonl` index. The macOS counterpart records HAR only.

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
