# Cryptographic Timestamp Proof — paper_single-signal-stochastic-clock-bounds (v4)

This document certifies the exact cryptographic SHA-256 fingerprint(s) of the artifact(s) listed below
at the stated UTC time(s), using zero-trust, independently verifiable third-party timestamping protocols.
Only 32-byte SHA-256 hashes left the author's workstation to obtain these proofs.

## Timestamp Status at a Glance
- **Certified Artifact / Version:** `paper_single-signal-stochastic-clock-bounds (v4)`
- **Proof Package Generated:** `2026-12-23 05:50:48 UTC`
- **Manifest (`SHA256SUMS.txt`) SHA-256:** `630ff0eb2468c29dafe60807ec9d4b278ae3ff4d7684eae07f7dbfbad9793c8d`
- **RFC 3161 Trusted Timestamp (Instant UTC):** **VERIFIED — 2026-12-23 05:50:47 UTC** (signed by DigiCert, serial `0xE6B2FE9E16A51FBEEF82BD384C7B0BE0`; verified locally with OpenSSL against system CA root bundle)
- **OpenTimestamps (Bitcoin Blockchain):** **Pending Bitcoin confirmation — submitted 2026-12-23 05:50 UTC** (4 public Bitcoin calendar(s) committed; Bitcoin block inclusion typically completes in 1–2 hours; not yet Bitcoin-confirmed)

## Certified Files & Exact SHA-256 Fingerprints
| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `single_signal_stochastic_clock_bounds_v4.pdf` | 856,645 | `f04deac83730c5f33e905210797f62bf2139419cbe513b9f77337b26c3892f0f` |
| `single_signal_stochastic_clock_bounds_v4_source.zip` | 33,391 | `cbc2842dacd54bdb230be3f83b1a634ae93f28788746837335f9662ccec2c06f` |

## Cryptographic Proof Files in This Folder
- **RFC 3161 (`.tsr`):** `SHA256SUMS.txt.tsr` certifies `SHA256SUMS.txt` (SHA-256 `630ff0eb2468c29dafe60807ec9d4b278ae3ff4d7684eae07f7dbfbad9793c8d`) at **`2026-12-23 05:50:47 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **RFC 3161 (`.tsr`):** `single_signal_stochastic_clock_bounds_v4.pdf.tsr` certifies `single_signal_stochastic_clock_bounds_v4.pdf` (SHA-256 `f04deac83730c5f33e905210797f62bf2139419cbe513b9f77337b26c3892f0f`) at **`2026-12-23 05:50:47 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **OpenTimestamps (`.ots`):** `SHA256SUMS.txt.ots` certifies `SHA256SUMS.txt` (SHA-256 `630ff0eb2468c29dafe60807ec9d4b278ae3ff4d7684eae07f7dbfbad9793c8d`) — **Pending Bitcoin confirmation — submitted 2026-12-23 05:50 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).
- **OpenTimestamps (`.ots`):** `single_signal_stochastic_clock_bounds_v4.pdf.ots` certifies `single_signal_stochastic_clock_bounds_v4.pdf` (SHA-256 `f04deac83730c5f33e905210797f62bf2139419cbe513b9f77337b26c3892f0f`) — **Pending Bitcoin confirmation — submitted 2026-12-23 05:50 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).

## Public Links & Third-Party Web Archives
- **Zenodo:** https://doi.org/10.5281/zenodo.25553533
- **GitHub:** https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds/tree/v4
- **Wayback Machine** (`https://doi.org/10.5281/zenodo.25553533`): `http_520` (Best-effort ping returned HTTP 520 (non-fatal))
- **Wayback Machine** (`https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds/tree/v4`): `http_520` (Best-effort ping returned HTTP 520 (non-fatal))
- **Software Heritage** (`https://github.com/david44hello/paper_single-signal-stochastic-clock-bounds`): `accepted` -> https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https%3A%2F%2Fgithub.com%2Fdavid44hello%2Fpaper_single-signal-stochastic-clock-bounds (Save request status: accepted)

## How Anyone Can Independently Verify This Proof

1. **Check that the artifact files match the signed manifest:**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verify the OpenTimestamps Bitcoin proof (no installation required):**
   - Drag and drop `SHA256SUMS.txt` and `SHA256SUMS.txt.ots` onto **https://opentimestamps.org**
   - Or drag and drop `single_signal_stochastic_clock_bounds_v4.pdf` and `single_signal_stochastic_clock_bounds_v4.pdf.ots` directly onto **https://opentimestamps.org**
   - Or from the command line (`opentimestamps-client`):
     ```bash
     ots verify SHA256SUMS.txt.ots
     ```
3. **Verify the instant RFC 3161 UTC timestamp with standard OpenSSL:**
   ```bash
   openssl ts -verify -in SHA256SUMS.txt.tsr -data SHA256SUMS.txt -CAfile /etc/ssl/certs/ca-certificates.crt
   openssl ts -reply -in SHA256SUMS.txt.tsr -text
   ```
