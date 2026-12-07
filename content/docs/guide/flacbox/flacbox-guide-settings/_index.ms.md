---
title: "Tetapan"
date: 2020-02-01
description: "Terokai setiap tetapan dalam Flacbox — dari keutamaan main balik, enjin audio FFmpeg / sistem, output audio Hi-Res, pelarasan penyama, pembetulan pic, tempoh penimbal IO, penyegerakan metadata, kawalan senarai main, pemindahan fail, widget Skrin Utama, Apple CarPlay, personalisasi UI, bahasa, kod laluan, sandaran & pemulihan dan naik taraf Premium."
keywords: [
  "tetapan Flacbox", "konfigurasi pemain audio", "naik taraf premium Flacbox",
  "WiFi Drive", "penyegerakan metadata", "penyama", "kelajuan main balik",
  "pendua senarai main", "tetapan pengurus fail", "penyegerakan muzik luar talian",
  "editor tag audio", "mod gelap", "pulihkan pembelian", "tetapan sandaran",
  "tetapan widget Flacbox", "tetapan CarPlay Flacbox",
  "tetapan FFmpeg Flacbox", "tetapan kadar sampel Flacbox",
  "tetapan pembetulan pic Flacbox", "penimbal IO Flacbox",
  "kod laluan Flacbox", "bahasa Flacbox", "personalisasi Flacbox",
  "analitik Flacbox"
]
tags: ["panduan", "flacbox", "tetapan"]
readingTime: 16
---


Skrin Tetapan adalah pusat kawalan Flacbox. Dari sini anda boleh naik taraf ke Premium, memilih enjin main balik (Piawai, Universal atau Kesan Bunyi), mengurus pustaka muzik anda, menyediakan pengurus fail, menyesuaikan editor tag audio, mengaktifkan widget Skrin Utama dan Apple CarPlay, menyandarkan data anda, dan mengakses bantuan dan maklumat undang-undang. Bahagian dikumpulkan di bawah tajuk: Pembelian & kemas kini, Keutamaan aplikasi, Bantuan, Maklum balas & lain-lain, dan Undang-undang & privasi.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Skrin Utama Tetapan Flacbox" image="/docs/guide/flacbox/img/settings-main.webp" >}}
{{< /cards >}}

## Naik Taraf ke Premium

Naik taraf aplikasi ke versi Premium untuk mengalih keluar semua had. Versi percuma aplikasi menawarkan pembelian dalam aplikasi seumur hidup sekali sahaja dan dua pilihan langganan (1 bulan dan 1 tahun) untuk mengalih keluar semua sekatan dan naik taraf ke Premium.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Naik Taraf ke Premium" image="/docs/guide/flacbox/img/upgrade-to-premium.webp" >}}
{{< /cards >}}

**Perkongsian Keluarga** diaktifkan untuk semua pembelian dan pelan, jadi anda boleh berkongsi versi Premium dengan sehingga lima ahli keluarga anda tanpa kos tambahan.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Pilih Pelan Premium" image="/docs/guide/flacbox/img/select-premium-plan.webp" >}}
{{< /cards >}}

Anda boleh membaca lebih lanjut tentang pembelian dan versi Premium di sini: [Apakah perbezaan antara Flacbox dan Flacbox Premium](/docs/faq/flacbox/what-is-the-difference-between-flacbox-and-flacbox-premium/).

## Berkongsi Pembelian Antara iOS dan Mac

Pembelian seumur hidup dan langganan dikongsi antara iOS dan Mac, menggunakan iCloud untuk menyegerakkan maklumat ini. Jika anda mempunyai versi Premium pada peranti iOS anda, pastikan anda mempunyai versi terbaru yang dipasang dan iCloud diaktifkan. Mulakan aplikasi pada iOS dan tunggu satu minit untuk maklumat pembelian anda dimuat naik ke iCloud.

Anda juga boleh cuba mengetik butang Pulihkan Pembelian dalam tetapan aplikasi. Selepas itu, pasang versi aplikasi terbaru dari App Store pada Mac anda dan mulakan aplikasi. Pastikan anda mempunyai sambungan internet dan menggunakan akaun iCloud dan App Store yang sama pada Mac yang anda gunakan pada iOS. Tunggu satu minit untuk aplikasi memuat turun maklumat pembelian dari iCloud — versi Premium sepatutnya diaktifkan pada Mac anda secara automatik.

## Pulihkan Pembelian pada Peranti Baru

Untuk memulihkan pembelian anda pada peranti baru, gunakan menu Pembelian → Pulihkan Pembelian. Anda akan melihat senarai pembelian anda. Jika anda tidak melihat semuanya, sahkan peranti disambungkan ke Apple ID yang sama yang digunakan untuk membuat pembelian, dan pastikan iCloud diaktifkan.

## Pembelian

Anda boleh memulihkan pembelian sebelumnya dari menu ini. Jika anda menghadapi ralat pengaktifan, cuba aktifkan pilihan Pulihkan Pembelian semasa Pelancaran Aplikasi.

## Kemas Kini Perisian

Ketik Kemas Kini Perisian untuk memeriksa sama ada versi Flacbox yang lebih baru tersedia. Aplikasi akan membandingkan versi yang dipasang dengan versi terbaru di App Store dan memberitahu anda jika kemas kini disyorkan.

## Apa yang Baru

Menu ini tersedia selepas versi baru dikeluarkan. Ia menunjukkan ringkasan perubahan dan ciri baru dalam kemas kini terbaru.

## Pemain Audio

Bahagian ini mengkonfigurasikan pemain audio dan enjin audio asas, termasuk pilihan enjin main balik dan pilihan output audio Hi-Res.

### Umum

Tetapan ini merangkumi aspek asas pemain audio — baris gilir main balik, output audio serta menyimpan baris gilir main balik dan kedudukan main balik.

- **Ulang** — pilih cara pemain audio berkelakuan apabila trek selesai:
  - **Semua** — mainkan semula semua trek dalam baris gilir anda.
  - **Satu** — ulang hanya trek semasa.
  - **Henti** — jeda main balik apabila trek semasa tamat.
  - **Dinyahaktifkan** — benarkan baris gilir anda dimainkan tanpa mengulang.
- **Rawak** — acak susunan trek dalam baris gilir anda. Anda boleh menetapkannya kepada **Dinyahaktifkan** atau **Diaktifkan**.
- **Enjin main balik** — pilih enjin audio yang digunakan untuk main balik:
  - **Piawai** — menggunakan penyahkod sistem terbina dalam (AVPlayer) dengan pecutan perkakasan dan penggunaan bateri yang lebih rendah. Pembetulan pic dan kadar sampel output audio tidak tersedia.
  - **Universal** — menggunakan FFmpeg untuk semua fail audio, dengan sokongan untuk pelbagai format, pembetulan pic dan kadar sampel output audio.
  - **Kesan Bunyi** — menggunakan enjin BASS™, menambah kesan audio dan pemprosesan isyarat digital di samping pembetulan pic dan kadar sampel output audio.
- **Kadar Sampel Output Audio** — laraskan kadar sampel output audio untuk mengoptimumkan kualiti bunyi, terutamanya berguna dengan DAC luaran. Nilai yang tersedia: **8 kHz, 11.025 kHz, 16 kHz, 22.05 kHz, 44.1 kHz, 48 kHz, 64 kHz, 88.2 kHz, 96 kHz, 176.4 kHz, 192 kHz, 312 kHz, 352.8 kHz** dan **384 kHz**.
- **Bilangan Saluran Output Audio** — untuk sistem audio berbilang saluran dengan DAC luaran, tentukan bilangan saluran: Mono, Stereo, Tengah / Kiri / Kanan, Tengah / Kiri / Kanan / Surround, ITU BS.775-1, 5.1 Surround dan SDDS.
- **Tempoh Penimbal IO Pilihan Output Audio** — konfigurasikan tempoh penimbal input / output. Nilai tipikal untuk meminimumkan latensi semasa memainkan audio resolusi tinggi adalah sekitar **5 milisaat (0.005 saat)**. Uji tempoh yang berbeza pada peranti sasaran anda untuk mencari keseimbangan terbaik antara latensi rendah dan main balik bebas gangguan.
- **Mod Output Audio (iOS sahaja)** — konfigurasikan output audio campuran supaya audio dari Flacbox bergabung dengan aplikasi lain. Arahan terperinci tersedia [di sini](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Simpan Kedudukan Main Balik** — menyimpan dan memulihkan kedudukan main balik untuk lagu dalam pustaka muzik anda.
- **Simpan baris gilir main balik** — menyimpan baris gilir main balik sebelum anda menutup aplikasi. Ketik butang main untuk memulihkan baris gilir main balik terakhir yang disimpan dan meneruskan dari tempat anda berhenti.

Setelah anda mengaktifkan kedua-dua **Simpan Kedudukan Main Balik** dan **Simpan baris gilir main balik**, buka mana-mana folder, album, artis atau genre dan anda akan melihat butang **Teruskan main balik** di bahagian atas skrin.

### Personalisasi

Personalisasi membolehkan anda menyesuaikan rupa skrin pemain audio, menukar kawalan yang tersedia pada skrin utama, skrin kunci dan bar status, serta mengkonfigurasikan kawalan langkau masa.

- **Gaya Skrin Pemain Audio** — konfigurasikan kedudukan elemen pada skrin pemain audio.
- **Gaya Tatal Karya Album** — konfigurasikan gaya tatal pilihan untuk karya album.
- **Elemen Tambahan** — aktifkan elemen tambahan pada skrin pemain audio. Maklumat Format Audio menunjukkan maklumat audio trek yang sedang dimainkan di atas karya seni; Slaid Kelantangan Audio menunjukkan slaid output audio di bawah kawalan main balik.
- **Tindakan pada skrin utama** — konfigurasikan butang mana yang harus kelihatan pada skrin pemain audio utama secara lalai: Mod Ulang dan Kocok, Lagu seterusnya, Lagu sebelumnya, Langkau masa ke belakang, Langkau masa ke hadapan, Pemasa Tidur, Google Chromecast, AirPlay dan Bluetooth, Penyama audio, Cari, Penanda buku, Lirik, Kelajuan, Tambah Penanda Buku, Tambah ke Kegemaran dan lain-lain.
- **Kawalan Main Balik pada Skrin Kunci** — pilih kawalan yang muncul pada skrin kunci. Nilai yang mungkin: Langkau masa ke belakang, Langkau masa ke hadapan, Tambah Penanda Buku, Tambah ke Kegemaran.
- **Langkau masa ke hadapan** dan **Langkau masa ke belakang** — pilih selang masa untuk setiap butang langkau masa.

### Pemuatan Fail

Semasa pemuatan fail, anda boleh menukar jenis rangkaian yang digunakan untuk memuatkan lagu. Pilihan yang tersedia: **Wi-Fi**, **Wi-Fi & Data Selular**.

- **Masa pemuatan awal** — tetapkan selang masa penimbal. Tingkatkan ini jika anda mempunyai sambungan rangkaian yang lemah.
- **Guna URL Terus** — apabila diaktifkan, URL terus digunakan untuk memuatkan lagu jika pelayan menyokongnya. Ini boleh mempercepatkan pemuatan lagu tetapi mungkin mempengaruhi kestabilan main balik.

### Penyama audio

Konfigurasikan penyama audio 10 jalur, pratetap dan prapenguat. Anda boleh membaca lebih lanjut tentang mengkonfigurasikan penyama audio [di sini](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Kelajuan Main Balik

Laraskan kelajuan main balik pemain audio dari **0.02× hingga 3.00×**. Ketik ikon konfigurasi di sudut kanan atas untuk beralih ke **mod tepat** untuk pelarasan yang lebih halus.

### Pembetulan Pic

Tukar tetapan pembetulan pic menggunakan nilai yang telah ditetapkan, atau beralih ke **mod tepat** dengan mengetik butang di sudut kanan atas. Pembetulan pic tersedia dengan enjin main balik Universal dan Kesan Bunyi, dengan julat dari **-1000 hingga +1000**.

### Cache Main Balik

Lagu dalam baris gilir pemain audio dimuat turun secara automatik untuk memastikan main balik yang lancar. Jika anda memuat turun fail audio secara manual, anda boleh melumpuhkan ini untuk mengelakkan pendua. Anda juga boleh mengkonfigurasikan saiz cache pemain audio di sini.

### Pemasa Tidur

Aktifkan pemasa untuk menghentikan main balik secara automatik selepas tempoh yang ditentukan. Ketik ikon konfigurasi di sudut kanan atas untuk **mod tepat** dengan perincian minit demi minit.

## Perpustakaan

Tetapan pustaka muzik anda — penyegerakan automatik, pembacaan metadata, pemuatan karya album, senarai main, terkini dan kegemaran — ada di sini.

### Imbasan metadata

Apabila anda menambah trek ke pustaka, **pembaca metadata** mula bekerja. Proses latar belakang ini membaca semua metadata dari trek anda dan menganjurkannya mengikut Artis, Album, Genre dan Penggubah. Anda boleh melaraskan kelajuan pembacaan metadata untuk memuatkan data lebih cepat (dengan kos lebih banyak bateri). Anda juga boleh melumpuhkan pembaca metadata dan memaparkan nama fail sebagai ganti maklumat tag.

Pembaca metadata **hanya mengemas kini metadata dalam pustaka muzik anda** dan tidak mengubah fail yang disimpan dalam akaun awan atau storan tempatan anda. Untuk mengedit metadata dalam fail audio itu sendiri, gunakan **editor tag** terbina dalam melalui tindakan yang sepadan dalam menu pilihan.

Apabila **Imbasan latar belakang** dihidupkan, pembaca terus bekerja dalam mod latar belakang. Jika aplikasi menggunakan terlalu banyak tenaga semasa main balik audio, iOS mungkin menangguhkannya.

Jika anda mempunyai koleksi muzik yang besar, lakukan penyegerakan metadata pada versi desktop aplikasi dan pindahkan pustaka muzik yang disegerakkan ke iOS menggunakan **Sandaran & Pemulihan**.

Apabila **Normalkan pengekodan metadata** diaktifkan, aplikasi secara automatik menormalisasikan pengekodan metadata untuk semua lagu. Ini membetulkan pengekodan tag yang rosak (contohnya selepas mengedit fail pada PC Windows) dan mencegah watak yang salah muncul dalam maklumat trek.

**Muat Semula Metadata** menandakan setiap fail dalam pustaka muzik anda sebagai mempunyai metadata yang hilang, yang menyebabkan pembaca metadata menyegar semula setiap rekod.

**Mulakan imbasan metadata** mencetuskan pembaca metadata secara manual. Kemajuan ditunjukkan di bawah tindakan.

### Imbasan storan awan

Penyegerakan muzik dalam talian automatik menambah trek dari perkhidmatan awan yang disambungkan ke pustaka muzik secara automatik. Untuk mengaktifkannya, buka **Tetapan → Perpustakaan → Imbasan storan awan** dan pilih **Folder awan**.

Dengan pilihan ini diaktifkan, aplikasi mengimbas folder yang dipilih, mengenal pasti fail audio yang disokong dan menambahnya ke pustaka anda. Mulakan atau hentikan imbasan dengan tindakan **Mulakan imbasan** / **Hentikan imbasan**.

Penyegerakan dalam talian hanya berjalan apabila aplikasi berada di hadapan, jadi menyegerakkan pustaka yang besar mungkin memerlukan masa. Untuk mempercepatkan, pastikan Flacbox dibuka, pasangkan peranti anda ke kuasa dan aktifkan **Tetapan → Tetingkap → Halang kunci skrin**.

Sebagai alternatif, lakukan penyegerakan dalam talian pada versi desktop aplikasi dan pindahkan hasilnya ke iOS menggunakan **Sandaran & Pemulihan**.

Anda juga boleh memilih seberapa kerap imbasan berjalan dengan **Selang imbasan**. Menetapkan selang ke **Segera** mencetuskan penyegerakan setiap kali anda membuka aplikasi.

### Imbasan storan setempat

Konfigurasikan pengimbasan storan setempat dan penyegerakan muzik luar talian.

#### Folder luar talian yang diselaraskan

Apabila anda menandakan folder dalam talian pada pelayan awan anda sebagai tersedia luar talian (menggunakan **Aktifkan mod luar talian** dalam menu **Lebih Banyak Tindakan**), ia muncul di sini. Kandungan folder dimuat turun ke **Fail Tempatan → Folder Luar Talian**. Apabila folder dalam talian berubah (fail ditambah, dibuang atau dikemas kini), aplikasi memeriksa perubahan dan mengemas kini salinan tempatan pada peranti anda. Senarai folder luar talian terletak dalam **Tetapan → Pengurus Fail → Folder luar talian yang diselaraskan**.

Pada skrin ini anda boleh memulakan penyegerakan folder luar talian secara manual, mendedahkan folder luar talian dalam folder yang memuatnya, dan melumpuhkan mod luar talian untuk folder. Melumpuhkan mod luar talian mengalih keluar semua salinan tempatan fail dari peranti anda.

#### Selang Masa

Pilih seberapa kerap aplikasi memeriksa folder luar talian untuk pengubahsuaian. Pilihan ini terletak dalam **Tetapan → Pengurus Fail → Selang penyegerakan folder luar talian**.

#### Pengimbasan folder setempat

Ketik **Mulakan imbasan** untuk mengimbas semua folder tempatan dalam direktori **Documents** aplikasi untuk fail audio yang disokong. Fail yang ditemui ditambah ke pustaka muzik secara automatik. Fail yang terletak pada peranti anda tetapi di luar direktori Documents aplikasi mesti ditambah ke pustaka muzik secara manual, kerana aplikasi tidak dapat mengaksesnya disebabkan sekatan keselamatan iOS / macOS.

**Penting:** Adalah dinasihatkan untuk memulakan penyegerakan muzik luar talian secara berkala untuk memastikan pustaka muzik anda dikemas kini dengan fail tempatan anda.

### Personalisasi

Konfigurasikan gaya skrin pustaka muzik. Dua pilihan tersedia: **Menu biasa** dan **Menu tab**. Anda juga boleh mengaktifkan atau melumpuhkan karya album dalam skrin butiran album.

### Kulit album

Konfigurasikan cara aplikasi memuatkan dan menyimpan karya album.

- **Jenis Rangkaian** — pilih **Wi-Fi** atau **Wi-Fi & Data Selular** untuk muat turun karya.
- **Muatkan kulit album untuk fail dalam talian** — apabila diaktifkan, karya album terbenam dimuatkan untuk fail yang disimpan dalam storan awan. Ini mungkin menggunakan data rangkaian tambahan.
- **Cari dalam Folder** — apabila diaktifkan, jika trek tidak mempunyai karya terbenam, aplikasi mencari imej JPEG atau PNG dalam folder yang sama dan menggunakannya sebagai karya album.
- **Kualiti** — pilih kualiti karya album yang disimpan pada peranti anda.
- **Tunjuk dalam Folder** — buka folder tempat karya album dicache.
- **Padam Semua** — padam karya album yang dicache untuk membebaskan storan dan paksa aplikasi memuatkannya semula mengikut permintaan.

### Senarai main

Aktifkan pilihan untuk menambah lagu yang sama ke senarai main dua kali. Secara lalai, pilihan ini dilumpuhkan.

### Terkini

Urus senarai lagu yang baru-baru ini dimainkan.

- **Padam Senarai** — padam keseluruhan senarai lagu yang baru-baru ini dimainkan.
- **Bilangan item dalam senarai** — tetapkan bilangan item yang muncul dalam senarai.
- **Eksport senarai** — eksport senarai lagu yang baru-baru ini dimainkan sebagai M3U, CSV atau TXT. Arahan terperinci tersedia [di sini](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Kegemaran

Urus senarai lagu kegemaran anda.

- **Penyuntingan Serentak** — apabila diaktifkan, menambah lagu ke kegemaran menambahnya dalam kedua-dua pustaka muzik dan bahagian fail secara serentak.
- **Padam Senarai** — padam keseluruhan senarai lagu kegemaran.
- **Eksport senarai** — seperti Terkini, eksport kegemaran sebagai M3U, CSV atau TXT.

### Padam perpustakaan

Padamkan pangkalan data pustaka muzik. Fail muzik anda pada storan dibiarkan tidak tersentuh.

## Kod Laluan

Aktifkan skrin kod laluan untuk melindungi data aplikasi anda dengan kod laluan berangka 4 digit. Apabila diaktifkan, anda akan diminta memasukkan kod laluan setiap kali aplikasi dilancarkan. Gabungkan dengan iOS Face ID / Touch ID pada peranti untuk perlindungan tambahan.

## Pengurus Fail

Bahagian Pengurus Fail mengawal cara fail dipindahkan, disimpan dan dipratat.

### Jenis rangkaian untuk pemindahan fail

Pilih keutamaan rangkaian anda untuk memuat turun fail ke peranti anda.

### Had pemindahan fail selari

Tetapkan bilangan urutan muat turun selari. Nombor yang lebih tinggi mempercepatkan muat turun tetapi menggunakan lebih banyak bateri.

### Tugasan Pemindahan Fail

Memaparkan tugasan muat naik dan muat turun yang sedang aktif.

### Pemindahan Latar Belakang

Benarkan muat turun semasa aplikasi berada di latar belakang. Jika pemindahan latar belakang menggunakan banyak tenaga, iOS mungkin menangguhkan aplikasi.

### Simpan Fail yang Dimuat Turun Ke

Pilih direktori muat turun lalai, atau minta aplikasi bertanya setiap kali.

### Folder luar talian yang diselaraskan

Urus penyegerakan luar talian untuk folder yang dipilih. Untuk mengaktifkan penyegerakan luar talian, ketik butang tiga titik di sebelah folder dan pilih **Aktifkan mod luar talian**. Fail baru yang ditambah ke folder awan dimuat turun ke peranti anda secara automatik. Baca lebih lanjut tentang mod luar talian [di sini](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Selang penyegerakan folder luar talian

Pilih seberapa kerap folder luar talian disegerakkan. **Segera** mencetuskan penyegerakan setiap kali anda membuka aplikasi.

### Tunjukkan semua sambungan nama fail

Tunjukkan nama fail lengkap, termasuk sambungan, dalam pengurus fail.

### Edit Fail Dalam Talian

Lumpuhkan pengeditan fail dalam talian untuk beralih ke mod baca sahaja untuk perkhidmatan awan yang disambungkan dan mencegah pemadaman yang tidak disengajakan. Tindakan ini mengalih keluar operasi pengeditan fail dari antara muka pengguna.

### Apabila membuka fail luaran dalam aplikasi ini

Tentukan cara aplikasi mengendalikan fail yang diimport dari aplikasi lain.

### Storan lakaran kecil

Urus dan padam lakaran kecil fail yang dijana untuk membebaskan ruang storan.

### Fail sementara

Kosongkan folder cache aplikasi untuk mendapatkan semula ruang storan.

## Editor Tag Audio

Konfigurasikan editor tag audio terbina dalam — berguna untuk membetulkan isu artis / album / tahun / genre / karya sampul secara kelompok merentas fail awan dan tempatan.

### Penskalaan Sampul Album

Pilih kaedah penskalaan yang digunakan apabila sampul album disimpan ke dalam tag audio.

### Kemas Kini Fail Dalam Talian

Apabila diaktifkan, aplikasi secara automatik mengemas kini metadata fail pada pelayan awan selepas anda selesai mengeditnya.

### Edit fail dalam talian

Pilih sama ada aplikasi harus memadam salinan yang dimuat turun selepas selesai mengedit fail dalam talian pada pelayan awan: **Sentiasa padam fail yang dimuat turun** atau **Jangan padam fail yang dimuat turun**.

### Butang pada skrin utama

Pilih butang yang kelihatan pada skrin utama editor tag audio.

Untuk pengeditan kelompok yang lebih mendalam merentasi banyak fail sekaligus, pasang aplikasi teman kami **Evertag**.

## Widget

Aktifkan widget supaya aplikasi mengemas kini data widget semasa main balik. Kemas kini widget memerlukan tenaga tambahan, jadi togol dimatikan secara lalai — aktifkannya hanya jika anda benar-benar menggunakan widget pada Skrin Utama atau Skrin Kunci anda.

Anda boleh menambah widget Flacbox dengan menekan lama Skrin Utama atau Skrin Kunci anda, mengetik **+**, mencari **Flacbox** dan memilih saiz widget. Widget menunjukkan karya seni semasa, tajuk trek dan artis, dan ketik terus ke pemain skrin penuh. Widget juga berfungsi pada macOS dalam Pusat Pemberitahuan.

## CarPlay

Tukar tetapan CarPlay di sini. Menu ini juga tersedia dalam antara muka CarPlay supaya anda boleh melaraskan pengalaman semasa memandu.

### Isih

Konfigurasikan pilihan pengisihan untuk semua skrin CarPlay.

### Item setiap halaman

Pilih sama ada aplikasi menggunakan penomoran halaman pada skrin CarPlay. Penomoran halaman mengekalkan menu responsif pada pustaka yang besar.

### Skema Warna

Pilih skema warna untuk skrin utama CarPlay.

### Tunjukkan Imej

Lumpuhkan imej pada skrin CarPlay untuk mengoptimumkan kelajuan pemuatan dan mengurangkan penggunaan memori pada pustaka yang besar.

## Wi-Fi Drive

Aktifkan **Wi-Fi Drive** untuk memindahkan fail dari komputer ke peranti anda menggunakan pelayar web desktop, Finder atau File Explorer. Arahan terperinci tentang cara menggunakan Wi-Fi Drive tersedia [di sini](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalisasi

Sesuaikan antara muka pengguna mengikut keutamaan anda.

### Skema Warna

Pilih tema antara muka pengguna dan aktifkan mod gelap. Apabila **Automatik** dipilih, aplikasi mengikut tetapan penampilan seluruh peranti.

### Gaya Latar Belakang

Ubah suai gaya latar belakang aplikasi. Pada masa ini satu-satunya pilihan ialah **Sampul Album Kabur**, yang menggunakan karya seni trek yang sedang dimainkan sebagai latar belakang aplikasi yang kabur.

### Penampilan Item dalam Senarai

Laraskan cara item dipaparkan dalam senarai. Berguna pada skrin kecil — anda boleh membiarkan aplikasi melaraskan ketinggian baris secara automatik berdasarkan kandungan, atau menunjukkan ikon yang lebih kecil dalam sel senarai untuk memberi lebih banyak ruang kepada teks.

### Item setiap halaman

Secara lalai aplikasi menggunakan penomoran halaman untuk mempercepatkan pemuatan kandungan. Anda boleh melumpuhkan penomoran halaman untuk memuatkan semuanya sekaligus.

### Gaya Skrin Fail Tempatan

Tukar gaya pembentangan bahagian **Fail Tempatan**.

### Gaya skrin perpustakaan

Sesuaikan rupa skrin **Perpustakaan**. Pilihan ini terletak dalam **Tetapan → Perpustakaan → Personalisasi**.

### Gaya Skrin Pemain Audio

Konfigurasikan rupa skrin **Pemain Audio**. Pilihan ini terletak dalam **Tetapan → Pemain audio → Personalisasi**.

### Gaya Menu Konteks

Pilih gaya menu konteks yang ditunjukkan apabila anda mengetik butang **Lebih Banyak Tindakan**.

## Tetingkap

Konfigurasikan keutamaan berkaitan tetingkap.

### Tetingkap baharu

Buka tetingkap aplikasi tambahan untuk bekerja dalam beberapa paparan bersebelahan (tersedia pada peranti yang menyokong berbilang tetingkap).

### Halang kunci skrin

Pilih sama ada skrin harus kekal aktif semasa anda menggunakan aplikasi. Berguna semasa mengimbas pustaka yang besar atau melakukan kerja pengeditan tag yang berpanjangan.

## Kebolehaksesan

Aktifkan **Mod Teks** untuk menyembunyikan semua imej dalam antara muka pengguna. Mod Teks diaktifkan secara automatik apabila VoiceOver aktif dan juga berguna untuk persediaan yang sangat kecil atau teks sahaja.

## Bahasa

Tukar bahasa aplikasi dan gantikan lalai sistem. Perubahan digunakan selepas anda menutup sepenuhnya dan membuka semula Flacbox. Penyetempatan yang disokong pada masa ini termasuk: Afrikaans, Akan, Albania, Amharic, Arab, Armenia, Assam, Aymara, Azerbaijan, Bambara, Bangla, Basque, Belarus, Bosnia, Bulgaria, Burma, Catalan, Cebuano, Cina (Ringkas), Cina (Tradisional), Corsica, Croatia, Czech, Denmark, Dhivehi, Dogri, Belanda, Inggeris, Esperanto, Estonia, Ewe, Filipina, Finland, Perancis, Galicia, Ganda, Georgia, Jerman, Greek, Guarani, Gujarati, Kreol Haiti, Hausa, Hawaii, Ibrani, Hindi, Hmong, Hungary, Iceland, Igbo, Iloko, Indonesia, Ireland, Itali, Jepun, Jawa, Kannada, Kazakh, Khmer, Kinyarwanda, Korea, Krio, Kurdi, Kurdi Sorani, Kyrgyz, Laos, Latin, Latvia, Lingala, Lithuania, Luxembourg, Macedonia, Maithili, Malagasy, Melayu, Malayalam, Malta, Maori, Marathi, Mizo, Mongolia, Nepal, Sotho Utara, Bokmål Norway, Nyanja, Odia, Oromo, Pashto, Parsi, Poland, Portugis, Punjabi, Romania, Rusia, Samoa, Sanskrit, Gaelik Scotland, Serbia, Shona, Sindhi, Sinhala, Slovak, Slovenia, Somalia, Sotho Selatan, Sepanyol, Sunda, Swahili, Sweden, Tajik, Tamil, Tatar, Telugu, Thai, Tsonga, Turki, Turkmen, Ukraine, Urdu, Uyghur, Uzbek, Vietnam, Welsh, Xhosa, Yiddish, Yoruba, Zulu.

## Sandaran dan pemulihan

Gunakan ciri ini untuk menyandarkan semua data aplikasi anda atau memindahkannya ke peranti lain. Anda boleh memilih apa yang hendak disertakan:

- **Pangkalan Data** — semua trek anda dalam pustaka muzik, termasuk senarai main. Trek luar talian tidak disertakan untuk mengekalkan saiz fail sandaran yang boleh diurus.
- **Kulit album** — semua karya album yang dicache.
- **Tetapan** — semua tetapan aplikasi anda.

Ketik **Sandarkan Data Aplikasi** untuk memulakan sandaran. Data aplikasi ditulis ke satu fail yang boleh anda gunakan kemudian untuk memulihkan keadaan aplikasi pada peranti baru atau selepas memasang semula aplikasi.

Untuk memulihkan data aplikasi pada peranti baru, pindahkan fail sandaran ke peranti baru menggunakan perkhidmatan awan yang disambungkan atau iCloud dan buka ia pada peranti baru.

Arahan langkah demi langkah terperinci: [Cara Memindahkan Pustaka Muzik Anda Antara Peranti: Panduan Langkah demi Langkah](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Panduan pengguna

Akses panduan aplikasi untuk mendapatkan bantuan dan panduan tentang menggunakan aplikasi dengan berkesan.

## Soalan Lazim

Cari jawapan kepada soalan biasa dalam bahagian FAQ.

## Hantar Maklum Balas

Ada maklum balas atau perlukan bantuan? Hantar maklum balas anda terus kepada pasukan sokongan kami dari aplikasi.

## Kongsi Aplikasi Ini

Kongsi aplikasi dengan rakan-rakan anda untuk menyebarkan berita.

## Dapatkan lebih banyak aplikasi

Terokai aplikasi lain dari Everappz.

## Terma dan Syarat

Menggariskan terma dan syarat untuk menggunakan aplikasi. Sila baca sebelum menggunakan aplikasi.

## Dasar Privasi

Lawati halaman dasar privasi untuk memahami amalan pengendalian data kami. Sila baca sebelum menggunakan aplikasi.

## Analitik dan Pengumpulan Data

Semak perkhidmatan mana yang diaktifkan untuk analitik dan pengumpulan data dan nyahaktifkan mana-mana yang tidak anda mahukan.

## Notis Undang-Undang

Mengandungi maklumat tentang setiap pustaka yang digunakan dalam aplikasi bersama nombor versi aplikasi dan maklumat binaan.
