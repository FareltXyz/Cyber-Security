# Serangan DSA dari Nonce yang Dipakai Ulang

> DSA dan ECDSA sama-sama memakai nonce rahasia `k` untuk tiap signature. Pengulangan atau kebocoran nonce dapat mengungkap private key melalui persamaan modular linear.

DSA hanya dipertahankan untuk verifikasi signature lama pada FIPS 186-5; standar tersebut tidak menyetujui pembuatan signature DSA baru. Persamaan di sini dipakai untuk memahami signature historis/CTF.[FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final)

## Model DSA

Parameter DSA memakai prime `p`, prime subgroup order `q` yang membagi `p-1`, generator `g`, private key `x`, dan public key `y=g^x mod p`. Untuk message hash integer `z`, signer memilih `k` di `1..q-1`, lalu menghitung `r=(g^k mod p) mod q` dan `s=k^-1(z+x*r) mod q`.

Jika dua signature berbagi nonce sama `k`, maka `r` sama (dengan key/parameter sama). Dari `(r,s1,z1)` dan `(r,s2,z2)`:

```text
k = (z1-z2) * inverse(s1-s2, q) mod q
x = (s1*k-z1) * inverse(r, q) mod q
```

Nilai hash yang digunakan adalah integer sesuai transformasi standard DSA, bukan sembarang encoding string.

## Contoh aljabar toy

`q=101`, `x=17`, `k=29`, `r=7`, `z1=12`, `z2=44` menghasilkan `s1=8`, `s2=30`; recovery mengembalikan `k=29`, `x=17`.

```python
q = 101
x, k, r = 17, 29, 7
z1, z2 = 12, 44
s1 = (pow(k, -1, q) * (z1 + x * r)) % q
s2 = (pow(k, -1, q) * (z2 + x * r)) % q
k_found = ((z1 - z2) * pow(s1 - s2, -1, q)) % q
x_found = ((s1 * k_found - z1) * pow(r, -1, q)) % q
print(s1, s2, k_found, x_found)
```

Output `8 30 29 17`. Angka toy bukan parameter DSA valid untuk deployment; snippet hanya memverifikasi algebra modulo subgroup order.

## Penyebab dan mitigasi

Nonce reuse dapat berasal dari RNG buruk, race/state reset, implementasi cacat, atau pemakaian nonce lintas signature. Bias atau partial leakage juga bisa memungkinkan lattice attacks, tetapi bukan formula reuse sederhana ini. Gunakan nonce generation standar, deterministic DSA/ECDSA sesuai RFC 6979 bila sesuai profil, constant-time library, dan random source yang tepat untuk key generation. Deterministic nonce tidak membuat private key generation deterministic/aman tanpa entropy.

### Sign dan verify DSA legacy dengan Python

`cryptography` menyediakan API DSA untuk interoperability dan pembelajaran legacy (`python -m pip install cryptography`). FIPS 186-5 tidak menyetujui pembuatan signature DSA baru, jadi contoh ini bukan rekomendasi untuk sistem baru.

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import dsa

private_key = dsa.generate_private_key(key_size=2048)
public_key = private_key.public_key()
message = b"signature DSA untuk latihan"
signature = private_key.sign(message, hashes.SHA256())
public_key.verify(signature, message, hashes.SHA256())
print("signature valid")
```

Output `signature valid`. Verifier melempar `InvalidSignature` jika data atau signature tidak cocok. API menangani pemilihan nonce; kode aplikasi tidak boleh membuat `k` sendiri.

## Referensi

- [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979.html) — T. Pornin, IETF, Agustus 2013; definisi DSA/ECDSA dan deterministic nonce; diperiksa 26 Desember 2026.
- [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) — NIST, 2023; Digital Signature Standard; status diperiksa 26 Desember 2026.
- [DSA — cryptography documentation](https://cryptography.io/en/stable/hazmat/primitives/asymmetric/dsa/) — API generate/sign/verify; dokumentasi diperiksa 26 Desember 2026.
