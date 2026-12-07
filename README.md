# PKI Certificate Validation Lab

A defensive cybersecurity project that evaluates five fictional TLS certificate chains. It checks DNS identity, validity dates, signature chains, trusted root fingerprints, and certificate revocation lists (CRLs).

| Case | Decision | Finding |
| --- | --- | --- |
| T1 | Accept | The requested hostname, certificate dates, trusted chain, and revocation checks all pass. |
| T2 | Reject | The requested mail hostname is absent from the leaf certificate's SAN. |
| T3 | Reject | The leaf certificate has expired. |
| T4 | Reject | The root name matches the trusted root, but its fingerprint differs. The CRL cannot be verified with the presented issuer key. |
| T5 | Reject | The issuer's CRL lists the leaf certificate's serial number. |

## Files

- [Completed notebook](PKI_Certificates_Lab.ipynb) with the certificate evidence, diagrams, validation matrix, reference checks, and model review.
- [Worksheet](WORKSHEET.md) ([Word download](PKI-Worksheet.docx)) with findings from the same run as the notebook.

## Reproduce

Open the notebook in Jupyter or Google Colab. The notebook generates synthetic certificates and a signed CRL. Run the setup cells for the optional local model review. Certificate fingerprints, serial numbers, and dates change when you regenerate the certificate set. The saved worksheet and notebook outputs correspond to a single run.

The lab models specific validation checks on synthetic data. Production TLS validation should use the platform's supported TLS and certificate-validation libraries.
