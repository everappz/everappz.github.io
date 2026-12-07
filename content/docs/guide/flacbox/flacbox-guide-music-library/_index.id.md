---
title: "Perpustakaan Musik"
date: 2020-02-01
description: "Pelajari cara membangun, mengatur, dan menyinkronkan perpustakaan musik di Flacbox di iPhone, iPad, dan Mac. Tambahkan trek secara manual atau sinkronkan dari layanan cloud, kelola metadata, sampul album, daftar putar, favorit, terbaru, dan bookmark. Termasuk dukungan audio Hi-Res, editor tag MusicBrainz, sinkronisasi online dan offline, dan opsi personalisasi."
keywords: [
  "perpustakaan musik Flacbox", "sinkronkan musik dari cloud", "atur metadata musik",
  "edit tag audio Flacbox", "sinkronisasi musik offline", "impor musik lokal",
  "manajemen playlist Flacbox", "pencarian artwork album Flacbox",
  "metadata musik iPhone", "panduan aplikasi Flacbox",
  "Flacbox MusicBrainz", "normalisasi tag Flacbox",
  "perpustakaan musik hi-res Flacbox", "perpustakaan FFmpeg Flacbox",
  "album solo Flacbox", "tampilan komposer Flacbox"
]
tags: ["musik", "panduan", "flacbox", "perpustakaan"]
readingTime: 11
---


Mengelola perpustakaan musik sangat mudah dengan Flacbox, di mana Anda dapat mengatur semua trek — FLAC lokal, ALAC, DSD, MP3, M4A, OGG, WMA, APE, dan puluhan format lainnya — ke dalam satu koleksi yang dapat dicari. Anda memiliki dua opsi untuk membangun perpustakaan musik: penambahan manual (Anda memilih persis apa yang ditambahkan) atau sinkronisasi otomatis (Flacbox memindai folder cloud yang ditentukan dan menambahkan file baru secara otomatis saat muncul).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Tampilan Album Perpustakaan Musik Flacbox" image="/docs/guide/flacbox/img/media-library-albums.webp" >}}
{{< /cards >}}

## Penambahan Manual

Untuk menambahkan trek secara manual, ketuk ikon **Tambahkan musik** di sudut kiri atas dan pilih folder atau file dari layanan penyimpanan cloud yang terhubung atau file yang ada di perangkat Anda. Saat Anda menambahkan trek ke perpustakaan, hanya tautan ke trek tersebut yang dibuat, sementara file sebenarnya tetap di lokasi aslinya untuk menghemat ruang disk yang berharga. Jika Anda ingin trek tersedia secara offline, Anda dapat menggunakan tindakan Unduh dari menu opsi atau mengaktifkan Mode offline untuk daftar putar dan koleksi trek.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Tambahkan Lagu ke Perpustakaan Musik" image="/docs/guide/flacbox/img/library-add-songs.webp" >}}
{{< /cards >}}

Anda juga dapat menyeret dan melepas file ke perpustakaan di versi Mac, atau menggunakan **Buka file...** / **Buka folder...** dari pemilih file sistem di iPhone dan iPad.

## Lanjutkan Pemutaran

Pulihkan antrean pemutar audio dari posisi yang terakhir disimpan jika fitur ini diaktifkan di pengaturan aplikasi. Aktifkan **Simpan antrean pemutaran** dan **Simpan posisi pemutaran** di Pengaturan → Pemutar audio → Umum untuk pengalaman terbaik. Setelah diaktifkan, tombol **Lanjutkan pemutaran** muncul di bagian atas setiap layar folder, album, artis, genre, dan daftar putar. Ketuk tombol tersebut untuk langsung kembali ke trek dan posisi persis tempat Anda terakhir berhenti.

## Lokasi

Semua trek di perpustakaan Anda dikelompokkan dengan cermat berdasarkan jenis sumber dan tag musik. Anda dapat menyaring lagu berdasarkan lokasi menggunakan tombol **Tindakan lainnya** di sudut kanan atas dan memilih **Saring**.

### File online

Bagian ini menampilkan musik dari layanan penyimpanan cloud yang terhubung. Trek di sini di-streaming sesuai permintaan; tidak ada yang menggunakan penyimpanan lokal sampai Anda secara eksplisit mengunduhnya atau mengaktifkan mode offline.

### File dalam aplikasi ini

Di sini Anda dapat menemukan musik yang tersedia untuk pemutaran offline, yang bersumber dari file lokal Anda. Ini mencakup file di direktori Dokumen aplikasi, yaitu apa pun yang Anda unduh, transfer melalui Wi-Fi Drive, atau impor melalui Berbagi File di Finder.

### File di iPhone / iPad / Mac Ini

Kategori ini mencakup musik yang diimpor ke aplikasi dari perangkat Anda, yang ditambahkan melalui dialog sistem **Buka file...**. File asli tetap berada di lokasi aslinya; Flacbox hanya menyimpan tautan ke file tersebut.

## Kategori

Saat Anda menambahkan trek ke perpustakaan musik, aplikasi secara otomatis membaca tag audionya dan mengaturnya ke dalam kategori seperti Lagu, Lagu yang belum diputar, Album, Artis album, Artis, Genre, dan Komposer.

## Pengelompokan Tag

Kategori ini membantu Anda mengatur trek berdasarkan tag musik. Saat Anda menambahkan trek ke perpustakaan musik, aplikasi membaca metadatanya dan mengelompokkannya berdasarkan kategori ini. Jika Anda tidak melihat semua album, pastikan aplikasi telah memindai setiap trek. Anda dapat memeriksa kemajuan pemindaian di Pengaturan → Perpustakaan → Pemindaian metadata → File diproses di perpustakaan. Untuk file lokal, Anda juga dapat memindai ulang folder offline di Pengaturan → Perpustakaan → Pemindaian penyimpanan lokal → Pemindaian folder lokal → Mulai pemindaian. Setelah pembaca metadata menyelesaikan semua operasi, Anda akan melihat kategori berikut di perpustakaan musik Anda:

- **Lagu** — semua lagu dikelompokkan berdasarkan tag TRACK_TITLE. Anda dapat memeriksa urutan pengurutan menggunakan menu Tindakan lainnya di sudut kanan atas.
- **Lagu yang belum diputar** — semua lagu yang belum pernah diputar.
- **Album** — lagu dikelompokkan berdasarkan tag ALBUM_NAME, dengan mengabaikan tag artis, artis album, dan komposer. Jika Anda memiliki beberapa album dengan nama yang sama tetapi artis yang berbeda, pertimbangkan untuk menggunakan pengurutan Album Eksklusif yang dijelaskan di bawah.
- **Artis album** — lagu dikelompokkan hanya berdasarkan ALBUM_ARTIST_TAG. Berguna untuk memisahkan kompilasi dan kolaborasi secara rapi dari karya solo.
- **Artis** — lagu dikelompokkan hanya berdasarkan ARTIST_TAG.
- **Genre** — lagu dikelompokkan berdasarkan tag GENRE.
- **Komposer** — lagu dikelompokkan berdasarkan tag COMPOSER, sangat berharga untuk perpustakaan musik klasik di mana komposer adalah sumbu navigasi utama.

## Favorit

Anda dapat menandai lagu sebagai favorit di layar pemutar audio atau menggunakan menu opsi. Favorit muncul di bagiannya sendiri sehingga Anda dapat menemukannya dengan satu ketukan.

## Terbaru

Bagian ini menampilkan semua trek yang baru diputar. Anda dapat menyesuaikan berapa banyak item yang disimpan daftar terbaru di Pengaturan → Perpustakaan → Terbaru → Jumlah item dalam daftar, dan mengekspor daftar ke M3U / CSV / TXT untuk mencadangkan riwayat mendengarkan Anda.

## Penanda

Anda dapat membuat penanda audio saat lagu diputar dan mengelolanya di layar ini, sangat cocok untuk buku audio, mix panjang, kuliah, atau sekadar menandai refrain trek favorit. Petunjuk terperinci tentang cara menggunakan penanda audio tersedia [di sini](/docs/guide/evermusic/evermusic-guide-music-library).

## Bilah Alat Atas

Terletak tepat di bawah bilah navigasi, bilah alat atas menawarkan beberapa tindakan praktis: Cari, Putar semua, Acak semua, dan Lanjutkan pemutaran. Anda dapat menampilkan atau menyembunyikan bilah alat ini dengan gerakan geser ke bawah yang sederhana.

## Pencarian

Fitur pencarian memungkinkan Anda menemukan trek, artis, album, atau genre tertentu di perpustakaan musik Anda. Di layar Cari, Anda dapat menggunakan tindakan Urutkan, Saring, dan tampilan Kisi / Daftar. Pencarian berjalan secara lokal terhadap basis data perpustakaan musik, sehingga berfungsi sepenuhnya offline dan menampilkan hasil saat Anda mengetik.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pencarian Perpustakaan Musik Flacbox" image="/docs/guide/flacbox/img/media-library-search.webp" >}}
{{< /cards >}}

## Menu Opsi

Setiap lagu di perpustakaan musik Anda memiliki menu dengan tindakan lainnya, yang dapat diakses dengan mengetuk tombol tiga titik di dekat judul lagu. Tindakan ini berbeda tergantung pada apakah itu satu lagu atau bagian dari koleksi.

### Untuk Lagu Individual

- **Putar berikutnya** — menambahkan lagu ke bagian atas antrean pemutar.
- **Putar nanti** — menambahkan lagu ke bagian bawah antrean pemutar.
- **Tambahkan ke daftar putar** — menambahkan lagu ke daftar putar.
- **Tambahkan ke favorit** — menandai lagu sebagai favorit untuk akses cepat.
- **Unduh** — menyimpan lagu ke file lokal. Lagu muncul di tab **File lokal** dan bagian **File dalam aplikasi ini**.
- **Edit tag audio** — membuka editor tag audio bawaan untuk melengkapi metadata yang hilang; perhatikan bahwa tindakan ini akan mengubah lagu di penyimpanan Anda.
- **Tampilkan di folder** — menampilkan folder tempat file audio disimpan.
- **Tampilkan di Finder** — untuk file yang diimpor dari Mac, tindakan ini menampilkan folder tempat file audio berada di Mac Anda.
- **Buka di** — mengekspor file audio ke aplikasi lain.
- **Hapus dari penyimpanan cloud** — menghapus file dari perpustakaan musik sekaligus dari penyimpanan cloud. **Tindakan ini tidak dapat dibatalkan.**
- **Hapus dari perpustakaan** — menghapus lagu dari perpustakaan musik Anda, tetapi file tetap ada di penyimpanan. Jika sinkronisasi otomatis diaktifkan dan file ada di penyimpanan jarak jauh, lagu akan muncul kembali di perpustakaan Anda setelah operasi sinkronisasi.

### Untuk Koleksi Lagu

Untuk koleksi lagu seperti Album, Artis, Genre, atau Komposer, menu opsi berisi tindakan berikut.

- **Putar semua** — mengganti antrean pemutar dengan lagu dari koleksi yang dipilih.
- **Putar berikutnya** — menambahkan lagu dari koleksi ini ke bagian atas antrean pemutar.
- **Putar nanti** — menambahkan lagu dari koleksi ini ke bagian bawah antrean pemutar.
- **Tambahkan ke daftar putar** — memasukkan lagu dari koleksi ini ke daftar putar, dengan opsi untuk membuat daftar putar baru.
- **Aktifkan mode offline** — mengunduh lagu dari koleksi ini ke file lokal. File muncul di tab **File lokal** dan bagian **File dalam aplikasi ini**. Jika item baru ditambahkan ke koleksi di server, item tersebut akan diunduh secara otomatis.
- **Edit gambar** — mengubah sampul album untuk koleksi lagu.
- **Tambahkan ke arsip** — menggabungkan seluruh koleksi ke dalam satu file ZIP untuk memudahkan pencadangan atau transfer (fitur Premium).
- **Ekspor daftar** — mengekspor koleksi ke M3U, CSV, atau TXT untuk digunakan di pemutar lain atau untuk pengarsipan.
- **Hapus dari perpustakaan** — menghapus koleksi lagu dari perpustakaan musik Anda. Tindakan ini tidak menghapus file sebenarnya dari penyimpanan. Jika sinkronisasi otomatis diaktifkan dan file ada di penyimpanan jarak jauh, file tersebut akan muncul kembali di perpustakaan Anda setelah operasi sinkronisasi.

## Mode Pemilihan

Anda dapat mengaktifkan mode pemilihan menggunakan tombol Tindakan lainnya di sudut kanan atas. Dalam mode ini, Anda dapat memilih beberapa trek sekaligus dan melakukan tindakan massal: menambahkan ke daftar putar, menandai sebagai favorit, menghapus dari perpustakaan, mengunduh, dan lainnya.

## Detail Album

Saat Anda membuka bagian Artis, Artis album, atau Komposer, Anda dapat melihat pengalih untuk Lagu / Semua Album / Album Eksklusif / Album Solo.

- **Lagu** — menampilkan semua lagu di mana Artis / Artis album / Komposer ini muncul dalam tag audio.
- **Semua Album** — menampilkan album kompilasi dan semua album di mana artis tersebut muncul.
- **Album Eksklusif** — menampilkan album di mana artis yang ditentukan adalah satu-satunya artis dengan nama album tersebut.
- **Album Solo** — menampilkan album di mana hanya trek artis yang ditentukan yang muncul, meskipun artis lain memiliki album dengan nama yang sama.

Ini sangat berguna untuk merapikan kompilasi "Various Artists" yang berantakan di perpustakaan besar.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Layar Detail Album Flacbox" image="/docs/guide/flacbox/img/media-library-album-details-screen.webp" >}}
{{< /cards >}}

## Pengaturan

Ketuk Tindakan lainnya → Pengaturan untuk mengonfigurasi preferensi perpustakaan musik Anda.

### Pemindaian metadata

Saat Anda menambahkan trek ke perpustakaan, pembaca metadata mulai bekerja. Proses latar belakang ini membaca semua metadata dari trek Anda dan mengaturnya berdasarkan Artis, Album, Genre, dan Komposer. Anda dapat menyesuaikan kecepatan pembacaan metadata untuk memuat data lebih cepat; perlu diingat bahwa pembacaan yang lebih cepat menggunakan lebih banyak energi. Anda juga dapat menonaktifkan pembaca metadata sepenuhnya dan menampilkan nama file sebagai ganti informasi tag.

Yang penting, pembaca metadata hanya memperbarui metadata di perpustakaan musik Anda dan tidak mengubah file yang tersimpan di akun cloud atau penyimpanan lokal Anda. Jika Anda ingin mengedit metadata file audio, Anda dapat melakukannya dengan editor tag bawaan, yang dapat Anda aktifkan dari tindakan yang sesuai di menu opsi.

### Mode yang Tersedia untuk Pembaca Metadata

- **Dinonaktifkan** — pembaca metadata nonaktif dan nama file ditampilkan sebagai ganti data tag audio.
- **Lagu saat ini** — aplikasi hanya membaca metadata untuk lagu yang sedang diputar. Gunakan opsi ini jika koneksi jaringan Anda lambat untuk mencegah pembaca metadata mengirim banyak permintaan ke server cloud, yang dapat menyebabkan gangguan pemutaran.
- **Antrean pemutaran** — aplikasi membaca metadata untuk semua lagu dalam antrean pemutar audio.
- **Perpustakaan** — aplikasi membaca metadata untuk semua lagu di perpustakaan musik.

Saat sakelar **Pemindaian latar belakang** aktif, pembaca metadata terus bekerja dalam mode latar belakang. Perhatikan bahwa jika aplikasi menggunakan banyak energi selama pemutaran audio, sistem operasi iOS dapat menangguhkannya.

Jadi, jika Anda memiliki koleksi musik yang besar, sebaiknya gunakan versi desktop aplikasi untuk sinkronisasi metadata. Anda kemudian dapat menggunakan fitur Cadangkan dan pulihkan di pengaturan aplikasi untuk mentransfer perpustakaan yang telah disinkronkan dari desktop ke perangkat seluler.

Saat opsi **Normalisasi pengodean metadata** diaktifkan, aplikasi secara otomatis menormalkan pengodean metadata untuk semua lagu di perpustakaan musik. Ini memperbaiki masalah ketika pengodean tag audio rusak (misalnya setelah mengedit file di PC Windows) dan mencegah munculnya karakter yang salah dalam informasi trek.

Tindakan **Muat ulang metadata** menandai setiap file di perpustakaan musik Anda sebagai file dengan metadata yang hilang, sehingga pembaca metadata memperbarui setiap catatan.

Ketuk **Mulai pemindaian metadata** untuk menjalankan pembaca secara manual. Kemajuan operasi ditampilkan di bawahnya.

### Pemindaian penyimpanan cloud

Sinkronisasi musik online otomatis memungkinkan Anda menambahkan trek dari layanan cloud yang terhubung ke perpustakaan musik secara otomatis. Untuk mengaktifkan fitur ini, buka Pengaturan → Perpustakaan → Pemindaian penyimpanan cloud dan pilih **Folder cloud**.

Dengan opsi ini diaktifkan, aplikasi memindai semua folder yang dipilih, mengenali file audio yang didukung, dan menambahkannya dengan mulus ke perpustakaan Anda. Anda dapat memulai atau menghentikan pemindaian dengan mengetuk **Mulai pemindaian** atau **Hentikan pemindaian**.

Sinkronisasi musik online hanya berjalan saat aplikasi berada di latar depan, artinya sinkronisasi perpustakaan yang besar dapat memakan waktu. Untuk mempercepat prosesnya, biarkan aplikasi tetap terbuka, sambungkan ke sumber daya listrik, dan aktifkan Jendela → Cegah kunci layar di pengaturan aplikasi.

Sebagai alternatif, Anda dapat melakukan sinkronisasi musik online di versi desktop aplikasi dan mentransfer perpustakaan musik ke versi iOS menggunakan fitur Cadangkan dan pulihkan.

Anda juga dapat mengatur seberapa sering folder cloud dipindai dengan **Interval pemindaian**. Jika Anda mengatur interval ke Segera, sinkronisasi online akan dimulai setiap kali Anda membuka aplikasi.

### Sinkronisasi Offline

Folder offline yang disinkronkan dikonfigurasi di Pengaturan → Pengelola file, dan folder lokal dipindai di Pengaturan → Perpustakaan → Pemindaian penyimpanan lokal.

#### Folder offline yang disinkronkan

Saat Anda membuat folder cloud tersedia secara offline (melalui menu Tindakan lainnya), folder tersebut muncul di bagian File lokal → Folder offline. Aplikasi mengunduh isinya ke perangkat Anda. Jika Anda membuat perubahan pada folder di cloud, seperti menambahkan, menghapus, atau memperbarui file, aplikasi mendeteksi perubahan tersebut dan memperbarui salinan lokal secara otomatis.

Di layar ini, Anda dapat memulai sinkronisasi folder offline secara manual, menampilkan folder offline di folder induknya, dan menonaktifkan mode offline untuk folder tersebut. Menonaktifkan mode offline akan menghapus semua salinan lokal file dari perangkat Anda.

#### Interval sinkronisasi folder offline

Anda dapat mengatur interval waktu seberapa sering aplikasi memeriksa perubahan pada folder offline.

#### Pemindaian folder lokal

Ketuk **Mulai pemindaian** untuk memindai semua folder lokal yang terletak di direktori Dokumen aplikasi untuk menemukan file audio yang didukung. Semua file lokal ini ditambahkan dengan mulus ke perpustakaan musik Anda. File lokal yang berada di perangkat Anda tetapi di luar aplikasi ini harus ditambahkan ke perpustakaan musik secara manual, karena aplikasi tidak memiliki akses ke file di luar direktori Dokumen aplikasi akibat batasan keamanan iOS / macOS.

#### Penting

Sebaiknya jalankan sinkronisasi musik offline secara berkala agar perpustakaan musik Anda selalu diperbarui dengan file lokal Anda.

### Personalisasi

Di bagian ini, Anda dapat mengonfigurasi gaya layar perpustakaan musik sesuai preferensi Anda. Dua opsi tersedia: Menu biasa dan Menu tab. Anda juga dapat mengaktifkan atau menonaktifkan tampilan sampul album di layar detail album.

### Sampul album

Di sini, Anda dapat mengonfigurasi cara aplikasi memuat dan menyimpan sampul album.

- **Jenis jaringan** — pilih Wi-Fi atau Wi-Fi & Data Seluler untuk mengunduh sampul.
- **Muat sampul album untuk file online** — jika diaktifkan, sampul album yang disematkan dimuat untuk file yang tersimpan di penyimpanan cloud. Ini dapat menggunakan data jaringan tambahan.
- **Cari di Folder** — jika diaktifkan dan trek tidak memiliki sampul yang disematkan, aplikasi mencari gambar JPEG atau PNG di folder yang sama dan menggunakannya sebagai sampul album.
- **Kualitas** — pilih kualitas sampul album yang disimpan di perangkat Anda.
- **Tampilkan di folder** — buka folder tempat sampul album di-cache agar Anda dapat mengelola atau mencadangkannya.
- **Hapus semua** — hapus sampul album yang di-cache untuk mengosongkan ruang penyimpanan dan memaksa aplikasi memuatnya kembali saat diperlukan.

Secara default, aplikasi memeriksa sampul album yang disematkan di trek Anda dan menampilkannya jika tersedia. Jika tidak ada sampul album yang disematkan dan opsi **Cari di Folder** diaktifkan, aplikasi memeriksa folder induk untuk mencari gambar JPEG atau PNG dan menggunakannya sebagai sampul album untuk semua trek di folder tersebut.

### Daftar Putar

Anda dapat mengaktifkan opsi untuk menambahkan lagu yang sama ke daftar putar dua kali. Secara default, opsi ini dinonaktifkan.

### Terbaru

Anda dapat mengelola daftar lagu yang baru diputar.

- **Hapus Daftar** — hapus seluruh daftar lagu yang baru diputar.
- **Jumlah item dalam daftar** — atur jumlah item yang muncul dalam daftar.
- **Ekspor daftar** — ekspor daftar lagu yang baru diputar ke M3U, CSV, atau TXT. Petunjuk terperinci tersedia [di sini](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favorit

Anda dapat mengelola daftar lagu favorit Anda.

- **Pengeditan simultan** — jika diaktifkan, menambahkan lagu ke favorit akan menambahkannya di perpustakaan musik dan bagian file sekaligus.
- **Hapus Daftar** — hapus seluruh daftar lagu favorit.
- **Ekspor daftar** — sama seperti Terbaru, ekspor daftar favorit ke M3U, CSV, atau TXT.

### Hapus perpustakaan

Tindakan ini akan menghapus basis data perpustakaan musik, tetapi file musik Anda di penyimpanan tidak akan tersentuh.

### Item per halaman

Secara default, aplikasi menggunakan penomoran halaman untuk mengurangi waktu pemuatan konten dan menjaga perpustakaan besar tetap responsif. Namun, Anda dapat menonaktifkan opsi ini dan membiarkan aplikasi memuat semua data yang tersedia sekaligus. Untuk melakukannya, buka pengaturan aplikasi, gulir ke bawah ke Personalisasi → Item per halaman, lalu pilih Semua item.
