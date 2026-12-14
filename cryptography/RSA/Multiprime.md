# Multi-prime RSA

Multi-prime RSA adalah varian RSA dengan modulus:

`n = r₁ × r₂ × … × r_u`, dengan `u ≥ 3`

Berbeda dari RSA biasa yang memakai dua prima (`p` dan `q`), varian ini memakai lebih banyak faktor prima. Standar PKCS #1 mendefinisikan struktur multi-prime RSA dan parameter CRT-nya.

## Mengapa dipakai?

Operasi dekripsi dan penandatanganan dapat dipercepat dengan CRT, karena eksponensiasi dilakukan pada modulus prima yang lebih kecil lalu hasilnya digabung kembali. Ini dapat berguna pada perangkat yang membutuhkan performa privat-key tinggi.

Namun, untuk ukuran `n` yang sama, setiap faktor prima menjadi lebih pendek saat jumlah prima bertambah. Faktor yang lebih pendek memberi margin keamanan faktorisasi yang lebih kecil. Karena itu, multi-prime RSA adalah pertukaran antara performa dan keamanan, bukan peningkatan keamanan.

## Parameter kunci

Untuk `u` prima yang berbeda:

- `λ(n) = lcm(r₁ - 1, r₂ - 1, …, r_u - 1)`
- pilih `e` sehingga `gcd(e, λ(n)) = 1`
- hitung `d = e⁻¹ mod λ(n)`

Implementasi biasanya menyimpan eksponen CRT `d_i = d mod (r_i - 1)` serta koefisien CRT. Semua prima dan parameter CRT ini adalah bagian dari rahasia kunci privat.

## Risiko dan salah konfigurasi

| Risiko | Penjelasan |
| --- | --- |
| Faktor terlalu kecil | Semakin banyak prima untuk modulus tetap, semakin pendek tiap prima dan semakin rendah keamanan faktorisasi. |
| RNG buruk | Faktor dapat terulang pada kunci lain; `gcd` antar-modulus dapat menemukan faktor bersama. |
| Implementasi CRT | Fault atau side channel pada operasi privat dapat membocorkan faktor atau kunci. |
| Interoperabilitas | Tidak semua perangkat lunak, HSM, atau protokol menerima format multi-prime. |

## Praktik aman

1. Utamakan RSA dua-prima kecuali ada kebutuhan performa yang jelas dan terukur.
2. Bila memakai multi-prime, gunakan ukuran modulus dan ukuran setiap prima yang memenuhi rekomendasi keamanan organisasi/standar.
3. Gunakan pustaka kriptografi terpelihara dan generator angka acak kriptografis.
4. Terapkan OAEP untuk enkripsi, PSS untuk tanda tangan, serta perlindungan side-channel/fault pada operasi CRT.
5. Uji kompatibilitas format kunci sebelum deployment.

## Catatan tentang “attack”

Multi-prime RSA bukan otomatis rentan. Kerentanannya muncul apabila penambahan jumlah prima membuat faktor terlalu kecil, dipadukan dengan parameter lemah, atau implementasi bocor. Modulus multi-prime yang dirancang sesuai standar tetap memerlukan upaya faktorisasi besar untuk dipecahkan.

## Referensi

- [RFC 8017, Appendix A.1.2 — Multi-prime RSA](https://www.rfc-editor.org/rfc/rfc8017#appendix-A.1.2)
- [NIST SP 800-56B Rev. 2](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final)
