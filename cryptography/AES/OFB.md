# Serangan dan Risiko AES-OFB

> OFB membentuk keystream dari block cipher dan IV. Keystream dapat dipakai untuk mengenkripsi pesan dengan panjang bebas, tetapi IV tidak boleh diulang dengan key yang sama dan mode tidak mengautentikasi data.

## Cara kerja

OFB membentuk `O_0 = IV`, `O_i = AES_K(O_(i-1))`, lalu `C_i = P_i XOR O_i`. Keystream tidak bergantung pada plaintext/ciphertext. Dekripsi meng-XOR ciphertext dengan keystream yang sama.

## Reuse IV dan malleability

Jika IV sama dipakai lagi dengan key yang sama, keystream berulang: `C1 XOR C2 = P1 XOR P2`. Ini membuka hubungan antar-plaintext. Mengubah ciphertext bit membalik bit plaintext yang sama; tanpa autentikasi penerima tidak dapat memastikan data asli. Kesalahan bit tidak membuktikan keutuhan.

## Mitigasi

Pastikan IV unik per key dan jangan pernah memakai keystream ulang. Tambahkan autentikasi standar sebelum menerima plaintext atau migrasikan ke AEAD. Hindari membangun MAC sendiri.

## Implementasi AES-OFB dengan Python

Contoh memakai `cryptography` (`python -m pip install cryptography`), key 128-bit, dan IV acak 16 byte. OFB adalah mode stream-like sehingga tidak memerlukan padding blok.

```python
import os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

key = b"0123456789abcdef"
iv = os.urandom(16)
message = b"data OFB bebas panjang"
encryptor = Cipher(algorithms.AES(key), modes.OFB(iv)).encryptor()
ciphertext = encryptor.update(message) + encryptor.finalize()
decryptor = Cipher(algorithms.AES(key), modes.OFB(iv)).decryptor()
recovered = decryptor.update(ciphertext) + decryptor.finalize()
print(recovered)
```

Output `b'data OFB bebas panjang'`. Simpan IV agar penerima dapat membentuk keystream yang sama, tetapi jangan mengulang pasangan key/IV.

## Referensi

- [NIST SP 800-38A](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38a.pdf) — NIST, 2001; OFB; diperiksa 26 Desember 2026.
- [NIST IR 8459](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8459.pdf) — NIST, September 2024; confidentiality loss dan malleability; diperiksa 26 Desember 2026.
- [Cryptography symmetric encryption](https://cryptography.io/en/stable/hazmat/primitives/symmetric-encryption/) — dokumentasi `cryptography`; OFB API; diperiksa 26 Desember 2026.
