# Serangan pada Linear Congruential Generator

> LCG adalah generator cepat dengan recurrence linear modulo `m`. Jika state atau output penuh serta parameter diketahui, output masa depan dapat dihitung langsung; beberapa output juga dapat membuka parameter tertentu.

## Model dan kelemahan

LCG menghitung `X_(i+1) = (a*X_i + c) mod m`. `X_i` adalah state, `a` multiplier, `c` increment, dan `m` modulus. Untuk state penuh yang terlihat, tidak ada rahasia tambahan yang melindungi nilai berikutnya. Truncation output membuat recovery lebih rumit, tetapi LCG tetap tidak dirancang sebagai CSPRNG.

Jika output berturut-turut diketahui, selisih memenuhi `X_(i+2)-X_(i+1) = a*(X_(i+1)-X_i) mod m`. Bila selisih dapat diinvers modulo `m`, `a` dapat dipulihkan, kemudian `c`.

## Contoh hitung terverifikasi

Dengan `m=97`, output `17, 58, 87`, diperoleh `a=22`, `c=72`; prediksi berikutnya `46`.

```python
m = 97
x0, x1, x2 = 17, 58, 87
a = ((x2 - x1) * pow(x1 - x0, -1, m)) % m
c = (x1 - a * x0) % m
next_state = (a * x2 + c) % m
print(a, c, next_state)
```

Output `22 72 46`. `pow(value, -1, m)` menghitung inverse modular di Python 3.8+. Contoh mensyaratkan `x1-x0` koprima dengan `m`; jika tidak, persamaan ini belum tentu memberi inverse tunggal.

## Analisis dan mitigasi

Di lab, cocokkan model generator, parameter, apakah output terpotong, dan jarak output yang diamati. Jangan mengasumsikan tiga keluaran selalu cukup; contoh di atas sengaja memilih selisih yang invertible. Jangan memakai LCG untuk password reset, session ID, key, nonce rahasia, atau challenge. Gunakan CSPRNG; tambah seed entropy tidak memperbaiki recurrence linear.

## Referensi

- [NIST SP 800-90A Rev. 1](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final) — NIST, Juni 2015; DRBG; diperiksa 26 Desember 2026.
- [Python `secrets`](https://docs.python.org/3/library/secrets.html) — Python Software Foundation; dokumentasi diperiksa 26 Desember 2026.
