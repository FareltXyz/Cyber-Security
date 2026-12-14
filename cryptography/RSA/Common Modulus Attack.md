# Common Modulus Attack

Common Modulus Attack terjadi saat **modulus yang sama** `n` dipakai untuk mengenkripsi pesan `m` yang sama dengan dua eksponen publik berbeda, `e₁` dan `e₂`. Ini adalah desain yang keliru: sebuah modulus RSA harus terkait pada satu pasangan kunci, bukan dibagikan antar pengguna atau skema.

## Prasyarat

Tersedia dua ciphertext:

`c₁ = m^e₁ mod n`  
`c₂ = m^e₂ mod n`

serta:

- `n` sama pada kedua public key;
- plaintext `m` sama;
- `gcd(e₁, e₂) = 1`;
- umumnya `m` harus relatif prima terhadap `n` agar invers modular yang diperlukan ada.

## Mengapa berhasil

Karena `gcd(e₁, e₂) = 1`, Extended Euclidean Algorithm dapat mencari bilangan bulat `a` dan `b` sehingga:

`a × e₁ + b × e₂ = 1`

Kemudian:

`m = c₁^a × c₂^b mod n`

Jika salah satu koefisien negatif, pangkat negatif dihitung sebagai invers modular ciphertext terkait, bukan sebagai pembagian biasa.

## Ilustrasi

Misalnya Extended Euclidean Algorithm menghasilkan `a = 2` dan `b = -1`, sehingga `2e₁ - e₂ = 1`. Pesan dapat dihitung dari `c₁² × c₂⁻¹ mod n`. Tidak ada faktorisasi `n` yang diperlukan; relasi kedua eksponen sudah cukup.

## Kondisi yang tidak cocok

- Jika pesannya tidak sama, persamaan di atas tidak menghasilkan plaintext.
- Jika modulus berbeda, gunakan materi lain; serangan ini tidak berlaku.
- Jika `gcd(e₁, e₂) ≠ 1`, serangan bentuk dasar tidak langsung memberi `m`.
- Padding probabilistik yang benar membuat blok yang masuk ke RSA berbeda, sehingga pesan aplikasi yang sama tidak menghasilkan nilai `m` internal yang sama.

## Mitigasi

- Buat modulus unik untuk setiap pemilik kunci RSA.
- Jangan membagikan `p`, `q`, atau `n` antar sertifikat, pengguna, maupun layanan.
- Gunakan OAEP untuk enkripsi dan PSS untuk tanda tangan.
- Saat audit, kelompokkan public key berdasarkan `n`; modulus duplikat harus diperlakukan sebagai insiden desain dan kunci perlu diganti.

## Referensi

- [RFC 8017 — RSAES-OAEP](https://www.rfc-editor.org/rfc/rfc8017#section-7.1)
- [Handbook of Applied Cryptography, Chapter 8](https://cacr.uwaterloo.ca/hac/)
