# Common Modulus Attack

> Common modulus attack memulihkan plaintext yang sama bila raw RSA memakai modulus `n` yang sama dengan dua eksponen publik relatif prima. Praktik ini merupakan kegagalan desain key management.

## Dasar matematis

Dua ciphertext memenuhi `c1=m^e1 mod n` dan `c2=m^e2 mod n`. Jika `gcd(e1,e2)=1`, Extended Euclidean Algorithm memberi integer `a,b` sehingga `a*e1+b*e2=1`. Maka `m = c1^a * c2^b mod n`. Pangkat negatif berarti modular inverse. Rumus langsung memerlukan ciphertext yang dapat diinvers modulo `n`, umumnya `gcd(m,n)=1`.

## Contoh modular

Untuk `n=55`, `m=7`, `e1=3`, `e2=5`, identitas `2*3 - 1*5 = 1` memberi `m = c1^2 * inverse(c2) mod 55`.

```python
n, m = 55, 7
e1, e2 = 3, 5
c1, c2 = pow(m, e1, n), pow(m, e2, n)
recovered = (pow(c1, 2, n) * pow(c2, -1, n)) % n
print(c1, c2, recovered)
```

Output `13 32 7`. Contoh memakai angka kecil dan textbook RSA untuk memperlihatkan identitas Bézout; bukan konfigurasi aman.

## Syarat dan kasus gagal

Modulus harus sama, plaintext representative sama, eksponen relatif prima, dan padding tidak boleh mengubah representative secara berbeda. Jika `gcd(e1,e2)>1`, relasi Bézout tidak memberi 1. Jika `gcd(m,n)>1`, inverse mungkin tidak ada; beberapa kondisi justru dapat membuat GCD mengungkap faktor.

## Mitigasi

Setiap entitas harus memiliki modulus RSA unik. Jangan berbagi faktor atau `n` antar sertifikat/pemilik. Pakai OAEP untuk encryption dan PSS untuk signatures. Inventory modulus publik dan cari duplikasi secara aman; bila ditemukan, rotasi kunci dan telaah pemakaian.

## Referensi

- [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017.html) — IETF, November 2016; OAEP/PSS; diakses 26 Desember 2026.
- [Handbook of Applied Cryptography, Chapter 8](https://cacr.uwaterloo.ca/hac/) — Menezes, van Oorschot, dan Vanstone, 1996; diakses 26 Desember 2026.
