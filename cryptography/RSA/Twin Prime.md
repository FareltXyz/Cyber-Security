# Risiko Faktor RSA yang Berdekatan

> “Twin prime attack” biasanya merujuk pada modulus RSA dengan faktor `p` dan `q` yang sangat dekat, terutama pasangan prima kembar `q=p+2`. Fermat factorization menemukan faktor dekat jauh lebih cepat daripada faktor berjauhan.

## Fermat factorization

Untuk modulus ganjil `n=p*q`, tulis `n=a^2-b^2=(a-b)(a+b)`, dengan `a=(p+q)/2` dan `b=(q-p)/2`. Jika `p` dan `q` dekat, `b` kecil dan `a` dekat `sqrt(n)`. Pencarian mulai dari `ceil(sqrt(n))` sampai `a^2-n` merupakan kuadrat sempurna.

## Contoh

Dengan `p=101`, `q=103`, `n=10403`: `a=102`, `b=1`, dan `102^2-10403=1`. Maka faktor ialah `102-1=101` dan `102+1=103`.

```python
from math import isqrt

n = 101 * 103
a = isqrt(n)
if a * a < n:
    a += 1
while True:
    difference = a * a - n
    b = isqrt(difference)
    if b * b == difference:
        p, q = a - b, a + b
        break
    a += 1
print(p, q)
```

Output `101 103`. Contoh ini hanya menunjukkan ide dan tidak merepresentasikan RSA produksi.

## Dampak dan mitigasi

Setelah faktor ditemukan, parameter privat RSA dapat dihitung dan key dianggap kompromi. Buat faktor memakai generator prima kriptografis tepercaya; jangan memilih dari daftar tetap atau pola buatan sendiri. Implementasi key generation harus membuat faktor secara independen dan memenuhi standar. Kedekatan tertentu tidak selalu berarti factoring cepat pada semua ukuran; risiko paling jelas saat jaraknya sangat kecil.

## Referensi

- [Handbook of Applied Cryptography, Chapter 3](https://cacr.uwaterloo.ca/hac/) — faktorisasi integer; diakses 26 Desember 2026.
- [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017.html) — IETF, parameter RSA; diakses 26 Desember 2026.
