# Vigenère Cipher

> Vigenère memakai rangkaian shift yang ditentukan oleh key berulang. Ia menyamarkan frekuensi huruf tunggal lebih baik daripada Caesar, tetapi periodisitas key memungkinkan analisis Kasiski dan index of coincidence.

## Model matematis

Petakan huruf `A=0..Z=25`. Untuk plaintext `P_i` dan key `K_i`, `C_i=(P_i+K_i) mod 26`; decrypt `P_i=(C_i-K_i) mod 26`. Key diulang agar sepanjang teks. Konvensi contoh ini hanya menggeser huruf dan mempertahankan karakter nonhuruf.

## Contoh

Plaintext `ATTACKATDAWN`, key `LEMON` diulang menjadi `LEMONLEMONLE`, ciphertext `LXFOPVEFRNHR`.

```python
def vigenere(text, key, decrypt=False):
    key = ''.join(ch.upper() for ch in key if ch.isascii() and ch.isalpha())
    if not key:
        raise ValueError("Key harus memiliki huruf A-Z.")
    result, position = [], 0
    direction = -1 if decrypt else 1
    for char in text:
        if char.isascii() and char.isalpha():
            base = ord('A') if char.isupper() else ord('a')
            shift = ord(key[position % len(key)]) - ord('A')
            result.append(chr((ord(char) - base + direction * shift) % 26 + base))
            position += 1
        else:
            result.append(char)
    return ''.join(result)

ciphertext = vigenere("ATTACKATDAWN", "LEMON")
print(ciphertext, vigenere(ciphertext, "LEMON", decrypt=True))
```

Output `LXFOPVEFRNHR ATTACKATDAWN`. Key position maju hanya saat huruf diproses.

## Kasiski dan panjang key

Jika potongan plaintext berulang sejajar dengan posisi key sama, ciphertext dapat memperlihatkan potongan berulang. Kasiski examination mencari jarak pengulangan dan faktor persekutuan sebagai kandidat panjang key; index of coincidence dapat membantu menguji kandidat. Keduanya heuristik: ciphertext pendek atau key acak panjang dapat mengurangi sinyal.

## Sejarah dan batasan

Sandi ini sering dikaitkan dengan Blaise de Vigenère, tetapi bentuk yang kini disebut Vigenère lebih awal dijelaskan oleh Giovan Battista Bellaso pada abad ke-16. Vigenère tetap cipher klasik yang rentan; key berulang bukan one-time pad.

## Referensi

- [Trithemius, Bellaso, Vigenère: Origins of the Polyalphabetic Ciphers](https://ep.liu.se/ecp/171/007/ecp2020_171_007.pdf) — Paolo Bonavoglia, HistoCrypt 2020; diakses 26 Desember 2026.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/) — 1996; diakses 26 Desember 2026.
