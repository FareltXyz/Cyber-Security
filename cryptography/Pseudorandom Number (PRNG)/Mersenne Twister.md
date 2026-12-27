# Serangan pada Mersenne Twister

> MT19937 dirancang untuk urutan pseudorandom berkualitas statistik tinggi. Tempering output bersifat invertible; 624 output 32-bit berturut-turut dalam kondisi standar cukup untuk merekonstruksi state internal dan memprediksi output berikutnya.

## Cara kerja singkat

MT19937 menyimpan state berisi 624 word 32-bit, menggunakan recurrence linear dan tempering untuk membentuk output. Paper asli memberi periode `2^19937 - 1` dan equidistribution hingga 623 dimensi. Kedua sifat statistik itu tidak membuat generator tahan prediksi.[Matsumoto dan Nishimura](https://www.math.sci.hiroshima-u.ac.jp/m-mat/MT/ARTICLES/mt.pdf)

## Serangan clone-state

Setiap output 32-bit adalah state word yang telah melalui rangkaian XOR, shift, dan mask. Transformasi tempering dapat dibalik. Setelah cukup output penuh berturut-turut, attacker meng-untemper output, menyusun state clone, lalu memajukan recurrence yang sama. Serangan memerlukan observasi sesuai API dan batas 32-bit; `random()` Python menghasilkan float dari beberapa bit/output, jadi perlu menyesuaikan model konsumsi output.

```python
import random

rng = random.Random(2026)
print([rng.getrandbits(32) for _ in range(3)])
```

Output contoh deterministik untuk Python MT19937: `[511616025, 1372175472, 2158288730]`. Seed diketahui pada lab toy ini. Pada target, state clone memerlukan output yang memadai dan urut; snippet ini hanya mengenalkan output penuh 32-bit, bukan implementasi clone.

## Risiko dan mitigasi

MT cocok untuk simulasi yang perlu reproducibility, tetapi bukan rahasia kriptografis. Hindari untuk token, key, nonce yang harus unpredictable, reset link, atau session ID. Python menyarankan `secrets` menggantikan `random` untuk data keamanan.[Dokumentasi Python `secrets`](https://docs.python.org/3/library/secrets.html)

```python
import secrets

token = secrets.token_urlsafe(32)
print(len(token) > 0)
```

Output `True`; pada aplikasi jangan log atau membagikan nilai tokennya.

## Referensi

- [Mersenne Twister paper](https://www.math.sci.hiroshima-u.ac.jp/m-mat/MT/ARTICLES/mt.pdf) — Makoto Matsumoto dan Takuji Nishimura, 1998; diakses 26 Desember 2026.
- [Python `random`](https://docs.python.org/3/library/random.html) dan [Python `secrets`](https://docs.python.org/3/library/secrets.html) — dokumentasi resmi; diperiksa 26 Desember 2026.
