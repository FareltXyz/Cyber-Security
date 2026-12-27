# Substitution Cipher

> Substitution cipher mengganti simbol plaintext dengan simbol ciphertext menurut pemetaan berkunci. Sandi monoalphabetic memakai satu pemetaan tetap sehingga pola frekuensi dan struktur bahasa tetap terjaga.

## Pengertian dan model

Untuk alfabet 26 huruf, key monoalphabetic adalah permutasi dari A–Z. Enkripsi mengganti setiap huruf plaintext menurut tabel tersebut; dekripsi memakai inverse permutation. Ruang key berukuran `26!`, tetapi ukuran ruang key besar tidak menjamin keamanan: ciphertext mempertahankan frekuensi huruf tunggal, pasangan huruf, pengulangan kata, dan pola panjang kata.

Caesar, Atbash, dan Affine adalah keluarga substitution khusus dengan ruang pemetaan terbatas. Vigenère berbeda karena pemetaan berubah berulang mengikuti posisi key.

## Analisis frekuensi

Pada ciphertext cukup panjang, frekuensi simbol dapat dibandingkan dengan bahasa yang diduga. Ini hanya petunjuk awal: huruf umum tidak selalu langsung cocok, dan konteks bigram/trigram serta pola kata diperlukan. Teks pendek, bahasa campuran, encoding yang mengubah huruf, atau padding dapat membuat analisis tidak meyakinkan.

Di lab, buat ciphertext sintetis, hitung frekuensi, uji hipotesis pemetaan dan validasi dengan konsistensi seluruh teks. Jangan mengklaim satu huruf paling sering pasti mewakili `E`.

## Contoh pemetaan

Jika alfabet plaintext `ABCDEFGHIJKLMNOPQRSTUVWXYZ` dipetakan ke ciphertext `QWERTYUIOPASDFGHJKLZXCVBNM`, plaintext `HELLO` menjadi `ITSSJ`. Pemetaan harus bijektif agar setiap ciphertext bisa dikembalikan dengan inverse key.

```python
plain_alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
cipher_alphabet = "QWERTYUIOPASDFGHJKLZXCVBNM"
translation = str.maketrans(plain_alphabet, cipher_alphabet)
encrypted = "HELLO".translate(translation)
print(encrypted)
```

Output `ITSSJ`. Contoh hanya mengenkripsi huruf kapital Latin; untuk dekripsi, balik pasangan `cipher_alphabet` dan `plain_alphabet` pada `maketrans`.

## Mitigasi dan relevansi

Jangan gunakan classical substitution untuk kerahasiaan. Gunakan cipher modern dan protokol terautentikasi. Dalam CTF, identifikasi jenis sandi, alfabet, perlakuan spasi/tanda baca, lalu analisis pola sebagai proses edukasi.

## Referensi

- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/) — Menezes, van Oorschot, dan Vanstone, 1996; diakses 26 Desember 2026.
- [Substitution cipher](https://www.britannica.com/topic/substitution-cipher) — Encyclopaedia Britannica; diakses 26 Desember 2026.
