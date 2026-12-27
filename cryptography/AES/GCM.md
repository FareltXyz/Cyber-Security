# Serangan dan Risiko AES-GCM

> GCM menggabungkan CTR dan autentikasi GHASH sehingga menjadi AEAD. Keunikan nonce per key adalah syarat keamanan kritis; reuse nonce dapat membocorkan relasi plaintext dan merusak autentikasi.

## Cara kerja

GCM mengenkripsi plaintext dengan counter mode dan menghitung authentication tag yang mengikat ciphertext, nonce, dan AAD. AAD tidak dienkripsi tetapi tag melindunginya. Decrypt harus memverifikasi tag sebelum aplikasi memakai plaintext.

## Serangan dari nonce reuse

Nonce sama dengan key sama mengulang counter stream, sehingga XOR dua ciphertext mengungkap XOR plaintext. Pada saat yang sama, reuse menciptakan relasi pada GHASH yang dapat memungkinkan pemulihan informasi autentikasi dan pemalsuan tag dalam kondisi serangan yang sesuai. Dampaknya bergantung pada jumlah pesan, panjangnya, tag length, dan oracle; jangan menganggap tag tetap aman karena ciphertext masih rahasia.

Nonce GCM umumnya 96 bit, dengan konstruksi langsung yang disukai spesifikasi. Random generation memiliki collision probability yang meningkat seiring jumlah pemakaian; sistem ber-throughput tinggi sebaiknya memakai nonce allocation yang dirancang dan dipersistenkan secara benar. Jangan pernah mengulang nonce karena restart atau restore state.

## Kesalahan implementasi

- Memakai nonce konstan atau mengulang nonce di bawah key sama.
- Memotong tag di luar parameter yang diperbolehkan protokol.
- Menggunakan plaintext hasil decrypt sebelum verifikasi berhasil.
- Tidak mengautentikasi metadata sensitif sebagai AAD.
- Menggunakan satu key lintas sistem yang masing-masing mengalokasikan nonce tanpa koordinasi.

## Mitigasi

Pakai API AEAD library. Tetapkan strategi nonce yang menjamin uniqueness lintas worker, restart, backup restore, dan perangkat; rotasi key bila state uniqueness tak dapat dijamin. Tangani kegagalan tag sebagai kegagalan total dan jangan bedakan oracle error secara informatif. RFC 8452 mendefinisikan AES-GCM-SIV sebagai varian nonce-misuse-resistant, tetapi tetap ikuti batasan dan protokolnya; ia bukan alasan untuk sengaja mengulang nonce.[RFC 8452](https://www.rfc-editor.org/rfc/rfc8452.html)

## Implementasi AES-GCM dengan Python

Gunakan class high-level `AESGCM` dari `cryptography` (`python -m pip install cryptography`). Nonce 12 byte dibuat sekali per pesan; AAD harus sama pada decrypt. Hasil `encrypt()` memuat ciphertext beserta tag. Jika tag salah, `decrypt()` melempar exception dan plaintext tidak boleh dipakai.

```python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = AESGCM.generate_key(bit_length=128)
aesgcm = AESGCM(key)
nonce = os.urandom(12)
aad = b"version=1"
message = b"pesan terenkripsi dan diautentikasi"
ciphertext_and_tag = aesgcm.encrypt(nonce, message, aad)
recovered = aesgcm.decrypt(nonce, ciphertext_and_tag, aad)
print(recovered)
```

Output `b'pesan terenkripsi dan diautentikasi'`. Nonce dapat disimpan di samping ciphertext; keunikannya di bawah key yang sama tetap wajib.

## Referensi

- [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) — NIST, 2007; GCM/GMAC; diperiksa 26 Desember 2026.
- [NIST IR 8459](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8459.pdf) — NIST, September 2024; karakteristik dan batas GCM; diperiksa 26 Desember 2026.
- [RFC 8452, AES-GCM-SIV](https://www.rfc-editor.org/rfc/rfc8452.html) — IETF, April 2019; diperiksa 26 Desember 2026.
- [Cryptography AEAD primitives](https://cryptography.io/en/stable/hazmat/primitives/aead/) — dokumentasi `cryptography`; AESGCM API; diperiksa 26 Desember 2026.
