# Pseudorandom Number Generators

| Materi | Fokus |
| --- | --- |
| [LFSR](LFSR.md) | recurrence linear GF(2), Berlekamp–Massey, state recovery |
| [LCG](LCG.md) | recurrence modulo `m`, parameter/state prediction |
| [Mersenne Twister](Mersenne%20Twister.md) | MT19937, tempering, state cloning dan alasan bukan CSPRNG |
| [Ringkasan serangan PRNG](Ringkasan%20Serangan%20PRNG.md) | perbandingan, konteks dan mitigasi |

PRNG simulasi mengutamakan kecepatan dan sifat statistik; CSPRNG dirancang untuk menghalangi prediksi. Untuk token, key, atau nonce rahasia, gunakan API CSPRNG dari OS/library.
