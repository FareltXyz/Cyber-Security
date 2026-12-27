# Elliptic Curve Cryptography

| Materi | Fokus |
| --- | --- |
| [Smart's attack](Smart%27s%20Attack.md) | ECDLP pada kurva anomalous `#E(F_p)=p`, p-adic lifting, pemilihan parameter |

Smart's attack hanya berlaku pada kelas kurva khusus. Gunakan parameter kurva dari standar seperti [NIST SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final). Materi ECDSA dan nonce ada di [folder DSA](../DSA/README.md), sebab nonce reuse adalah cacat signature generation yang berbeda dari kelemahan kurva.
