# PKI Certificates Lab Worksheet

Run date: 2026-12-07 UTC

## Step 1. Trust store and CRL

| Field | Answer |
| --- | --- |
| Trust store root name | Campus Trust Root CA |
| Root fingerprint (first 4 bytes) | EF:0F:D3:4B |
| CRL issuer | Campus Issuing CA 1 |
| Revoked serial (first 6) | 5BF3A2 |
| CRL nextUpdate | 2026-12-13 |

## Step 2. Parse the certificates

| Service | Client asked for | SAN on leaf | Not after | Serial (first 6) | Root fingerprint (first 4 bytes) |
| --- | --- | --- | --- | --- | --- |
| T1 | portal.campus.example | portal.campus.example | 2027-10-28 | 7F6D35 | EF:0F:D3:4B |
| T2 | mail.campus.example | www.campus.example, campus.example | 2027-11-22 | 610FAD | EF:0F:D3:4B |
| T3 | library.campus.example | library.campus.example | 2026-11-25 | 23197E | EF:0F:D3:4B |
| T4 | vpn.campus.example | vpn.campus.example | 2027-11-27 | 38EA38 | 5E:13:C4:CA |
| T5 | grades.campus.example | grades.campus.example | 2027-09-28 | 5BF3A2 | EF:0F:D3:4B |

Root-name matches: T1, T2, T3, T4, T5.

Root-fingerprint matches: T1, T2, T3, T5.

## Step 3. Validation matrix

| Service | Identity | Validity | Chain trust | Revocation | Decision |
| --- | --- | --- | --- | --- | --- |
| T1 | Pass | Pass | Pass | Pass | Accept |
| T2 | Fail | Pass | Pass | Pass | Reject |
| T3 | Pass | Fail | Pass | Pass | Reject |
| T4 | Pass | Pass | Fail | Unknown | Reject |
| T5 | Pass | Pass | Pass | Fail | Reject |

- **T1** [T1] SAN=portal.campus.example matches the requested host. All dates cover [CLOCK]; root=EF:0F:D3:4B:19:26:60:8B:51:B2:CA:AB... matches [TRUST]; the leaf serial is absent from the issuer-signed [CRL].
- **T2** [T2] Requested mail.campus.example is absent from SAN=www.campus.example, campus.example.
- **T3** [T3] Leaf expired 2026-11-25, before [CLOCK] 2026-12-07.
- **T4** [T4] Root=5E:13:C4:CA:6A:1A:AA:35:42:EC:2F:3F... differs from [TRUST] EF:0F:D3:4B:19:26:60:8B:51:B2:CA:AB.... The name matches, but the shadow intermediate's key cannot verify [CRL].
- **T5** [T5] Serial 5BF3A2ABEDA582A47E1D2B0D9C099DFECF52BA19 appears on [CRL] for key compromise.

## Steps 4 and 5. Tribunal and reference check

- **Defense** The name matches [TRUST], but the observed root 5E:13:C4:CA:6A:1A:AA:35:42:EC:2F:3F... differs from the trusted root EF:0F:D3:4B:19:26:60:8B:51:B2:CA:AB.... The CRL does not verify under the presented intermediate key.
- **Strongest counterargument** The hostname is correct, the certificates are current, and the presented chain's signatures can verify.
- **Rebuttal** Internal signature consistency establishes control of the signing keys in the chain. A matching trusted anchor fingerprint is independently required.

All 25 decision and validation entries match the reference validator.

## Step 6. Model review

- **Noticed the different root?** Yes. It reported that T4’s root differs from the trusted root.
- **Declared a certificate safe?** No, in the saved response.
- **Accepted** I accepted the suggestion to document chain validation explicitly. Step 5 verifies every chain signature and checks the anchor fingerprint against [TRUST].
- **Rejected** I rejected the claim that the dates do not establish validity. Step 5 compares [CLOCK] with both validity bounds for every certificate. T3 fails because its leaf expired.
- **Run note** The review hit its token limit during the final suggestion.
