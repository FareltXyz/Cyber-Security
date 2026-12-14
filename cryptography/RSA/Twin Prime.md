# Twin Prime Attack

Dalam konteks RSA, “twin prime attack” biasanya mengacu pada modulus `n = p × q` dengan dua faktor prima yang **sangat berdekatan**—khususnya *twin primes* jika `q = p + 2`. Modulus seperti ini jauh lebih mudah difaktorkan daripada dua prima acak yang dipilih secara independen.

## Hubungan dengan faktorisasi Fermat

Fermat's factorization menulis modulus ganjil sebagai selisih kuadrat:

`n = a² - b² = (a - b)(a + b)`

Jika `p` dan `q` dekat, maka:

`a = (p + q) / 2` dan `b = (q - p) / 2`

bernilai kecil. Algoritma cukup mencoba nilai `a` mulai dari `ceil(√n)` hingga `a² - n` merupakan kuadrat sempurna. Untuk twin primes, nilai yang benar berada sangat dekat dengan akar kuadrat `n`.

## Contoh kecil

Ambil `p = 101` dan `q = 103`, maka `n = 10403`.

- `a = (101 + 103) / 2 = 102`
- `b = (103 - 101) / 2 = 1`
- `10403 = 102² - 1² = (102 - 1)(102 + 1) = 101 × 103`

Contoh ini hanya untuk menunjukkan pola. Kunci produksi tidak boleh menggunakan angka kecil.

## Dampak terhadap RSA

Setelah `p` dan `q` diketahui, penyerang dapat menghitung `φ(n) = (p - 1)(q - 1)` dan memperoleh eksponen privat `d` dari invers modular `e`. Karena itu, memilih faktor dekat membuat seluruh pasangan kunci tidak aman.

## Mitigasi

- Gunakan generator prima kriptografis dari pustaka tepercaya, bukan prima buatan sendiri.
- Pilih `p` dan `q` secara independen dari sumber acak kriptografis.
- Tolak pasangan prima yang selisihnya terlalu kecil; implementasi pembuat kunci yang baik lazimnya sudah melakukan pemeriksaan jarak.
- Jangan memakai prima berstruktur atau prima dari daftar statis.

## Catatan

Fermat bukan metode praktis untuk memfaktorkan RSA-2048 yang dibuat dengan benar. Serangan ini penting sebagai pelajaran bahwa “prima” saja tidak cukup: cara memilih prima juga menentukan keamanan.

## Referensi

- [Handbook of Applied Cryptography, Chapter 3 — Factoring](https://cacr.uwaterloo.ca/hac/)
