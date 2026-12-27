# Single-byte XOR

> Single-byte XOR mengenkripsi tiap byte dengan satu byte key yang berulang. Ruang key hanya 256 kemungkinan, sehingga bisa dicoba seluruhnya; kualitas tebakan bahasa tetap perlu diuji.

## Mekanisme

Untuk tiap byte `P_i`, ciphertext `C_i=P_i XOR k`, dengan `k` satu nilai 0–255. Decrypt memakai operasi sama. Dalam CTF, ciphertext sering ditulis hex atau Base64; decode representation sebelum XOR.

## Demo exhaustive search

```python
ciphertext = bytes.fromhex("0b1e1e0b0901")
for key in range(256):
    candidate = bytes(byte ^ key for byte in ciphertext)
    try:
        text = candidate.decode("ascii")
    except UnicodeDecodeError:
        continue
    if text.isprintable():
        print(key, text)
```

Salah satu hasil yang dicetak adalah key `74` dengan teks `ATTACK`. Output lain dapat lolos printable filter; ranking berdasarkan bahasa lebih baik daripada memilih satu hasil berdasarkan tebakan tunggal.

## Batasan

Single-byte XOR bukan secure encryption. Pada data biner, ASCII filter tidak berlaku; pada teks pendek, banyak kandidat ambigu. Contoh ini hanya untuk ciphertext toy/CTF berizin.

## Referensi

- [Cryptopals Set 1](https://cryptopals.com/sets/1) — NCC Group, tantangan XOR edukasi; diperiksa 26 Desember 2026.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — 1996; diakses 26 Desember 2026.
