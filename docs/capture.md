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
Clearcote browser for the whole run using Playwright's `connect_over_cdp`
(detaching without closing the browser):

- **HAR recorder (`har_record_cdp.py`, v0.6):** writes the HAR file for the run.
- **DOM recorder (`dom_capture_cdp.py`, optional):** snapshots the page at each
  distinct state (initial load, navigations, and debounced SPA DOM/input
  changes), deduplicating consecutive live states by URL, HTML hash, and live
  control state (excluding bounding boxes, since `outerHTML` does not reflect
  typed values or checked/selected state). Each snapshot writes up to three
  files under `dom/` (`NNNN.png` is omitted with `pngFile: null` if screenshot
  capture fails):

  | File | Contents |
  | --- | --- |
  | `NNNN.html` | Rendered document (`<!DOCTYPE ...>` when present plus `document.documentElement.outerHTML`), UTF-8, bounded at 5 MiB. |
  | `NNNN.fields.json` | Page summary and bounded controls (form inputs/selects/textareas, buttons, `[role="button"]`, links, iframes, `contenteditable` elements) across the document and open shadow roots (tag, type, name, label, selector, shadow path, visibility, bounding box, current value, form context). Values are live current values, including passwords; treat as secret. |
  | `NNNN.png` | Viewport screenshot of that state. |

  `dom/manifest.jsonl` records one compact JSON object per line: snapshot
  records (sequence, timestamp, URL, title, trigger, file names, field counts,
  HTML hash, truncation flags, hit limits) plus one-time `limit` marker lines
  when a bound is reached. Trigger types are `initial`, `navigation`, `load`,
  `mutation`, `page_open`, and `stop`. A final snapshot (`trigger: stop`,
  `final: true`) is always written on stop while the browser is still alive.
  Default bounds: 200 snapshots (199 live plus 1 reserved for the final stop
  snapshot), 5 MiB HTML, 2000 fields, 4000 visible-text characters, 80 headings.
  The DOM recorder can be disabled per run (its init script and polling are
  visible page surfaces).

The macOS counterpart records HAR only (no DOM recorder).

## Proxy egress

Fresh runs can optionally use a randomly selected ISP-pool route or a residential
sticky-session route. The private capture toolchain's loopback forwarder
(`isp_proxy_forwarder.py`, not redistributed in this repository) adds the
upstream `Proxy-Authorization` header. The only proxy settings in the CDP URL
are the loopback proxy address and `geoip=true`; upstream credentials stay out
of CDP URLs, logs, and capture state.

## Output and repository boundary

The default Windows output is one run folder per capture under
`HAR World\<target-label>\<run-id>\` on the Desktop, containing the HAR file and
the `dom/` snapshot files (manifest, numbered HTML / fields JSON / PNG) when the
DOM recorder is enabled. Cloud-synced output folders (including a cloud-synced
Desktop) are refused unless explicitly allowed, and junctions and other
reparse-point targets are refused. Repository evidence can use a flat
`<artifacts-root>\<run-id>\` layout instead.

Raw HAR and DOM output can contain cookies, tokens, and form values. Treat it as
secret and never commit it. The capture toolchain, conformance harness, and raw
captures are private and are not redistributed in this repository.
