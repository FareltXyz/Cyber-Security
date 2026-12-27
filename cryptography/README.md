# Cryptography

Indeks materi kriptografi dalam vault. Susunan folder mengikuti kategori pada [SOURCE.md](../SOURCE.md); setiap folder kategori memiliki indeks dan file materi per subtopik.

## Peta kategori

| Kategori | Isi | Prasyarat awal |
| --- | --- | --- |
| [Classical cipher](classical%20cipher/README.md) | Caesar, Atbash, Affine, Vigenère, substitusi, XOR | modulo, alfabet, XOR |
| [RSA](RSA/README.md) | RSA dasar, Håstad, common modulus, faktor berdekatan, multi-prime | modulo, invers, CRT |
| [PRNG](Pseudorandom%20Number%20%28PRNG%29/README.md) | LFSR, LCG, Mersenne Twister, prediksi state | bitwise, recurrence, modulo |
| [AES](AES/README.md) | ECB, CBC, CFB, OFB, CTR, GCM | AES, XOR, block cipher |
| [ECC](ECC/README.md) | Smart's attack dan kurva anomalous | grup titik, ECDLP, finite field |
| [DSA dan tanda tangan](DSA/README.md) | DSA/ECDSA nonce reuse, risiko RSA signature | modulo, signature, hash |
| [Hashing](Hashing/README.md) | length extension, HMAC, sifat hash | blok hash, MAC |
| [Diffie–Hellman](Diffie-Hellman/Diffie-Hellman.md) | key agreement dan implementasi | modulo, perpangkatan |
| [Base encoding](Base/Base64.md) | Base64 dan encoding data | byte, ASCII/Unicode |

## Cara belajar

Mulai dari penjelasan dasar pada folder terkait, lanjutkan ke rumus, contoh toy, kondisi serangan, analisis hasil, dan mitigasi. Contoh angka kecil menunjukkan mekanisme matematika; angka tersebut tidak ditujukan untuk proteksi produksi. Gunakan algoritma standar dan library terawat pada sistem nyata.

## Referensi cakupan

Daftar topik lomba ada pada [SOURCE.md](../SOURCE.md). Setiap artikel mencantumkan sumber teknis yang mendukung klaim di dalamnya.
