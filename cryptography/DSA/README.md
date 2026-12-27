# DSA dan Digital Signature

Folder ini mengelompokkan serangan terhadap algoritma tanda tangan dari kisi-kisi, termasuk DSA/ECDSA dan RSA signature. DSA/ECDSA memakai nonce per signature; RSA signature memakai padding/encoding yang berbeda dari RSA encryption.

Catatan standar: FIPS 186-5 tidak lagi menyetujui DSA untuk membuat signature baru; DSA hanya dipertahankan untuk verifikasi signature lama. DSA nonce reuse di catatan berikut adalah materi analisis/CTF, bukan rekomendasi penggunaan.[FIPS 186-5](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf)

| Materi | Ruang lingkup |
| --- | --- |
| [DSA nonce reuse](DSA%20-%20Nonce%20Reuse.md) | reuse/predictability `k`, same recovery algebra on subgroup order `q` |
| [ECDSA nonce reuse](ECDSA%20-%20Reuse%20Nonce%20dan%20Pemulihan%20Kunci.md) | relasi signature, pemulihan key jika `k` berulang, mitigasi deterministic nonce |
| [RSA signature attacks](RSA%20Signature%20Attacks.md) | raw RSA, PKCS #1 v1.5 verification flaws, PSS |

FIPS 186-5 mencakup ECDSA, EdDSA, dan RSA signature; RFC 6979 membahas deterministic DSA/ECDSA; RFC 8017 menentukan RSA signature schemes.[FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979.html) [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017.html)
