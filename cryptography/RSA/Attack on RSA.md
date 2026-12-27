# Attack on RSA

> Serangan RSA umumnya mengeksploitasi key generation, penggunaan raw RSA, padding, reuse parameter, atau kebocoran implementasi. Memiliki public key saja bukan berarti dapat mematahkan RSA yang dibuat dan digunakan sesuai standar.

## Keluarga serangan

| Materi | Prasyarat pokok | Hasil/risiko |
| --- | --- | --- |
| [Håstad broadcast](Hastad.md) | pesan sama, exponent kecil, beberapa modulus coprime, raw RSA | pulihkan message dengan CRT dan exact root |
| [Common modulus](Common%20Modulus%20Attack.md) | modulus sama, message sama, exponent coprime, raw RSA | pulihkan message dari Bézout relation |
| [Faktor prima dekat](Twin%20Prime.md) | faktor `p,q` berjarak kecil | Fermat factorization dapat menemukan faktor |
| [Multi-prime RSA](Multiprime.md) | terlalu banyak faktor untuk panjang modulus tertentu | faktor individual lebih kecil, factoring lebih mudah |
| [Signature](../DSA/RSA%20Signature%20Attacks.md) | raw operation atau verifier/encoding bermasalah | signature forgery sesuai kelemahan implementasi |

## Audit dalam sistem berizin

Catat public modulus dan exponent, padding/encryption scheme, skema signature, format key, serta versi library. Periksa duplikasi `n` dan common factor antar-modulus dengan GCD pada inventory yang berwenang. Tinjau bahwa API mengimplementasikan OAEP/PSS, validasi tidak membocorkan oracle, serta operasi private key terlindungi dari timing/fault.

Contoh pemeriksaan GCD lokal berikut menerima modulus yang memang Anda punya izin untuk audit. GCD selain 1 menunjukkan dua modulus punya faktor bersama; modulus yang sama menghasilkan GCD sama dengan modulus itu sendiri.

```python
from math import gcd

moduli = [3233, 3763, 493]
for i, left in enumerate(moduli):
    for right in moduli[i + 1:]:
        common = gcd(left, right)
        if common > 1:
            print(left, right, common)
```

Output memuat pasangan modulus toy yang berbagi faktor. Untuk inventory nyata, jangan mengeluarkan seluruh modulus/key ke log publik; laporan harus membatasi akses.

Hasil kecil/toy menerangkan matematika saja. Jangan menjalankan oracle atau pengujian pada endpoint tanpa izin. Eksponen kecil `e=3` bukan otomatis kerentanan bila OAEP dan semua parameter digunakan benar.

## Referensi

- [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017.html) — IETF, November 2016; OAEP, PSS, dan multi-prime; diakses 26 Desember 2026.
- [NIST SP 800-56B Rev. 2](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — NIST, Maret 2019; diperiksa 26 Desember 2026.
