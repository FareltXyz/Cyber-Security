# Attack on RSA

> Catatan ini membahas kelemahan **implementasi** RSA, bukan cara mematahkan RSA yang dikonfigurasi dengan benar. RSA modern dengan modulus yang cukup besar, parameter yang benar, dan padding standar tidak dapat diserang hanya dari kunci publiknya.

## Gambaran umum

Keamanan RSA bergantung pada dua hal: sulitnya memfaktorkan modulus `n`, serta cara RSA digunakan. Banyak serangan muncul ketika pembuat kunci memilih prima yang buruk, memakai parameter yang sama untuk beberapa pihak, atau mengenkripsi *raw RSA* tanpa padding.

Public key RSA adalah `(n, e)`, dengan `n = p × q`. Ciphertext dasar dihitung sebagai:

`c = m^e mod n`

Dalam praktik, pesan **tidak boleh** langsung dipakai sebagai `m`. Gunakan RSA-OAEP untuk enkripsi dan RSA-PSS untuk tanda tangan.

## Keluarga serangan

| Kategori | Kondisi yang salah | Dampak |
| --- | --- | --- |
| Faktorisasi lemah | `p` dan `q` memiliki pola atau terlalu dekat | Penyerang memperoleh faktor `n`, lalu kunci privat |
| Eksponen/pesan kecil | `e` kecil dan pesan sama dikirim ke banyak penerima tanpa padding | Pesan dapat dipulihkan (Håstad) |
| Modulus dipakai ulang | Satu `n` dipakai oleh beberapa eksponen privat | Pesan dapat dipulihkan (Common Modulus) |
| Terlalu banyak faktor | `n` dibuat dari banyak prima sehingga masing-masing lebih pendek | Faktorisasi menjadi lebih mudah |
| Implementasi | Oracle padding, perbedaan waktu, cache/power leakage, RNG lemah | Dapat membocorkan plaintext atau kunci |

## Alur audit yang aman

1. Inventarisasi pasangan `(n, e)` dan jenis padding dari sistem yang memang berwenang diuji.
2. Periksa apakah modulus unik dan apakah `gcd(n_i, n_j) = 1` untuk pasangan kunci yang berbeda. Nilai GCD lebih dari 1 menandakan faktor prima dipakai ulang.
3. Validasi parameter pembangkit kunci: prima acak, berbeda, berukuran seimbang, dan tidak berdekatan.
4. Pastikan enkripsi memakai OAEP dan tanda tangan memakai PSS; *textbook/raw RSA* tidak aman.
5. Uji implementasi terhadap kebocoran waktu, pesan galat, dan oracle padding secara terkontrol.

## Catatan penting

- Panjang modulus yang lazim dipakai saat ini adalah minimal **2048 bit**; 3072 bit dapat dipilih untuk kebutuhan masa pakai lebih panjang.
- Ganti seluruh kunci yang terbukti berbagi faktor, memiliki prima lemah, atau pernah diproses oleh generator angka acak yang bermasalah.
- Serangan berikut sangat bergantung pada prasyaratnya. Mengetahui `e = 3`, misalnya, **bukan** berarti sebuah RSA-OAEP dapat dipecahkan.

## Materi lanjutan

- [[Hastad]] — broadcast attack pada eksponen publik kecil.
- [[Common Modulus Attack]] — satu modulus dipakai untuk eksponen berbeda.
- [[Twin Prime]] — faktor prima terlalu berdekatan.
- [[Multiprime]] — konsekuensi RSA dengan lebih dari dua prima.

## Referensi

- [RFC 8017 — PKCS #1: RSA Cryptography Specifications](https://www.rfc-editor.org/rfc/rfc8017)
- [NIST SP 800-56B Rev. 2](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final)
