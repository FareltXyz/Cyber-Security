# Caesar Cipher

> Caesar cipher adalah sandi substitusi monoalphabetic yang menggeser setiap huruf dengan jumlah posisi tetap. Ruang key-nya kecil sehingga seluruh key dapat dicoba dengan mudah.

## Model matematis

Petakan A=0 sampai Z=25. Untuk plaintext `P` dan key shift `k`, enkripsi `C=(P+k) mod 26`; dekripsi `P=(C-k) mod 26`. Operasi dilakukan per huruf. Implementasi perlu menetapkan apakah spasi, digit, dan tanda baca dipertahankan atau diubah.

## Contoh perhitungan

Untuk `H=7` dan `k=3`, `C=(7+3) mod 26=10`, yaitu `K`. Membaliknya memberi `(10-3) mod 26=7`, yaitu `H`.

```python
def shift_text(text, shift):
    result = []
    for char in text:
        if char.isascii() and char.isalpha():
            base = ord('A') if char.isupper() else ord('a')
            result.append(chr((ord(char) - base + shift) % 26 + base))
        else:
            result.append(char)
    return ''.join(result)

encrypted = shift_text("HELLO, LKS!", 3)
print(encrypted, shift_text(encrypted, -3))
```

Output `KHOOR, ONV! HELLO, LKS!`. Modulo menangani perputaran Z ke A dan nilai shift negatif saat decrypt.

## Analisis dan batasan

Ada hanya 25 shift nontrivial. Brute force semua kandidat mempertahankan bentuk kata dan biasanya jelas dari bahasa hasilnya. Caesar tidak aman untuk kerahasiaan; ROT13 hanyalah shift khusus dan bukan enkripsi.

## Referensi

- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/) — 1996; diakses 26 Desember 2026.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/) — 1996; diakses 26 Desember 2026.
