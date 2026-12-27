# Mode AES dan Kesalahan Penggunaan

> AES adalah block cipher dengan ukuran blok tetap 128 bit. Mode operasi menentukan bagaimana primitive itu memproses pesan lebih panjang; mode yang hanya memberi confidentiality tidak otomatis memberi integritas.

## Pengertian Dasar

AES memetakan satu blok 128-bit ke satu blok ciphertext di bawah key 128, 192, atau 256 bit. Karena pesan umumnya lebih panjang dari satu blok, sebuah *mode of operation* mengatur hubungan antarblok, IV/nonce, dan perilaku pemrosesan. NIST SP 800-38A mendefinisikan ECB, CBC, CFB, OFB, dan CTR sebagai mode confidentiality untuk block cipher seperti AES.[NIST SP 800-38A](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38a.pdf)

## Konsep dan Istilah Penting

| Istilah | Arti |
| --- | --- |
| plaintext / ciphertext | Data sebelum / sesudah enkripsi. |
| block | Unit tetap AES, 128 bit atau 16 byte. |
| IV | Nilai awal mode; sifat wajibnya bergantung pada mode, biasanya unik atau tidak dapat diprediksi. |
| nonce | Nilai yang dipakai sekali pada konteks key tertentu; pada CTR/GCM keunikan sangat penting. |
| padding | Pengisian agar panjang cocok dengan blok; CTR dan GCM tidak memerlukan padding blok. |
| AEAD | *Authenticated Encryption with Associated Data*, memberi confidentiality dan autentikasi ciphertext serta AAD. |
| AAD | Data yang tidak dienkripsi tetapi ikut diautentikasi, misalnya header protokol. |

## Mekanisme dan Perbandingan

### ECB

ECB mengenkripsi tiap blok secara mandiri: `C_i = E_K(P_i)`. Blok plaintext yang sama dengan key sama menghasilkan ciphertext sama, sehingga pola berulang tetap tampak. ECB juga tidak mengautentikasi data. Jangan gunakan untuk mengenkripsi pesan umum.

### CBC

CBC menghitung `C_1 = E_K(P_1 XOR IV)` dan `C_i = E_K(P_i XOR C_(i-1))`. CBC memerlukan padding untuk pesan yang bukan kelipatan blok dan IV yang unpredictable untuk enkripsi semantik. CBC sendiri tidak menyediakan integritas; ciphertext yang dimodifikasi dapat mengubah plaintext. Kesalahan padding yang dapat diamati dapat menciptakan padding oracle.

### CTR

CTR menghitung `C_i = P_i XOR E_K(Nonce || Counter_i)`. Counter block tidak boleh berulang di bawah key yang sama. Jika nonce/counter dipakai ulang, stream key yang sama di-XOR dengan dua plaintext; relasi `C_1 XOR C_2 = P_1 XOR P_2` membocorkan relasi plaintext. CTR juga tidak mengautentikasi.

### GCM

GCM menggabungkan CTR untuk enkripsi dan GHASH untuk autentikasi. Ia AEAD dan dapat mengautentikasi AAD. NIST menyarankan desain nonce 96-bit sebagai jalur langsung; keunikan nonce di bawah key yang sama adalah syarat krusial. Reuse nonce merusak confidentiality CTR dan dapat melemahkan autentikasi secara serius.[NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) [NIST IR 8459](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8459.pdf)

| Mode | Kerahasiaan | Autentikasi bawaan | Kebutuhan penting |
| --- | --- | --- | --- |
| ECB | Ya, dengan kebocoran pola | Tidak | Hindari untuk data umum |
| CBC | Ya | Tidak | IV aman, padding aman, MAC terpisah bila diperlukan |
| CTR | Ya | Tidak | Counter block unik per key |
| GCM | Ya | Ya (AEAD) | Nonce unik per key dan verifikasi tag |

## Contoh Perhitungan XOR CTR

Angka di bawah hanya 8-bit agar hubungan terlihat; AES sebenarnya memakai blok 128-bit. Misalkan plaintext byte `P=0x41` dan keystream `S=0x2A`. Maka ciphertext `C=P XOR S=0x6B`; decrypt mengulang XOR: `C XOR S=P`.

```python
plaintext = 0x41
keystream = 0x2A
ciphertext = plaintext ^ keystream
recovered = ciphertext ^ keystream
print(hex(ciphertext), hex(recovered))
```

Output: `0x6b 0x41`. XOR bersifat involutif, sehingga XOR ciphertext dengan stream yang sama mengembalikan plaintext. Contoh ini menjelaskan operasi CTR, bukan implementasi AES atau contoh aman.

## Implementasi AES-GCM di Python

Contoh berikut menggunakan `cryptography` (`python -m pip install cryptography`). Nonce dibuat acak 12 byte untuk satu enkripsi. Aplikasi yang mengenkripsi berkali-kali di bawah key persisten harus mengelola nonce agar tidak pernah berulang; random nonce saja memiliki risiko collision yang meningkat dengan banyak pemakaian. `AESGCM.decrypt` menolak ciphertext/tag yang tidak valid.

```python
from os import urandom
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = AESGCM.generate_key(bit_length=128)
aesgcm = AESGCM(key)
nonce = urandom(12)
plaintext = b"catatan lab"
aad = b"format=v1"

ciphertext_and_tag = aesgcm.encrypt(nonce, plaintext, aad)
recovered = aesgcm.decrypt(nonce, ciphertext_and_tag, aad)
print(recovered)
```

Output yang diharapkan `b'catatan lab'`. API mengembalikan ciphertext dengan tag terpasang. Nonce dan AAD yang sama harus diberikan saat decrypt. Jangan menangkap kegagalan autentikasi lalu tetap menggunakan hasil parsial; operasi dekripsi harus dianggap gagal seluruhnya.

## Analisis Kesalahan dan Mitigasi

Jika data terdekripsi salah, periksa key, nonce, AAD, format penyimpanan, dan apakah tag disertakan tanpa pemotongan. GCM tidak memerlukan padding; menambah padding manual biasanya kesalahan format. Untuk CBC atau CTR lama yang tidak bisa diganti, autentikasi ciphertext dengan konstruksi teruji dan verifikasi MAC sebelum memproses plaintext. Hindari detail error yang membedakan kegagalan padding dan MAC.

Gunakan AEAD yang disediakan library, misalnya AES-GCM atau ChaCha20-Poly1305 bila sesuai protokol. Buat aturan nonce per key, simpan nonce bersama ciphertext karena nonce bukan rahasia, rotasi key secara terencana, dan ikat metadata penting sebagai AAD. Mode mode klasik di SP 800-38A menyediakan confidentiality; jangan menyimpulkan bahwa ia juga menjamin integritas. Draft revisi SP 800-38A yang dipublikasikan untuk komentar pada 2026 mengusulkan pembatasan ECB; status dokumen harus diperiksa kembali ketika kebijakan kepatuhan menjadi persyaratan.[NIST draft SP 800-38A Rev. 1](https://csrc.nist.gov/pubs/sp/800/38/a/r1/ipd)

## Kesimpulan

Keamanan AES dalam aplikasi bergantung pada mode, pengelolaan nonce/IV, autentikasi, dan penanganan error. ECB membocorkan pola, CBC/CTR tidak memberi autentikasi, sedangkan GCM memberi AEAD tetapi sangat bergantung pada nonce unik.

## Referensi

- [FIPS 197, Advanced Encryption Standard](https://csrc.nist.gov/pubs/fips/197/final) — NIST, 2001; diperbarui 2023 tanpa perubahan teknis; diperiksa 26 Desember 2026.
- [SP 800-38A, Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38a.pdf) — NIST, 2001; diakses 26 Desember 2026.
- [SP 800-38D, GCM and GMAC](https://csrc.nist.gov/pubs/sp/800/38/d/final) — NIST, 2007; laman publikasi diperiksa 26 Desember 2026.
- [NIST IR 8459, Block Cipher Modes of Operation in the NIST SP 800-38 Series](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8459.pdf) — NIST, September 2024; diakses 26 Desember 2026.
- [SP 800-38A Rev. 1 Initial Public Draft](https://csrc.nist.gov/pubs/sp/800/38/a/r1/ipd) — NIST, draft 2026; status draft diperiksa 26 Desember 2026.
