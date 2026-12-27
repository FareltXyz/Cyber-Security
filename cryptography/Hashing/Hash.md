# Cryptographic Hash

> Cryptographic hash memetakan data dengan panjang bebas menjadi digest berukuran tetap. Hash membantu mengenali perubahan data, tetapi hash biasa tidak membuktikan siapa pembuat data dan tidak menyembunyikan isi pesan.

## Konteks dan tujuan

Hash function dipakai untuk membuat ringkasan data yang konsisten, memeriksa integritas ketika digest tepercaya tersedia, membangun digital signatures, MAC, key derivation, dan struktur data seperti Merkle tree. Hasil hash disebut `digest` atau `hash value`. Input biasanya berupa bytes; teks harus dikodekan secara eksplisit, misalnya UTF-8.

SHA-256 memetakan pesan ke digest 256-bit (32 byte). Input satu bit berbeda diharapkan menghasilkan digest yang tidak dapat diprediksi dari digest sebelumnya; namun ini bukan jaminan tanpa collision. NIST membedakan collision resistance, preimage resistance, dan second-preimage resistance.[NIST Hash Functions](https://csrc.nist.gov/projects/hash-functions)

## Sifat keamanan

| Sifat | Pertanyaan yang dijawab | Target kerja generik untuk digest `n` bit |
| --- | --- | --- |
| Preimage resistance | Diberi digest `h`, seberapa sulit mencari `m` dengan `H(m)=h`? | sekitar `2^n` percobaan |
| Second-preimage resistance | Diberi `m1`, seberapa sulit mencari `m2 != m1` dengan digest sama? | sekitar `2^n` untuk hash ideal |
| Collision resistance | Seberapa sulit mencari pasangan bebas `m1 != m2` dengan digest sama? | sekitar `2^(n/2)` akibat birthday bound |

Ini model ideal dan bukan perkiraan langsung untuk tiap algoritma, panjang input, atau struktur. Collision tidak sama dengan preimage: menemukan dua input yang cocok tidak berarti dapat mengganti satu file tertentu dengan file yang dipilih.

## Keluarga algoritma dan pilihan

FIPS 180-4 mencakup SHA-1 dan SHA-2; FIPS 202 mendefinisikan SHA-3 berbasis sponge. SHA-1 tidak lagi cocok untuk kebutuhan collision resistance modern. Pilih SHA-256/SHA-384/SHA-512 atau SHA3 sesuai protokol. BLAKE2 juga tersedia pada banyak library, tetapi gunakan pilihan yang kompatibel dengan standar/protokol aplikasi.[NIST Hash Functions](https://csrc.nist.gov/projects/hash-functions)

Hash bersifat deterministik dan tidak memiliki secret key. Jangan menganggap `SHA256(secret || message)` sebagai MAC; gunakan [HMAC](Length%20Extension%20dan%20HMAC.md). Jangan gunakan SHA-256 biasa untuk password storage karena cepat; password memerlukan password hashing/KDF yang sengaja mahal dan salt unik, misalnya Argon2id, scrypt, atau PBKDF2 sesuai kebijakan aplikasi.

## Implementasi SHA-256 dengan Python

`hashlib` adalah standard library. `update()` dapat menerima potongan bytes berurutan sehingga data besar tidak perlu dimuat sekaligus.

```python
import hashlib

message = "halo kriptografi".encode("utf-8")
digest = hashlib.sha256(message).hexdigest()
print(len(digest), digest)
```

Output berisi panjang hex `64` dan digest SHA-256 untuk bytes UTF-8 tersebut. Hex string dua kali panjang digest karena setiap byte ditulis dengan dua digit hex.

## Menghitung hash file secara streaming

```python
import hashlib

hasher = hashlib.sha256()
with open("sample.bin", "rb") as file:
    while chunk := file.read(1024 * 1024):
        hasher.update(chunk)
print(hasher.hexdigest())
```

Kode membaca file lokal dalam potongan 1 MiB dan memperbarui state hash. Digest yang sama dengan manifest tepercaya menunjukkan bytes yang sama untuk algoritma itu; bila attacker dapat mengubah file sekaligus manifest, hash saja tidak membuktikan asal file. Gunakan signature atau kanal tepercaya untuk mengautentikasi manifest.

## Hash versus MAC, encryption, dan password hash

| Kebutuhan | Primitive yang tepat | Mengapa |
| --- | --- | --- |
| Fingerprint file | SHA-256/SHA-3 | Identifikasi perubahan bila nilai pembanding tepercaya |
| Integritas dengan secret bersama | HMAC/KMAC | Digest dikunci dengan secret dan diverifikasi dengan tag |
| Confidentiality | AEAD (AES-GCM, ChaCha20-Poly1305) | Hash tidak menyembunyikan data |
| Penyimpanan password | Argon2id/scrypt/PBKDF2 + salt | Hash cepat mudah dicoba massal; password KDF mengatur biaya |
| Signature publik | RSA-PSS, ECDSA, EdDSA sesuai protokol | Memerlukan private/public key, bukan sekadar digest |

## Collision dan aturan perbandingan

Jangan menyimpan password sebagai `SHA256(password)`; salt bukan pengganti password KDF. Jangan memakai hash untuk membandingkan secret MAC dengan operator `==` pada sistem yang membutuhkan resistance timing; pakai `hmac.compare_digest`. Jangan mengandalkan digest yang diterima dari kanal yang sama tidak tepercaya untuk menyatakan file aman.

## Kesimpulan

Hash memberi digest tetap dari bytes, dengan sifat keamanan yang berbeda: collision, preimage, dan second preimage. Hash berguna sebagai building block, tetapi autentikasi, encryption, dan password storage masing-masing membutuhkan primitive yang dirancang untuk tujuan itu.

## Referensi

- [NIST Hash Functions](https://csrc.nist.gov/projects/hash-functions) — NIST; algoritma hash dan sifat keamanan; diperiksa 26 Desember 2026.
- [FIPS 180-4, Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST, Agustus 2015; laman status diperiksa 26 Desember 2026.
- [FIPS 202, SHA-3 Standard](https://csrc.nist.gov/pubs/fips/202/final) — NIST, Agustus 2015; diperiksa 26 Desember 2026.
- [Python `hashlib`](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation; diperiksa 26 Desember 2026.
- [Python `hmac`](https://docs.python.org/3/library/hmac.html) — Python Software Foundation; perbandingan tag diperiksa 26 Desember 2026.
