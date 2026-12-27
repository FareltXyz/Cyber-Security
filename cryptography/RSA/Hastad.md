# Håstad's Broadcast Attack

> Håstad's broadcast attack memulihkan pesan yang sama dari beberapa ciphertext textbook RSA bila eksponen publik kecil, modulus penerima berbeda dan pairwise coprime, serta nilai pesan tidak diproteksi padding probabilistik.

## Model serangan

Setiap penerima memiliki `n_i` berbeda, memakai eksponen publik `e` yang sama, dan menerima representative yang sama `m`. Ciphertext memenuhi `c_i = m^e mod n_i`. Dengan sedikitnya `e` sampel dan `gcd(n_i,n_j)=1`, Chinese Remainder Theorem menggabungkan residu menjadi `x = m^e mod N`, dengan `N=product(n_i)`. Jika `m^e < N`, maka `x` adalah nilai integer `m^e` tanpa reduksi, sehingga akar integer ke-e memulihkan `m`.

## Contoh hitung kecil

Pilih `m=42`, `e=3`, modulus `101`, `103`, dan `107`. Ciphertext masing-masing adalah `42^3 mod n_i`. CRT menghasilkan `74088` karena `42^3=74088` dan nilai itu lebih kecil daripada `101*103*107`.

```python
from math import prod

m, e = 42, 3
moduli = [101, 103, 107]
ciphertexts = [pow(m, e, n) for n in moduli]
N = prod(moduli)
x = sum(c * (N // n) * pow(N // n, -1, n)
        for c, n in zip(ciphertexts, moduli)) % N
root = 0
while (root + 1) ** e <= x:
    root += 1
print(ciphertexts, x, root, root ** e == x)
```

Untuk contoh ini output ciphertext `[55, 31, 44]`, CRT result `74088`, dan root `42`, dengan pemeriksaan bernilai `True`. Loop kecil tersebut mencari floor integer cube root secara eksak untuk toy value ini. Pada software nyata gunakan algoritma integer-root eksak yang sesuai.

## Prasyarat dan batasan

Pesan internal RSA harus identik, terdapat minimal `e` pasangan ciphertext/modulus, modulus pairwise coprime, dan raw RSA digunakan tanpa OAEP. Jika `m^e` lebih besar dari `N`, nilai CRT bukan langsung `m^e`; bentuk dasar tidak berlaku. Jika ada modulus berbagi faktor, GCD dapat mengungkap masalah key generation terpisah.

## Mitigasi

Gunakan RSAES-OAEP sesuai RFC 8017, yang mengacak representative sehingga pesan aplikasi sama tidak menjadi representative raw yang sama. Jangan mengenkripsi representative RSA langsung atau membuat padding sendiri. Mengubah eksponen publik saja bukan pengganti OAEP.

## Referensi

- [RFC 8017, RSAES-OAEP](https://www.rfc-editor.org/rfc/rfc8017.html#section-7.1) — IETF, November 2016; diperiksa 26 Desember 2026.
- Johan Håstad, “On Using RSA with Low Exponent in a Public Key Network,” CRYPTO 1985.
