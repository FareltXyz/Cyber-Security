# Håstad's Broadcast Attack

Håstad's broadcast attack dapat memulihkan pesan ketika **pesan plaintext yang sama** dikirim kepada sedikitnya `e` penerima, memakai eksponen publik kecil yang sama (`e`, sering `3`), modulus berbeda yang saling koprima, dan **tanpa padding**.

## Prasyarat

Untuk setiap penerima berlaku:

`c_i = m^e mod n_i`

Serangan berlaku bila:

- terdapat minimal `e` ciphertext untuk pesan `m` yang sama;
- setiap penerima memakai modulus berbeda `n_i`;
- `gcd(n_i, n_j) = 1` untuk setiap pasangan modulus;
- enkripsi dilakukan sebagai *textbook RSA*—tidak ada OAEP atau random padding lain.

## Intuisi matematis

Dengan Chinese Remainder Theorem (CRT), penyerang menggabungkan `c_1, c_2, …, c_e` menjadi satu nilai `x` yang memenuhi:

`x = m^e mod (n_1 × n_2 × … × n_e)`

Karena `m` adalah pesan yang sama dan ukurannya cukup kecil, pada kasus broadcast nilai sebenarnya `m^e` lebih kecil dari hasil kali seluruh modulus. Tidak terjadi *wrap-around*, sehingga `x = m^e` sebagai bilangan bulat biasa. Akar pangkat-`e` bulat dari `x` menghasilkan `m`.

## Contoh konsep untuk `e = 3`

Tiga orang menerima pesan yang sama dengan public key `(n_1, 3)`, `(n_2, 3)`, dan `(n_3, 3)`. Masing-masing ciphertext adalah `m³ mod n_i`. CRT menyatukan ketiga sisa tersebut menjadi `m³`; kemudian akar kubik tepat menghasilkan pesan asal.

Ini bukan brute force dan tidak membutuhkan kunci privat—kelemahannya berasal dari sifat deterministik raw RSA.

## Batasan

- Bila pesannya berbeda untuk tiap penerima, bentuk dasar serangan ini tidak berlaku.
- Bila modulus tidak saling koprima, CRT standar gagal; tetapi `gcd(n_i, n_j) > 1` justru dapat mengungkap faktor bersama, yang merupakan masalah kunci lain.
- OAEP menambahkan pengacakan sebelum eksponensiasi. Dengan OAEP yang benar, ciphertext untuk pesan sama akan berbeda dan serangan ini tidak berlaku.

## Mitigasi

1. Gunakan **RSAES-OAEP** untuk enkripsi; jangan pernah menerapkan `m^e mod n` langsung ke data aplikasi.
2. Jangan mendesain protokol yang menyebarkan blok RSA identik kepada banyak penerima.
3. Pertahankan `e = 65537` sebagai pilihan umum yang aman dan efisien. Mengganti `e` saja bukan pengganti OAEP.

## Referensi

- [RFC 8017, bagian RSAES-OAEP](https://www.rfc-editor.org/rfc/rfc8017#section-7.1)
- Johan Håstad, *On Using RSA with Low Exponent in a Public Key Network* (1985)
