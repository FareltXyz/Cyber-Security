# Affine Cipher

> Affine cipher menggabungkan perkalian dan penjumlahan modulo alfabet. Key hanya valid bila multiplier memiliki inverse modulo ukuran alfabet.

## Rumus dan key

Dengan A=0 sampai Z=25, enkripsi adalah `E(x)=(a*x+b) mod 26`. Dekripsi adalah `D(y)=a_inverse*(y-b) mod 26`. Syarat bijeksi: `gcd(a,26)=1`. Nilai `a` valid dari 1 sampai 25 adalah 1,3,5,7,9,11,15,17,19,21,23,25.

Untuk `a=5`, `b=8`, huruf `H=7` menjadi `(5*7+8) mod 26=17`, yaitu `R`. Inverse 5 modulo 26 adalah 21 sebab `5*21 mod 26=1`; decrypt `21*(17-8) mod 26=7`, kembali ke H.

```python
a, b, x = 5, 8, 7
y = (a * x + b) % 26
a_inverse = pow(a, -1, 26)
recovered = (a_inverse * (y - b)) % 26
print(y, a_inverse, recovered)
```

Output `17 21 7`. Python `pow(a,-1,26)` memerlukan gcd(a,26)=1.

## Serangan dan batasan

Affine cipher adalah substitution monoalphabetic. Frekuensi simbol dan pola bahasa dipertahankan; ruang key efektif hanya 12×26=312 kombinasi sebelum mengabaikan key equivalent tertentu. Brute force serta analisis frekuensi cukup untuk teks pendek/menengah. Ini materi klasik, bukan encryption modern.

## Referensi

- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/) — 1996; diakses 26 Desember 2026.
- [Affine cipher](https://www.britannica.com/topic/cryptology/Affine-cipher) — Encyclopaedia Britannica; diakses 26 Desember 2026.
