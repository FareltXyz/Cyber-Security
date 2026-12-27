# Classical Ciphers dan XOR

| Materi | Konsep |
| --- | --- |
| [Substitution cipher](Substitution%20Cipher.md) | monoalphabetic substitution, frekuensi, ruang kunci |
| [Caesar cipher](Caesar%20Cipher.md) | pergeseran modulo 26, brute force 25 key |
| [Atbash](Atbash%20Cipher.md) | substitusi refleksi tanpa key |
| [Affine cipher](Affine%20Cipher.md) | transformasi linear modulo 26, inverse |
| [Vigenère cipher](Vigenere%20Cipher.md) | substitusi periodik, Kasiski dan index of coincidence |
| [XOR context](XOR%20Context.md) | operasi bitwise dan sifat involutif |
| [Single-byte XOR](Single-byte%20XOR.md) | brute-force key byte pada data toy |

Semua sandi klasik ini berguna untuk belajar pola dan modular arithmetic, tetapi tidak cocok melindungi data modern. XOR bukan enkripsi aman dengan sendirinya; keamanan one-time pad hanya berlaku ketika key benar-benar acak, sepanjang pesan, rahasia, dan tidak pernah dipakai ulang.
