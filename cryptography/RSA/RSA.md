# RSA

> RSA adalah primitive public-key yang mendukung skema encryption dan digital signature. Penggunaan yang aman bergantung pada key generation dan skema encoding terstandar seperti OAEP atau PSS; raw RSA tidak aman untuk aplikasi.

## Konsep dan parameter

Key tradisional dibangun dari prima rahasia `p` dan `q`, modulus `n=p*q`, serta public exponent `e`. Private exponent `d` dipilih sehingga `e*d ≡ 1 mod λ(n)`, dengan `λ(n)=lcm(p-1,q-1)`. Public key `(n,e)` boleh dibagikan; private key beserta faktor prima harus dilindungi.

Operasi RSA primitive untuk representative `m` adalah `c=m^e mod n` dan kebalikannya `m=c^d mod n`. Ini bukan langsung skema encryption: input perlu encoding/padding dengan properti keamanan.

## Contoh matematika toy

Pilih `p=61`, `q=53`, `n=3233`, `λ(n)=780`, `e=17`, dan `d=413`, karena `17*413 mod 780=1`. Untuk `m=65`, primitive menghasilkan ciphertext `2790` dan inverse kembali ke 65.

```python
p, q = 61, 53
n = p * q
lambda_n = 780
e, d = 17, pow(17, -1, lambda_n)
message = 65
ciphertext = pow(message, e, n)
recovered = pow(ciphertext, d, n)
print(n, d, ciphertext, recovered)
```

Output `3233 413 2790 65`. Angka ini hanya memeriksa relasi RSA dasar; kunci toy dapat difaktorkan seketika dan tidak memiliki padding.

## Encryption dan signatures

RSAES-OAEP mengacak dan meng-encode message sebelum RSA operation agar encryption memiliki semantic security sesuai parameter skema. RSASSA-PSS adalah skema signature berbasis encoding probabilistik. RSA encryption memberi confidentiality untuk recipient, sedangkan signature memberi authenticity/integrity; keduanya tidak boleh dicampur sebagai “encrypt with private key”. RFC 8017 mendefinisikan kedua skema.[RFC 8017](https://www.rfc-editor.org/rfc/rfc8017.html)

### RSA-OAEP dengan Python

Contoh menggunakan `cryptography` (`python -m pip install cryptography`). Key toy dibuat langsung untuk satu proses; aplikasi nyata perlu penyimpanan, rotasi, dan perlindungan key yang sesuai. OAEP membatasi ukuran plaintext per operasi; RSA biasanya dipakai untuk membungkus key simetris, bukan mengenkripsi file besar.

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()
message = b"secret kecil untuk latihan"
encryption_padding = padding.OAEP(
    mgf=padding.MGF1(hashes.SHA256()),
    algorithm=hashes.SHA256(),
    label=None,
)
ciphertext = public_key.encrypt(message, encryption_padding)
recovered = private_key.decrypt(ciphertext, encryption_padding)
print(recovered)
```

Output `b'secret kecil untuk latihan'`. Gunakan parameter OAEP yang sama saat decrypt. Jangan simpan private key plaintext pada aplikasi produksi.

## Key generation dan keamanan

Gunakan library terpelihara untuk menghasilkan key, bukan implementasi primality/randomness sendiri. Ukuran key ditentukan target keamanan dan standar saat pemakaian; 2048-bit adalah parameter yang sering dipakai untuk RSA modern, tetapi harus mengikuti kebijakan dan masa retensi. Hindari faktor terlalu dekat, reuse faktor lintas key, modulus reuse, random generator lemah, dan operasi CRT yang tidak dilindungi side-channel/fault.

RSA bukan post-quantum: algoritma Shor pada komputer kuantum fault-tolerant skala besar akan mengancam factoring RSA. Risiko masa depan tidak mengubah fakta bahwa key generation dan padding yang benar tetap diperlukan saat ini.

## Kesimpulan

RSA primitive adalah operasi modular, bukan protokol lengkap. Gunakan OAEP untuk encryption dan PSS untuk signature melalui API library; validasi ukuran key, format, randomness, serta implementasi sesuai standar.

## Referensi

- [RFC 8017, PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017.html) — IETF, November 2016; diakses 26 Desember 2026.
- [NIST SP 800-56B Rev. 2](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — NIST, Maret 2019; diperiksa 26 Desember 2026.
