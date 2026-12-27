# AGENTS.md — Finch & Fingerproxy Fork Setup

This repository provides minimal delta patches (`changes/finch.patch` and `changes/fingerproxy.patch`) and reproducible build instructions for a six-patch fork of [0x4D31/finch](https://github.com/0x4D31/finch) and [0x4D31/fingerproxy](https://github.com/0x4D31/fingerproxy). Full upstream source trees and compiled binaries are not redistributed here.

## Mandatory Agent Rules

1. **No Secrets or Private Keys**: Never print, log, or commit certificates, private keys, credentials, or environment secrets.
2. **No Private Targets or Raw Captures**: Never reference, fetch, or process private target sites, target URLs, or raw HAR/DOM capture files.
3. **No Live Probing**: Do not probe live third-party endpoints. Verification must remain offline/loopback only.
4. **Harness Boundary (`status: private-reference`)**: The Python HAR conformance harness is private and not included in this repository. Mark any harness-dependent step (intake, fixture generation, loopback replay, or verdict evaluation) as **unavailable** until a sanitized standalone public harness is published.
5. **Attribution & Licensing**: Preserve upstream Apache-2.0 [LICENSE](LICENSE) and [NOTICE](NOTICE) (Fingerproxy copyright attribution). Do not claim upstream authorship or upstream endorsement.

## Prerequisites & Directory Layout

- **Git** and **Go**:
  - `finch/go.mod` specifies `go 1.24` (`toolchain go1.24.5`); upstream `.github/workflows/go.yml` uses `go-version-file: go.mod`.
  - `fingerproxy/go.mod` specifies `go 1.21.7`.
  - Reference builds were verified on Go `1.27.0` (`windows/amd64`) and Go `1.27.3` (`darwin/arm64`).
- **Sibling Layout Requirement**: `finch/go.mod` adds `replace github.com/0x4D31/fingerproxy => ../fingerproxy`. Both repositories **must** sit side-by-side as sibling directories (`finch/` and `fingerproxy/`).

Recommended workspace layout (create a `work/` directory inside the cloned setup repository so `../changes/*.patch` resolves cleanly):

```text
finch-har/
├── AGENTS.md
├── LICENSE
├── NOTICE
├── changes/
│   ├── finch.patch
│   └── fingerproxy.patch
└── work/
    ├── finch/          # cloned at dab1338
    └── fingerproxy/    # cloned at 69308e3
```

## Step-by-Step Setup & Build

Run the following from `finch-har/work/` (create it with `mkdir -p work && cd work`):

1. **Clone upstream at pinned commits**:

   ```bash
   git clone https://github.com/0x4D31/finch.git finch && git -C finch checkout dab1338
   git clone https://github.com/0x4D31/fingerproxy.git fingerproxy && git -C fingerproxy checkout 69308e3
   ```

   Full pinned commit SHAs for strict verification:
   - `finch`: `dab1338816b8277f08c538d21258e656c69f142b`
   - `fingerproxy`: `69308e3d6d1cda7325506961a5bd0ffe83553e90` (tag `v1.2.6-finch`)

2. **Dry-run and apply patches**:

   ```bash
   git -C finch apply --check ../changes/finch.patch
   git -C fingerproxy apply --check ../changes/fingerproxy.patch
   git -C finch apply ../changes/finch.patch && git -C fingerproxy apply ../changes/fingerproxy.patch
   ```

   (`finch.patch` includes the new test file `internal/proxy/echo_conn_id_test.go` and the `replace` directive in `go.mod`.)

3. **Build from `finch/`**:

   - **Windows (PowerShell)**:
     ```powershell
     Push-Location finch
     $env:CGO_ENABLED = "0"
     go build -o ..\finch.exe .\cmd\finch
     Pop-Location
     ```
   - **Windows (POSIX shell / Git Bash)**:
     ```bash
     (cd finch && CGO_ENABLED=0 go build -o ../finch.exe ./cmd/finch)
     ```
   - **Unix (macOS / Linux)**:
     ```bash
     mkdir -p bin
     (cd finch && CGO_ENABLED=0 go build -o ../bin/finch ./cmd/finch)
     ```
     *(Note: on Unix, `-o ../finch` collides with the `finch/` source directory; writing to `../bin/finch` or `../finch-bin` avoids that collision.)*

## Verification

Run the upstream Go verification suites inside the sibling directories:

```bash
(cd fingerproxy && go test ./...)
(cd finch && go vet ./... && go test ./...)
```

### Verification Ledger (Observed vs. Unverified)

- **Verified on clean patched clones** (macOS `darwin/arm64`, Go `1.27.3`):
  - `git apply --check` and `git apply` exit `0` for both `changes/finch.patch` and `changes/fingerproxy.patch` at the pinned commits above.
  - `fingerproxy`: `go test ./...` passes across all 11 test-bearing packages (`pkg/fingerprint`, `pkg/hack`, `pkg/http2`, `pkg/http2/h2c`, `pkg/http2/hpack`, `pkg/ja4`, `pkg/ja4h`, `pkg/ja4pcap`, `pkg/metadata`, `pkg/proxyserver`, `pkg/reverseproxy`).
  - `finch`: `go vet ./...` exits `0`; `go test ./...` (default CGO enabled) passes across all 13 packages (`cmd/finch`, `internal/admin`, `internal/config`, `internal/fingerprint`, `internal/loader`, `internal/logger`, `internal/proxy`, `internal/rules`, `internal/sse`, `internal/watch`, `pkg/fingerprint`, `pkg/logger`, `pkg/quic`).
  - `finch`: `CGO_ENABLED=0 go build ./cmd/finch` succeeds and produces a working CLI binary (`--help` and `echo --help` exit `0`).
- **Unverified / Environment-Specific**:
  - Byte-identical Windows binary reproduction (`SHA-256: 09394a6f388133775d14d54ffd165dfdd9f2ed491bc678e75efec23e0c6d3cf6`) requires Go `1.27.0` on `windows/amd64` with `CGO_ENABLED=0`.
  - All HAR conformance harness steps (`intake`, `spec`, `verify`, `replay`) are **unavailable** in public environments (`status: private-reference`).
