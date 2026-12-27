# Linear Feedback Shift Register (LFSR)

> Linear Feedback Shift Register (LFSR) adalah generator deterministik yang memperbarui state bit dengan operasi linear di atas GF(2). LFSR berguna untuk memahami PRNG dan stream cipher, tetapi output LFSR dasar dapat dipulihkan dari sejumlah bit yang cukup sehingga tidak cocok untuk menghasilkan rahasia kriptografis.

## Pengertian Dasar

LFSR adalah register geser yang bit masuknya dihitung dari XOR beberapa bit state sebelumnya. Register berisi sejumlah tahap flip-flop; setiap clock menggeser isi register, lalu bit feedback mengisi tahap yang kosong. Karena semua operasi deterministik, seed dan aturan feedback yang sama selalu menghasilkan urutan yang sama.

LFSR menghasilkan **pseudorandom sequence**: urutannya deterministik, tetapi pada periode tertentu beberapa sifat statistiknya dapat menyerupai urutan acak. Sifat statistik yang baik atau periode panjang tidak otomatis berarti urutan itu sulit diprediksi. Pada LFSR, hubungan linear antarbit justru membuat state dan polinomial feedback dapat dipulihkan secara efisien dari output yang cukup.

LFSR dipakai dalam rangkaian digital, pembangkit pola uji, scrambling, dan konstruksi stream cipher tertentu. Materi ini membahas LFSR sebagai PRNG dan objek analisis kriptografi. Untuk kebutuhan kriptografi nyata, gunakan DRBG yang dirancang dan direkomendasikan untuk tujuan tersebut, bukan LFSR polos. NIST SP 800-90A Rev. 1 menetapkan mekanisme DRBG berbasis hash atau block cipher; [NIST menjelaskan ruang lingkup SP 800-90A](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final).

## Konsep dan Istilah Penting

| Istilah | Makna |
|---|---|
| State | Isi seluruh tahap register pada satu saat. Untuk register berukuran \(n\), state adalah vektor \(n\) bit. |
| Seed | State awal. Seed menentukan seluruh urutan berikutnya. |
| Tap | Posisi bit state yang ikut dihitung ke feedback. |
| Feedback | Bit baru hasil XOR tap pada LFSR biner. |
| Output / keystream | Bit atau nilai yang dikeluarkan setiap clock. Definisi posisi output harus dinyatakan karena konvensi implementasi berbeda. |
| Feedback polynomial | Polinomial di GF(2) yang merepresentasikan relasi rekuren. |
| Periode | Jumlah state berbeda yang dilalui sebelum state terulang. |
| Linear complexity | Panjang LFSR terpendek yang dapat menghasilkan suatu urutan. |
| m-sequence | Urutan dengan panjang maksimum \(2^n-1\) dari LFSR \(n\)-bit dengan polinomial primitif dan seed bukan nol. |

GF(2) adalah finite field yang elemennya hanya 0 dan 1. Penjumlahan di GF(2) sama dengan XOR: \(1+1=0\), \(1+0=1\). Tidak ada carry seperti pada penjumlahan bilangan biasa.

![Diagram LFSR Fibonacci 16-bit](https://commons.wikimedia.org/wiki/Special:FilePath/LFSR-F16.svg)

*Diagram LFSR konfigurasi Fibonacci 16-bit. Gambar CC0 dari [Wikimedia Commons, LFSR-F16.svg](https://commons.wikimedia.org/wiki/File:LFSR-F16.svg). Tap dan arah shift pada diagram mengikuti contoh diagram tersebut; detail implementasi dapat memakai konvensi berbeda.*

## Cara Kerja

Pada konfigurasi Fibonacci, satu feedback dihitung dengan XOR atas tap yang dipilih, kemudian dimasukkan pada satu ujung register. Bit pada ujung lain dapat menjadi output. Misalkan state saat ini \((a_1,a_2,\ldots,a_n)\), outputnya \(a_1\), dan bit baru adalah

$$
f_t = c_1a_1 \oplus c_2a_2 \oplus \cdots \oplus c_na_n,
$$

di mana setiap \(c_i\in\{0,1\}\) menentukan apakah posisi tersebut adalah tap. Pada konvensi contoh di bawah, state berikutnya adalah \((a_2,a_3,\ldots,a_n,f_t)\). Perubahan urutan state, sisi output, atau penomoran tap dapat mengubah bentuk persamaan/polinomial yang ditulis, walaupun rangkaian yang ekuivalen dapat menghasilkan urutan yang sama dengan pergeseran fase.

```mermaid
flowchart LR
    A[State saat ini] --> B[Ambil bit tap]
    B --> C[XOR di GF(2)]
    C --> D[Bit feedback]
    A --> E[Shift register]
    D --> E
    E --> F[State berikutnya dan output]
    F --> A
```

Diagram menunjukkan satu pembaruan state per clock: bit tap menentukan feedback, lalu register bergeser. Seed nol menjadi state terkunci pada LFSR XOR biasa karena XOR atas nol tetap nol.

## Model Matematis

Satu cara menulis urutan output LFSR adalah relasi rekuren

$$
s_{t+n}=c_1s_{t+n-1}\oplus c_2s_{t+n-2}\oplus\cdots\oplus c_ns_t,
$$

dengan \(s_t\in GF(2)\), panjang register \(n\), dan koefisien tap \(c_i\in GF(2)\). Operasi seluruh ruas adalah di GF(2). Definisi indeks di literatur bisa berbeda; karena itu, jangan menebak tap hanya dari daftar eksponen tanpa mengetahui konvensi shift dan output.

Polinomial karakteristik yang terkait sering ditulis \(p(x)=x^n+c_1x^{n-1}+\cdots+c_n\), atau dalam bentuk resiprokalnya. Untuk polinomial berderajat \(n\), sifat primitif memastikan periode maksimum \(2^n-1\) untuk state bukan nol. Periode maksimum bukan sifat keamanan: linearitas tetap ada dan dapat dianalisis. Sifat polinomial primitif dan contoh m-sequence dibahas pada [De Bruijn Sequences and Universal Cycles](https://debruijnsequence.org/db/lfsr).

Jumlah state nonnol hanya \(2^n-1\). State nol selalu tetap nol untuk feedback XOR, sehingga tidak masuk ke siklus m-sequence. Seed bukan nol diperlukan untuk mencapai siklus nontrivial.

### Contoh Perhitungan Manual

Gunakan LFSR 5-bit dengan polinomial \(x^5+x^2+1\), seed `00001`, output bit paling kiri sebelum shift, dan feedback \(f=a_1\oplus a_4\). Ini adalah konvensi yang sama dengan contoh di [De Bruijn Sequences and Universal Cycles](https://debruijnsequence.org/db/lfsr). Perhitungan awalnya:

| State sebelum clock | Output \(a_1\) | Feedback \(a_1\oplus a_4\) | State sesudah shift |
|---|---:|---:|---|
| `00001` | 0 | \(0\oplus0=0\) | `00010` |
| `00010` | 0 | \(0\oplus1=1\) | `00101` |
| `00101` | 0 | \(0\oplus0=0\) | `01010` |
| `01010` | 0 | \(0\oplus1=1\) | `10101` |
| `10101` | 1 | \(1\oplus0=1\) | `01011` |

Urutan output berlanjut sebagai `0000101011101100011111001101001` sepanjang 31 bit sebelum state awal berulang. Implementasi dengan urutan bit atau arah shift berbeda dapat menuliskan tap/polinomial secara berbeda, jadi spesifikasi konvensinya perlu dicatat.

```python
state = [0, 0, 0, 0, 1]
outputs = []

for _ in range(10):
    outputs.append(state[0])
    feedback = state[0] ^ state[3]
    state = state[1:] + [feedback]

print("Output:", "".join(map(str, outputs)))
```

`state` memuat bit dari kiri ke kanan, `state[0]` adalah output, dan indeks 0 serta 3 menjadi tap. Kode hanya menampilkan sepuluh bit pertama; ia memakai definisi rekuren eksplisit di atas dan tidak mengklaim sebagai implementasi semua konvensi LFSR.

## Jenis Konfigurasi

| Konfigurasi | Cara kerja | Catatan |
|---|---|---|
| Fibonacci (external/XOR) | Tap digabung menjadi satu XOR, lalu feedback masuk ke ujung register. | Mudah dibaca sebagai satu relasi rekuren. |
| Galois (internal/XOR) | Feedback dibagikan ke beberapa tahap saat register bergeser. | Sering mengurangi jumlah gerbang XOR pada jalur feedback hardware; output sequence terkait bisa sama dengan beda fase jika polinomial/state dipetakan tepat. |
| XNOR LFSR | XOR diganti XNOR. | State all-ones umumnya menjadi state terkunci, bergantung pada definisi rangkaian. Jangan memakai tabel tap XOR tanpa menyesuaikan kondisi state terkunci dan pemetaan. |

Perbandingan tersebut menjelaskan bentuk rangkaian, bukan tingkat keamanan. Menggabungkan beberapa LFSR dengan fungsi nonlinear atau clock control dapat menaikkan linear complexity, tetapi keamanan harus dianalisis untuk desain gabungan secara utuh; sekadar menggabungkan output bukan jaminan aman.

## Analisis Serangan pada LFSR

### Pemulihan State dari Output

Jika output langsung mengungkap bit register dan susunan output diketahui, sejumlah bit output awal dapat memberi state secara langsung. Setelah state dan taps diketahui, seluruh bit berikutnya dihitung deterministik. Pada stream cipher yang memakai XOR antara plaintext dan keystream, plaintext yang diketahui dapat mengungkap bagian keystream melalui \(K=P\oplus C\), dengan \(P\) plaintext, \(C\) ciphertext, dan \(K\) keystream. Menggunakan hasil itu untuk menguji pemulihan state harus dilakukan pada data milik sendiri atau challenge/lab berizin.

### Berlekamp–Massey dan Linear Complexity

Berlekamp–Massey (BM) menerima deret bit dan mencari shortest linear recurrence yang cocok dengan deret tersebut. Untuk deret yang benar-benar berasal dari LFSR berukuran \(L\), hingga sekitar \(2L\) bit output berturut-turut cukup untuk menentukan recurrence secara unik dalam kondisi umum/noiseless. Ini adalah batas identifikasi, bukan berarti setiap skema yang memakai LFSR langsung bisa dipatahkan hanya dengan jumlah byte tertentu: output bisa difilter, diselingi, digabung, atau tidak seluruhnya terlihat. Lihat pembahasan [Berlekamp–Massey dalam *Codes and Cryptography* (Cambridge)](https://www.dpmms.cam.ac.uk/~tkc10/CodesandCryptography/CodesandCryptography.pdf) dan definisi linear complexity pada [catatan kuliah IERG6120](https://piazza.com/class_profile/get_resource/isgy6spmwwm3ba/iwg4az9vjjz3em).

Berikut implementasi Python ringkas BM untuk bit di GF(2). Kode memakai `sequence` sebagai deret output yang sudah diketahui, lalu menghasilkan koefisien koneksi \([1,c_1,\ldots,c_L]\) yang memenuhi \(s_t\oplus c_1s_{t-1}\oplus\cdots\oplus c_Ls_{t-L}=0\). Urutan koefisien recurrence ini harus dipetakan ke arah shift/tap implementasi sebelum diterapkan pada rangkaian tertentu.

```python
def berlekamp_massey(sequence):
    connection = [1]
    previous = [1]
    length = 0
    shift = 1

    for position in range(len(sequence)):
        discrepancy = sequence[position]
        for index in range(1, length + 1):
            discrepancy ^= connection[index] & sequence[position - index]

        if discrepancy == 0:
            shift += 1
            continue

        old_connection = connection[:]
        needed = len(previous) + shift
        connection += [0] * max(0, needed - len(connection))
        for index, bit in enumerate(previous):
            connection[index + shift] ^= bit

        if 2 * length <= position:
            length = position + 1 - length
            previous = old_connection
            shift = 1
        else:
            shift += 1

    return length, connection[:length + 1]

sequence = [int(bit) for bit in "0000101011101100011111001101001"]
length, polynomial = berlekamp_massey(sequence)
print("Linear complexity:", length)
print("Connection coefficients:", polynomial)
```

`discrepancy` adalah selisih XOR antara bit yang diamati dan prediksi recurrence saat ini. Output menunjukkan linear complexity dan koefisien koneksi untuk sampel. Deret contoh yang dimasukkan harus konsisten dengan konvensi sumber; untuk data nyata, BM hanya menghasilkan recurrence terpendek yang cocok dengan sampel, tidak membuktikan asal atau keamanan generator.

## Kondisi dan Batasan Analisis

Pemulihan BM paling langsung ketika penyerang memperoleh urutan output berurutan dan tidak terdistorsi dari satu LFSR, mengetahui bahwa model linear relevan, serta memiliki cukup sampel. Analisis menjadi berbeda bila hanya sebagian output terlihat, ada decimation/clock control, noise, atau ada combining/filter function non-linear. Dalam kondisi tersebut, BM pada output mentah tidak otomatis mengungkap seluruh komponen; analisis tambahan diperlukan.

Seed berentropi tinggi tidak memperbaiki kelemahan struktural generator linear jika output yang cukup terlihat. Sebaliknya, mengetahui polinomial saja tidak selalu memberi state jika seed tetap rahasia dan output tidak tersedia. Jangan menyamakan “periode panjang”, “lulus uji statistik”, dan “aman secara kriptografis”.

## Implementasi dan Pemeriksaan Hasil

Contoh kecil berikut menghasilkan satu siklus state, lalu memeriksa kapan seed kembali. Untuk LFSR 5-bit dengan feedback yang ditetapkan di contoh kode, hasil periode yang terukur berlaku hanya untuk konvensi itu.

```python
seed = [0, 0, 0, 0, 1]
state = seed[:]
seen = set()

while tuple(state) not in seen:
    seen.add(tuple(state))
    feedback = state[0] ^ state[3]
    state = state[1:] + [feedback]

print("Jumlah state unik:", len(seen))
print("Kembali ke seed:", state == seed)
```

Setiap tuple state dimasukkan ke `seen`; loop berhenti saat state berulang. Jika polinomial primitif dan implementasi sesuai dengan pemetaan polinomial, periode nonnol maksimum untuk register 5-bit adalah \(2^5-1=31\). Kode ini mengukur periode empiris untuk definisi tap yang digunakan, bukan menguji primitivitas polinomial secara umum.

Troubleshooting dasar mencakup memastikan bit output diambil sebelum atau sesudah shift sesuai spesifikasi, urutan bit tidak terbalik, indeks tap cocok dengan polinomial, semua operasi tap berupa XOR, dan seed tidak berada pada state terkunci. Perbedaan satu konvensi saja dapat menghasilkan urutan yang tampak berbeda.

## Mitigasi dan Best Practices

- Jangan memakai LFSR polos untuk key, nonce, token, salt rahasia, atau keystream kriptografis.
- Untuk aplikasi, gunakan CSPRNG/DRBG dari platform atau library kriptografi yang terpelihara, dengan seed entropy sesuai dokumentasi implementasi.
- Bila LFSR diperlukan untuk hardware, test pattern, atau scrambling, dokumentasikan taps, polinomial, arah shift, bit output, seed, dan keadaan reset secara eksplisit.
- Perlakukan output yang terekspos sebagai data yang dapat dianalisis. Jangan mengandalkan periode panjang atau hasil uji statistik sebagai bukti unpredictability.
- Untuk stream cipher rancangan sendiri, jangan menganggap kombinasi beberapa LFSR aman tanpa analisis formal dan evaluasi kriptografi yang tepat.

NIST SP 800-90A Rev. 1 membahas mekanisme DRBG berbasis hash dan block cipher, sedangkan halaman [NIST Random Bit Generation](https://csrc.nist.gov/Projects/Random-Bit-Generation/) mengarahkan ke seri rekomendasi untuk random bit generation. Gunakan sumber tersebut untuk memilih pendekatan yang sesuai aplikasi, bukan menukar langsung LFSR dengan rancangan sendiri.

## Kesimpulan

LFSR memperbarui state dengan shift dan feedback linear di GF(2); polinomial primitif dapat memberi periode maksimum \(2^n-1\). Mekanisme yang sederhana ini bermanfaat untuk rangkaian dan pembelajaran, tetapi output linear membuat recurrence dapat dipulihkan dengan teknik seperti Berlekamp–Massey ketika sampel yang sesuai tersedia. Karena itu, LFSR dasar bukan CSPRNG dan tidak boleh menjadi sumber rahasia kriptografis.

## Referensi

- *Recommendation for Random Number Generation Using Deterministic Random Bit Generators (NIST SP 800-90A Rev. 1)*, NIST, Juni 2015. [Halaman publikasi](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final). Diakses 26 Desember 2026.
- *De Bruijn Sequences and Universal Cycles: LFSR*, University of Oregon / debruijnsequence.org. [Halaman LFSR](https://debruijnsequence.org/db/lfsr). Diakses 26 Desember 2026.
- *Codes and Cryptography*, T. K. Carne, University of Cambridge, bagian 14.2 “The Berlekamp–Massey Algorithm”. [PDF](https://www.dpmms.cam.ac.uk/~tkc10/CodesandCryptography/CodesandCryptography.pdf). Diakses 26 Desember 2026.
- *IERG6120 Coding for Distributed Storage Systems, Lecture 12: Berlekamp–Massey decoding of RS code*, Kenneth Shum / Bowen Zhang, 2016. [PDF](https://piazza.com/class_profile/get_resource/isgy6spmwwm3ba/iwg4az9vjjz3em). Diakses 26 Desember 2026.
- *LFSR-F16.svg*, Wikimedia Commons, CC0 1.0. [Halaman berkas dan lisensi](https://commons.wikimedia.org/wiki/File:LFSR-F16.svg). Diakses 26 Desember 2026.
