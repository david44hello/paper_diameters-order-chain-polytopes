# Cryptographic Timestamp Proof — paper_diameters-order-chain-polytopes (v3)

This document certifies the exact cryptographic SHA-256 fingerprint(s) of the artifact(s) listed below
at the stated UTC time(s), using zero-trust, independently verifiable third-party timestamping protocols.
Only 32-byte SHA-256 hashes left the author's workstation to obtain these proofs.

## Timestamp Status at a Glance
- **Certified Artifact / Version:** `paper_diameters-order-chain-polytopes (v3)`
- **Proof Package Generated:** `2026-12-26 00:15:29 UTC`
- **Manifest (`SHA256SUMS.txt`) SHA-256:** `363a62449786bf6dff4237a2c83946353e21855742040d7eab71578e831f412e`
- **RFC 3161 Trusted Timestamp (Instant UTC):** **VERIFIED — 2026-12-26 00:15:22 UTC** (signed by DigiCert, serial `0xD372AAAA247E48EF56D7714EC63A7A02`; verified locally with OpenSSL against system CA root bundle)
- **OpenTimestamps (Bitcoin Blockchain):** **Pending Bitcoin confirmation — submitted 2026-12-26 00:15 UTC** (3 public Bitcoin calendar(s) committed; Bitcoin block inclusion typically completes in 1–2 hours; not yet Bitcoin-confirmed)

## Certified Files & Exact SHA-256 Fingerprints
| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `Goel_order_chain_polytope_diameters_connected_poset.pdf` | 520,498 | `b60b1ea7fca924cdc54ed76e032f5c6461dcfb3096835bfea19977bf50a935ac` |
| `Goel_order_chain_polytope_diameters_connected_poset.tex` | 27,463 | `a286bee20c985b35a2978f86ea48fb754951e15bfa80d508f2a3527a9bbc6a19` |
| `Goel_order_chain_polytope_diameters_connected_poset_source.zip` | 26,936 | `1e7025bf023c60b91a7583d9e815be9db6b63968c41a62e7d5c2c813b9181042` |

## Cryptographic Proof Files in This Folder
- **RFC 3161 (`.tsr`):** `SHA256SUMS.txt.tsr` certifies `SHA256SUMS.txt` (SHA-256 `363a62449786bf6dff4237a2c83946353e21855742040d7eab71578e831f412e`) at **`2026-12-26 00:15:22 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **RFC 3161 (`.tsr`):** `Goel_order_chain_polytope_diameters_connected_poset.pdf.tsr` certifies `Goel_order_chain_polytope_diameters_connected_poset.pdf` (SHA-256 `b60b1ea7fca924cdc54ed76e032f5c6461dcfb3096835bfea19977bf50a935ac`) at **`2026-12-26 00:15:22 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **OpenTimestamps (`.ots`):** `SHA256SUMS.txt.ots` certifies `SHA256SUMS.txt` (SHA-256 `363a62449786bf6dff4237a2c83946353e21855742040d7eab71578e831f412e`) — **Pending Bitcoin confirmation — submitted 2026-12-26 00:15 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).
- **OpenTimestamps (`.ots`):** `Goel_order_chain_polytope_diameters_connected_poset.pdf.ots` certifies `Goel_order_chain_polytope_diameters_connected_poset.pdf` (SHA-256 `b60b1ea7fca924cdc54ed76e032f5c6461dcfb3096835bfea19977bf50a935ac`) — **Pending Bitcoin confirmation — submitted 2026-12-26 00:15 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).

## Public Links & Third-Party Web Archives
- **Zenodo:** https://doi.org/10.5281/zenodo.25643139
- **GitHub:** https://github.com/david44hello/paper_diameters-order-chain-polytopes/tree/v3
- **Wayback Machine** (`https://doi.org/10.5281/zenodo.25643139`): `unavailable` (Best-effort ping did not complete within 6s (TimeoutError: The read operation timed out))
- **Wayback Machine** (`https://github.com/david44hello/paper_diameters-order-chain-polytopes/tree/v3`): `unavailable` (Best-effort ping did not complete within 6s (TimeoutError: The read operation timed out))
- **Software Heritage** (`https://github.com/david44hello/paper_diameters-order-chain-polytopes`): `accepted` -> https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https%3A%2F%2Fgithub.com%2Fdavid44hello%2Fpaper_diameters-order-chain-polytopes (Save request status: accepted)

## How Anyone Can Independently Verify This Proof

1. **Check that the artifact files match the signed manifest:**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verify the OpenTimestamps Bitcoin proof (no installation required):**
   - Drag and drop `SHA256SUMS.txt` and `SHA256SUMS.txt.ots` onto **https://opentimestamps.org**
   - Or drag and drop `Goel_order_chain_polytope_diameters_connected_poset.pdf` and `Goel_order_chain_polytope_diameters_connected_poset.pdf.ots` directly onto **https://opentimestamps.org**
   - Or from the command line (`opentimestamps-client`):
     ```bash
     ots verify SHA256SUMS.txt.ots
     ```
3. **Verify the instant RFC 3161 UTC timestamp with standard OpenSSL:**
   ```bash
   openssl ts -verify -in SHA256SUMS.txt.tsr -data SHA256SUMS.txt -CAfile /etc/ssl/certs/ca-certificates.crt
   openssl ts -reply -in SHA256SUMS.txt.tsr -text
   ```
