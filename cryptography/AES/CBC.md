# Serangan dan Risiko AES-CBC

> CBC menghubungkan setiap blok plaintext dengan ciphertext sebelumnya. Keamanan praktis memerlukan IV yang unpredictable untuk enkripsi dan autentikasi terpisah; padding oracle dapat muncul bila aplikasi membocorkan validitas padding.

## Cara kerja dan rumus

`C_0 = IV`; `C_i = AES_K(P_i XOR C_(i-1))`. Dekripsi: `P_i = AES^-1_K(C_i) XOR C_(i-1)`. AES-CBC memerlukan padding untuk panjang bukan kelipatan 16 byte. IV bukan rahasia, tetapi SP 800-38A mensyaratkan IV CBC tidak dapat diprediksi sebelum plaintext dienkripsi.

## Bit flipping

Mengubah bit pada `C_(i-1)` membalik bit yang sama pada `P_i`; blok plaintext sebelumnya menjadi rusak secara acak karena input AES berubah. Jika parser menerima perubahan itu tanpa MAC/tag, attacker dapat memanipulasi field terpilih. IV juga berperan sebagai ciphertext sebelumnya untuk blok pertama, sehingga integritas IV harus dilindungi.

## Padding oracle

Jika aplikasi memberi kanal berbeda untuk padding benar dan salah (pesan error, status, atau timing), oracle itu dapat membocorkan informasi tentang hasil AES dekripsi. Manipulasi blok sebelumnya memungkinkan byte plaintext ditemukan dari respons validasi padding berulang. Serangan memerlukan akses oracle dan target yang memproses ciphertext buatan; CBC sebagai primitive tidak otomatis membocorkan data jika pesan diautentikasi dengan benar.

## Pemeriksaan aman dan mitigasi

Di lab lokal, bandingkan respons untuk ciphertext toy yang rusak dan pastikan antarmuka tidak mengungkap kondisi padding. Periksa urutan verifikasi. Untuk skema Encrypt-then-MAC, verifikasi MAC sebelum decrypt/padding; utamakan migrasi ke AEAD. Samakan perilaku error dan timing, tetapi jangan menganggap penyamaan error saja cukup.

## Implementasi AES-CBC dengan Python

Contoh berikut memakai `cryptography`, AES-128, IV baru, dan PKCS#7. Instal dengan `python -m pip install cryptography`. CBC ini hanya enkripsi/dekripsi; kode tidak memasang MAC, jadi ciphertext produksi tidak terlindungi dari modifikasi.

```python
import os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.padding import PKCS7

key = b"0123456789abcdef"
iv = os.urandom(16)
message = b"contoh CBC untuk lab"
padder = PKCS7(128).padder()
padded = padder.update(message) + padder.finalize()
encryptor = Cipher(algorithms.AES(key), modes.CBC(iv)).encryptor()
ciphertext = encryptor.update(padded) + encryptor.finalize()
decryptor = Cipher(algorithms.AES(key), modes.CBC(iv)).decryptor()
padded_result = decryptor.update(ciphertext) + decryptor.finalize()
unpadder = PKCS7(128).unpadder()
recovered = unpadder.update(padded_result) + unpadder.finalize()
print(recovered)
```

Output `b'contoh CBC untuk lab'`. Kirim/simpan IV bersama ciphertext (IV bukan rahasia), tetapi buat IV baru untuk tiap enkripsi dengan key yang sama.

## Referensi

- [NIST SP 800-38A](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38a.pdf) — NIST, 2001; diperiksa 26 Desember 2026.
- [NIST IR 8459](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8459.pdf) — NIST, September 2024; bit flipping/malleability dan IV; diperiksa 26 Desember 2026.
- [Cryptopals Set 3](https://cryptopals.com/sets/3) — NCC Group, tantangan padding oracle untuk lab; diperiksa 26 Desember 2026.
- [Cryptography symmetric encryption](https://cryptography.io/en/stable/hazmat/primitives/symmetric-encryption/) — dokumentasi `cryptography`; CBC dan padding; diperiksa 26 Desember 2026.
