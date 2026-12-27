# AES dan Mode Operasi

AES adalah block cipher 128-bit; mode menentukan cara memproses pesan yang lebih panjang. Catatan overview dan serangan tiap mode dipisah agar syarat nonce, IV, serta dampak modifikasi tidak tercampur.

## Urutan belajar

| Materi | Fokus |
| --- | --- |
| [Overview mode AES](AES%20Modes%20Overview.md) | block cipher, mode, nonce, AEAD, API AES-GCM |
| [ECB](ECB.md) | pola blok dan cut-and-paste |
| [CBC](CBC.md) | IV, bit flipping, padding oracle |
| [CFB](CFB.md) | IV dan malleability pada feedback |
| [OFB](OFB.md) | reuse IV, keystream, bit flipping |
| [CTR](CTR.md) | reuse nonce/counter dan XOR plaintext |
| [GCM](GCM.md) | AEAD, tag, kegagalan nonce reuse |

SP 800-38A mencakup ECB/CBC/CFB/OFB/CTR sebagai mode confidentiality; SP 800-38D menetapkan GCM sebagai AEAD. Mode yang hanya memberi confidentiality tidak mengautentikasi ciphertext.[NIST SP 800-38A](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38a.pdf) [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)
