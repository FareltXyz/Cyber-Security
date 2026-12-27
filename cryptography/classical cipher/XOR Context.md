# XOR dalam Kriptografi

> XOR adalah operasi bitwise dengan sifat `a XOR a = 0` dan `a XOR 0 = a`. Sifat ini muncul pada stream cipher, CTR, dan one-time pad, tetapi XOR sendiri bukan cipher yang aman.

## Tabel dan sifat

| A | B | A XOR B |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

XOR bersifat komutatif dan asosiatif. Jika `C=P XOR K`, maka `P=C XOR K`, sebab `(P XOR K) XOR K=P`.

## Contoh byte

`0x41 XOR 0x2A = 0x6B`; lalu `0x6B XOR 0x2A=0x41`.

```python
plaintext = 0x41
key_byte = 0x2A
ciphertext = plaintext ^ key_byte
print(hex(ciphertext), hex(ciphertext ^ key_byte))
```

Output `0x6b 0x41`. Untuk byte string, XOR dilakukan byte per byte dan panjang operands perlu ditangani eksplisit.

## Reuse key dan one-time pad

Jika key byte sama dipakai pada dua pesan, `C1 XOR C2=P1 XOR P2`; struktur bahasa atau known plaintext dapat membocorkan pesan lain. One-time pad memiliki keamanan informasi-teoretis hanya saat key benar-benar uniform acak, sama panjang dengan pesan, rahasia, dan dipakai sekali. Key reuse membatalkan syarat itu.

## Referensi

- [NIST SP 800-38A](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38a.pdf) — XOR pada mode operasi; diakses 26 Desember 2026.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — 1996; diakses 26 Desember 2026.
