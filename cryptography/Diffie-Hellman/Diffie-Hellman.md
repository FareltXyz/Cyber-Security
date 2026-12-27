# Diffie-Hellman

> Materi ini menjelaskan Diffie-Hellman (DH) dari dasar matematika sampai pertimbangan keamanan implementasi. Contoh Python memakai parameter mainan untuk belajar saja, bukan untuk melindungi data.

## Pengertian Dasar

Diffie-Hellman adalah metode *key agreement*, yaitu cara dua pihak membentuk nilai rahasia bersama melalui kanal komunikasi yang dapat diamati tanpa mengirim rahasia itu secara langsung. DH klasik bukan algoritma enkripsi pesan dan tidak dengan sendirinya membuktikan identitas pihak. Karena itu, pertukaran ini perlu menjadi bagian dari protokol yang juga menangani autentikasi, integritas, dan pemrosesan key.

NIST SP 800-56A Rev. 3 membahas skema key establishment berbasis discrete logarithm pada finite field dan elliptic curve, termasuk variasi DH dan persyaratan validasi serta pemrosesan material kunci. Laman NIST memberi catatan bahwa publikasi ini direncanakan untuk diperbarui.[NIST SP 800-56A Rev. 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final)

## Konsep dan Istilah Penting

Finite-field DH bekerja pada subgroup perkalian dalam finite field modulo bilangan prima `p`. Parameter domain standar mencakup `p`, `q`, dan `g`: `q` adalah orde subgroup dan membagi `p−1`, sementara `g` adalah generator subgroup. Pemilihan grup dan ukuran parameter berpengaruh langsung pada keamanan. NIST SP 800-56A Rev. 3 mensyaratkan key FFC yang dicakup rekomendasi tersebut berada pada subgroup siklik berorde prima `q`.[NIST SP 800-56A Rev. 3, bagian 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/nist.sp.800-56Ar3.pdf)

| Simbol | Arti |
| --- | --- |
| `p` | Bilangan prima yang menjadi modulus. |
| `q` | Orde subgroup pada domain parameters FFC. |
| `g` | Generator subgroup yang dipilih. |
| `a`, `b` | Private exponent Alice dan Bob. Keduanya dirahasiakan dan dibuat dengan randomness kriptografis. |
| `A`, `B` | Public value Alice dan Bob. |
| `s_A`, `s_B` | Shared secret yang dihitung Alice dan Bob secara independen. |

*Modulus* menentukan sisa pembagian; contohnya \(25 \bmod 23 = 2\). Generator menghasilkan elemen subgroup melalui perpangkatan modular. Pada demonstrasi di bawah `p=23`, `g=5` memiliki orde 22 modulo 23. Grup ini dipakai karena hitungannya kecil, bukan sebagai parameter aman.

## Cara Kerja

Alice dan Bob menyepakati domain parameters publik. Alice memilih private exponent `a`, Bob memilih `b`; masing-masing menghitung public value lalu mengirimkannya. Alice menggabungkan `B` dengan `a`, sedangkan Bob menggabungkan `A` dengan `b`. Keduanya mendapat hasil yang sama karena operasi berlangsung pada grup yang sama.

```mermaid
sequenceDiagram
    participant Alice
    participant Bob

    Note over Alice,Bob: Domain parameters digunakan bersama (p, g)

    Alice->>Alice: Pilih private key a
    Alice->>Alice: Hitung A = g^a mod p

    Bob->>Bob: Pilih private key b
    Bob->>Bob: Hitung B = g^b mod p

    Alice->>Bob: Kirim public key A
    Bob->>Alice: Kirim public key B

    Alice->>Alice: Hitung shared secret s_A = B^a mod p
    Bob->>Bob: Hitung shared secret s_B = A^b mod p

    Note over Alice,Bob: Kedua shared secret bernilai sama (s_A = s_B)
```

Pengamat pasif mengetahui parameter dan public value, tetapi seharusnya tidak dapat memperoleh private exponent atau shared secret secara praktis jika parameter benar. Keamanan berhubungan dengan Discrete Logarithm Problem (DLP), yaitu mencari exponent dari nilai hasil perpangkatan, dan Computational Diffie-Hellman Problem (CDH), yaitu menghitung shared secret dari public values.

## Rumus dan Perhitungan Modular

Public value Alice dan Bob masing-masing dihitung sebagai:

$$A = g^a \bmod p$$

```python
p, g, a = 23, 5, 6
A = pow(g, a, p)
print(A)
```

`pow(g, a, p)` menghitung \(g^a \bmod p\) tanpa membentuk pangkat besar lebih dulu. Hasil demonstrasi adalah `8`.

$$B = g^b \bmod p$$

```python
p, g, b = 23, 5, 15
B = pow(g, b, p)
print(B)
```

Kode menghitung public value Bob dan menghasilkan `19`. Private exponent `b` tetap rahasia.

Alice dan Bob menghitung shared secret dengan public value pihak lain:

$$s_A = B^a \bmod p$$

```python
p, B, a = 23, 19, 6
s_A = pow(B, a, p)
print(s_A)
```

Alice memakai `B` dan private exponent `a`; hasilnya `2`.

$$s_B = A^b \bmod p$$

```python
p, A, b = 23, 8, 15
s_B = pow(A, b, p)
print(s_B)
```

Bob memakai `A` dan private exponent `b`; hasilnya juga `2`.

Kesetaraan hasil dapat diturunkan sebagai \(s_A=(g^b)^a \bmod p = g^{ab} \bmod p\) dan \(s_B=(g^a)^b \bmod p = g^{ab} \bmod p\). Maka \(s_A=s_B\).

Contoh pemeriksaan dua sisi yang dapat dijalankan mandiri:

```python
p, g, a, b = 23, 5, 6, 15
A = pow(g, a, p)
B = pow(g, b, p)
s_A = pow(B, a, p)
s_B = pow(A, b, p)
print(A, B, s_A, s_B, s_A == s_B)
```

Output `8 19 2 2 True` menunjukkan public value dan kesamaan hasil pada parameter mainan.

### Perhitungan Manual

Dengan \(p=23\), \(g=5\), \(a=6\), dan \(b=15\), Alice memperoleh:

$$A = 5^6 \bmod 23 = 15625 \bmod 23 = 8$$

Bob memperoleh \(B=5^{15} \bmod 23=19\). Alice lalu menghitung \(s_A=19^6 \bmod 23=2\), sementara Bob menghitung \(s_B=8^{15} \bmod 23=2\). Jadi keduanya mempunyai shared secret yang sama. Angka kecil ini memudahkan perhitungan manual dan tidak memberi gambaran keamanan parameter produksi.

## Mencari Private Exponent pada Parameter Mainan

Mencari private exponent dari public value berarti mencari `x` yang memenuhi \(g^x \bmod p=A\). Ini adalah pencarian discrete logarithm. Pada parameter kecil, pencarian kandidat langsung bisa berhasil:

```python
p, g, A = 23, 5, 8
a_found = next((x for x in range(2, 22) if pow(g, x, p) == A), None)
print(a_found)
```

Hasil `6` diverifikasi karena `pow(5, 6, 23)` sama dengan `A`. Brute force ini hanya untuk parameter kecil; contoh tidak mengukur keamanan grup atau metode serangan pada ukuran nyata.

## Implementasi Terpadu untuk Lab Lokal

Script berikut memakai Python 3 dan standard library. Ini tambahan yang menghubungkan pertukaran, pemeriksaan hasil, serta pencarian exponent. Contoh pendek per rumus di bagian sebelumnya tetap menjadi cara utama melihat tiap operasi secara terpisah.

```python
from typing import Optional


def public_value(p: int, g: int, private_exponent: int) -> int:
    if p <= 2 or not (1 < g < p):
        raise ValueError("Gunakan p > 2 dan 1 < g < p.")
    if not (1 < private_exponent < p - 1):
        raise ValueError("Private exponent harus berada pada rentang 2 sampai p-2.")
    return pow(g, private_exponent, p)


def shared_secret(p: int, peer_public: int, private_exponent: int) -> int:
    if p <= 2 or not (1 < peer_public < p - 1):
        raise ValueError("Public value peer di luar rentang demonstrasi.")
    if not (1 < private_exponent < p - 1):
        raise ValueError("Private exponent harus berada pada rentang 2 sampai p-2.")
    return pow(peer_public, private_exponent, p)


def find_private_exponent(
    p: int, g: int, target_public: int, search_limit: int
) -> Optional[int]:
    if p <= 2 or not (1 < g < p):
        raise ValueError("Gunakan p > 2 dan 1 < g < p.")
    if not (1 < target_public < p - 1):
        raise ValueError("Target public value di luar rentang demonstrasi.")
    if search_limit < 2:
        raise ValueError("search_limit harus minimal 2.")

    for candidate in range(2, search_limit + 1):
        if pow(g, candidate, p) == target_public:
            return candidate
    return None


p, g = 23, 5  # Parameter mainan saja
alice_private, bob_private = 6, 15
alice_public = public_value(p, g, alice_private)
bob_public = public_value(p, g, bob_private)
alice_secret = shared_secret(p, bob_public, alice_private)
bob_secret = shared_secret(p, alice_public, bob_private)

print(f"Alice public value: {alice_public}")
print(f"Bob public value: {bob_public}")
print(f"Alice shared secret: {alice_secret}")
print(f"Bob shared secret: {bob_secret}")
print(f"Shared secret cocok: {alice_secret == bob_secret}")

recovered = find_private_exponent(p, g, alice_public, search_limit=21)
print(f"Exponent yang ditemukan dari A: {recovered}")
print(f"Verifikasi pencarian: {recovered is not None and pow(g, recovered, p) == alice_public}")
missing = find_private_exponent(p, g, target_public=7, search_limit=5)
print(f"Pencarian target 7 dengan batas 5: {missing}")
```

Output yang diverifikasi:

```text
Alice public value: 8
Bob public value: 19
Alice shared secret: 2
Bob shared secret: 2
Shared secret cocok: True
Exponent yang ditemukan dari A: 6
Verifikasi pencarian: True
Pencarian target 7 dengan batas 5: None
```

Fungsi `shared_secret` menghitung rahasia dari public value peer dan private exponent lokal. Fungsi `find_private_exponent` berbeda: ia mencoba kandidat sampai `search_limit`, memvalidasi kandidat dengan menghitung ulang public value, dan mengembalikan `None` jika pencarian terbatas tidak menemukan hasil. Validasi di script hanya untuk demonstrasi; script tidak memeriksa primalitas, subgroup, kekuatan parameter, atau ketahanan side-channel.

## Variasi DH

| Variasi | Mekanisme dan konteks |
| --- | --- |
| Finite-field DH | Perpangkatan modular di subgroup finite field. RFC 7919 menentukan grup FFDHE bernama untuk negosiasi TLS dan menjelaskan validasi public value dalam konteks grup tersebut.[RFC 7919](https://datatracker.ietf.org/doc/html/rfc7919) |
| ECDH | *Elliptic-Curve Diffie-Hellman* memakai scalar multiplication pada grup kurva eliptik. X25519 dan X448 didefinisikan sebagai fungsi key agreement berbasis kurva Montgomery dalam RFC 7748.[RFC 7748](https://datatracker.ietf.org/doc/html/rfc7748) |
| DHE / ECDHE | `E` berarti ephemeral key pair. Key pair sementara dapat mendukung Forward Secrecy jika protokol, autentikasi, implementasi, dan penghapusan secret memenuhi rancangan yang aman. |

X25519 dan X448 memakai scalar serta u-coordinate dengan encoding yang dijelaskan RFC 7748; keduanya bukan rumus perpangkatan finite-field. Ikuti spesifikasi algoritma dan API library, termasuk aturan pemrosesan input serta pemeriksaan output yang berlaku.[RFC 7748, bagian 5 dan 6](https://datatracker.ietf.org/doc/html/rfc7748#section-5)

## Dari Shared Secret ke Keying Material

Shared secret mentah bukan otomatis key enkripsi siap pakai. KDF menurunkan keying material dari input rahasia. HKDF mengikuti pola `Extract` untuk menghasilkan pseudorandom key, lalu `Expand` untuk menghasilkan output sesuai panjang dan konteks. Protokol menentukan cara menggunakan salt, `info`, serta panjang key; jangan menciptakan key schedule sendiri untuk protokol nyata.[RFC 5869](https://www.rfc-editor.org/rfc/rfc5869.html)

TLS 1.3 memberi contoh integrasi (EC)DHE dengan key schedule berbasis HKDF dan autentikasi handshake. Pada handshake bersertifikat, autentikasi dan integritas transcript mengikat pertukaran ke identitas server. Ini menunjukkan DH adalah bagian dari protokol yang lebih besar, bukan pengganti autentikasi.[RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html)

## Ancaman dan Batas Keamanan

**Discrete Logarithm Problem.** Penyerang yang mengetahui `g`, `p`, dan \(A=g^a \bmod p\) ingin menemukan `a`. Grup lemah, parameter terlalu kecil, atau implementasi yang buruk dapat mengurangi keamanan. Sulitnya masalah pada angka mainan tidak mewakili grup nyata.

**Man-in-the-Middle (MITM).** DH tanpa autentikasi tidak mengikat public value ke identitas. Penyerang aktif dapat mengganti nilai sehingga membuat satu shared secret dengan Alice dan secret berbeda dengan Bob, kemudian meneruskan pesan. Autentikasi dapat dilakukan lewat tanda tangan yang diverifikasi dengan identitas tepercaya atau protokol authenticated key exchange.

**Parameter dan public value tidak valid.** Input yang lemah atau salah dapat menyebabkan serangan subgroup atau kegagalan protokol. Gunakan grup standar dan validasi sesuai skema. RFC 7919 meminta pemeriksaan rentang `1 < Y < p−1` untuk public value dalam grup FFDHE bernama yang ditetapkannya. NIST SP 800-56A Rev. 3 juga membahas validasi penuh public key FFC, termasuk pemeriksaan subgroup; pemeriksaan rentang saja tidak otomatis cukup untuk grup arbitrary.[RFC 7919, bagian 5.1](https://datatracker.ietf.org/doc/html/rfc7919#section-5.1) [NIST SP 800-56A Rev. 3, bagian 5.6.2.3](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/nist.sp.800-56Ar3.pdf)

**Forward Secrecy memiliki prasyarat.** Penggunaan ephemeral key dapat memberi Forward Secrecy, tetapi nama DHE/ECDHE saja bukan jaminan. Pemakaian ulang ephemeral key, pencurian secret sementara, autentikasi yang gagal, atau kelemahan implementasi bisa mengubah perlindungan yang didapat.

**Side-channel dan kualitas randomness.** Timing, konsumsi daya, kebocoran memori, atau random number generator yang buruk dapat membocorkan private exponent. Gunakan implementasi kriptografi yang dirancang untuk lingkungan produksi; Python `pow` pada kode edukasi bukan implementasi DH produksi.

## Analisis Hasil dan Troubleshooting

Jika hasil dua pihak tidak sama, pastikan domain parameters identik, public value tidak tertukar, dan setiap pihak memakai private exponent sendiri dengan public value peer. Rumusnya adalah `B^a mod p` dan `A^b mod p`, bukan `g^(a+b) mod p`. Periksa juga apakah angka benar-benar dihitung modulo `p`.

Keberhasilan contoh menunjukkan konsistensi aljabar saja. Contoh tidak menguji autentikasi, validasi subgroup, side-channel, kualitas randomness, atau keamanan parameter produksi. `find_private_exponent` mengembalikan `None` jika batas pencarian terlalu kecil; hasil itu tidak membuktikan exponent tidak ada.

## Mitigasi dan Praktik Baik

Gunakan grup dan algoritma standar melalui library terawat. Buat private exponent dengan randomness kriptografis, validasi domain parameters dan public value sesuai spesifikasi, lalu autentikasi pertukaran dalam protokol. Terapkan KDF dan context binding seperti yang disyaratkan protokol. Lindungi secret saat digunakan dan hapus material ephemeral setelah tidak diperlukan.

Untuk TLS, gunakan versi dan konfigurasi yang masih didukung serta grup yang dinegosiasikan sesuai protokol; RFC 7919 mencakup finite-field FFDHE bernama. Untuk X25519/X448, patuhi RFC 7748. NIST SP 800-56A Rev. 3 tetap rujukan yang diperiksa untuk skema DH yang dicakupnya, dengan catatan NIST merencanakan pembaruan publikasi tersebut.[NIST SP 800-56A Rev. 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final)

## Kesimpulan

DH memungkinkan dua pihak memperoleh shared secret tanpa mengirimkannya langsung. Rumus \((g^b)^a \equiv (g^a)^b \equiv g^{ab} \pmod p\) menjelaskan mengapa kedua hasil cocok. DH dasar tidak mengenkripsi pesan dan tidak mengautentikasi peer. Penggunaan nyata membutuhkan parameter standar, validasi, autentikasi, KDF, implementasi aman, dan pengelolaan secret yang tepat.

## Referensi

- [SP 800-56A Rev. 3, Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final) — NIST, 16 April 2018; laman status dan dokumen diperiksa 26 Desember 2026.
- [RFC 7919: Negotiated Finite Field Diffie-Hellman Ephemeral Parameters for TLS](https://datatracker.ietf.org/doc/html/rfc7919) — IETF, Agustus 2016; diperiksa 26 Desember 2026.
- [RFC 7748: Elliptic Curves for Security](https://datatracker.ietf.org/doc/html/rfc7748) — IETF, Januari 2016; diperiksa 26 Desember 2026.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869.html) — IETF, Mei 2010; diperiksa 26 Desember 2026.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) — IETF, Agustus 2018; diperiksa 26 Desember 2026.
