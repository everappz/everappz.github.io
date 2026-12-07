---
title: "Pengaturan"
date: 2020-02-01
description: "Jelajahi setiap pengaturan di Flacbox — dari preferensi pemutaran, mesin audio FFmpeg / sistem, output audio Hi-Res, penyesuaian equalizer, koreksi pitch, durasi IO buffer, sinkronisasi metadata, kontrol playlist, transfer file, widget Layar Beranda, Apple CarPlay, personalisasi UI, bahasa, kode sandi, cadangan & pemulihan, dan peningkatan Premium."
keywords: [
  "pengaturan Flacbox", "konfigurasi pemutar audio", "peningkatan premium Flacbox",
  "WiFi Drive", "sinkronisasi metadata", "equalizer", "kecepatan pemutaran",
  "duplikat playlist", "pengaturan manajer file", "sinkronisasi musik offline",
  "editor tag audio", "mode gelap", "pulihkan pembelian", "pengaturan cadangan",
  "pengaturan widget Flacbox", "pengaturan CarPlay Flacbox",
  "pengaturan FFmpeg Flacbox", "pengaturan sample rate Flacbox",
  "pengaturan koreksi pitch Flacbox", "IO buffer Flacbox",
  "kode sandi Flacbox", "bahasa Flacbox", "personalisasi Flacbox",
  "analitik Flacbox"
]
tags: ["panduan", "flacbox", "pengaturan"]
readingTime: 16
---


Layar Pengaturan adalah pusat kendali Flacbox. Dari sini Anda dapat meningkatkan ke Premium, memilih mesin pemutaran (Standar, Universal, atau Efek Suara), mengelola perpustakaan musik, menyiapkan pengelola file, menyesuaikan editor tag audio, mengaktifkan widget Layar Utama dan Apple CarPlay, mencadangkan data Anda, serta mengakses bantuan dan informasi hukum. Bagian-bagian dikelompokkan di bawah judul: Pembelian & pembaruan, Preferensi aplikasi, Bantuan, Umpan Balik & Lainnya, dan Hukum & privasi.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Layar Utama Pengaturan Flacbox" image="/docs/guide/flacbox/img/settings-main.webp" >}}
{{< /cards >}}

## Tingkatkan ke Premium

Tingkatkan aplikasi ke versi Premium untuk menghapus semua batasan. Versi gratis aplikasi menawarkan pembelian dalam aplikasi seumur hidup satu kali dan dua opsi berlangganan (1 bulan dan 1 tahun) untuk menghapus semua batasan dan meningkatkan ke Premium.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Tingkatkan ke Premium" image="/docs/guide/flacbox/img/upgrade-to-premium.webp" >}}
{{< /cards >}}

**Berbagi Keluarga** diaktifkan untuk semua pembelian dan paket, sehingga Anda dapat berbagi versi Premium dengan hingga lima anggota keluarga tanpa biaya tambahan.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Pilih Paket Premium" image="/docs/guide/flacbox/img/select-premium-plan.webp" >}}
{{< /cards >}}

Anda dapat membaca lebih lanjut tentang pembelian dan versi Premium di sini: [Apa perbedaan antara Flacbox dan Flacbox Premium](/docs/faq/flacbox/what-is-the-difference-between-flacbox-and-flacbox-premium/).

## Berbagi Pembelian antara iOS dan Mac

Pembelian seumur hidup dan langganan dibagikan antara iOS dan Mac, menggunakan iCloud untuk menyinkronkan informasi ini. Jika Anda memiliki versi Premium di perangkat iOS, pastikan Anda telah menginstal versi terbaru dan iCloud diaktifkan. Jalankan aplikasi di iOS dan tunggu satu menit agar informasi pembelian Anda diunggah ke iCloud.

Anda juga dapat mencoba mengetuk tombol Pulihkan pembelian di pengaturan aplikasi. Setelah itu, instal versi aplikasi terbaru dari App Store di Mac Anda dan jalankan aplikasi. Pastikan Anda terhubung ke internet dan menggunakan akun iCloud dan App Store yang sama di Mac seperti yang Anda gunakan di iOS. Tunggu satu menit hingga aplikasi mengunduh informasi pembelian dari iCloud. Versi Premium akan aktif di Mac Anda secara otomatis.

## Pulihkan Pembelian di Perangkat Baru

Untuk memulihkan pembelian Anda di perangkat baru, gunakan menu Pembelian → Pulihkan pembelian. Anda akan melihat daftar pembelian Anda. Jika Anda tidak melihat semuanya, pastikan perangkat terhubung ke Apple ID yang sama yang digunakan untuk melakukan pembelian, dan pastikan iCloud diaktifkan.

## Pembelian

Anda dapat memulihkan pembelian sebelumnya dari menu ini. Jika Anda mengalami kesalahan aktivasi, coba aktifkan opsi Pulihkan pembelian saat aplikasi diluncurkan.

## Pembaruan Perangkat Lunak

Ketuk Pembaruan Perangkat Lunak untuk memeriksa apakah versi Flacbox yang lebih baru tersedia. Aplikasi akan membandingkan versi yang terinstal dengan versi terbaru di App Store dan memberi tahu Anda jika pembaruan disarankan.

## Yang Baru

Menu ini tersedia setelah versi baru dirilis. Menu ini menampilkan ringkasan perubahan dan fitur baru dalam pembaruan terbaru.

## Pemutar Audio

Bagian ini mengonfigurasi pemutar audio dan mesin audio yang mendasarinya, termasuk pilihan mesin pemutaran dan opsi keluaran audio Hi-Res.

### Umum

Pengaturan ini mencakup aspek dasar pemutar audio: antrean pemutaran, keluaran audio, serta penyimpanan antrean pemutaran dan posisi pemutaran.

- **Ulangi** — pilih bagaimana pemutar audio berperilaku ketika trek selesai:
  - **Semua** — memutar ulang semua trek dalam antrean Anda.
  - **Satu** — hanya mengulangi trek saat ini.
  - **Hentikan** — menjeda pemutaran ketika trek saat ini berakhir.
  - **Dinonaktifkan** — membiarkan antrean Anda diputar sampai habis tanpa pengulangan.
- **Acak** — mengacak urutan trek dalam antrean Anda. Anda dapat mengaturnya ke **Dinonaktifkan** atau **Diaktifkan**.
- **Mesin pemutaran** — pilih mesin audio yang digunakan untuk pemutaran:
  - **Standar** — menggunakan dekoder sistem bawaan (AVPlayer) dengan akselerasi perangkat keras dan penggunaan baterai yang lebih rendah. Koreksi nada dan laju sampel keluaran audio tidak tersedia.
  - **Universal** — menggunakan FFmpeg untuk semua file audio, dengan dukungan berbagai format, koreksi nada, dan laju sampel keluaran audio.
  - **Efek Suara** — menggunakan mesin BASS™, menambahkan efek audio dan pemrosesan sinyal digital di samping koreksi nada dan laju sampel keluaran audio.
- **Laju sampel keluaran audio** — sesuaikan laju sampel keluaran audio untuk mengoptimalkan kualitas suara, sangat berguna dengan DAC eksternal. Nilai yang tersedia: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz,** dan **384 kHz**.
- **Jumlah saluran keluaran audio** — untuk sistem audio multisaluran dengan DAC eksternal, tentukan jumlah saluran: Mono, Stereo, Center / Left / Right, Center / Left / Right / Surround, ITU BS.775-1, 5.1 Surround, dan SDDS.
- **Durasi IO Buffer Keluaran Audio yang Disukai** — konfigurasikan durasi buffer input / output. Nilai tipikal untuk meminimalkan latensi saat memutar audio resolusi tinggi adalah sekitar **5 milidetik (0,005 detik)**. Uji berbagai durasi di perangkat target Anda untuk menemukan keseimbangan terbaik antara latensi rendah dan pemutaran tanpa gangguan.
- **Mode keluaran audio (hanya iOS)** — konfigurasikan keluaran audio campuran agar audio dari Flacbox berbaur dengan aplikasi lain. Petunjuk terperinci tersedia [di sini](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Simpan posisi pemutaran** — menyimpan dan memulihkan posisi pemutaran lagu di perpustakaan musik Anda.
- **Simpan antrean pemutaran** — menyimpan antrean pemutaran sebelum Anda menutup aplikasi. Ketuk tombol putar untuk memulihkan antrean pemutaran terakhir yang tersimpan dan melanjutkan dari titik terakhir.

Setelah Anda mengaktifkan **Simpan posisi pemutaran** dan **Simpan antrean pemutaran**, buka folder, album, artis, atau genre mana pun dan Anda akan melihat tombol **Lanjutkan pemutaran** di bagian atas layar.

### Personalisasi

Personalisasi memungkinkan Anda menyesuaikan tampilan layar pemutar audio, mengubah kontrol yang tersedia di layar utama, layar kunci, dan bilah status, serta mengonfigurasi kontrol lewati waktu.

- **Gaya layar pemutar audio** — konfigurasikan penempatan elemen pada layar pemutar audio.
- **Gaya Gulir Sampul Album** — konfigurasikan gaya gulir yang disukai untuk sampul album.
- **Elemen Tambahan** — aktifkan elemen ekstra pada layar pemutar audio. Info Format Audio menampilkan info audio trek yang sedang diputar di atas sampul; Penggeser Volume Audio menampilkan penggeser keluaran audio di bawah kontrol pemutaran.
- **Tindakan pada layar utama** — konfigurasikan tombol mana yang terlihat di layar utama pemutar audio secara default: Mode Ulangi dan Acak, Trek berikutnya, Trek sebelumnya, Lewati waktu ke belakang, Lewati waktu ke depan, Pengatur waktu tidur, Google Chromecast, AirPlay dan Bluetooth, Ekualiser audio, Cari, Penanda, Lirik, Kecepatan, Tambah Penanda, Tambahkan ke favorit, dan lainnya.
- **Kontrol pemutaran di layar kunci** — pilih kontrol mana yang muncul di layar kunci. Nilai yang mungkin: Lewati waktu ke belakang, Lewati waktu ke depan, Tambah Penanda, Tambahkan ke favorit.
- **Lewati waktu ke depan** dan **Lewati waktu ke belakang** — pilih interval waktu untuk masing-masing tombol lewati waktu.

### Pemuatan file

Untuk pemuatan file, Anda dapat mengubah jenis jaringan yang digunakan untuk memuat lagu. Opsi yang tersedia: **Wi-Fi**, **Wi-Fi & Data Seluler**.

- **Waktu pemuatan awal** — atur interval waktu buffering. Tingkatkan nilai ini jika koneksi jaringan Anda buruk.
- **Gunakan URL Langsung** — jika diaktifkan, URL langsung digunakan untuk memuat lagu bila server mendukungnya. Ini dapat mempercepat pemuatan lagu, tetapi dapat memengaruhi stabilitas pemutaran.

### Ekualiser audio

Konfigurasikan ekualiser audio 10-band, preset, dan preamplifier. Anda dapat membaca lebih lanjut tentang cara mengonfigurasi ekualiser audio [di sini](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Kecepatan Pemutaran

Sesuaikan kecepatan pemutaran pemutar audio dari **0,02× hingga 3,00×**. Ketuk ikon konfigurasi di pojok kanan atas untuk beralih ke **mode presisi** untuk penyesuaian yang lebih halus.

### Koreksi nada

Ubah pengaturan koreksi nada menggunakan nilai yang telah ditentukan, atau beralih ke **mode presisi** dengan mengetuk tombol di pojok kanan atas. Koreksi nada tersedia dengan mesin pemutaran Universal dan Efek Suara, dengan rentang dari **-1000 hingga +1000**.

### Cache pemutaran

Lagu dalam antrean pemutar audio diunduh secara otomatis untuk memastikan pemutaran yang lancar. Jika Anda mengunduh file audio secara manual, Anda dapat menonaktifkan opsi ini untuk menghindari duplikat. Anda juga dapat mengonfigurasi ukuran cache pemutar audio di sini.

### Pengatur waktu tidur

Aktifkan pengatur waktu untuk menghentikan pemutaran secara otomatis setelah periode tertentu. Ketuk ikon konfigurasi di pojok kanan atas untuk **mode presisi** dengan ketelitian per menit.

## Perpustakaan

Pengaturan perpustakaan musik Anda (sinkronisasi otomatis, pembacaan metadata, pemuatan sampul album, daftar putar, terbaru, dan favorit) ada di sini.

### Pemindaian metadata

Saat Anda menambahkan trek ke perpustakaan, **pembaca metadata** mulai bekerja. Proses latar belakang ini membaca semua metadata dari trek Anda dan mengaturnya berdasarkan Artis, Album, Genre, dan Komposer. Anda dapat menyesuaikan kecepatan pembacaan metadata untuk memuat data lebih cepat (dengan konsumsi baterai yang lebih besar). Anda juga dapat menonaktifkan pembaca metadata dan menampilkan nama file sebagai ganti informasi tag.

Pembaca metadata **hanya memperbarui metadata di perpustakaan musik Anda** dan tidak mengubah file yang tersimpan di akun cloud atau penyimpanan lokal Anda. Untuk mengedit metadata di dalam file audio itu sendiri, gunakan **editor tag** bawaan melalui tindakan yang sesuai di menu opsi.

Saat **Pemindaian latar belakang** aktif, pembaca terus bekerja dalam mode latar belakang. Jika aplikasi menggunakan terlalu banyak energi selama pemutaran audio, iOS dapat menangguhkannya.

Jika Anda memiliki koleksi musik yang besar, lakukan sinkronisasi metadata di versi desktop aplikasi dan transfer perpustakaan musik yang telah disinkronkan ke iOS menggunakan **Cadangkan dan pulihkan**.

Saat **Normalisasi pengodean metadata** diaktifkan, aplikasi secara otomatis menormalkan pengodean metadata untuk semua lagu. Ini memperbaiki pengodean tag yang rusak (misalnya setelah mengedit file di PC Windows) dan mencegah munculnya karakter yang salah dalam informasi trek.

**Muat ulang metadata** menandai setiap file di perpustakaan musik Anda sebagai file dengan metadata yang hilang, sehingga pembaca metadata memperbarui setiap catatan.

**Mulai pemindaian metadata** menjalankan pembaca metadata secara manual. Kemajuannya ditampilkan di bawah tindakan tersebut.

### Pemindaian penyimpanan cloud

Sinkronisasi musik online otomatis menambahkan trek dari layanan cloud yang terhubung ke perpustakaan musik secara otomatis. Untuk mengaktifkannya, buka **Pengaturan → Perpustakaan → Pemindaian penyimpanan cloud** dan pilih **Folder cloud**.

Dengan opsi ini diaktifkan, aplikasi memindai folder yang dipilih, mengenali file audio yang didukung, dan menambahkannya ke perpustakaan Anda. Mulai atau hentikan pemindaian dengan tindakan **Mulai pemindaian** / **Hentikan pemindaian**.

Sinkronisasi online hanya berjalan saat aplikasi berada di latar depan, sehingga sinkronisasi perpustakaan yang besar dapat memakan waktu. Untuk mempercepatnya, biarkan Flacbox tetap terbuka, sambungkan perangkat Anda ke sumber daya listrik, dan aktifkan **Pengaturan → Jendela → Cegah kunci layar**.

Sebagai alternatif, lakukan sinkronisasi online di versi desktop aplikasi dan transfer hasilnya ke iOS menggunakan **Cadangkan dan pulihkan**.

Anda juga dapat memilih seberapa sering pemindaian berjalan dengan **Interval pemindaian**. Mengatur interval ke **Segera** memicu sinkronisasi setiap kali Anda membuka aplikasi.

### Pemindaian penyimpanan lokal

Konfigurasikan pemindaian penyimpanan lokal dan sinkronisasi musik offline.

#### Folder offline yang disinkronkan

Saat Anda menandai folder online di server cloud Anda sebagai tersedia offline (menggunakan **Aktifkan mode offline** di menu **Tindakan lainnya**), folder tersebut muncul di sini. Konten folder diunduh ke **File lokal → Folder offline**. Saat folder online berubah (file ditambahkan, dihapus, atau diperbarui), aplikasi memeriksa perubahan tersebut dan memperbarui salinan lokal di perangkat Anda. Daftar folder offline terletak di **Pengaturan → Pengelola file → Folder offline yang disinkronkan**.

Di layar ini Anda dapat memulai sinkronisasi folder offline secara manual, menampilkan folder offline di folder induknya, dan menonaktifkan mode offline untuk folder tersebut. Menonaktifkan mode offline akan menghapus semua salinan lokal file dari perangkat Anda.

#### Interval waktu

Pilih seberapa sering aplikasi memeriksa perubahan pada folder offline. Opsi ini terletak di **Pengaturan → Pengelola file → Interval sinkronisasi folder offline**.

#### Pemindaian folder lokal

Ketuk **Mulai pemindaian** untuk memindai semua folder lokal di direktori **Dokumen** aplikasi untuk mencari file audio yang didukung. File yang ditemukan ditambahkan ke perpustakaan musik secara otomatis. File yang berada di perangkat Anda tetapi di luar direktori Dokumen aplikasi harus ditambahkan ke perpustakaan musik secara manual, karena aplikasi tidak dapat mengaksesnya akibat batasan keamanan iOS / macOS.

**Penting:** Sebaiknya jalankan sinkronisasi musik offline secara berkala agar perpustakaan musik Anda selalu diperbarui dengan file lokal Anda.

### Personalisasi

Konfigurasikan gaya layar perpustakaan musik. Dua opsi tersedia: **Menu biasa** dan **Menu tab**. Anda juga dapat mengaktifkan atau menonaktifkan sampul album di layar detail album.

### Sampul album

Konfigurasikan cara aplikasi memuat dan menyimpan sampul album.

- **Jenis jaringan** — pilih **Wi-Fi** atau **Wi-Fi & Data Seluler** untuk mengunduh sampul.
- **Muat sampul album untuk file online** — jika diaktifkan, sampul album yang disematkan dimuat untuk file yang tersimpan di penyimpanan cloud. Ini dapat menggunakan data jaringan tambahan.
- **Cari di Folder** — jika diaktifkan dan trek tidak memiliki sampul yang disematkan, aplikasi mencari gambar JPEG atau PNG di folder yang sama dan menggunakannya sebagai sampul album.
- **Kualitas** — pilih kualitas sampul album yang disimpan di perangkat Anda.
- **Tampilkan di folder** — buka folder tempat sampul album di-cache.
- **Hapus semua** — hapus sampul album yang di-cache untuk mengosongkan penyimpanan dan memaksa aplikasi memuatnya kembali saat diperlukan.

### Daftar Putar

Aktifkan opsi untuk menambahkan lagu yang sama ke daftar putar dua kali. Secara default, opsi ini dinonaktifkan.

### Terbaru

Kelola daftar lagu yang baru diputar.

- **Hapus Daftar** — hapus seluruh daftar lagu yang baru diputar.
- **Jumlah item dalam daftar** — atur jumlah item yang muncul dalam daftar.
- **Ekspor daftar** — ekspor daftar lagu yang baru diputar sebagai M3U, CSV, atau TXT. Petunjuk terperinci tersedia [di sini](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favorit

Kelola daftar lagu favorit Anda.

- **Pengeditan simultan** — jika diaktifkan, menambahkan lagu ke favorit akan menambahkannya di perpustakaan musik dan bagian file secara bersamaan.
- **Hapus Daftar** — hapus seluruh daftar lagu favorit.
- **Ekspor daftar** — seperti Terbaru, ekspor favorit sebagai M3U, CSV, atau TXT.

### Hapus perpustakaan

Hapus basis data perpustakaan musik. File musik Anda di penyimpanan tidak tersentuh.

## Kode Sandi

Aktifkan layar kode sandi untuk melindungi data aplikasi Anda dengan kode sandi numerik 4 digit. Jika diaktifkan, Anda akan diminta memasukkan kode sandi setiap kali aplikasi diluncurkan. Kombinasikan dengan Face ID / Touch ID iOS di perangkat untuk perlindungan tambahan.

## Pengelola file

Bagian Pengelola file mengontrol cara file ditransfer, disimpan, dan dipratinjau.

### Jenis jaringan untuk transfer file

Pilih preferensi jaringan untuk mengunduh file ke perangkat Anda.

### Batas transfer file paralel

Atur jumlah thread unduhan paralel. Angka yang lebih tinggi mempercepat unduhan, tetapi menggunakan lebih banyak baterai.

### Tugas transfer file

Menampilkan tugas unggahan dan unduhan yang sedang aktif.

### Transfer Latar Belakang

Izinkan unduhan saat aplikasi berada di latar belakang. Jika transfer latar belakang menghabiskan banyak energi, iOS dapat menangguhkan aplikasi.

### Simpan File yang Diunduh Ke

Pilih direktori unduhan default, atau biarkan aplikasi menanyakan setiap kali.

### Folder offline yang disinkronkan

Kelola sinkronisasi offline untuk folder yang dipilih. Untuk mengaktifkan sinkronisasi offline, ketuk tombol tiga titik di samping folder dan pilih **Aktifkan mode offline**. File baru yang ditambahkan ke folder cloud akan diunduh ke perangkat Anda secara otomatis. Baca lebih lanjut tentang mode offline [di sini](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Interval sinkronisasi folder offline

Pilih seberapa sering folder offline disinkronkan. **Segera** memicu sinkronisasi setiap kali Anda membuka aplikasi.

### Tampilkan semua ekstensi nama file

Tampilkan nama file lengkap, termasuk ekstensinya, di pengelola file.

### Edit file online

Nonaktifkan pengeditan file online untuk beralih ke mode hanya-baca bagi layanan cloud yang terhubung dan mencegah penghapusan yang tidak disengaja. Tindakan ini menghapus operasi pengeditan file dari antarmuka pengguna.

### Saat membuka file eksternal di aplikasi ini

Tentukan cara aplikasi menangani file yang diimpor dari aplikasi lain.

### Penyimpanan thumbnail

Kelola dan hapus thumbnail file yang dihasilkan untuk mengosongkan ruang penyimpanan.

### File sementara

Bersihkan folder cache aplikasi untuk mendapatkan kembali ruang penyimpanan.

## Editor tag audio

Konfigurasikan editor tag audio bawaan, yang berguna untuk memperbaiki masalah artis / album / tahun / genre / sampul secara massal di file cloud maupun lokal.

### Penskalaan Sampul Album

Pilih metode penskalaan yang digunakan saat sampul album disimpan ke dalam tag audio.

### Perbarui file online

Jika diaktifkan, aplikasi secara otomatis memperbarui metadata file di server cloud setelah Anda selesai mengeditnya.

### Edit file online

Pilih apakah aplikasi harus menghapus salinan yang diunduh setelah selesai mengedit file online di server cloud: **Selalu hapus file yang diunduh** atau **Jangan hapus file yang diunduh**.

### Tombol di layar utama

Pilih tombol mana yang terlihat di layar utama editor tag audio.

Untuk pengeditan massal yang lebih mendalam pada banyak file sekaligus, instal aplikasi pendamping kami, **Evertag**.

## Widget

Aktifkan widget agar aplikasi memperbarui data widget selama pemutaran. Pembaruan widget memerlukan energi tambahan, sehingga opsi ini nonaktif secara default. Aktifkan hanya jika Anda benar-benar menggunakan widget di Layar Utama atau Layar Kunci.

Anda dapat menambahkan widget Flacbox dengan menekan lama Layar Utama atau Layar Kunci, mengetuk **+**, mencari **Flacbox**, dan memilih ukuran widget. Widget menampilkan sampul, judul trek, dan artis saat ini, dan ketukan pada widget langsung membuka pemutar layar penuh. Widget juga berfungsi di macOS pada Pusat Pemberitahuan.

## CarPlay

Ubah pengaturan CarPlay di sini. Menu ini juga tersedia di dalam antarmuka CarPlay sehingga Anda dapat menyesuaikan pengalaman saat berkendara.

### Urutkan

Konfigurasikan opsi pengurutan untuk semua layar CarPlay.

### Item per halaman

Pilih apakah aplikasi menggunakan penomoran halaman pada layar CarPlay. Penomoran halaman menjaga menu tetap responsif pada perpustakaan yang besar.

### Skema Warna

Pilih skema warna untuk layar beranda CarPlay.

### Tampilkan Gambar

Nonaktifkan gambar pada layar CarPlay untuk mengoptimalkan kecepatan pemuatan dan mengurangi penggunaan memori pada perpustakaan yang besar.

## Wi-Fi Drive

Aktifkan **Wi-Fi Drive** untuk mentransfer file dari komputer ke perangkat Anda menggunakan browser web desktop, Finder, atau File Explorer. Petunjuk terperinci tentang cara menggunakan Wi-Fi Drive tersedia [di sini](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalisasi

Sesuaikan antarmuka pengguna sesuai preferensi Anda.

### Skema Warna

Pilih tema antarmuka pengguna dan aktifkan mode gelap. Jika **Otomatis** dipilih, aplikasi mengikuti pengaturan tampilan perangkat.

### Gaya latar belakang

Ubah gaya latar belakang aplikasi. Saat ini satu-satunya opsi adalah **Sampul Album Buram**, yang menggunakan sampul trek yang sedang diputar sebagai latar belakang aplikasi yang diburamkan.

### Tampilan item dalam daftar

Sesuaikan cara item ditampilkan dalam daftar. Berguna pada layar kecil: Anda dapat membiarkan aplikasi menyesuaikan tinggi baris secara otomatis berdasarkan konten, atau menampilkan ikon yang lebih kecil di sel daftar agar teks mendapat lebih banyak ruang.

### Item per halaman

Secara default aplikasi menggunakan penomoran halaman untuk mempercepat pemuatan konten. Anda dapat menonaktifkan penomoran halaman untuk memuat semuanya sekaligus.

### Gaya Layar File Lokal

Ubah gaya presentasi bagian **File lokal**.

### Gaya layar perpustakaan

Sesuaikan tampilan layar **Perpustakaan**. Opsi ini terletak di **Pengaturan → Perpustakaan → Personalisasi**.

### Gaya layar pemutar audio

Konfigurasikan tampilan layar **Pemutar audio**. Opsi ini terletak di **Pengaturan → Pemutar audio → Personalisasi**.

### Gaya Menu Konteks

Pilih gaya menu konteks yang ditampilkan saat Anda mengetuk tombol **Tindakan lainnya**.

## Jendela

Konfigurasikan preferensi terkait jendela.

### Jendela baru

Buka jendela aplikasi tambahan untuk bekerja dengan beberapa tampilan secara berdampingan (tersedia di perangkat yang mendukung banyak jendela).

### Cegah kunci layar

Pilih apakah layar harus tetap aktif saat Anda menggunakan aplikasi. Berguna saat memindai perpustakaan yang besar atau saat mengedit tag dalam waktu lama.

## Aksesibilitas

Aktifkan **Mode teks** untuk menyembunyikan semua gambar di antarmuka pengguna. Mode teks diaktifkan secara otomatis saat VoiceOver aktif dan juga berguna untuk layar yang sangat kecil atau penggunaan khusus teks.

## Bahasa

Ubah bahasa aplikasi dan ganti bahasa default sistem. Perubahan berlaku setelah Anda benar-benar keluar dan membuka kembali Flacbox. Lokalisasi yang saat ini didukung meliputi: Afrikaans, Akan, Albania, Amhara, Arab, Armenia, Assam, Aymara, Azerbaijan, Bambara, Bangla, Basque, Belarus, Bosnia, Bulgaria, Burma, Katalan, Cebuano, Tionghoa (Sederhana), Tionghoa (Tradisional), Korsika, Kroasia, Ceko, Denmark, Dhivehi, Dogri, Belanda, Inggris, Esperanto, Estonia, Ewe, Filipino, Finlandia, Prancis, Galisia, Ganda, Georgia, Jerman, Yunani, Guarani, Gujarati, Kreol Haiti, Hausa, Hawaii, Ibrani, Hindi, Hmong, Hungaria, Islandia, Igbo, Iloko, Indonesia, Irlandia, Italia, Jepang, Jawa, Kannada, Kazakh, Khmer, Kinyarwanda, Korea, Krio, Kurdi, Kurdi Sorani, Kirgiz, Lao, Latin, Latvia, Lingala, Lituania, Luksemburg, Makedonia, Maithili, Malagasi, Melayu, Malayalam, Malta, Māori, Marathi, Mizo, Mongolia, Nepali, Sotho Utara, Norwegia Bokmål, Nyanja, Odia, Oromo, Pashto, Persia, Polandia, Portugis, Punjabi, Rumania, Rusia, Samoa, Sanskerta, Gaelik Skotlandia, Serbia, Shona, Sindhi, Sinhala, Slovakia, Slovenia, Somalia, Sotho Selatan, Spanyol, Sunda, Swahili, Swedia, Tajik, Tamil, Tatar, Telugu, Thai, Tsonga, Turki, Turkmen, Ukraina, Urdu, Uyghur, Uzbek, Vietnam, Wales, Xhosa, Yiddish, Yoruba, Zulu.

## Cadangkan dan pulihkan

Gunakan fitur ini untuk mencadangkan semua data aplikasi Anda atau memindahkannya ke perangkat lain. Anda dapat memilih apa yang akan disertakan:

- **Basis Data** — semua trek di perpustakaan musik Anda, termasuk daftar putar. Trek offline tidak disertakan agar ukuran file cadangan tetap wajar.
- **Sampul album** — semua sampul album yang di-cache.
- **Pengaturan** — semua pengaturan aplikasi Anda.

Ketuk **Cadangkan Data Aplikasi** untuk memulai pencadangan. Data aplikasi ditulis ke satu file yang nantinya dapat Anda gunakan untuk memulihkan keadaan aplikasi di perangkat baru atau setelah menginstal ulang aplikasi.

Untuk memulihkan data aplikasi di perangkat baru, pindahkan file cadangan ke perangkat baru menggunakan layanan cloud yang terhubung atau iCloud, lalu buka file tersebut di perangkat baru.

Petunjuk langkah demi langkah terperinci: [Cara Mentransfer Perpustakaan Musik Anda Antar Perangkat: Panduan Langkah demi Langkah](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Panduan pengguna

Akses panduan aplikasi untuk mendapatkan bantuan dan petunjuk menggunakan aplikasi secara efektif.

## Pertanyaan yang Sering Diajukan

Temukan jawaban atas pertanyaan umum di bagian FAQ.

## Kirim Umpan Balik

Punya umpan balik atau butuh bantuan? Kirim umpan balik Anda ke tim dukungan kami langsung dari aplikasi.

## Bagikan aplikasi ini

Bagikan aplikasi dengan teman-teman Anda untuk menyebarkan informasinya.

## Dapatkan lebih banyak aplikasi

Jelajahi aplikasi lain dari Everappz.

## Syarat dan Ketentuan

Menguraikan syarat dan ketentuan penggunaan aplikasi. Harap baca sebelum menggunakan aplikasi.

## Kebijakan Privasi

Kunjungi halaman kebijakan privasi untuk memahami praktik penanganan data kami. Harap baca sebelum menggunakan aplikasi.

## Analitik dan pengumpulan data

Periksa layanan mana yang diaktifkan untuk analitik dan pengumpulan data, lalu nonaktifkan yang tidak Anda inginkan.

## Pemberitahuan Hukum

Berisi informasi tentang setiap pustaka yang digunakan dalam aplikasi beserta nomor versi aplikasi dan informasi build.
