**lamat IP versi 4** (atau **IPv4**) adalah versi keempat dari [Protokol Internet](https://id.wikipedia.org/wiki/Protokol_Internet "Protokol Internet") (IP). Ini adalah salah satu protokol inti dari metode internetworking berbasis standar di [Internet](https://id.wikipedia.org/wiki/Internet "Internet") dan jaringan packet-switched lainnya. IPv4 adalah versi pertama yang digunakan untuk produksi di [ARPANET](https://id.wikipedia.org/wiki/ARPANET "ARPANET") pada tahun 1983. IPv4 masih merutekan sebagian besar lalu lintas Internet saat ini,[[1]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-1) meskipun penerapan protokol penerus, [IPv6](https://id.wikipedia.org/wiki/IPv6 "IPv6") sedang berlangsung. IPv4 dijelaskan dalam publikasi [IETF](https://id.wikipedia.org/wiki/IETF "IETF") [RFC 791](https://datatracker.ietf.org/doc/html/rfc791) (September 1981), menggantikan definisi sebelumnya ([RFC 760](https://datatracker.ietf.org/doc/html/rfc760), Januari 1980).

IPv4 menggunakan ruang [alamat](https://id.wikipedia.org/wiki/Alamat_IP "Alamat IP") 32-bit yang menyediakan 4.294.967.296 (232) alamat unik, tetapi blok besar digunakan untuk metode jaringan khusus.

## Kegunaan

Protokol internet adalah protokol yang mendefinisikan dan memungkinkan [antarjaringan](https://id.wikipedia.org/wiki/Antarjaringan "Antarjaringan") pada lapisan internet dari [Internet Protocol Suite](https://id.wikipedia.org/wiki/Internet_protocol_suite "Internet protocol suite"). Intinya itu membentuk Internet. Ini menggunakan sistem pengalamatan logis dan melakukan routing, yang merupakan penerusan paket dari host sumber ke router berikutnya yang satu hop lebih dekat ke host tujuan yang dituju di jaringan lain.

IPv4 adalah protokol [tanpa koneksi](https://id.wikipedia.org/wiki/Komunikasi_tanpa_koneksi?action=edit&redlink=1 "Komunikasi tanpa koneksi (halaman belum tersedia)"), dan beroperasi pada model [pengiriman upaya terbaik](https://id.wikipedia.org/wiki/Pengiriman_upaya_terbaik?action=edit&redlink=1 "Pengiriman upaya terbaik (halaman belum tersedia)"), dalam hal itu tidak menjamin pengiriman, juga tidak menjamin urutan yang tepat atau menghindari pengiriman duplikat. Aspek-aspek ini, termasuk integritas data, ditangani oleh protokol transportasi [lapisan atas](https://id.wikipedia.org/wiki/Enkapsulasi_\(jaringan\) "Enkapsulasi (jaringan)"), seperti [Transmission Control Protocol](https://id.wikipedia.org/wiki/Transmission_control_protocol "Transmission control protocol") (TCP).

## Pengalamatan

[![](https://thumb.wikimedia.org/wikipedia/commons/thumb/7/74/Ipv4_address.svg/330px-Ipv4_address.svg.png?utm_source=id.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)](https://id.wikipedia.org/wiki/Berkas:Ipv4_address.svg)

Dekomposisi representasi alamat IPv4 kuadrat ke nilai [biner](https://id.wikipedia.org/wiki/Biner "Biner")nya

IPv4 menggunakan alamat 32-bit yang membatasi [ruang alamat](https://id.wikipedia.org/wiki/Ruang_alamat?action=edit&redlink=1 "Ruang alamat (halaman belum tersedia)") ke alamat 4294967296 (232).

IPv4 meluangkan blok alamat khusus untuk [jaringan pribadi](https://id.wikipedia.org/wiki/Jaringan_pribadi "Jaringan pribadi") (~ 18 juta alamat) dan alamat [multicast](https://id.wikipedia.org/wiki/Multicast "Multicast") (~ 270 juta alamat).

### Representasi alamat

Alamat IPv4 dapat direpresentasikan dalam notasi apa pun yang menyatakan nilai integer 32-bit. Mereka paling sering ditulis dalam [notasi titik-desimal](https://id.wikipedia.org/wiki/Notasi_titik-desimal?action=edit&redlink=1 "Notasi titik-desimal (halaman belum tersedia)"), yang terdiri dari empat [oktet](https://id.wikipedia.org/wiki/Oktet_\(komputasi\)?action=edit&redlink=1 "Oktet (komputasi) (halaman belum tersedia)") dari alamat yang dinyatakan secara individual dalam angka [desimal](https://id.wikipedia.org/wiki/Desimal "Desimal") dan dipisahkan oleh titik.

Misalnya, alamat IP titik-titik _192.0.2.235_ mewakili angka [desimal](https://id.wikipedia.org/wiki/Sistem_bilangan_desimal "Sistem bilangan desimal") 32-bit 3221226219, yang dalam format [heksadesimal](https://id.wikipedia.org/wiki/Heksadesimal "Heksadesimal") adalah 0xC00002EB. Ini juga dapat dinyatakan dalam format hex bertitik sebagai 0xC0.0x00.0x02.0xEB, atau dengan nilai bita [oktal](https://id.wikipedia.org/wiki/Oktal "Oktal") sebagai 0300.0000.0002.0353.

[Notasi CIDR](https://id.wikipedia.org/wiki/Classless_Inter-Domain_Routing#Notasi_CIDR "Classless Inter-Domain Routing") menggabungkan alamat dengan awalan perutean dalam format ringkas, di mana alamat diikuti oleh karakter garis miring (/) dan jumlah 1 bit berturut-turut dalam awalan perutean ([subnet mask](https://id.wikipedia.org/wiki/Subnet_mask "Subnet mask")).

Representasi alamat lain yang umum digunakan ketika [jaringan berkelas](https://id.wikipedia.org/wiki/Jaringan_berkelas?action=edit&redlink=1 "Jaringan berkelas (halaman belum tersedia)") (_classful_) dipraktikkan. Misalnya, alamat _loopback_ 127.0.0.1 umumnya ditulis sebagai 127.1, mengingat bahwa itu milik jaringan kelas-A dengan delapan bit untuk topeng jaringan dan 24 bit untuk nomor host. Ketika kurang dari empat angka ditentukan dalam alamat dalam notasi bertitik, nilai terakhir diperlakukan sebagai [bilangan bulat](https://id.wikipedia.org/wiki/Bilangan_bulat "Bilangan bulat") sebanyak bita yang diperlukan untuk mengisi alamat menjadi empat oktet. Dengan demikian, alamat _127.65530_ setara dengan _127.0.255.250_.

### Alokasi

Dalam desain asli IPv4, alamat IP dibagi menjadi dua bagian: pengidentifikasi jaringan adalah oktet paling signifikan dari alamat, dan pengidentifikasi host adalah sisa alamat. Yang terakhir juga disebut _bidang istirahat_. Struktur ini diizinkan maksimum 256 pengidentifikasi jaringan, yang dengan cepat ditemukan tidak memadai.

Untuk mengatasi batas ini, oktet alamat paling signifikan didefinisikan ulang pada tahun 1981 untuk membuat _kelas jaringan_, dalam suatu sistem yang kemudian dikenal sebagai [jaringan berkelas](https://id.wikipedia.org/wiki/Jaringan_berkelas?action=edit&redlink=1 "Jaringan berkelas (halaman belum tersedia)"). Sistem yang direvisi mendefinisikan lima kelas. Kelas A, B, dan C memiliki panjang bit yang berbeda untuk identifikasi jaringan. Alamat lainnya digunakan seperti sebelumnya untuk mengidentifikasi host dalam jaringan. Karena ukuran bidang yang berbeda di kelas yang berbeda, setiap kelas jaringan memiliki kapasitas yang berbeda untuk menangani host. Selain tiga kelas untuk pengalamatan host, Kelas D didefinisikan untuk pengalamatan multicast dan Kelas E digunakan untuk aplikasi masa depan.

### Alamat penggunaan khusus

[Internet Engineering Task Force](https://id.wikipedia.org/wiki/Internet_Engineering_Task_Force "Internet Engineering Task Force") (IETF) dan IANA telah membatasi penggunaan umum berbagai [alamat IP yang digunakan](https://id.wikipedia.org/wiki/Alamat_IP_yang_dicadangkan?action=edit&redlink=1 "Alamat IP yang dicadangkan (halaman belum tersedia)") untuk keperluan khusus. Khususnya alamat ini digunakan untuk lalu lintas [multicast](https://id.wikipedia.org/wiki/Multicast "Multicast") dan untuk menyediakan ruang pengalamatan untuk penggunaan tidak terbatas pada jaringan pribadi.

Blok alamat khusus
|Alamat blok|Jarak alamat|Jumlah alamat|Cakupan|Deskripsi|
|---|---|---|---|---|
|0.0.0.0/8|0.0.0.0–0.255.255.255|16.777.216|Perangkat lunak|Jaringan saat ini[[2]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc6890-2) (hanya valid sebagai alamat sumber).|
|10.0.0.0/8|10.0.0.0–10.255.255.255|16.777.216|Jaringan pribadi|Digunakan untuk komunikasi lokal dalam [jaringan pribadi](https://id.wikipedia.org/wiki/Jaringan_pribadi "Jaringan pribadi").[[3]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc1918-3)|
|100.64.0.0/10|100.64.0.0–100.127.255.255|4.194.304|Jaringan pribadi|[Ruang alamat bersama](https://id.wikipedia.org/wiki/Ruang_alamat_IPv4_bersama?action=edit&redlink=1 "Ruang alamat IPv4 bersama (halaman belum tersedia)")[[4]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc6598-4) untuk komunikasi antara penyedia layanan dan pelanggannya saat menggunakan [NAT tingkat operator](https://id.wikipedia.org/wiki/NAT_tingkat_operator?action=edit&redlink=1 "NAT tingkat operator (halaman belum tersedia)").|
|127.0.0.0/8|127.0.0.0–127.255.255.255|16.777.216|Host|Digunakan untuk [alamat loopback](https://id.wikipedia.org/wiki/Alamat_loopback?action=edit&redlink=1 "Alamat loopback (halaman belum tersedia)") ke host lokal.[[2]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc6890-2)|
|169.254.0.0/16|169.254.0.0–169.254.255.255|65.536|Subnet|Digunakan untuk [alamat lokal](https://id.wikipedia.org/wiki/Alamat_tautan-lokal?action=edit&redlink=1 "Alamat tautan-lokal (halaman belum tersedia)")[[5]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc3927-5) antara dua host pada satu tautan ketika tidak ada alamat IP yang ditentukan, seperti yang biasanya diambil dari peladen [DHCP](https://id.wikipedia.org/wiki/DHCP "DHCP").|
|172.16.0.0/12|172.16.0.0–172.31.255.255|1.048.576|Jaringan pribadi|Digunakan untuk komunikasi lokal dalam jaringan pribadi.[[3]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc1918-3)|
|192.0.0.0/24|192.0.0.0–192.0.0.255|256|Jaringan pribadi|Penugasan Protokol IETF.[[2]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc6890-2)|
|192.0.2.0/24|192.0.2.0–192.0.2.255|256|Dokumentasi|Ditugaskan sebagai TEST-NET-1, dokumentasi dan contoh.[[6]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc5737-6)|
|192.88.99.0/24|192.88.99.0–192.88.99.255|256|Internet|digunakan.[[7]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc7526-7) Sebelumnya digunakan untuk relay [IPv6 ke IPv4](https://id.wikipedia.org/wiki/6to4?action=edit&redlink=1 "6to4 (halaman belum tersedia)")[[8]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc3068-8) (termasuk [IPv6](https://id.wikipedia.org/wiki/IPv6 "IPv6") blok alamat [2002 :: / 16](https://id.wikipedia.org/wiki/Alamat_IPv6#Alamat_khusus "Alamat IPv6")).|
|192.168.0.0/16|192.168.0.0–192.168.255.255|65.536|Jaringan pribadi|Digunakan untuk komunikasi lokal dalam jaringan pribadi.[[3]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc1918-3)|
|198.18.0.0/15|198.18.0.0–198.19.255.255|131.072|Jaringan pribadi|Digunakan untuk pengujian benchmark komunikasi antar-jaringan antara dua subnet yang terpisah.[[9]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc2544-9)|
|198.51.100.0/24|198.51.100.0–198.51.100.255|256|Dokumentasi|Ditugaskan sebagai TEST-NET-2, dokumentasi dan contoh.[[6]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc5737-6)|
|203.0.113.0/24|203.0.113.0–203.0.113.255|256|Dokumentasi|Ditugaskan sebagai TEST-NET-3, dokumentasi dan contoh.[[6]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc5737-6)|
|224.0.0.0/4|224.0.0.0–239.255.255.255|268.435.456|Internet|Digunakan untuk [IP multicast](https://id.wikipedia.org/wiki/IP_multicast?action=edit&redlink=1 "IP multicast (halaman belum tersedia)").[[10]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc5771-10) (Bekas jaringan Kelas D).|
|240.0.0.0/4|240.0.0.0–255.255.255.254|268.435.455|Internet|digunakan untuk penggunaan pada masa mendatang.[[11]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc3232-11) (Bekas jaringan Kelas E).|
|255.255.255.255/32|255.255.255.255|1|Subnet|digunakan untuk alamat tujuan "terbatas [siaran](https://id.wikipedia.org/wiki/Siaran "Siaran")".[[2]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc6890-2)[[12]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc919-12)|

### Jaringan pribadi

Dari sekitar empat miliar alamat yang ditentukan dalam IPv4, sekitar 18 juta alamat dalam tiga rentang digunakan untuk penggunaan dalam [jaringan pribadi](https://id.wikipedia.org/wiki/Jaringan_pribadi "Jaringan pribadi"). Alamat paket dalam rentang ini tidak dapat dirutekan di Internet publik; mereka diabaikan oleh semua [perute](https://id.wikipedia.org/wiki/Perute "Perute") publik. Oleh karena itu, host pribadi tidak dapat secara langsung berkomunikasi dengan jaringan publik, tetapi memerlukan [penerjemah alamat jaringan](https://id.wikipedia.org/wiki/Penafsir_alamat_jaringan?action=edit&redlink=1 "Penafsir alamat jaringan (halaman belum tersedia)") pada gerbang perutean untuk tujuan ini.

|   |   |   |   |   |
|---|---|---|---|---|
Rentang jaringan IPv4 pribadi yang dipakai[[3]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-rfc1918-3)
|Nama|Blok [CIDR](https://id.wikipedia.org/wiki/Classless_Inter-Domain_Routing "Classless Inter-Domain Routing")|Kisaran alamat|Jumlah alamat|Deskripsi [kelas](https://id.wikipedia.org/wiki/Jaringan_berkelas?action=edit&redlink=1 "Jaringan berkelas (halaman belum tersedia)")|
|Blok 24-bit|10.0.0.0/8|10.0.0.0 – 10.255.255.255|16.777.216|Kelas tunggal A.|
|Blok 20-bit|172.16.0.0/12|172.16.0.0 – 172.31.255.255|1.048.576|Kisaran 16 blok B yang berdekatan.|
|Blok 16-bit|192.168.0.0/16|192.168.0.0 – 192.168.255.255|65.536|Kisaran 256 blok C yang berdekatan.|

Karena dua jaringan pribadi, misalnya, dua kantor cabang, tidak dapat secara langsung beroperasi melalui Internet publik, kedua jaringan harus dijembatani di Internet melalui [jaringan pribadi virtual](https://id.wikipedia.org/wiki/Jaringan_pribadi_virtual "Jaringan pribadi virtual") (VPN) atau [terowongan IP](https://id.wikipedia.org/wiki/Terowongan_IP?action=edit&redlink=1 "Terowongan IP (halaman belum tersedia)"), yang [merangkum](https://id.wikipedia.org/wiki/Enkapsulasi_\(jaringan\) "Enkapsulasi (jaringan)") paket, termasuk tajuk yang berisi alamat pribadi, dalam lapisan protokol selama transmisi di jaringan publik. Selain itu, paket [enkapsulasi](https://id.wikipedia.org/wiki/Enkapsulasi_\(komputer\) "Enkapsulasi (komputer)") dapat dienkripsi untuk transmisi di jaringan publik untuk mengamankan data.

### Alamat subnet pertama dan terakhir

Alamat pertama di subnet digunakan untuk mengidentifikasi subnet itu sendiri. Di alamat ini semua bit host adalah _0_. Untuk menghindari ambiguitas dalam representasi, alamat ini dicadangkan.[[13]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-13) Alamat terakhir mengatur semua bit host ke _1_. Ini digunakan sebagai [alamat siaran](https://id.wikipedia.org/wiki/Alamat_siaran?action=edit&redlink=1 "Alamat siaran (halaman belum tersedia)") lokal untuk mengirim pesan ke semua perangkat di subnet secara bersamaan. Untuk jaringan berukuran /24 atau lebih besar, alamat siaran selalu diakhiri dengan 255.

Sebagai contoh, dalam subnet 192.168.5.0/255.255.255.0 (192.168.5.0/24) pengidentifikasi 192.168.5.0 biasanya digunakan untuk merujuk ke seluruh subnet. Untuk menghindari ambiguitas dalam representasi, alamat yang diakhiri dengan oktet _0_ dimiliki.[[14]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-14)

||Bentuk biner|Notasi titik-desimal|
|---|---|---|
|Ruang jaringan|`11000000.10101000.00000101.**00000000**`|192.168.5.0|
|Alamat siaran|`11000000.10101000.00000101.**11111111**`|192.168.5.255|
|Dalam huruf tebal, ditampilkan bagian host dari alamat IP; bagian lainnya adalah awalan jaringan. Host akan terbalik (TIDAK logis), tetapi prefix jaringan tetap utuh.|   |   |

Namun, ini tidak berarti bahwa setiap alamat yang diakhiri dengan 0 atau 255 tidak dapat digunakan sebagai alamat host. Misalnya, dalam subnet 192.168.0.0/255.255.0.0, yang setara dengan kisaran alamat 192.168.0.0–192.168.255.255, alamat broadcast adalah 192.168.255.255. Seseorang dapat menggunakan alamat berikut untuk host, meskipun berakhir dengan 255: 192.168.1.255, 192.168.2.255, dll. Juga, 192.168.0.0 adalah pengidentifikasi jaringan dan tidak boleh ditugaskan ke antarmuka.[[15]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-15) Alamat 192.168.1.0, 192.168.2.0, dll., Dapat ditetapkan, meskipun diakhiri dengan 0.

Pada masa lalu, konflik antara alamat jaringan dan alamat siaran muncul karena beberapa [perangkat lunak](https://id.wikipedia.org/wiki/Perangkat_lunak "Perangkat lunak") menggunakan alamat siaran non-standar dengan nol bukan satu.[[16]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-16)

Dalam jaringan yang lebih kecil dari / 24, alamat broadcast tidak harus diakhiri dengan 255. Misalnya, subnet CIDR 203.0.113.16/28 memiliki alamat broadcast 203.0.113.31.

||Bentuk biner|Notasi titik-desimal|
|---|---|---|
|Ruang jaringan|`11001011.00000000.01110001.0001**0000**`|203.0.113.16|
|Alamat siaran|`11001011.00000000.01110001.0001**1111**`|203.0.113.31|
|Dalam huruf tebal, ditampilkan bagian host dari alamat IP; bagian lainnya adalah awalan jaringan. Host akan terbalik (TIDAK logis), tetapi prefix jaringan tetap utuh.|   |   |

Sebagai kasus khusus, jaringan / 31 memiliki kapasitas hanya untuk dua host. Jaringan ini biasanya digunakan untuk koneksi point-to-point. Tidak ada pengidentifikasi jaringan atau alamat broadcast untuk jaringan ini.[[17]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-17)

### Tautan alamat lokal

[RFC 3927](https://datatracker.ietf.org/doc/html/rfc3927) mendefinisikan blok alamat khusus 169.254.0.0/16 untuk pengalamatan tautan-lokal. Alamat-alamat ini hanya valid pada tautan (seperti segmen jaringan lokal atau koneksi point-to-point) yang terhubung langsung ke host yang menggunakannya. Alamat-alamat ini tidak dapat dirutekan. Seperti alamat pribadi, alamat ini tidak dapat menjadi sumber atau tujuan paket yang melintasi internet. Alamat ini terutama digunakan untuk konfigurasi otomatis alamat ([Zeroconf](https://id.wikipedia.org/wiki/Zeroconf "Zeroconf")) ketika sebuah host tidak dapat memperoleh alamat IP dari server DHCP atau metode konfigurasi internal lainnya.

Ketika blok alamat digunakan, tidak ada standar untuk konfigurasi otomatis alamat. [Microsoft](https://id.wikipedia.org/wiki/Microsoft "Microsoft") menciptakan sebuah implementasi yang disebut [Automatic Private IP Addressing](https://id.wikipedia.org/wiki/Automatic_Private_IP_Addressing?action=edit&redlink=1 "Automatic Private IP Addressing (halaman belum tersedia)") (APIPA), yang digunakan pada jutaan mesin dan menjadi [standar _de facto_](https://id.wikipedia.org/wiki/Standar_de_facto?action=edit&redlink=1 "Standar de facto (halaman belum tersedia)"). Bertahun-tahun kemudian, pada Mei 2005, IETF menetapkan standar formal dalam [RFC 3927](https://datatracker.ietf.org/doc/html/rfc3927), yang berjudul _Dynamic Configuration of IPv4 Link-Local Addresses_.

### Loopback

Jaringan kelas A 127.0.0.0 (jaringan tanpa kelas 127.0.0.0/8) disediakan untuk [loopback](https://id.wikipedia.org/wiki/Loopback "Loopback"). Paket IP yang alamat sumbernya milik jaringan ini seharusnya tidak pernah muncul di luar host. Paket yang diterima pada antarmuka non-loopback dengan sumber loopback atau alamat tujuan harus dibuang.

### Resolusi alamat

Artikel utama: [Sistem Penamaan Domain](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain "Sistem Penamaan Domain")

Host di [Internet](https://id.wikipedia.org/wiki/Internet "Internet") biasanya dikenal dengan nama, mis., www.example.com, bukan terutama berdasarkan alamat IP mereka, yang digunakan untuk perutean dan identifikasi antarmuka jaringan. Penggunaan [nama domain](https://id.wikipedia.org/wiki/Nama_domain "Nama domain") membutuhkan penerjemahan, disebut _penyelesaian_, untuk alamat dan sebaliknya. Ini analog dengan mencari nomor telepon di buku telepon menggunakan nama penerima.

Terjemahan antara alamat dan nama domain dilakukan oleh [Domain Name System](https://id.wikipedia.org/wiki/Domain_Name_System "Domain Name System") (DNS), sistem penamaan terdistribusi hierarkis yang memungkinkan subdelegasi [ruang nama](https://id.wikipedia.org/wiki/Ruang_nama?action=edit&redlink=1 "Ruang nama (halaman belum tersedia)") ke server DNS lain.

## Struktur paket

[Paket](https://id.wikipedia.org/wiki/Paket_jaringan "Paket jaringan") IP terdiri dari bagian header dan bagian data. Sebuah paket IP tidak memiliki checksum data atau catatan kaki lain apa pun setelah bagian data. Biasanya [lapisan taut data](https://id.wikipedia.org/wiki/Lapisan_taut_data "Lapisan taut data") merangkum paket IP dalam bingkai dengan footer CRC yang mendeteksi sebagian besar kesalahan, dan biasanya checksum lapisan TCP ujung-ke-ujung mendeteksi sebagian besar kesalahan lainnya.[[18]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-18)

### Header

Header paket IPv4 terdiri dari 14 bidang, di mana 13 diperlukan. Bidang 14 adalah opsional dan diberi nama: opsi. Bidang-bidang dalam header dikemas dengan bita paling signifikan pertama ([_big endian_](https://id.wikipedia.org/wiki/Endian "Endian")), dan untuk diagram dan diskusi, bit paling signifikan dianggap lebih dulu ([penomoran bit 0 MSB](https://id.wikipedia.org/wiki/Penjumlahan_bit?action=edit&redlink=1#MSB_0 "Penjumlahan bit (halaman belum tersedia)")). Bit yang paling signifikan adalah bernomor 0, jadi bidang versi sebenarnya ditemukan dalam empat bit paling signifikan dari bita pertama, misalnya.

|   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
Format Header IPv4
|_Offset_|[Oktet](https://id.wikipedia.org/wiki/Oktet_\(komputasi\)?action=edit&redlink=1 "Oktet (komputasi) (halaman belum tersedia)")|0|   |   |   |   |   |   |   |1|   |   |   |   |   |   |   |2|   |   |   |   |   |   |   |3|   |   |   |   |   |   |   |
|[Oktet](https://id.wikipedia.org/wiki/Oktet_\(komputasi\)?action=edit&redlink=1 "Oktet (komputasi) (halaman belum tersedia)")|[Bit](https://id.wikipedia.org/wiki/Bit "Bit")|0|1|2|3|4|5|6|7|8|9|10|11|12|13|14|15|16|17|18|19|20|21|22|23|24|25|26|27|28|29|30|31|
|0|0|[Versi](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#Versi)|   |   |   |[IHL](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#IHL)|   |   |   |[DSCP](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#DSCP)|   |   |   |   |   |[ECN](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#ECN)|   |[Total Panjang](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#Total_Panjang)|   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
|4|32|[Identifikasi](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#Identifikasi)|   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |[Flag](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#Flag)|   |   |[Offset Fragmen](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#Offset_Fragmen)|   |   |   |   |   |   |   |   |   |   |   |   |
|8|64|[Time To Live](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#TTL)|   |   |   |   |   |   |   |[Protokol](https://id.wikipedia.org/wiki/Daftar_nomor_protokol_IP?action=edit&redlink=1 "Daftar nomor protokol IP (halaman belum tersedia)")|   |   |   |   |   |   |   |[Checksum Header](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#Checker_Header)|   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
|12|96|[Sumber Alamat IP](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#Alamat_sumber)|   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
|16|128|[Alamat Tujuan IP](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#Alamat_tujuan)|   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
|20|160|[Opsi](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#Opsi) (jika IHL > 5)|   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
|24|192|
|28|224|
|32|256|

Versi

Bidang header pertama dalam paket IP adalah bidang versi empat-bit. Untuk IPv4, ini selalu sama dengan 4.

Internet Header Length (IHL)

Header IPv4 adalah variabel dalam ukuran karena bidang 14 opsional (opsi). Bidang IHL berisi ukuran header IPv4, memiliki 4 bit yang menentukan jumlah [kata](https://id.wikipedia.org/wiki/Kata_\(arsitektur_komputer\)?action=edit&redlink=1 "Kata (arsitektur komputer) (halaman belum tersedia)") 32-bit di header. Nilai minimum untuk bidang ini adalah 5,[[19]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-19) yang menunjukkan panjang 5 × 32 bit = 160 bit = 20 bita. Sebagai bidang 4-bit, nilai maksimum adalah 15, ini berarti bahwa ukuran maksimum header IPv4 adalah 15 × 32 bit, atau 480 bit = 60 bita.

[Differentiated Services Code Point](https://id.wikipedia.org/wiki/Differentiated_Services_Code_Point?action=edit&redlink=1 "Differentiated Services Code Point (halaman belum tersedia)") (DSCP)

Awalnya didefinisikan sebagai [type of service](https://id.wikipedia.org/wiki/Type_of_service?action=edit&redlink=1 "Type of service (halaman belum tersedia)") (ToS), bidang ini menentukan [differentiated services](https://id.wikipedia.org/wiki/Differentiated_services?action=edit&redlink=1 "Differentiated services (halaman belum tersedia)") (DiffServ) per [RFC 2474](https://datatracker.ietf.org/doc/html/rfc2474).[[a]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-20) Streaming data waktu nyata memanfaatkan bidang DSCP. Sebuah contoh adalah [Voice over IP](https://id.wikipedia.org/wiki/Voice_over_IP "Voice over IP") (VoIP), yang digunakan untuk layanan suara interaktif.

[Explicit Congestion Notification](https://id.wikipedia.org/wiki/Explicit_Congestion_Notification?action=edit&redlink=1 "Explicit Congestion Notification (halaman belum tersedia)") (ECN)

Bidang ini didefinisikan dalam [RFC 3168](https://datatracker.ietf.org/doc/html/rfc3168) dan memungkinkan pemberitahuan ujung ke ujung tentang kemacetan jaringan tanpa menurunkan paket. ECN adalah fitur opsional tersedia ketika kedua titik akhir mendukungnya dan efektif bila juga didukung oleh jaringan yang mendasarinya.

Total panjang

Bidang 16-bit ini mendefinisikan seluruh ukuran paket dalam byte, termasuk header dan data. Ukuran minimum adalah 20 bita (header tanpa data) dan maksimum adalah 65.535 bita. Semua host diharuskan untuk menyusun kembali datagram ukuran hingga 576 bita, tetapi kebanyakan host modern menangani paket yang jauh lebih besar. Terkadang tautan memaksakan pembatasan lebih lanjut pada ukuran paket, di mana datagram harus terfragmentasi. Fragmentasi dalam IPv4 ditangani di host atau di router.

Identifikasi

Bidang ini adalah bidang identifikasi dan terutama digunakan untuk mengidentifikasi secara unik kelompok fragmen datagram IP tunggal. Beberapa karya eksperimental telah menyarankan penggunaan bidang ID untuk tujuan lain, seperti untuk menambahkan informasi penelusuran paket untuk membantu melacak datagram dengan alamat sumber palsu,[[20]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-21) tetapi [RFC 6864](https://datatracker.ietf.org/doc/html/rfc6864) sekarang melarang penggunaan semacam itu.

Flag

Bidang tiga-bit mengikuti dan digunakan untuk mengontrol atau mengidentifikasi fragmen. Mereka (dalam urutan, dari yang paling signifikan hingga yang paling tidak signifikan):

- bit 0: Dicadangkan; harus nol.
- bit 1: Don't Fragment (DF)
- bit 2: Lebih Banyak Fragmen (MF)

Jika flag DF diatur, dan fragmentasi diperlukan untuk merutekan paket, maka paket tersebut dijatuhkan. Ini dapat digunakan saat mengirim paket ke host yang tidak memiliki sumber daya untuk menangani fragmentasi. Itu juga dapat digunakan untuk [jalur penemuan MTU](https://id.wikipedia.org/wiki/Jalur_Penemuan_MTU?action=edit&redlink=1 "Jalur Penemuan MTU (halaman belum tersedia)"), baik secara otomatis oleh perangkat lunak IP host, atau secara [manual](https://id.wikipedia.org/wiki/Transmisi_manual "Transmisi manual") menggunakan alat diagnostik seperti [ping](https://id.wikipedia.org/wiki/Ping "Ping") atau [traceroute](https://id.wikipedia.org/wiki/Traceroute "Traceroute"). Untuk paket yang tidak dibagi, bendera MF dihapus. Untuk paket terfragmentasi, semua fragmen kecuali yang terakhir memiliki flag MF yang ditetapkan. Fragmen terakhir memiliki bidang Fragmen Offset tidak ada-nol, membedakannya dari paket yang tidak terfragmentasi.

Fragment Offset

Bidang ini menentukan offset dari fragmen tertentu relatif terhadap awal datagram IP asli yang tidak terfragmentasi dalam unit blok delapan bita. Fragmen pertama memiliki offset nol. Bidang 13 bit memungkinkan offset maksimum (213 – 1) × 8 = 65,528 bita, yang, dengan menyertakan panjang header (65,528 + 20 = 65,548 bita), mendukung fragmentasi paket yang melebihi panjang IP maksimum 65.535 bita.

Header Checksum

Bidang [checksum header IPv4](https://id.wikipedia.org/wiki/Checksum_header_IPv4?action=edit&redlink=1 "Checksum header IPv4 (halaman belum tersedia)") 16-bit digunakan untuk pemeriksaan kesalahan pada header. Saat paket tiba di router, router menghitung checksum dari header dan membandingkannya dengan kolom checksum. Jika nilainya tidak cocok, router akan membuang paket tersebut. Kesalahan dalam bidang data harus ditangani oleh protokol yang dienkapsulasi. Baik [UDP](https://id.wikipedia.org/wiki/User_Datagram_Protocol "User Datagram Protocol") dan [TCP](https://id.wikipedia.org/wiki/Transmission_Control_Protocol "Transmission Control Protocol") memiliki kolom checksum.

Ketika sebuah paket tiba di sebuah router, router tersebut menurunkan bidang TTL. Akibatnya, router harus menghitung checksum baru.

Protokol

Bidang ini mendefinisikan protokol yang digunakan dalam bagian data datagram IP. IANA menyimpan [daftar nomor protokol IP](https://id.wikipedia.org/wiki/Daftar_nomor_protokol_IP?action=edit&redlink=1 "Daftar nomor protokol IP (halaman belum tersedia)") seperti yang diarahkan oleh [RFC 790](https://datatracker.ietf.org/doc/html/rfc790).

Alamat sumber

Bidang ini adalah [alamat IPv4](https://id.wikipedia.org/wiki/Alamat_IPv4 "Alamat IPv4") pengirim paket. Perhatikan bahwa alamat ini dapat diubah saat transit oleh perangkat [terjemahan alamat jaringan](https://id.wikipedia.org/wiki/Network_Address_Translation "Network Address Translation").

Alamat tujuan

Bidang ini adalah alamat IPv4 penerima paket. Lain halnya dengan alamat sumber, ini dapat diubah saat transit oleh perangkat terjemahan alamat jaringan.

## Mengatasi kehabisan alamat

Sejak 1980-an, tampak jelas bahwa kumpulan alamat IPv4 yang tersedia semakin menipis pada tingkat yang pada awalnya tidak diantisipasi dalam desain asli jaringan.[[21]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-22) Kekuatan pasar utama yang mempercepat penipisan alamat termasuk meningkatnya jumlah pengguna Internet, yang semakin banyak menggunakan perangkat komputasi mobile, seperti [komputer laptop](https://id.wikipedia.org/wiki/Laptop "Laptop"), [asisten digital pribadi](https://id.wikipedia.org/wiki/Personal_digital_assistant "Personal digital assistant") (PDA), dan [ponsel pintar](https://id.wikipedia.org/wiki/Ponsel_pintar "Ponsel pintar") dengan layanan data IP. Selain itu, akses Internet kecepatan tinggi didasarkan pada perangkat yang selalu aktif. Ancaman kehabisan memotivasi pengenalan sejumlah teknologi remedial, seperti metode [Classless Inter-Domain Routing](https://id.wikipedia.org/wiki/Classless_Inter-Domain_Routing "Classless Inter-Domain Routing") (CIDR) pada pertengahan 1990-an, penggunaan yang luas dari [terjemahan alamat jaringan](https://id.wikipedia.org/wiki/Penafsiran_alamat_jaringan "Penafsiran alamat jaringan") (NAT) dalam sistem penyedia akses jaringan, dan penggunaan yang ketat- kebijakan alokasi berdasarkan pada pendaftar Internet regional dan lokal.

Kumpulan alamat utama Internet, dikelola oleh IANA, habis pada 3 Februari 2011, ketika lima blok terakhir dialokasikan ke lima RIR.[[22]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-23) [APNIC](https://id.wikipedia.org/wiki/Asia_Pacific_Network_Information_Centre?action=edit&redlink=1 "Asia Pacific Network Information Centre (halaman belum tersedia)") adalah RIR pertama yang menghabiskan kumpulan regionalnya pada 15 April 2011, kecuali untuk sejumlah kecil ruang alamat yang disediakan untuk teknologi transisi ke IPv6, yang akan dialokasikan berdasarkan kebijakan terbatas.[[23]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-24)

Solusi jangka panjang untuk mengatasi kehabisan alamat adalah spesifikasi 1998 dari versi baru dari Protokol Internet, IPv6.[[24]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-25) Ini memberikan ruang alamat yang sangat meningkat, tetapi juga memungkinkan peningkatan agregasi rute di Internet, dan menawarkan alokasi subnetwork besar dengan minimal 264 alamat host untuk pengguna akhir. Namun, IPv4 tidak secara langsung dapat dioperasikan dengan IPv6, sehingga host hanya IPv4 tidak dapat berkomunikasi secara langsung dengan host khusus IPv6. Dengan penghentian jaringan eksperimental [6bone](https://id.wikipedia.org/wiki/6bone?action=edit&redlink=1 "6bone (halaman belum tersedia)") yang dimulai pada tahun 2004, penyebaran formal permanen IPv6 dimulai pada tahun 2006.[[25]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-26) Penyelesaian penyebaran IPv6 diperkirakan akan memakan waktu yang cukup lama,[[26]](https://id.wikipedia.org/wiki/Alamat_IP_versi_4#cite_note-27) sehingga [teknologi transisi](https://id.wikipedia.org/wiki/Mekanisme_transisi_IPv6?action=edit&redlink=1 "Mekanisme transisi IPv6 (halaman belum tersedia)") menengah diperlukan untuk memungkinkan host berpartisipasi di Internet menggunakan kedua versi protokol.

## Fragmentasi dan penyusunan kembali

Protokol Internet memungkinkan lalu lintas antar jaringan. Desainnya mengakomodasi jaringan-jaringan fisik yang beragam; itu tidak tergantung pada teknologi transmisi yang digunakan dalam lapisan tautan. Jaringan dengan [perangkat keras](https://id.wikipedia.org/wiki/Perangkat_keras "Perangkat keras") yang berbeda biasanya bervariasi tidak hanya dalam kecepatan transmisi, tetapi juga dalam [unit transmisi maksimum](https://id.wikipedia.org/wiki/Unit_Transmisi_Maksimum "Unit Transmisi Maksimum") (MTU). Ketika satu jaringan ingin mengirimkan datagram ke jaringan dengan MTU yang lebih kecil, itu dapat [fragmentasi](https://id.wikipedia.org/wiki/Fragmentasi_IP?action=edit&redlink=1 "Fragmentasi IP (halaman belum tersedia)") datagram-nya. Dalam IPv4, fungsi ini ditempatkan di [Lapisan Internet](https://id.wikipedia.org/wiki/Lapisan_internet?action=edit&redlink=1 "Lapisan internet (halaman belum tersedia)"), dan dilakukan di router IPv4, yang karenanya tidak memerlukan implementasi lapisan yang lebih tinggi untuk fungsi routing paket IP.

### Fragmentasi

Ketika router menerima paket, itu memeriksa alamat tujuan dan menentukan antarmuka keluar untuk digunakan dan MTU antarmuka itu. Jika ukuran paket lebih besar dari MTU, dan bit Do not Fragment (DF) di header paket diatur ke 0, maka router dapat memecah-mecah paket.

Router membagi paket menjadi beberapa bagian. Ukuran maksimum setiap fragmen adalah MTU minus ukuran header IP (minimum 20 bita; maksimum 60 bita). Router menempatkan setiap fragmen ke dalam paketnya masing-masing, setiap paket fragmen memiliki perubahan berikut:

- _Bidang panjang_ total adalah ukuran fragmen.
- Lebih banyak _bendera_ fragmen (MF) diatur untuk semua fragmen kecuali yang terakhir, yang diatur ke 0.
- _Bidang offset_ fragmen diatur, berdasarkan offset fragmen dalam muatan data asli. Ini diukur dalam satuan blok delapan bita.
- _Bidang checksum_ header dihitung ulang.

Misalnya, untuk MTU 1.500 bita dan ukuran header 20 bita, offset fragmen akan menjadi kelipatan dari 1500−208=185. Kelipatannya adalah 0, 185, 370, 555, 740, ...

Ada kemungkinan bahwa suatu paket terfragmentasi pada satu router, dan bahwa fragmen-fragmen tersebut selanjutnya terfragmentasi pada router lain. Misalnya, paket 4.520 bita, termasuk 20 bita header IP (tanpa opsi) terfragmentasi menjadi dua paket pada tautan dengan MTU 2.500 bita:

|Fragmen|Ukuran  <br>(bita)|Ukuran header  <br>(bita)|Ukuran data  <br>(bita)|Flag  <br>_lebih banyak fragmen_|Offset fragmen  <br>(Blok 8 bita)|
|---|---|---|---|---|---|
|1|2500|20|2480|1|0|
|2|2040|20|2020|0|310|

Ukuran data total dipertahankan: 2480 bita + 2020 bita = 4.500 bita. Offsetnya adalah 0 dan 0+24808=310.

Pada tautan dengan MTU 1.500 bita, setiap fragmen menghasilkan dua fragmen:

|Fragmen|Ukuran  <br>(bita)|Ukuran header  <br>(bita)|Ukuran data  <br>(bita)|Flag  <br>_lebih banyak fragmen_|Offset fragmen  <br>(Blok 8 bita)|
|---|---|---|---|---|---|
|1|1500|20|1480|1|0|
|2|1020|20|1000|1|185|
|3|1500|20|1480|1|310|
|4|560|20|540|0|495|

Sekali lagi, ukuran data dipertahankan: 1480 + 1000 = 2480, dan 1480 + 540 = 2020.

Juga dalam kasus ini, bit _Fragmen Lainnya_ tetap 1 untuk semua fragmen yang datang dengan 1 di dalamnya dan untuk fragmen terakhir yang tiba, itu berfungsi seperti biasa, yaitu bit MF diatur ke 0 hanya di yang terakhir. Dan tentu saja, bidang Identifikasi terus memiliki nilai yang sama di semua fragmen yang terfragmentasi. Dengan cara ini, bahkan jika fragmen-fragmen ulang, penerima tahu bahwa mereka semua awalnya dimulai dari paket yang sama.

Offset terakhir dan ukuran data terakhir digunakan untuk menghitung ukuran data total: 495×8+540=3960+540=4500.

### Penyusunan kembali

Penerima tahu bahwa sebuah paket adalah sebuah fragmen, jika setidaknya salah satu dari kondisi berikut ini benar:

- Flag "lebih banyak fragmen" diatur, yang berlaku untuk semua fragmen kecuali yang terakhir.
- Bidang "offset fragmen" adalah bukan nol, yang berlaku untuk semua fragmen kecuali yang pertama.

Penerima mengidentifikasi fragmen yang cocok menggunakan alamat asing dan lokal, ID protokol, dan bidang identifikasi. Penerima menyusun kembali data dari fragmen dengan ID yang sama menggunakan offset fragmen dan bendera fragmen yang lebih banyak. Ketika penerima menerima fragmen terakhir, yang memiliki bendera "fragmen lebih" diatur ke 0, ia dapat menghitung ukuran muatan data asli, dengan mengalikan offset fragmen terakhir dengan delapan, dan menambahkan ukuran data fragmen terakhir. Dalam contoh yang diberikan, perhitungan ini adalah 495 * 8 + 540 = 4.500 bita.

Ketika penerima memiliki semua fragmen, mereka dapat disusun kembali dalam urutan yang benar sesuai dengan offset, untuk membentuk datagram asli.

## Protokol bantu

Alamat IP tidak terikat secara permanen dengan identifikasi perangkat keras dan, memang, antarmuka jaringan dapat memiliki beberapa alamat IP dalam sistem operasi modern. Host dan perute memerlukan mekanisme tambahan untuk mengidentifikasi hubungan antara antarmuka perangkat dan alamat IP, agar dapat mengirimkan paket IP dengan benar ke host tujuan pada tautan. [Address Resolution Protocol](https://id.wikipedia.org/wiki/Address_resolution_protocol "Address resolution protocol") (ARP) melakukan penafsiran alamat IP ke [alamat MAC](https://id.wikipedia.org/wiki/Alamat_MAC "Alamat MAC") untuk IPv4. Selain itu, korelasi terbalik sering kali diperlukan. Misalnya, ketika host IP di-_boot_ atau terhubung ke jaringan, ia perlu menentukan alamat IP-nya, kecuali jika alamat sudah dikonfigurasikan sebelumnya oleh administrator. Protokol untuk korelasi terbalik seperti itu ada di [Internet Protocol Suite](https://id.wikipedia.org/wiki/Internet_protocol_suite "Internet protocol suite"). Metode yang saat ini digunakan adalah [Dynamic Host Configuration Protocol](https://id.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol "Dynamic Host Configuration Protocol") (DHCP), [Bootstrap Protocol](https://id.wikipedia.org/wiki/Bootstrap_Protocol?action=edit&redlink=1 "Bootstrap Protocol (halaman belum tersedia)") (BOOTP) dan, jarang, [membalikkan ARP](https://id.wikipedia.org/wiki/ARP "ARP").