# Serangan dan Risiko AES-CFB

> CFB memakai block cipher sebagai generator feedback stream. Ia menghindari padding blok pada data, tetapi mode CFB standar hanya menyediakan confidentiality dan tetap malleable.

## Cara kerja

Pada CFB dengan segment size `s`, block cipher mengenkripsi IV/state sebelumnya; bagian teratas hasilnya di-XOR dengan segment plaintext menjadi ciphertext, lalu ciphertext menjadi feedback. AES-CFB dapat memakai segment 1, 8, atau 128 bit sesuai definisi/API. Parameter segment dan konvensi API harus sama pada kedua sisi.

## Dampak manipulasi

Bit yang diubah pada ciphertext membalik bit terkait di plaintext segment saat ini, lalu menyebabkan korupsi pada segmen selanjutnya ketika ciphertext yang diubah masuk ke state feedback. Hasilnya menunjukkan error propagation, bukan jaminan integrity. IV yang dipakai ulang atau dapat diprediksi juga merusak confidentiality; detail bergantung pada segment size dan pola pesan.

## Analisis dan mitigasi

Pada implementasi lab, periksa apakah ciphertext dapat dimodifikasi tanpa terdeteksi dan apakah IV dihasilkan sesuai ketentuan. Jangan gunakan CFB sendirian untuk data yang dapat dimanipulasi. Gunakan AEAD, atau protokol Encrypt-then-MAC dengan encoding dan urutan verifikasi yang benar.

## Implementasi AES-CFB dengan Python

Contoh menggunakan CFB standar full-block, key 128-bit, dan IV acak 16 byte. Instal `cryptography` dengan `python -m pip install cryptography`. CFB tidak memerlukan padding, tetapi tetap tidak memberi autentikasi.

```python
import os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

key = b"0123456789abcdef"
iv = os.urandom(16)
message = b"data CFB tanpa padding"
encryptor = Cipher(algorithms.AES(key), modes.CFB(iv)).encryptor()
ciphertext = encryptor.update(message) + encryptor.finalize()
decryptor = Cipher(algorithms.AES(key), modes.CFB(iv)).decryptor()
recovered = decryptor.update(ciphertext) + decryptor.finalize()
print(recovered)
```

Output `b'data CFB tanpa padding'`. Bila dua ujung memakai CFB8, API-nya `modes.CFB8(iv)`; jangan menyamakan CFB8 dengan CFB full-block saat interoperasi.

## Referensi

- [NIST SP 800-38A](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38a.pdf) — NIST, 2001; definisi CFB dan confidentiality; diperiksa 26 Desember 2026.
- [NIST IR 8459](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8459.pdf) — NIST, September 2024; integritas dan IV CFB; diperiksa 26 Desember 2026.
- [Cryptography symmetric encryption](https://cryptography.io/en/stable/hazmat/primitives/symmetric-encryption/) — dokumentasi `cryptography`; CFB API; diperiksa 26 Desember 2026.
