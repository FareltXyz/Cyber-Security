# Atbash Cipher

> Atbash membalik alfabet: A↔Z, B↔Y, dan seterusnya. Tidak ada secret key; transformasinya self-inverse dan hanya cocok untuk teka-teki atau pengenalan substitution.

## Rumus dan contoh

Untuk huruf alfabet Latin dengan indeks `x` dari 0 sampai 25, hasilnya `y=25-x`. Karena operasi yang sama membalik lagi, enkripsi dan dekripsi identik. Contoh `KOPI` menjadi `PLKR`.

```python
def atbash(text):
    output = []
    for char in text:
        if 'A' <= char <= 'Z':
            output.append(chr(ord('Z') - (ord(char) - ord('A'))))
        elif 'a' <= char <= 'z':
            output.append(chr(ord('z') - (ord(char) - ord('a'))))
        else:
            output.append(char)
    return ''.join(output)

encoded = atbash("KOPI!")
print(encoded, atbash(encoded))
```

Output `PLKR! KOPI!`. Tanda baca dan spasi dipertahankan; alfabet lain memerlukan pemetaan tersendiri.

## Asal nama dan keamanan

Nama Atbash berasal dari pasangan huruf Ibrani aleph–taw dan bet–shin. Pada alfabet Latin, karena mapping tetap dan diketahui, siapa pun dapat membalik ciphertext tanpa menebak key. Tidak menawarkan confidentiality.

## Referensi

- [Atbash](https://www.biblicaltraining.org/library/atbash) — BiblicalTraining Encyclopedia; diakses 26 Desember 2026.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — 1996; diakses 26 Desember 2026.
