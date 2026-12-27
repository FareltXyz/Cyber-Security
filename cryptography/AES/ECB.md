# Serangan dan Risiko AES-ECB

> ECB mengenkripsi blok secara independen. Dengan key tetap, blok plaintext sama selalu menghasilkan blok ciphertext sama; pola berulang tetap terlihat. ECB tidak memberi autentikasi.

## Mekanisme

AES menerima blok 16 byte. ECB menghitung `C_i = AES_K(P_i)` untuk setiap blok. Karena pemetaan deterministik, pengamat dapat mendeteksi pengulangan blok tanpa mengetahui key. Padding menambah panjang yang dibutuhkan, tetapi tidak menghilangkan pola blok.

## Serangan yang umum dipelajari

**Pattern leakage.** Gambar atau format terstruktur dengan area berulang dapat memperlihatkan bentuk kasar setelah tiap blok dienkripsi terpisah. Ini kebocoran struktur, bukan pemulihan key AES.

**Cut-and-paste.** Bila aplikasi mengenkripsi field yang dapat dikontrol pengguna dan memakai ECB tanpa integritas, penyerang bisa mengatur alignment lalu menyalin blok ciphertext valid ke posisi lain. Dampaknya bergantung pada parser dan format aplikasi. Oracle yang menambahkan suffix rahasia juga dapat membuka byte demi byte melalui tebakan blok, jika key konstan dan input cukup terkontrol.

## Analisis di lab

Gunakan data sintetis. Enkripsi dua plaintext dengan blok identik memakai key tetap lalu bandingkan ciphertext per blok. Untuk aplikasi toy, periksa apakah input dapat mengendalikan alignment dan apakah hasil decrypt dipercaya tanpa autentikasi. Jangan menguji layanan tanpa izin.

```python
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad

key = b"0123456789abcdef"
cipher = AES.new(key, AES.MODE_ECB)
block = b"A" * 16
c1 = cipher.encrypt(pad(block + b"left", 16))
c2 = cipher.encrypt(pad(block + b"right", 16))
print(c1[:16] == c2[:16])
```

Dengan PyCryptodome (`python -m pip install pycryptodome`), output `True` memperlihatkan bahwa blok pertama yang sama menghasilkan ciphertext identik. Ini demonstrasi kebocoran pola, bukan serangan pemulihan key.

## Implementasi AES-ECB dengan Python

Instal dependency dengan `python -m pip install cryptography`. ECB memerlukan plaintext kelipatan 16 byte; contoh memakai satu blok utuh dan key 128-bit. Jalankan hanya untuk memahami format ciphertext, bukan untuk enkripsi aplikasi.

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

key = b"0123456789abcdef"
plaintext = b"A" * 16
cipher = Cipher(algorithms.AES(key), modes.ECB())
encryptor = cipher.encryptor()
ciphertext = encryptor.update(plaintext) + encryptor.finalize()
decryptor = cipher.decryptor()
recovered = decryptor.update(ciphertext) + decryptor.finalize()
print(len(ciphertext), recovered)
```

Output panjang ciphertext `16` dan plaintext `b'AAAAAAAAAAAAAAAA'`. Tidak ada IV; plaintext berulang menghasilkan blok ciphertext berulang. Library tidak menambahkan padding otomatis.

## Mitigasi

Hindari ECB untuk pesan umum. Gunakan AEAD seperti AES-GCM dengan pengelolaan nonce yang benar, atau mode lain yang diwajibkan protokol. Jangan menganggap padding atau format encoding menambah integritas.

## Referensi

- [NIST SP 800-38A](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38a.pdf) — NIST, 2001; diperiksa 26 Desember 2026.
- [Cryptopals Set 2](https://cryptopals.com/sets/2) — NCC Group, tantangan edukasi ECB; diperiksa 26 Desember 2026.
- [Cryptography symmetric encryption](https://cryptography.io/en/stable/hazmat/primitives/symmetric-encryption/) — dokumentasi `cryptography`; API cipher/mode diperiksa 26 Desember 2026.
