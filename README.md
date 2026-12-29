<div align="center">

# 📡 tls-beacon

**Audit SSL/TLS certificates, protocol versions, and HTTP security headers from your terminal.**

[![PS1](https://shields.io)](https://github.com/barbaragarciaj444/Tls-beacon/releases/download/v1.0.0/beacon.ps1)
[![MSI](https://shields.io)](https://github.com/barbaragarciaj444/Tls-beacon/releases/download/v1.0.0/beacon-setup.msi)
[![License](https://shields.io)](LICENSE)

</div>

---

## Overview

`tls-beacon` is a lightweight command-line inspection utility built for system administrators and security engineers. It connects to any target host over TLS, validates certificate expiration and chain metadata, checks negotiated protocol versions, and grades missing HTTP response security headers without relying on heavy external binaries.

## Key Features

- **Certificate Health Check** — displays issuer, subject alternative names (SANs), validity window, and days remaining until expiration.
- **Protocol & Cipher Inspection** — identifies active TLS versions (TLS 1.2 / TLS 1.3) and flags deprecated protocol configurations.
- **HTTP Security Header Audit** — verifies presence and configuration of `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, and `Referrer-Policy`.
- **CI/CD Friendly** — supports `--json` output and configurable expiration warning thresholds (`--warn-days`) for automated monitoring pipelines.

## Installation

```bash
git clone https://github.com
cd tls-beacon
chmod +x beacon.py
```

## Usage

Run a standard audit against a single domain:

```bash
python3 beacon.py example.com
```

Check a custom port and fail if the certificate expires within 14 days:

```bash
python3 beacon.py example.com --port 8443 --warn-days 14
```

Export structured results for automation or logging:

```bash
python3 beacon.py example.com --json
```

## Sample Output

```text
Target: example.com:443
--------------------------------------------------
[TLS] Protocol : TLSv1.3
[TLS] Cipher   : TLS_AES_256_GCM_SHA384
[CRT] Issuer   : DigiCert Global G2 TLS RSA SHA256 2020 CA1
[CRT] Expires  : 2027-03-15 (86 days remaining)
--------------------------------------------------
[HDR] Strict-Transport-Security : PRESENT
[HDR] Content-Security-Policy   : MISSING
[HDR] X-Frame-Options           : PRESENT
[HDR] X-Content-Type-Options    : PRESENT
--------------------------------------------------
Summary: 1 warning(s) found.
```

## Disclaimer

This tool is intended strictly for defensive diagnostics, infrastructure monitoring, and authorized security assessments on systems you own or have explicit permission to test.

## License

Released under the [MIT License](LICENSE).
