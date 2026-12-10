**Domain** atau **Sistem Penamaan Ranah** ([bahasa Inggris](https://id.wikipedia.org/wiki/Bahasa_Inggris "Bahasa Inggris"): (_Domain Name System_, **DNS**) adalah sistem penamaan [hierarkis](https://id.wikipedia.org/wiki/Hierarki "Hierarki") dan [desentralisasi](https://id.wikipedia.org/wiki/Desentralisasi "Desentralisasi") untuk komputer, layanan, atau sumber daya lain yang terhubung ke Internet atau jaringan pribadi. Ini mengaitkan berbagai informasi dengan nama domain yang ditetapkan untuk masing-masing entitas yang berpartisipasi. Yang paling menonjol, ini menerjemahkan nama domain yang lebih mudah dihafal ke [alamat IP](https://id.wikipedia.org/wiki/Alamat_IP "Alamat IP") numerik yang diperlukan untuk mencari dan mengidentifikasi layanan dan perangkat komputer dengan [protokol jaringan](https://id.wikipedia.org/wiki/Protokol_komunikasi?action=edit&redlink=1 "Protokol komunikasi (halaman belum tersedia)") yang mendasarinya. Dengan menyediakan [layanan direktori](https://id.wikipedia.org/wiki/Layanan_direktori?action=edit&redlink=1 "Layanan direktori (halaman belum tersedia)") ter[distribusi](https://id.wikipedia.org/wiki/Komputasi_terdistribusi "Komputasi terdistribusi") di seluruh dunia, Domain Name System telah menjadi komponen penting dari fungsi Internet sejak 1985.

Sistem Nama Domain mendelegasikan tanggung jawab untuk menetapkan nama domain dan memetakan nama-nama tersebut ke sumber daya Internet dengan menunjuk server nama resmi untuk setiap domain. Administrator jaringan dapat mendelegasikan wewenang atas [sub-domain](https://id.wikipedia.org/wiki/Subdomain "Subdomain") dari ruang nama yang dialokasikan untuk server nama lain. Mekanisme ini menyediakan layanan terdistribusi dan [toleran terhadap kesalahan](https://id.wikipedia.org/wiki/Toleransi_kesalahan "Toleransi kesalahan") dan dirancang untuk menghindari database pusat tunggal yang besar.

Sistem Nama Domain juga menentukan fungsionalitas teknis dari layanan [basis data](https://id.wikipedia.org/wiki/Model_basis_data?action=edit&redlink=1 "Model basis data (halaman belum tersedia)") yang merupakan intinya. Ini mendefinisikan protokol DNS, spesifikasi terperinci dari struktur data dan pertukaran komunikasi data yang digunakan dalam DNS, sebagai bagian dari [Internet Protocol Suite](https://id.wikipedia.org/wiki/Internet_protocol_suite "Internet protocol suite").

Internet memiliki dua ruang nama utama, hierarki nama domain[[1]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-Mockapetris-1) dan [ruang alamat](https://id.wikipedia.org/wiki/Ruang_alamat?action=edit&redlink=1 "Ruang alamat (halaman belum tersedia)") [Protokol Internet](https://id.wikipedia.org/wiki/Protokol_Internet "Protokol Internet") (IP).[[2]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-2) Sistem Nama Domain memelihara hierarki nama domain dan menyediakan layanan terjemahan antara itu dan ruang alamat. Server nama internet dan protokol komunikasi menerapkan Sistem Nama Domain.[[3]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-tools.ietf.org-3) Server nama DNS adalah server yang menyimpan catatan DNS untuk domain; server nama DNS merespons dengan jawaban atas pertanyaan terhadap basis datanya.

Jenis catatan paling umum yang disimpan dalam database DNS adalah untuk Start of Authority ([SOA](https://id.wikipedia.org/wiki/Catatan_SOA?action=edit&redlink=1 "Catatan SOA (halaman belum tersedia)")), [alamat IP](https://id.wikipedia.org/wiki/Alamat_IP "Alamat IP") (A dan AAAA), [penukar surat](https://id.wikipedia.org/wiki/Message_transfer_agent?action=edit&redlink=1 "Message transfer agent (halaman belum tersedia)") [SMTP](https://id.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol "Simple Mail Transfer Protocol") (MX), server nama (NS), pointer untuk [reverse DNS lookups](https://id.wikipedia.org/wiki/Reverse_DNS_lookups?action=edit&redlink=1 "Reverse DNS lookups (halaman belum tersedia)") (PTR), dan [alias nama domain](https://id.wikipedia.org/wiki/Alias_nama_domain?action=edit&redlink=1 "Alias nama domain (halaman belum tersedia)") (CNAME). Meskipun tidak dimaksudkan sebagai database tujuan umum, DNS telah diperluas dari waktu ke waktu untuk menyimpan catatan untuk tipe data lain untuk pencarian otomatis, seperti catatan [DNSSEC](https://id.wikipedia.org/wiki/DNSSEC "DNSSEC"), atau untuk pertanyaan manusia seperti catatan _orang yang bertanggung jawab_ (RP). Sebagai basis data tujuan umum, DNS juga telah digunakan dalam memerangi email yang tidak diminta (spam) dengan menyimpan daftar blackhole real-time (RBL). Database DNS secara tradisional disimpan dalam file teks terstruktur, file zona, tetapi sistem database lainnya adalah umum.

## Fungsi

Analogi yang sering digunakan untuk menjelaskan Sistem Nama Domain adalah bahwa ia berfungsi sebagai [buku telepon](https://id.wikipedia.org/wiki/Buku_telepon "Buku telepon") untuk Internet dengan menerjemahkan [nama host](https://id.wikipedia.org/wiki/Nama_hos "Nama hos") komputer yang ramah manusia ke alamat IP. Misalnya, nama domain _[www.example.com](https://id.wikipedia.org/wiki/Example.com?action=edit&redlink=1 "Example.com (halaman belum tersedia)")_ diterjemahkan ke alamat _93.184.216.34_ (IPv4) dan _2606: 2800: 220: 1: 248: 1893: 25c8: 1946_ (IPv6). DNS dapat diperbarui dengan cepat dan transparan, memungkinkan lokasi layanan di jaringan berubah tanpa memengaruhi pengguna akhir, yang terus menggunakan nama host yang sama. Pengguna mengambil keuntungan dari ini ketika mereka menggunakan Uniform Resource Locators ([URL](https://id.wikipedia.org/wiki/Url "Url")) dan [alamat email](https://id.wikipedia.org/wiki/Alamat_email "Alamat email") yang berarti tanpa harus tahu bagaimana sebenarnya komputer menemukan layanan.

## Sejarah

Menggunakan nama yang lebih sederhana dan lebih berkesan menggantikan alamat numerik tuan rumah, kembali ke era ARPANET. Stanford Research Institute (sekarang SRI Internasional) memelihara file teks bernama [HOSTS.TXT](https://id.wikipedia.org/wiki/Host_\(file\)?action=edit&redlink=1 "Host (file) (halaman belum tersedia)") yang memetakan nama host ke alamat numerik komputer di ARPANET.[[4]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-4)[[5]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-5) Elizabeth Feinler mengembangkan dan memelihara direktori ARPANET pertama.[[6]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-6) Pemeliharaan alamat numerik, disebut Daftar Nomor yang Ditugaskan, ditangani oleh [Jon Postel](https://id.wikipedia.org/wiki/Jon_Postel "Jon Postel") di [Institut Ilmu Informasi](https://id.wikipedia.org/wiki/Institut_Ilmu_Informasi?action=edit&redlink=1 "Institut Ilmu Informasi (halaman belum tersedia)") [Universitas California Selatan](https://id.wikipedia.org/wiki/Universitas_California_Selatan "Universitas California Selatan") (ISI), yang timnya bekerja sama erat dengan SRI.

Pada awal 1980-an, mempertahankan satu, tabel host terpusat telah menjadi lambat dan berat dan jaringan yang muncul membutuhkan sistem penamaan otomatis untuk mengatasi masalah teknis dan personel. Postel mengarahkan tugas menempa kompromi antara lima proposal solusi yang bersaing untuk Paul Mockapetris. Mockapetris sebagai gantinya menciptakan Sistem Nama Domain pada tahun 1983.

[Gugus Tugas Teknik Internet](https://id.wikipedia.org/wiki/Internet_Engineering_Task_Force "Internet Engineering Task Force") menerbitkan spesifikasi asli dalam [RFC 882](https://datatracker.ietf.org/doc/html/rfc882) dan [RFC 883](https://datatracker.ietf.org/doc/html/rfc883) pada November 1983.[[7]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-7)

Pada tahun 1984, empat mahasiswa [UC Berkeley](https://id.wikipedia.org/wiki/UC_Berkeley "UC Berkeley"), Douglas Terry, Mark Painter, David Riggle, dan Songnian Zhou, menulis implementasi server nama Unix pertama untuk Berkeley Internet Name Domain, yang biasa disebut sebagai [BIND](https://id.wikipedia.org/wiki/BIND "BIND").[[8]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-8) Pada tahun 1985, Kevin Dunlap dari DEC secara substansial merevisi implementasi DNS. [Mike Karels](https://id.wikipedia.org/wiki/Mike_Karels?action=edit&redlink=1 "Mike Karels (halaman belum tersedia)"), Phil Almquist, dan Paul Vixie telah mempertahankan BIND sejak saat itu.[[9]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-:0-9) Pada awal 1990-an, BIND diangkut ke platform [Windows NT](https://id.wikipedia.org/wiki/Windows_NT "Windows NT"). Itu didistribusikan secara luas, terutama pada sistem Unix, dan masih merupakan perangkat lunak DNS yang paling banyak digunakan di Internet.[[9]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-:0-9)

Pada November 1987, [RFC 1034](https://datatracker.ietf.org/doc/html/rfc1034)[[1]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-Mockapetris-1) dan [RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035)[[3]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-tools.ietf.org-3) menggantikan spesifikasi DNS 1983. Beberapa Permintaan tambahan untuk Komentar telah mengusulkan ekstensi ke protokol DNS inti.[[10]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-10)

## Teori bekerja DNS

### Para pemain inti

Pengelola dari sistem DNS terdiri dari tiga komponen:

- **DNS resolver**, sebuah program klien yang berjalan di komputer pengguna, yang membuat permintaan DNS dari program aplikasi.
- **recursive DNS server**, yang melakukan pencarian melalui DNS sebagai tanggapan permintaan dari _resolver_, dan mengembalikan jawaban kepada para _resolver_ tersebut;
- **authoritative DNS server** yang memberikan jawaban terhadap permintaan dari _recursor_, baik dalam bentuk sebuah jawaban, maupun dalam bentuk delegasi (misalkan: mereferensikan ke _authoritative DNS server_ lainnya)

### Pengertian beberapa bagian dari nama domain

Sebuah [nama domain](https://id.wikipedia.org/wiki/Nama_domain "Nama domain") biasanya terdiri dari dua bagian atau lebih (secara teknis disebut _label_), dipisahkan dengan titik.

- Label paling kanan menyatakan **[top-level domain](https://id.wikipedia.org/wiki/Top-level_domain "Top-level domain")** - domain tingkat atas/tinggi (misalkan, alamat `www.wikipedia.org` memiliki top-level domain `org`).
- Setiap label di sebelah kirinya menyatakan sebuah sub-divisi atau **subdomain** dari domain yang lebih tinggi. Catatan: "subdomain" menyatakan ketergantungan relatif, bukan absolut. Contoh: `wikipedia.org` merupakan subdomain dari domain `org`, dan `id.wikipedia.org` dapat membentuk subdomain dari domain `wikipedia.org` (pada praktiknya, `id.wikipedia.org` sesungguhnya mewakili sebuah nama host - lihat dibawah). Secara teori, pembagian seperti ini dapat mencapai kedalaman 127 level, dan setiap label dapat terbentuk sampai dengan 63 karakter, selama total nama domain tidak melebihi panjang 255 karakter. Namun, secara praktik, beberapa [pendaftar nama domain](https://id.wikipedia.org/wiki/Pendaftar_nama_domain?action=edit&redlink=1 "Pendaftar nama domain (halaman belum tersedia)") (_domain name registry_) memiliki batas yang lebih sedikit.
- Terakhir, bagian paling kiri dari bagian nama domain (biasanya) menyatakan nama host. Sisa dari nama domain menyatakan cara untuk membangun jalur logis untuk informasi yang dibutuhkan; nama host adalah tujuan sebenarnya dari nama sistem yang dicari alamat IP-nya. Contoh: nama domain `www.wikipedia.org` memiliki nama host "www".

DNS memiliki kumpulan hierarki dari **DNS servers**. Setiap domain atau subdomain memiliki satu atau lebih **authoritative DNS Servers** (server DNS otorisatif) yang memublikasikan informasi tentang domain tersebut dan nama-nama server dari setiap domain di-"bawah"-nya. Pada puncak hierarki, terdapat **[root servers](https://id.wikipedia.org/wiki/Root_nameserver?action=edit&redlink=1 "Root nameserver (halaman belum tersedia)")**- induk server nama: server yang ditanyakan ketika mencari (**menyelesaikan**/_resolving_) dari sebuah nama domain tertinggi (_top-level domain_).

### Sebuah contoh dari teori rekursif DNS

Sebuah contoh mungkin dapat memperjelas proses ini. Andaikan ada aplikasi yang memerlukan pencarian alamat IP dari `www.wikipedia.org`. Aplikasi tersebut bertanya ke _DNS recursor_ lokal.

- Sebelum dimulai, _recursor_ harus mengetahui di mana dapat menemukan _root nameserver_; administrator dari _recursive DNS server_ secara manual mengatur (dan melakukan update secara berkala) sebuah file dengan nama **root hints [zone](https://id.wikipedia.org/wiki/DNS_zone?action=edit&redlink=1 "DNS zone (halaman belum tersedia)")** (panduan akar DNS) yang menyatakan alamat-alamt IP dari para server tersebut.
- Proses dimulai oleh _recursor_ yang bertanya kepada para _root server_ tersebut - misalkan: server dengan alamat IP "198.41.0.4" - pertanyaan "apakah alamat IP dari `www.wikipedia.org`?"
- _Root server_ menjawab dengan sebuah **delegasi**, arti kasarnya: "Saya tidak tahu alamat IP dari `www.wikipedia.org`, tetapi saya "tahu" bahwa server DNS di 204.74.112.1 memiliki informasi tentang domain `org`."
- _Recursor_ DNS lokal kemudian bertanya kepada server DNS (yaitu: 204.74.112.1) pertanyaan yang sama seperti yang diberikan kepada _root server_. "apa alamat IP dari `www.wikipedia.org`?". (umumnya) akan didapatkan jawaban yang sejenis, "saya tidak tahu alamat dari `www.wikipedia.org`, tetapi saya "tahu" bahwa server 207.142.131.234 memiliki informasi dari domain `wikipedia.org`."
- Akhirnya, pertanyaan beralih kepada server DNS ketiga (207.142.131.234), yang menjawab dengan alamat IP yang dibutuhkan.

Proses ini menggunakan [pencarian rekursif](https://id.wikipedia.org/wiki/Pencarian_rekursif?action=edit&redlink=1 "Pencarian rekursif (halaman belum tersedia)") (_recursion / recursive searching_).

### Pengertian pendaftaran domain dan _glue records_

Membaca contoh di atas, Anda mungkin bertanya: "bagaimana caranya DNS server 204.74.112.1 tahu alamat IP mana yang diberikan untuk domain `wikipedia.org`?" Pada awal proses, kita mencatat bahwa sebuah _DNS recursor_ memiliki alamat IP dari para _root server_ yang (kurang-lebih) didata secara explisit (_hard coded_). Mirip dengan hal tersebut, server nama (_name server_) yang otoritatif untuk _top-level domain_ mengalami perubahan yang jarang.

Namun, server nama yang memberikan jawaban otorisatif bagi nama domain yang umum mengalami perubahan yang cukup sering. Sebagai bagian dari proses pendaftaran sebuah nama domain (dan beberapa waktu sesudahnya), pendaftar memberikan pendaftaran dengan server nama yang akan mengotorisasikan nama domain tersebut; maka ketika mendaftar `wikipedia.org`, domain tersebut terhubung dengan server nama `gunther.bomis.com` dan `zwinger.wikipedia.org` di pendaftar.org. Kemudian, dari contoh di atas, ketika server dikenali sebagai 204.74.112.1 menerima sebuah permintaan, DNS server memindai daftar domain yang ada, mencari `wikipedia.org`, dan mengembalikan server nama yang terhubung dengan domain tersebut.

Biasanya, server nama muncul berdasarkan urutan nama, selain berdasarkan alamat IP. Hal ini menimbulkan _string_ lain dari permintaan DNS untuk menyelesaikan nama dari server nama; ketika sebuah alamat IP dari server nama mendapatkan sebuah pendaftaran di zona induk, para programmer [jaringan komputer](https://id.wikipedia.org/wiki/Jaringan_komputer "Jaringan komputer") menamakannya sebuah **glue record**.

## DNS dalam praktik

Ketika sebuah aplikasi (misalkan web broswer), hendak mencari alamat IP dari sebuah nama domain, aplikasi tersebut tidak harus mengikuti seluruh langkah yang disebutkan dalam _teori_ di atas. Kita akan melihat dulu konsep _caching_, lalu mengartikan operasi DNS di "dunia nyata".

### Caching dan masa hidup (_caching and time to live_)

Karena jumlah permintaan yang besar dari sistem seperti DNS, perancang DNS menginginkan penyediaan mekanisme yang bisa mengurangi beban dari masing-masing server DNS. Rencana mekanisnya menyarankan bahwa ketika sebuah _DNS resolver_ (klien) menerima sebuah jawaban DNS, informasi tersebut akan di **[cache](https://id.wikipedia.org/wiki/Cache "Cache")** untuk jangka waktu tertentu. Sebuah nilai (yang di-set oleh administrator dari server DNS yang memberikan jawaban) menyebutnya sebagai **time to live** (masa hidup), atau _[TTL](https://id.wikipedia.org/wiki/Time_to_live?action=edit&redlink=1 "Time to live (halaman belum tersedia)")_ yang mendefinisikan periode tersebut. Saat jawaban masuk ke dalam _cache_, _resolver_ akan mengacu kepada jawaban yang disimpan di _cache_ tersebut; hanya ketika TTL usai (atau saat administrator mengosongkan jawaban dari memori _resolver_ secara manual) maka _resolver_ menghubungi server DNS untuk informasi yang sama.

### Waktu propagasi (_propagation time_)

Satu akibat penting dari arsitektur tersebar dan _cache_ adalah perubahan kepada suatu DNS terkadang efektif secara langsung dalam skala besar/global. Contoh berikut mungkin akan menjelaskannya: Jika seorang administrator telah mengatur [TTL](https://id.wikipedia.org/wiki/Time_to_live?action=edit&redlink=1 "Time to live (halaman belum tersedia)") selama 6 jam untuk host `www.wikipedia.org`, kemudian mengganti alamat IP dari `www.wikipedia.org` pada pk 12:01, administrator harus mempertimbangkan bahwa ada (paling tidak) satu individu yang menyimpan _cache_ jawaban dengan nilai lama pada pk 12:00 yang tidak akan menghubungi server DNS sampai dengan pk 18:00. Periode antara pk 12:00 dan pk 18:00 dalam contoh ini disebut sebagai **waktu propagasi** (_propagation time_), yang bisa didefiniskan sebagai periode waktu yang berawal antara saat terjadi perubahan dari data DNS, dan berakhir sesudah waktu maksimum yang telah ditentukan oleh [TTL](https://id.wikipedia.org/wiki/Time_to_live?action=edit&redlink=1 "Time to live (halaman belum tersedia)") berlalu. Ini akan mengarahkan kepada pertimbangan logis yang penting ketika membuat perubahan kepada DNS: _tidak semua akan melihat hal yang sama seperti yang Anda lihat_. [RFC1537](http://www.ietf.org/rfc/rfc1537.txt) dapat membantu penjelasan ini.

### DNS di dunia nyata

Di dunia nyata, user tidak berhadapan langsung dengan _DNS resolver_ - mereka berhadapan dengan program seperti [web brower](https://id.wikipedia.org/wiki/Browser_web "Browser web") ([Mozilla Firefox](https://id.wikipedia.org/wiki/Firefox "Firefox"), [Safari](https://id.wikipedia.org/wiki/Safari_\(browser_web\) "Safari (browser web)"), [Opera](https://id.wikipedia.org/wiki/Opera_\(perangkat_lunak\) "Opera (perangkat lunak)"), [Internet Explorer](https://id.wikipedia.org/wiki/Internet_Explorer "Internet Explorer"), [Netscape](https://id.wikipedia.org/wiki/Netscape_Navigator "Netscape Navigator"), [Konqueror](https://id.wikipedia.org/wiki/Konqueror "Konqueror") dan lain-lain dan klien mail ([Outlook Express](https://id.wikipedia.org/wiki/Outlook_Express?action=edit&redlink=1 "Outlook Express (halaman belum tersedia)"), [Mozilla Thunderbird](https://id.wikipedia.org/wiki/Mozilla_Thunderbird "Mozilla Thunderbird") dan lain-lain). Ketika user melakukan aktivitas yang meminta pencarian DNS (umumnya, nyaris semua aktivitas yang menggunakan Internet), program tersebut mengirimkan permintaan ke _DNS Resolver_ yang ada di dalam [sistem operasi](https://id.wikipedia.org/wiki/Sistem_operasi "Sistem operasi").

_DNS resolver_ akan selalu memiliki _cache_ (lihat di atas) yang memiliki isi pencarian terakhir. Jika _cache_ dapat memberikan jawaban kepada permintaan DNS, _resolver_ akan menggunakan nilai yang ada di dalam _cache_ kepada program yang memerlukan. Kalau _cache_ tidak memiliki jawabannya, _resolver_ akan mengirimkan permintaan ke server DNS tertentu. Untuk kebanyakan pengguna di rumah, [Internet Service Provider(ISP)](https://id.wikipedia.org/wiki/Internet_Service_Provider "Internet Service Provider") yang menghubungkan komputer tersebut biasanya akan menyediakan server DNS: pengguna tersebut akan mendata alamat server secara manual atau menggunakan [DHCP](https://id.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol "Dynamic Host Configuration Protocol") untuk melakukan pendataan tersebut. Namun jika administrator sistem / pengguna telah mengkonfigurasi sistem untuk menggunakan server DNS selain yang diberikan secara default oleh ISP misalnya seperti [Google Public DNS](https://id.wikipedia.org/wiki/Google_Public_DNS "Google Public DNS") ataupun [OpenDNS](https://id.wikipedia.org/wiki/OpenDNS "OpenDNS"),[[11]](https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain#cite_note-setting-11) maka _DNS resolver_ akan mengacu ke DNS server yang sudah ditentukan. Server nama ini akan mengikuti proses yang disebutkan di _Teori DNS_, baik mereka menemukan jawabannya maupun tidak. Hasil pencarian akan diberikan kepada _DNS resolver_; diasumsikan telah ditemukan jawaban, _resolver_ akan menyimpan hasilnya di _cache_ untuk penggunaan berikutnya, dan memberikan hasilnya kepada software yang meminta pencarian DNS tersebut.

Sebagai bagian akhir dari kerumitan ini, beberapa aplikasi seperti _web browser_ juga memiliki DNS _cache_ mereka sendiri, tujuannya adalah untuk mengurangi penggunaan referensi _DNS resolver_, yang akan meningkatkan kesulitan untuk melakukan _[debug](https://id.wikipedia.org/wiki/Debug "Debug")_ DNS, yang menimbulkan kerancuan data yang lebih akurat. _Cache_ seperti ini umumnya memiliki masa yang singkat dalam hitungan 1 menit.

### Penerapan DNS lainnya

Sistem yang dijabarkan di atas memberikan skenario yang disederhanakan. DNS meliputi beberapa fungsi lainnya:

- Nama host dan alamat IP tidak berarti terhubung secara satu-banding-satu. Banyak nama host yang diwakili melalui alamat IP tunggal: gabungan dengan [pengasuhan maya](https://id.wikipedia.org/wiki/Pengasuhan_maya?action=edit&redlink=1 "Pengasuhan maya (halaman belum tersedia)") (_virtual [hosting](https://id.wikipedia.org/wiki/Hosting "Hosting")_), hal ini memungkinkan satu komputer untuk malayani beberapa situs web. Selain itu, sebuah nama host dapat mewakili beberapa alamat IP: ini akan membantu toleransi kesalahan ([fault tolerance](https://id.wikipedia.org/wiki/Fault-tolerance?action=edit&redlink=1 "Fault-tolerance (halaman belum tersedia)") dan penyebaran beban (_load distribution_), juga membantu suatu situs berpindah dari satu lokasi fisik ke lokasi fisik lainnya secara mudah.
- Ada cukup banyak kegunaan DNS selain menerjemahkan nama ke alamat IP. Contoh:, agen pemindahan surat [Mail transfer agents(MTA)](https://id.wikipedia.org/wiki/Mail_transfer_agent "Mail transfer agent") menggunakan DNS untuk mencari tujuan pengiriman [E-mail](https://id.wikipedia.org/wiki/E-mail "E-mail") untuk alamat tertentu. Domain yang menginformasikan pemetaan _exchange_ disediakan melalui rekod MX (_[MX record](https://id.wikipedia.org/wiki/MX_records?action=edit&redlink=1 "MX records (halaman belum tersedia)")_) yang meningkatkan lapisan tambahan untuk toleransi kesalahan dan penyebaran beban selain dari fungsi pemetaan nama ke alamat IP.
- Kerangka Peraturan Pengiriman (_[Sender Policy Framework](https://id.wikipedia.org/wiki/Sender_Policy_Framework?action=edit&redlink=1 "Sender Policy Framework (halaman belum tersedia)")_) secara kontroversi menggunakan keuntungan jenis rekod DNS, dikenal sebagai rekod TXT.
- Menyediakan keluwesan untuk kegagalan komputer, beberapa server DNS memberikan perlindungan untuk setiap domain. Tepatnya, tigabelas server akar (_root servers_) digunakan oleh seluruh dunia. Program DNS maupun sistem operasi memiliki alamat IP dari seluruh server ini. [Amerika Serikat](https://id.wikipedia.org/wiki/Amerika_Serikat "Amerika Serikat") memiliki, secara angka, semua kecuali tiga dari server akar tersebut. Namun, karena banyak server akar menerapkan [anycast](https://id.wikipedia.org/wiki/Anycast?action=edit&redlink=1 "Anycast (halaman belum tersedia)"), yang memungkinkan beberapa komputer yang berbeda dapat berbagi alamat IP yang sama untuk mengirimkan satu jenis _services_ melalui area geografis yang luas, banyak server yang secara fisik (bukan sekadar angka) terletak di luar Amerika Serikat.

DNS menggunakan _[TCP](https://id.wikipedia.org/wiki/Transmission_Control_Protocol "Transmission Control Protocol")_ dan _[UDP](https://id.wikipedia.org/wiki/User_datagram_Protocol?action=edit&redlink=1 "User datagram Protocol (halaman belum tersedia)")_ di _[port komputer](https://id.wikipedia.org/wiki/Port "Port")_ 53 untuk melayani permintaan DNS. Nyaris semua permintaan DNS berisi permintaan UDP tunggal dari klien yang dikuti oleh jawaban UDP tunggal dari server. Umumnya TCP ikut terlibat hanya ketika ukuran data jawaban melebihi 512 byte, atau untuk pertukaaran zona DNS _[zone transfer](https://id.wikipedia.org/wiki/DNS_zone_transfer?action=edit&redlink=1 "DNS zone transfer (halaman belum tersedia)")_

### Keamanan DNS

Sistem DNS umumnya tidak dienkripsi sehingga rawan untuk disadap oleh pihak tertentu, beberapa implementasi telah dibuat untuk meningkatkan keamanan DNS yaitu [DNS over HTTPS](https://id.wikipedia.org/wiki/DNS_over_HTTPS "DNS over HTTPS"), [DNS over TLS](https://id.wikipedia.org/wiki/DNS_over_TLS "DNS over TLS"), dan [DNSSEC](https://id.wikipedia.org/wiki/DNSSEC "DNSSEC").

## Jenis-jenis catatan DNS

Beberapa kelompok penting dari data yang disimpan di dalam DNS adalah sebagai berikut:

- **A record** atau **catatan alamat** memetakan sebuah nama host ke alamat IP 32-bit (untuk [IPv4](https://id.wikipedia.org/wiki/IPv4 "IPv4")).
- **[AAAA record](https://id.wikipedia.org/wiki/AAAA_record?action=edit&redlink=1 "AAAA record (halaman belum tersedia)")** atau **catatan alamat IPv6** memetakan sebuah nama host ke alamat IP 128-bit (untuk [IPv6](https://id.wikipedia.org/wiki/IPv6 "IPv6")).
- **CNAME record** atau **catatan nama kanonik** membuat alias untuk nama domain. Domain yang di-alias-kan memiliki seluruh subdomain dan rekod DNS seperti aslinya.
- **[MX record](https://id.wikipedia.org/wiki/MX_record?action=edit&redlink=1 "MX record (halaman belum tersedia)")' _atau_ catatan pertukaran surat** memetakan sebuah nama domain ke dalam daftar _[mail exchange server](https://id.wikipedia.org/wiki/Mail_exchange_server?action=edit&redlink=1 "Mail exchange server (halaman belum tersedia)")_ untuk domain tersebut.
- **PTR record** atau **catatan penunjuk** memetakan sebuah nama host ke nama kanonik untuk host tersebut. Pembuatan rekod PTR untuk sebuah nama host di dalam domain `in-addr.arpa` yang mewakili sebuah alamat IP menerapkan pencarian balik DNS (_[reverse DNS lookup](https://id.wikipedia.org/wiki/Reverse_DNS_lookup?action=edit&redlink=1 "Reverse DNS lookup (halaman belum tersedia)")_) untuk alamat tersebut. Contohnya (saat penulisan / penerjemahan artikel ini), `www.icann.net` memiliki alamat IP 192.0.34.164, tetapi sebuah rekod PTR memetakan,,164.34.0.192.in-addr.arpa ke nama kanoniknya: `referrals.icann.org`.
- **NS record** atau **catatan server nama** memetakan sebuah nama domain ke dalam satu daftar dari server DNS untuk domain tersebut. Pewakilan bergantung kepada rekod NS.
- **SOA record** atau **catatan otoritas awal** (_Start of Authority_) mengacu server DNS yang menyediakan otorisasi informasi tentang sebuah domain Internet.
- **[SRV record](https://id.wikipedia.org/wiki/SRV_record?action=edit&redlink=1 "SRV record (halaman belum tersedia)")** adalah catatan lokasi secara umum.
- Catatan **TXT** mengizinkan administrator untuk memasukan data acak ke dalam catatan DNS; catatan ini juga digunakan di spesifikasi _[Sender Policy Framework](https://id.wikipedia.org/wiki/Sender_Policy_Framework?action=edit&redlink=1 "Sender Policy Framework (halaman belum tersedia)")_.

Jenis catatan lainnya semata-mata untuk penyediaan informasi (contohnya, catatan **LOC** memberikan letak _lokasi_ fisik dari sebuah host, atau data ujicoba (misalkan, catatan **WKS** memberikan sebuah daftar dari server yang memberikan servis yang dikenal (_well-known service_) seperti HTTP atau POP3 untuk sebuah domain.

## Nama domain yang diinternasionalkan

Nama domain harus menggunakan satu sub-kumpulan dari karakter [ASCII](https://id.wikipedia.org/wiki/ASCII "ASCII"), hal ini mencegah beberapa bahasa untuk menggunakan nama maupun kata lokal mereka. [ICANN](https://id.wikipedia.org/wiki/ICANN "ICANN") telah menyetujui [Punycode](https://id.wikipedia.org/wiki/Punycode "Punycode") yang berbasiskan sistem [IDNA](https://id.wikipedia.org/wiki/Internationalizing_Domain_Names_in_Applications?action=edit&redlink=1 "Internationalizing Domain Names in Applications (halaman belum tersedia)"), yang memetakan string [Unicode](https://id.wikipedia.org/wiki/Unicode "Unicode") ke karakter set yang valid untuk DNS, sebagai bentuk penyelesaian untuk masalah ini, dan beberapa [registries](https://id.wikipedia.org/wiki/Domain_name_registry?action=edit&redlink=1 "Domain name registry (halaman belum tersedia)") sudah mengadopsi metode IDNS ini.

## Perangkat lunak DNS

Beberapa jenis [perangkat lunak](https://id.wikipedia.org/wiki/Perangkat_lunak "Perangkat lunak") yang menerapkan metode DNS, di antaranya:

- [BIND](https://id.wikipedia.org/wiki/BIND "BIND") (Berkeley Internet Name Domain)
- [djbdns](https://id.wikipedia.org/wiki/Djbdns?action=edit&redlink=1 "Djbdns (halaman belum tersedia)") ([Daniel J. Bernstein](https://id.wikipedia.org/wiki/Daniel_J._Bernstein?action=edit&redlink=1 "Daniel J. Bernstein (halaman belum tersedia)")'s DNS)
- [MaraDNS](https://id.wikipedia.org/wiki/MaraDNS?action=edit&redlink=1 "MaraDNS (halaman belum tersedia)")
- [QIP](https://id.wikipedia.org/wiki/QIP?action=edit&redlink=1 "QIP (halaman belum tersedia)") (Lucent Technologies)
- [NSD](https://id.wikipedia.org/wiki/NSD?action=edit&redlink=1 "NSD (halaman belum tersedia)") (Name Server Daemon)
- [Unbound](https://id.wikipedia.org/wiki/Unbound?action=edit&redlink=1 "Unbound (halaman belum tersedia)")
- [PowerDNS](https://id.wikipedia.org/wiki/PowerDNS?action=edit&redlink=1 "PowerDNS (halaman belum tersedia)")
- [Microsoft DNS](https://id.wikipedia.org/wiki/Microsoft_DNS?action=edit&redlink=1 "Microsoft DNS (halaman belum tersedia)") (untuk edisi server dari [Windows 2000](https://id.wikipedia.org/wiki/Windows_2000 "Windows 2000") dan [Windows 2003](https://id.wikipedia.org/wiki/Windows_Server_2003 "Windows Server 2003"))

Utiliti berorientasi DNS termasuk:

- dig (domain information groper)

## Pengguna legal dari domain

### Pendaftar (_registrant_)

Tidak satupun individu di dunia yang "memiliki" nama domain kecuali [Network Information Centre](https://id.wikipedia.org/wiki/Network_Information_Centre?action=edit&redlink=1 "Network Information Centre (halaman belum tersedia)") (NIC), atau pendaftar nama domain (_[domain name registry](https://id.wikipedia.org/wiki/Domain_name_registry?action=edit&redlink=1 "Domain name registry (halaman belum tersedia)")_). Sebagian besar dari NIC di dunia menerima biaya tahunan dari para pengguna legal dengan tujuan bagi si pengguna legal menggunakan nama domain tersebut. Jadi sejenis perjanjian sewa-menyewa terjadi, bergantung kepada syarat dan ketentuan pendaftar. Bergantung kepada beberpa peraturan penamaan dari para pendaftar, pengguna legal dikenal sebagai "pendaftar" (_registrants_) atau sebagai "pemegang domain" (_domain holders_)

ICANN memegang daftar lengkap untuk pendaftar domain di seluruh dunia. Siapapun dapat menemukan pengguna legal dari sebuah domain dengan mencari melalui basis data [WHOIS](https://id.wikipedia.org/wiki/WHOIS?action=edit&redlink=1 "WHOIS (halaman belum tersedia)") yang disimpan oleh beberpa pendaftar domain.

Di (lebih kurang) 240 [country code top-level domains](https://id.wikipedia.org/wiki/Country_code_top-level_domain?action=edit&redlink=1 "Country code top-level domain (halaman belum tersedia)") (ccTLDs), pendaftar domain memegang sebuah acuan WHOIS (pendaftar dan nama server). Contohnya, [IDNIC](https://id.wikipedia.org/wiki/IDNIC?action=edit&redlink=1 "IDNIC (halaman belum tersedia)"), NIC Indonesia, memegang informasi otorisatif WHOIS untuk nama domain .ID.

Namun, beberapa pendaftar domain, seperti [VeriSign](https://id.wikipedia.org/wiki/VeriSign?action=edit&redlink=1 "VeriSign (halaman belum tersedia)"), menggunakan model pendaftar-pengguna. Untuk nama domain .COM dan .NET, pendaftar domain, VeriSign memegang informasi dasar WHOIS )pemegang domain dan server nama). Siapapun dapat mencari detail [WHOIS](https://id.wikipedia.org/wiki/WHOIS?action=edit&redlink=1 "WHOIS (halaman belum tersedia)") (Pemegang domain, server nama, tanggal berlaku, dan lain sebagainya) melalui pendaftar.

Sejak sekitar 2001, kebanyakan pendaftar [gTLD](https://id.wikipedia.org/wiki/GTLD?action=edit&redlink=1 "GTLD (halaman belum tersedia)") (.ORG, .BIZ, .INFO) telah mengadopsi metode pendaftar "tebal", menyimpan otoritatif [WHOIS](https://id.wikipedia.org/wiki/WHOIS?action=edit&redlink=1 "WHOIS (halaman belum tersedia)") di beberapa pendaftar dan bukan pendaftar itu saja.

### Kontak administratif (_administrative contact_)

Satu pemegang domain biasanya menunjuk kontak administratif untuk menangani nama domain. Fungsi manajemen didelegasikan ke kontak administratif yang mencakup (di antaranya):

- keharusan untuk mengikuti syarat dari pendaftar domain dengan tujuan memiliki hak untuk menggunakan nama domain
- otorisasi untuk melakukan pemutakhiran ke alamat fisik, alamat [surel](https://id.wikipedia.org/wiki/Surel "Surel") dan nomor telepon dan lain sebagainya via [WHOIS](https://id.wikipedia.org/wiki/WHOIS?action=edit&redlink=1 "WHOIS (halaman belum tersedia)")

### Kontak teknis (_technical contact_)

Satu kontak teknis menangani server nama dari sebuah nama domain. Beberapa dari banyak fungsi kontak teknis termasuk:

- memastikan bahwa konfigurasi dari nama domain mengikuti syarat dari pendaftar domain
- pemutakhiran zona domain
- menyediakan fungsi 24x7 untuk ke server nama (yang membuat nama domain bisa diakses)

### Kontak pembayaran (_billing contact_)

Tidak perlu dijelaskan, pihak ini adalah yang menerima tagihan dari [NIC](https://id.wikipedia.org/wiki/NIC "NIC").

### Server nama (_name server_)

Disebut sebagai server nama otoritatif yang mengasuh zona nama domain dari sebuah nama domain.

## Politik

Banyak penyelidikan telah menyuarakan kritik dari metode yang digunakan sekarang untuk mengatur kepemilikan domain. Umumnya, kritik mengklaim penyalahgunaan dengan monopoli, seperti [VeriSign](https://id.wikipedia.org/wiki/VeriSign?action=edit&redlink=1 "VeriSign (halaman belum tersedia)") Inc dan masalah-masalah dengan penunjukkan dari [top-level domain](https://id.wikipedia.org/wiki/Top-level_domain "Top-level domain") (TLD). Lembaga international [ICANN](https://id.wikipedia.org/wiki/ICANN "ICANN") (_Internet Corporation for Assigned Names and Numbers_) memelihara industri nama domain.

---
sumber: https://id.wikipedia.org/wiki/Sistem_Penamaan_Domain