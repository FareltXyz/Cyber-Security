# Hash: Length Extension dan HMAC

> Length extension memanfaatkan struktur iteratif hash tertentu ketika digest dipakai sebagai authenticator dengan konstruksi keliru `Hash(secret || message)`. HMAC dirancang untuk autentikasi keyed yang aman terhadap masalah tersebut.

## Pengertian Dasar

Cryptographic hash menerima input berukuran bebas dan menghasilkan digest berukuran tetap. Hash biasa tidak memiliki key dan tidak membuktikan siapa yang membuat pesan. Untuk autentikasi pesan dengan secret key, gunakan MAC (Message Authentication Code), misalnya HMAC, bukan menempelkan secret ke input hash secara manual.

SHA-256 memproses pesan dalam blok internal dan mempertahankan chaining state. SHA-1 dan SHA-256 memakai konstruksi Merkle–Damgård; hasil digest mengekspos state akhir yang dapat menjadi state awal untuk melanjutkan pemrosesan blok berikutnya. SHA-3 memakai konstruksi sponge yang berbeda dan tidak memiliki length extension klasik ini.[NIST Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)

## Mekanisme Length Extension


Misalkan server menghitung `tag = SHA256(secret || message)`. Penyerang melihat `message` dan `tag`, serta menebak panjang secret. Digest memberi representasi state akhir setelah hash memproses `secret || message || padding`. Penyerang dapat menambahkan suffix `extra` dengan melanjutkan kompresi dari state itu, menghasilkan digest yang valid untuk pesan diperluas:

```text
message || glue_padding(secret || message) || extra
```

Server yang menghitung ulang `SHA256(secret || pesan_diperluas)` akan memproses blok yang sama, sehingga tag cocok. `glue_padding` adalah padding internal hash, bukan byte yang bisa dihilangkan dari pesan yang dikirim. Serangan mensyaratkan fungsi hash yang rentan, format autentikasi yang keliru, panjang prefix secret yang diketahui/tertebak, dan validator yang menerima representasi pesan yang diperluas.

## Model Padding SHA-256

SHA-256 menambahkan bit `1`, lalu bit `0`, lalu panjang pesan asli 64-bit big-endian hingga total panjang kelipatan 512 bit. Padding untuk panjang tertentu bergantung pada panjang prefix secret yang tidak diketahui. Fungsi Python berikut hanya menghitung bentuk padding untuk memahami encoding, bukan menjalankan serangan atau mengimplementasikan SHA-256.

```python
def sha256_glue_padding(message_length_bytes):
    bit_length = message_length_bytes * 8
    zero_count = (56 - (message_length_bytes + 1) % 64) % 64
    return b"\x80" + b"\x00" * zero_count + bit_length.to_bytes(8, "big")

padding = sha256_glue_padding(23)
print(len(padding), padding.hex())
```

Output memiliki 41 byte padding: satu byte `80`, 32 byte nol, dan delapan byte encoding panjang `23*8=184` bit. Nilai 23 adalah panjang total byte yang telah di-hash, misalnya panjang secret ditambah message; angka ini hanya ilustrasi. Pada serangan, panjang prefix perlu diperkirakan dan kandidat diuji pada sistem lab.

## Perbedaan Hash dan MAC

| Konstruksi | Keyed? | Autentikasi aman? | Catatan |
| --- | --- | --- | --- |
| `SHA256(message)` | Tidak | Tidak | Integritas hanya jika digest disampaikan melalui kanal tepercaya |
| `SHA256(secret || message)` | Ya secara ad hoc | Tidak disarankan | Rentan length extension pada Merkle–Damgård hash |
| `HMAC-SHA256(key, message)` | Ya | Ya, bila key dan parameter dikelola benar | Konstruksi MAC standar |
| `SHA3-256(secret || message)` | Ad hoc | Jangan gunakan sebagai MAC custom | Tidak memiliki length extension klasik, tetapi desain MAC tetap sebaiknya standar |

HMAC memakai inner dan outer keyed hash dengan key yang diproses terhadap `ipad` dan `opad`. Struktur dua lapis ini tidak mengekspos state yang dapat dipakai untuk memperpanjang pesan dengan cara length extension klasik. RFC 2104 mendefinisikan HMAC sebagai konstruksi MAC berbasis hash dan secret key.[RFC 2104](https://www.rfc-editor.org/rfc/rfc2104.html)

## Implementasi HMAC di Python

```python
import hmac
import hashlib

key = b"lab-only-key"
message = b"role=user"
tag = hmac.new(key, message, hashlib.sha256).digest()
candidate = b"role=user"
valid = hmac.compare_digest(tag, hmac.new(key, candidate, hashlib.sha256).digest())
print(valid)
```

Output `True`. `hmac.new` membentuk HMAC-SHA-256 dan `compare_digest` membandingkan tag dengan cara yang dirancang menghindari kebocoran timing sederhana. Pada aplikasi, lakukan parsing dan verifikasi sesuai format protokol, gunakan key acak yang dikelola aman, serta jangan menerima perubahan pesan sebelum autentikasi berhasil.

## Analisis dan Troubleshooting

Length extension bukan collision attack: penyerang tidak mencari dua input dengan digest sama. Serangan juga tidak memulihkan secret; ia memanfaatkan kemampuan melanjutkan hash dari state digest. Jika eksperimen gagal, periksa panjang secret yang dicoba, encoding byte vs teks, penempatan glue padding, framing pesan, pemisah field, dan apakah server benar-benar memakai `Hash(secret || message)`.

SHA-256 tidak otomatis rentan dalam semua penggunaan. Pemakaian SHA-256 biasa untuk digest file atau bagian dari HMAC tidak berarti endpoint dapat dipalsukan. Sebaliknya, mengganti SHA-256 dengan hash lain pada konstruksi keyed ad hoc bukan strategi desain yang tepat.

## Mitigasi

Ganti `Hash(secret || message)` dengan HMAC dari library standar, atau gunakan AEAD bila pesan juga perlu dienkripsi. Gunakan key berbeda sesuai tujuan, verifikasi tag sebelum memproses data, ikat seluruh field relevan dalam format canonical yang tidak ambigu, dan jangan membandingkan tag dengan operasi yang mudah terkena timing side-channel. Bila skema lama sudah dipakai, migrasikan format dan invalidasi tag/session lama sesuai mekanisme aplikasi.

## Kesimpulan

Length extension mengubah digest Merkle–Damgård menjadi titik awal komputasi lanjutan. Kesalahan utamanya adalah memperlakukan hash tak berkunci sebagai MAC. HMAC menyediakan konstruksi autentikasi yang tepat dan tersedia langsung di standard library Python.

## Referensi

- [FIPS 180-4, Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST, Agustus 2015; laman diperiksa 26 Desember 2026.
- [RFC 2104, HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104.html) — IETF, Februari 1997; diakses 26 Desember 2026.
- [NIST Hash Functions](https://csrc.nist.gov/projects/hash-functions) — NIST; halaman proyek diperiksa 26 Desember 2026.
