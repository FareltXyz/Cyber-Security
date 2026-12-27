# Multi-prime RSA

> Multi-prime RSA memakai tiga atau lebih faktor prima pada modulus. CRT dapat mempercepat private operation, tetapi pada panjang modulus tetap setiap faktor menjadi lebih kecil dan security margin faktorisasi turun.

## Struktur dan rumus

`n = r1*r2*...*ru`, dengan faktor prima berbeda dan `u>=3`. Gunakan `lambda(n)=lcm(r1-1,...,ru-1)`, pilih `e` koprima terhadap `lambda(n)`, lalu `d=e^-1 mod lambda(n)`. Struktur serta nilai CRT tambahan didefinisikan dalam RFC 8017 Appendix A.1.2.

## Contoh toy

Untuk `r=[5,7,11]`, `n=385` dan `lambda(n)=lcm(4,6,10)=60`. Dengan `e=7`, inverse-nya `d=43` karena `7*43 mod 60=1`.

```python
from math import lcm

primes = [5, 7, 11]
n = 1
for prime in primes:
    n *= prime
lambda_n = lcm(*(prime - 1 for prime in primes))
e = 7
d = pow(e, -1, lambda_n)
message = 42
ciphertext = pow(message, e, n)
print(n, lambda_n, d, pow(ciphertext, d, n))
```

Output `385 60 43 42`. Ini menunjukkan relasi key dan round trip, bukan evaluasi keamanan atau format key produksi.

## Risiko dan pemilihan

Semakin banyak faktor pada bit length `n` tetap, faktor individual cenderung lebih pendek dan factoring dapat lebih efisien. Implementasi juga harus menangani CRT coefficients dengan benar, side-channel, fault attack, dan interoperability. Multi-prime bukan serangan otomatis; risiko muncul bila faktor atau implementasinya tidak memenuhi target.

## Praktik aman

Gunakan implementasi standar dan ukuran yang direkomendasikan, jangan memilih multi-prime hanya berdasarkan klaim “lebih cepat”, dan gunakan OAEP/PSS sesuai tujuan. Pastikan ekosistem menerima format key multi-prime. Jika tidak ada kebutuhan terukur, RSA dua faktor lebih interoperable.

## Referensi

- [RFC 8017, Appendix A.1.2](https://www.rfc-editor.org/rfc/rfc8017.html#appendix-A.1.2) — IETF, November 2016; diakses 26 Desember 2026.
- [NIST SP 800-56B Rev. 2](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — NIST, Maret 2019; diperiksa 26 Desember 2026.
