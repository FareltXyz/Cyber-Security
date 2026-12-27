# Smart's Attack pada Anomalous Elliptic Curve

> Smart's attack menyelesaikan Elliptic Curve Discrete Logarithm Problem (ECDLP) dengan efisien pada kelas kurva khusus yang disebut anomalous, ketika kurva di atas field prima F_p memiliki tepat p titik. Ini bukan serangan umum terhadap ECC yang dipilih dengan benar.

## Pengertian Dasar

ECDLP: diketahui kurva `E`, titik generator `G`, dan titik `Q=dG`, cari scalar `d`. Keamanan ECC standar bergantung pada sulitnya masalah ini untuk parameter yang dipilih. Smart (1999), serta Semaev dan Satoh–Araki secara independen, memberi metode polynomial-time untuk kurva anomalous di field prima, yaitu kurva dengan `#E(F_p)=p` (trace Frobenius satu). Sumber akademik menjelaskan serangan memakai lifting ke p-adic numbers.[Leprévost dkk., Generating Anomalous Elliptic Curves](https://www.monnerat.info/publications/anomalous.pdf)

## Konsep yang Dibutuhkan

Kurva Weierstrass sederhana di field `F_p` dapat ditulis `y^2 = x^3 + a*x + b mod p`, dengan syarat discriminant tidak nol agar kurva nonsingular. `E(F_p)` adalah himpunan titik kurva bersama titik infinity `O`; operasi grupnya adalah penjumlahan titik. `#E(F_p)` menyatakan jumlah titik, bukan ukuran field koordinat saja.

Trace Frobenius `t` berhubungan dengan jumlah titik melalui:

$$\#E(\mathbb{F}_p)=p+1-t$$

Maka anomalous curve memenuhi `t=1` dan `#E(F_p)=p`. Pada kurva umum jumlah titik berada dalam batas Hasse: `p + 1 - 2*sqrt(p) <= #E(F_p) <= p + 1 + 2*sqrt(p)`. Syarat anomalous adalah pengecualian khusus yang membuat struktur dapat dipetakan ke struktur aditif yang lebih mudah diselesaikan.

## Gambaran Mekanisme Smart's Attack

Smart's attack mengangkat kurva dan titik dari field hingga `F_p` ke ring p-adic, yaitu representasi yang mempertahankan informasi modulo pangkat `p`. Pada lift yang tepat, titik hasil operasi `pP` jatuh dekat identitas dalam kernel reduksi. Pemetaan formal-group dari lingkungan identitas ke bilangan p-adic mengubah operasi penjumlahan titik menjadi penjumlahan koordinat lokal. Relasi `Q=dG` kemudian dapat diterjemahkan menjadi rasio nilai lokal, sehingga `d mod p` dapat diperoleh dengan pembagian modular.

Langkah tepat membutuhkan pemilihan lift kurva dan titik, aritmetika p-adic dengan presisi yang cukup, serta rumus parameter formal-group. Kesalahan pada lift dapat menghasilkan nilai diskret log yang keliru. Pembahasan ringkas ini menjelaskan penyebab kelemahan; implementasi attack lengkap sebaiknya dipelajari dari paper asli dan dijalankan pada kurva toy yang dibuat untuk lab.

```mermaid
flowchart LR
    A[Curve dan titik di F_p] --> B[Periksa #E(F_p)=p]
    B --> C[Lift ke ring p-adic]
    C --> D[Map titik dekat identitas ke koordinat lokal]
    D --> E[Ubah Q=dG menjadi relasi aditif]
    E --> F[Pulihkan d mod p]
```

## Kondisi Rentan dan Perbandingan dengan Serangan Lain

Serangan ini hanya berlaku bila kurva adalah anomalous dan asumsi input sesuai algoritma. Mengetahui bahwa curve field berukuran prima `p` tidak cukup. Bila `#E(F_p)` bukan `p`, Smart's attack tidak langsung berlaku. Serangan umum seperti Pollard rho berlaku luas pada grup dengan orde prima, tetapi memerlukan kira-kira akar kuadrat orde grup operasi; Smart memanfaatkan struktur khusus dan karenanya tidak sebanding sebagai serangan universal.

| Pemeriksaan | Makna |
| --- | --- |
| `#E(F_p) = p` | Kurva anomalous untuk serangan ini. |
| Orde subgroup generator `G` | Menentukan ruang private scalar dan subgroup yang digunakan protokol. |
| Kurva nonsingular | Menghindari objek yang bukan elliptic curve yang valid. |
| Asal parameter | Membantu mendeteksi parameter custom atau manipulasi, tetapi tidak menggantikan pemeriksaan matematis. |

## Analisis di Lab dan Batasan

Pada lab lokal, gunakan SageMath atau perangkat matematika yang dapat menghitung order kurva di `F_p`, lalu uji hanya kurva kecil yang dibuat untuk pembelajaran. Pastikan hasil `#E(F_p)` diverifikasi secara independen, generator berada pada subgroup yang dimaksud, dan recovered scalar memenuhi `dG=Q`. Jangan menguji key atau layanan pihak lain tanpa izin.

Materi ini tidak memberikan script lengkap Smart attack karena komponen p-adic lifting sensitif terhadap representasi dan presisi; kode generik yang tidak diverifikasi mudah terlihat meyakinkan tetapi salah. Paper akademik di referensi adalah acuan implementasi, bukan klaim bahwa contoh di sini telah menjalankan eksperimen.

### Memeriksa kurva toy dan mencoba ECDLP dengan brute force

Kode berikut menghitung titik kurva `y^2=x^3+3x+2 mod 5`, lalu mencari scalar kecil dengan penjumlahan titik. Kurva ini anomalous karena ada tepat 5 titik termasuk titik infinity. Pencarian scalar dilakukan brute force karena grup hanya berukuran 5; kode ini **bukan implementasi Smart's attack** dan tidak memakai p-adic lifting.

```python
p, a, b = 5, 3, 2
points = [None] + [(x, y) for x in range(p) for y in range(p)
                   if (y * y - (x * x * x + a * x + b)) % p == 0]
G = (1, 1)

def add(P, Q):
    if P is None:
        return Q
    if Q is None:
        return P
    x1, y1 = P
    x2, y2 = Q
    if x1 == x2 and (y1 + y2) % p == 0:
        return None
    if P == Q:
        slope = ((3 * x1 * x1 + a) * pow(2 * y1, -1, p)) % p
    else:
        slope = ((y2 - y1) * pow(x2 - x1, -1, p)) % p
    x3 = (slope * slope - x1 - x2) % p
    y3 = (slope * (x1 - x3) - y1) % p
    return x3, y3

Q = add(G, add(G, G))
current = None
recovered = None
for scalar in range(1, len(points) + 1):
    current = add(current, G)
    if current == Q:
        recovered = scalar
        break
print(len(points), Q, recovered)
```

Output `5 (2, 1) 3`: enumerasi menemukan `#E(F_5)=5`, dan toy brute force mendapatkan `Q=3G`. Pada kurva produksi, grup besar membuat brute force tidak praktis; Smart's attack menggunakan struktur anomalous curve dan p-adic lifting.

## Mitigasi dan Praktik Baik

Gunakan kurva dan parameter dari standar tepercaya serta implementasi yang memvalidasi parameter/domain dan titik sesuai protokol. Kurva standar lazimnya dirancang agar subgroup memiliki order besar dan menghindari kelas khusus seperti anomalous curve. Untuk parameter custom, hitung jumlah titik dan order subgroup dengan metode tepercaya, tinjau proses generasi parameter, dan jangan menerima klaim “kurva kuat” tanpa verifikasi.

Smart's attack hanya menilai kelemahan ECDLP pada kelas kurva khusus. Ia tidak membahas nonce ECDSA yang buruk, invalid-curve attack, side-channel, kesalahan encoding, atau pencurian private key; semua itu masalah berbeda.

## Kesimpulan

Smart's attack menunjukkan bahwa ECC aman karena masalah matematisnya sulit pada grup yang tepat, bukan karena semua kurva eliptik memiliki kesulitan sama. Trace satu menghasilkan `#E(F_p)=p`, kondisi khusus yang membuat ECDLP dapat diselesaikan lewat p-adic lifting. Kurva standar dan validasi parameter mencegah kelas kelemahan ini.

## Referensi

- [Generating Anomalous Elliptic Curves](https://www.monnerat.info/publications/anomalous.pdf) — Franck Leprévost, Jean Monnerat, Sébastien Varrette, dan Serge Vaudenay, naskah 2004; bagian yang merangkum Smart's attack diperiksa 26 Desember 2026.
- [NIST SP 800-186, Elliptic Curve Domain Parameters](https://csrc.nist.gov/pubs/sp/800/186/final) — NIST, Februari 2023; status diperiksa 26 Desember 2026.
