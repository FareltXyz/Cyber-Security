# Ringkasan Serangan PRNG

PRNG yang cocok untuk simulasi belum tentu aman untuk cryptography. Perbedaan utama ada pada kemampuan attacker memprediksi state/output, bukan hanya periode atau kualitas statistik.

| Generator | Struktur | Analisis utama | Cocok untuk rahasia? |
| --- | --- | --- | --- |
| [LCG](LCG.md) | recurrence linear modulo `m` | relasi antar-output dan recovery parameter/state | Tidak |
| [Mersenne Twister](Mersenne%20Twister.md) | state besar, recurrence/tempering | untemper dan clone state dari output penuh cukup | Tidak |
| [LFSR](LFSR.md) | recurrence linear di GF(2) | state recovery dan Berlekamp–Massey | Tidak |
| CSPRNG/DRBG | dirancang tahan prediksi, dengan entropy/state management | threat model dan implementasi | Ya, melalui API standar |

## Cara menilai temuan

Tentukan generator dan implementasi tepat, apa yang terlihat dari output, bagaimana seed diperoleh, berapa banyak keluaran yang teramati, dan apakah aplikasi memetakan output (misalnya ke rentang terbatas). Jangan menarik kesimpulan dari nama generator saja tanpa memahami state transition dan output transformation.

Python menyatakan `random` dirancang untuk modeling/simulation dan merekomendasikan `secrets` untuk password, token, dan data rahasia.[Python `secrets`](https://docs.python.org/3/library/secrets.html)

## Mitigasi

Gunakan OS CSPRNG atau API kriptografi terawat; jangan tambal generator lemah dengan XOR, hashing seed, atau mengubah periodenya. Jaga key generation, nonce allocation, dan token entropy sebagai kebutuhan yang berbeda.

## Referensi

- [Python `secrets`](https://docs.python.org/3/library/secrets.html) — Python Software Foundation; diperiksa 26 Desember 2026.
- [NIST SP 800-90A Rev. 1](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final) — NIST, Juni 2015; diperiksa 26 Desember 2026.
