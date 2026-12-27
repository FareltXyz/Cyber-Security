# Serangan dan Risiko AES-CTR

> CTR mengubah AES menjadi stream cipher dengan mengenkripsi counter block. Keamanan confidentiality runtuh bila input counter block dipakai ulang di bawah key yang sama; mode ini tidak memberi integritas.

## Cara kerja

`S_i = AES_K(Nonce || Counter_i)` dan `C_i = P_i XOR S_i`. Counter harus bertambah tanpa wrap dan seluruh input block AES (nonce/counter construction) harus unik dalam lingkup satu key. Nonce biasanya disimpan bersama ciphertext dan tidak harus rahasia.

## Keystream reuse

Jika counter blocks berulang, ciphertext menggunakan stream `S` yang sama. Maka `C1 XOR C2 = P1 XOR P2`. Jika satu plaintext diketahui, bagian plaintext kedua dapat dihitung di posisi tersebut. Untuk protokol banyak pesan, counter harus dikelola secara global per key atau dibangun dengan partitioning yang mencegah tabrakan.

## Bit flipping

Karena `C=P XOR S`, perubahan delta pada ciphertext menghasilkan perubahan delta yang sama pada plaintext: `C' = C XOR delta`, maka `P' = P XOR delta`. Ini tidak memerlukan key dan menunjukkan mengapa CTR harus dipasangkan dengan autentikasi.

## Mitigasi

Gunakan AEAD yang menangani encryption dan tag bersama, kelola nonce/counter unik, dan tolak counter wrap. Untuk mengaudit sistem berizin, periksa konstruksi nonce, restart/recovery state, concurrency, dan key rotation.

## Implementasi AES-CTR dengan Python

Pada API `cryptography`, nilai `nonce` CTR harus satu block AES penuh (16 byte); dokumentasikan pembagian nonce/counter jika sistem membuat counter block sendiri. Instal `cryptography` dengan `python -m pip install cryptography`.

```python
import os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

key = b"0123456789abcdef"
counter_block = os.urandom(16)
message = b"data CTR bebas panjang"
encryptor = Cipher(algorithms.AES(key), modes.CTR(counter_block)).encryptor()
ciphertext = encryptor.update(message) + encryptor.finalize()
decryptor = Cipher(algorithms.AES(key), modes.CTR(counter_block)).decryptor()
recovered = decryptor.update(ciphertext) + decryptor.finalize()
print(recovered)
```

Output `b'data CTR bebas panjang'`. Random full-block input ini cocok untuk contoh satu pesan, tetapi aplikasi ber-volume tinggi harus merancang uniqueness dengan batas collision dan pengelolaan key yang sesuai.

## Referensi

- [NIST SP 800-38A](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38a.pdf) — NIST, 2001; CTR; diperiksa 26 Desember 2026.
- [NIST IR 8459](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8459.pdf) — NIST, September 2024; malleability dan reuse; diperiksa 26 Desember 2026.
- [Cryptography symmetric encryption](https://cryptography.io/en/stable/hazmat/primitives/symmetric-encryption/) — dokumentasi `cryptography`; CTR API; diperiksa 26 Desember 2026.
