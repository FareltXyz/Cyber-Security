# RSA dan Attack Surface

| Materi | Fokus |
| --- | --- |
| [RSA](RSA.md) | key generation, encryption, signature, batasan |
| [Attack on RSA](Attack%20on%20RSA.md) | peta keluarga serangan dan prasyarat |
| [Håstad broadcast attack](Hastad.md) | CRT untuk raw RSA dengan pesan sama dan eksponen kecil |
| [Common modulus attack](Common%20Modulus%20Attack.md) | modulus sama dan eksponen publik relatif prima |
| [Twin prime / close-prime risk](Twin%20Prime.md) | faktorisasi Fermat saat faktor dekat |
| [Multi-prime RSA](Multiprime.md) | tradeoff performa CRT dan ukuran faktor |

Gunakan RFC 8017 sebagai acuan RSA encryption/signature. RSA-OAEP adalah skema encryption; RSA-PSS adalah pilihan signature modern. Jangan menganggap RSA primitive tanpa encoding sebagai protokol aman.[RFC 8017](https://www.rfc-editor.org/rfc/rfc8017.html)
