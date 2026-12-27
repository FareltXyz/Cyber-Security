# Serangan pada RSA Signature

> RSA signature membuktikan asal dan integritas data melalui skema signature yang ditentukan. Raw RSA bukan skema tanda tangan; format encoding dan verifikasi yang longgar dapat membuka pemalsuan.

## RSA signature yang benar

RSA private operation pada encoding terstruktur menghasilkan signature `s`; verifier menghitung operasi public `s^e mod n` lalu memvalidasi encoding sesuai skema. RFC 8017 mendefinisikan RSASSA-PSS dan RSASSA-PKCS1-v1_5. Aplikasi harus memakai operasi `sign/verify` library, bukan menandatangani digest dengan perpangkatan RSA buatan sendiri.

## Kelas serangan

**Raw/textbook RSA.** Tanpa encoding, operasi RSA bersifat multiplicative: signature dari satu nilai dapat dikombinasikan secara aljabar untuk membuat signature atas nilai terkait. Penyerang dapat memilih representative yang struktur aplikasinya menerima; ini bukan pemalsuan terhadap skema standar yang diverifikasi ketat.

**Verifier PKCS #1 v1.5 yang longgar.** Skema v1.5 memerlukan struktur encoded message dan DigestInfo yang tepat. Verifier yang hanya mencari prefix/hash atau mengabaikan byte tertentu bisa menerima representative tidak valid. Serangan bergantung pada implementasi dan public exponent; jangan menggeneralisasi kerentanan pada semua verifier PKCS #1 v1.5.

**Hash/encoding confusion.** Ketidakcocokan hash identifier, canonicalization pesan, pemotongan digest, atau perbedaan antara format signature dapat membuat sistem menandatangani satu representasi dan memverifikasi representasi lain.

## Lab dan mitigasi

Untuk lab, gunakan key disposable dan uji fungsi verifikasi dengan test vector resmi serta signature yang byte-nya dimodifikasi. Jangan meminta target eksternal memverifikasi signature crafted. Gunakan PSS untuk sistem baru bila protokol mendukungnya, pilih hash kuat, validasi encoded message sepenuhnya lewat library, ikat algoritma/key ID pada protokol, dan tolak downgrade atau format ambigu. Jika interoperabilitas mensyaratkan PKCS #1 v1.5, ikuti verifier RFC secara penuh.

### Implementasi RSASSA-PSS

`cryptography` menggabungkan hashing dan encoding signature. Instal dengan `python -m pip install cryptography`.

```python
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()
message = b"pesan yang ditandatangani"
pss = padding.PSS(mgf=padding.MGF1(hashes.SHA256()),
                  salt_length=padding.PSS.MAX_LENGTH)
signature = private_key.sign(message, pss, hashes.SHA256())
try:
    public_key.verify(signature, message, pss, hashes.SHA256())
    print("signature valid")
except InvalidSignature:
    print("signature tidak valid")
```

Output `signature valid`. Untuk mendemonstrasikan penolakan, ubah `message` setelah signature dibuat: `verify()` akan melempar `InvalidSignature`. Kode tidak mengimplementasikan raw RSA.

## Batasan

PSS bukan kebal terhadap kesalahan implementasi, side-channel, key generation buruk, atau konfigurasi salah. Pergantian skema juga perlu dukungan protokol dan kompatibilitas sertifikat. RSA signature tidak mengenkripsi pesan; untuk confidentiality gunakan skema encryption terpisah.

## Referensi

- [RFC 8017, Sections 8–9](https://www.rfc-editor.org/rfc/rfc8017.html) — IETF, November 2016; definisi RSASSA; diakses 26 Desember 2026.
- [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) — NIST, Februari 2023; Digital Signature Standard; status diperiksa 26 Desember 2026.
- [On the Security of the PKCS#1 v1.5 Signature Scheme](https://eprint.iacr.org/2018/855.pdf) — IACR ePrint 2018/855; analisis proof/security context; diakses 26 Desember 2026.
- [RSA — cryptography documentation](https://cryptography.io/en/stable/hazmat/primitives/asymmetric/rsa/) — PSS sign/verify API; diperiksa 26 Desember 2026.
