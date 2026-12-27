# ECDSA: Reuse Nonce dan Pemulihan Kunci

> ECDSA menggunakan nonce rahasia baru pada setiap signature. Jika signer memakai nonce yang sama untuk dua pesan berbeda dengan private key yang sama, persamaan signature memungkinkan pemulihan nonce dan private key.

## Pengertian Dasar

ECDSA adalah skema digital signature berbasis kurva eliptik. Signature mendukung pemeriksaan integritas pesan dan autentikasi pemegang public key; signature bukan enkripsi. NIST FIPS 186-5 menetapkan ECDSA sebagai salah satu teknik tanda tangan yang disetujui.[NIST FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final)

## Notasi dan Cara Kerja

Misalkan kurva memiliki generator `G` dengan order `n`. Signer menyimpan private scalar `d` dan public key `Q=dG`. Untuk digest pesan `z`, signer memilih nonce rahasia `k` pada rentang `1 <= k < n`, lalu menghitung:

$$r=x(kG)\bmod n,\qquad s=k^{-1}(z+rd)\bmod n$$

Signature adalah pasangan `(r,s)`. Setiap invers dan operasi scalar pada persamaan signature dilakukan modulo `n`. `k` berbeda dari `d`, tetapi sama-sama rahasia. Jika `k` terulang, `r` biasanya sama karena `r` ditentukan oleh titik `kG`.

## Dampak Reuse Nonce

Untuk dua pesan dengan digest `z1` dan `z2`, signature `(r,s1)` dan `(r,s2)` dengan `r` sama, asumsi nonce identik `k`, menghasilkan:

$$s_1=k^{-1}(z_1+rd)\bmod n,\quad s_2=k^{-1}(z_2+rd)\bmod n$$

Kurangi kedua persamaan:

$$k=(z_1-z_2)(s_1-s_2)^{-1}\bmod n$$

Kemudian:

$$d=(s_1k-z_1)r^{-1}\bmod n$$

Formula perlu menangani representasi `s` yang mungkin dinormalisasi menjadi low-S; perubahan tanda dapat mengubah hubungan aljabarnya, sehingga investigasi signature nyata harus memperhitungkan aturan encoding/normalisasi protokol.

## Contoh Hitung Toy

Simulasi ini hanya menunjukkan aljabar scalar signature, bukan kurva produksi. Pilih `n=101`, private scalar `d=17`, nonce `k=29`, digest `z1=12`, `z2=44`, dan `r=7` (anggap `r` berasal dari `x(kG) mod n` pada grup toy). Hitung `s` dengan modular inverse, lalu pulihkan `k` dan `d` dari pasangan signature.

```python
n = 101
d, k, r = 17, 29, 7
z1, z2 = 12, 44
s1 = (pow(k, -1, n) * (z1 + r * d)) % n
s2 = (pow(k, -1, n) * (z2 + r * d)) % n
k_recovered = ((z1 - z2) * pow(s1 - s2, -1, n)) % n
d_recovered = ((s1 * k_recovered - z1) * pow(r, -1, n)) % n
print(s1, s2, k_recovered, d_recovered)
```

Output `8 30 29 17`. Variabel memakai aritmetika modulo `n`; perhitungan memverifikasi persamaan scalar. Pada ECDSA sungguhan, `r` harus berasal dari operasi kurva dan validasi signature/key mengikuti standar.

## Kondisi, Analisis, dan Batasan

Reuse nonce dapat disebabkan RNG rusak, state generator berulang setelah restart/fork, bug implementasi, atau pengelolaan concurrency yang keliru. Nonce yang bias atau bocor sebagian juga dapat mengancam private key melalui teknik yang lebih kompleks, tetapi bukan formula reuse sederhana di atas. Jangan menyimpulkan reuse hanya dari kesamaan `r` tanpa memastikan kunci, curve, dan kemungkinan representasi/format signature yang sama.

Dalam audit lab, kelompokkan signature menurut public key, curve, dan `r`; identifikasi pesan/digest tepat; konfirmasi versi signature dan normalisasi; lalu gunakan data sintetis untuk menguji persamaan. Jika ditemukan indikasi pada sistem nyata, perlakukan private key sebagai kompromi: hentikan signing, rotasi/revoke key, dan telusuri signature terdampak.

## Mitigasi

RFC 6979 menetapkan cara deterministik membentuk nonce dari private key dan digest dengan HMAC, dan signature tetap kompatibel dengan verifier ECDSA biasa.[RFC 6979](https://www.rfc-editor.org/rfc/rfc6979.html) Deterministic nonce menghindari kebutuhan RNG pada setiap signing, tetapi tidak memperbaiki private key yang lemah, kebocoran side-channel, implementasi salah, atau key-generation yang buruk. RFC 6979 menegaskan key generation tetap membutuhkan randomness kuat.

Gunakan implementasi ECDSA library yang matang, deterministic signing jika protokol/library mendukungnya, constant-time implementation, validasi input sesuai standar, serta test vector. Lindungi private key dan hindari logging nonce. FIPS 186-5 versi yang diperiksa masih tercantum sebagai standar final; NIST memberi planning note pada Desember 2026 bahwa isu errata akan dikoreksi dalam pembaruan berikutnya.[Status FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final)

## Sign dan verify ECDSA dengan Python

Kode berikut menggunakan P-256 dan SHA-256 melalui `cryptography` (`python -m pip install cryptography`). API menangani pembuatan nonce. Mode deterministic RFC 6979 dapat dipilih pada versi/library yang mendukungnya; default signing tetap harus menggunakan library yang tepat dan RNG sistem.

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec

private_key = ec.generate_private_key(ec.SECP256R1())
public_key = private_key.public_key()
message = b"dokumen latihan"
signature = private_key.sign(message, ec.ECDSA(hashes.SHA256()))
public_key.verify(signature, message, ec.ECDSA(hashes.SHA256()))
print("signature valid")
```

Output `signature valid`. Signature ECDSA dikodekan DER oleh library ini. Mengubah satu byte pesan menyebabkan verifier melempar `InvalidSignature`; jangan mengandalkan kesamaan byte signature sebagai uji validitas.

## Kesimpulan

ECDSA bergantung pada nonce yang rahasia dan tidak terulang. Dua signature yang memakai nonce sama dapat mengungkap private scalar lewat aritmetika modular sederhana. Pencegahan utama adalah implementasi standar, nonce generation yang tepat, dan respons rotasi segera bila reuse terdeteksi.

## Referensi

- [FIPS 186-5, Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final) — NIST, 3 Februari 2023; status diperiksa 26 Desember 2026.
- [RFC 6979, Deterministic Usage of DSA and ECDSA](https://www.rfc-editor.org/rfc/rfc6979.html) — T. Pornin, IETF, Agustus 2013; diakses 26 Desember 2026.
- [ECDSA: Handle with Care](https://blog.trailofbits.com/2020/06/11/ecdsa-handle-with-care/) — Trail of Bits, Juni 2020; diakses 26 Desember 2026.
- [Elliptic curve cryptography — cryptography documentation](https://cryptography.io/en/stable/hazmat/primitives/asymmetric/ec/) — API ECDSA sign/verify; diperiksa 26 Desember 2026.
