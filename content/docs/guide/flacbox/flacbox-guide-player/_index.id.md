---
title: "Pemutar Audio"
date: 2020-02-01
description: "Pelajari cara menggunakan pemutar audio Flacbox di iPhone, iPad, dan Mac. Kendalikan pemutaran, kelola antrian, konfigurasikan mesin audio FFmpeg / sistem, ubah sample rate, koreksi pitch, durasi buffer IO, equalizer, bookmark audio, AirPlay 2, Google Cast, CarPlay, widget, dan pintasan keyboard Mac."
keywords: [
  "panduan pemutar Flacbox", "pengaturan pemutar audio", "equalizer Flacbox",
  "streaming musik AirPlay", "musik Google Cast", "bookmark audio",
  "antrian pemutaran Flacbox", "pengulangan acak Flacbox", "kontrol volume Flacbox",
  "mini player macOS", "aplikasi musik voiceover",
  "Flacbox FFmpeg", "koreksi pitch Flacbox", "sample rate Flacbox",
  "DAC eksternal Flacbox", "surround sound Flacbox", "buffer IO Flacbox",
  "kecepatan pemutaran Flacbox", "sleep timer Flacbox"
]
tags: ["panduan", "flacbox", "pemutar"]
readingTime: 14
---


Pemutar Audio adalah layar utama aplikasi tempat Anda mengontrol musik dan sebagian besar fitur pemutaran. Di sinilah mesin audio hi-res Flacbox — yang dibangun di atas codec sistem ditambah perpustakaan **FFmpeg** yang disertakan — melakukan kerja keras. Mari jelajahi cara menggunakannya.

## Mengakses Pemutar Audio

Anda dapat membuka pemutar layar penuh dari bilah mini player. Di iPhone, mini player berada di bagian bawah layar utama. Di iPad dan Mac, ada di sisi kiri. Untuk menyembunyikan mini player di iPhone, ketuk sekali dan geser ke bawah. Untuk menutup sepenuhnya pemutar layar penuh, ketuk tombol tutup di sudut kanan bawah.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Layar Utama Pemutar Audio Flacbox" image="/docs/guide/flacbox/img/audio-player-main-screen.webp" >}}
{{< /cards >}}

## Format Audio yang Didukung

Flacbox memutar format audio paling populer — baik codec sistem Apple maupun banyak format tambahan yang ditangani oleh mesin FFmpeg yang disertakan:

3g2, 3gp, 3gp2, 3gpp, 8svx, aa, aac, aax, ac3, act, adt, adts, aif, aifc, aiff, alac, amr, amv, ape, asf, au, avi, awb, caf, cavs, cdda, cue, dct, dff, drc, dsf, dss, dvf, dvr-ms, ec3, f4a, f4b, f4p, f4v, flac, flv, gif, gifv, gsm, gxf, h261, h263, h264, ifv, iklax, ivf, ivs, l16, latm, loas, m2t, m2ts, m2v, m3u, m3u8, m4a, m4b, m4p, m4r, m4v, mka, mkv, mmf, mng, mod, mogg, mov, mp1, mp2, mp3, mp4, mp4v, mpa, mpc, mpe, mpeg, mpg, mpv, msv, mts, mxf, nsf, nsv, nut, oga, ogg, ogv, opus, pcm, pls, qt, ra, raw, rm, rmvb, roq, rv, sln, snd, svi, tod, tta, vob, voc, vox, vtt, w64, wav, wave, webm, wma, wmv, wv, xhe, xmv, y4m, yuv.

## Kontrol Pemutaran

Di bagian bawah layar pemutar, Anda akan melihat tombol untuk Putar, Jeda, Trek Berikutnya, dan Trek Sebelumnya. Ada juga tombol opsional seperti Lewati waktu ke depan dan Lewati waktu ke belakang yang dapat Anda aktifkan di pengaturan aplikasi. Anda dapat maju cepat atau mundur dengan menahan tombol Berikutnya / Sebelumnya. Untuk melompat ke bagian tertentu dari trek, seret slider pemutaran.

## Ulangi dan Acak

Ketuk tombol ulangi untuk beralih antara mode pengulangan:

- **Ulangi: Semua** — memutar ulang semua trek dalam antrian.
- **Ulangi: Satu** — mengulang hanya trek saat ini.
- **Ulangi: Hentikan** — menjeda saat trek saat ini berakhir.
- **Ulangi: Dinonaktifkan** — memutar antrian sekali tanpa mengulang.

Gunakan tombol **Acak** untuk mengacak urutan trek dalam antrian.

## Kontrol Volume

Buka layar Pengaturan Audio dengan mengetuk ikon suara di bawah kontrol pemutaran untuk mengakses slider volume. Anda juga akan menemukan tombol untuk **Google Cast** dan **AirPlay** di sini.

## Google Cast (Chromecast)

Untuk pengguna Google Cast, ikon **Cast** muncul di bagian bawah pemutar. Ketuk untuk memilih perangkat dan mulai streaming. Pastikan perangkat Anda dan penerima Google Cast berada di jaringan Wi-Fi yang sama. Catatan: tidak semua format audio kompatibel dengan Google Cast; beberapa format hi-res mungkin perlu ditranskode.

## AirPlay

Untuk AirPlay, cari tombol **AirPlay** di bagian bawah pemutar. Ketuk dan pilih perangkat untuk streaming. Flacbox mendukung **AirPlay 2**, sehingga Anda dapat memutar ke beberapa HomePod, Apple TV, atau speaker yang kompatibel dengan AirPlay 2 secara bersamaan.

## Ekualiser Audio

Flacbox menyertakan **equalizer 10 band** dengan preset bergaya iPod. Ketuk Ekualiser audio pada tampilan volume, lalu aktifkan di sudut kanan atas. Anda dapat menggunakan preset seperti Acoustic dan Bass Booster, atau menyesuaikan setiap band frekuensi dengan slider. Instruksi lebih terperinci tentang cara menggunakan equalizer tersedia [di sini](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Equalizer Pemutar Audio Flacbox" image="/docs/guide/flacbox/img/audio-player-equalizer.webp" >}}
{{< /cards >}}

## Bilah Alat Mode Pemutar

Untuk beberapa gaya pemutar, tersedia bilah alat khusus di bagian atas pemutar layar penuh. Bilah alat ini berisi tiga tombol yang berguna:

- **Cari** — temukan trek tertentu dengan cepat di antrean pemutar Anda.
- **Kecepatan** — sesuaikan kecepatan pemutaran dari 0,02× hingga 3,00×. Sangat cocok untuk buku audio, podcast, dan kuliah. Ketuk Kecepatan normal untuk kembali ke kecepatan default.
- **Penanda** — buat beberapa penanda per trek. Petunjuk lengkap tentang cara menggunakan penanda tersedia [di sini](/docs/howto/how-to-listen-to-audiobooks-on-iphone-ipad-mac-using-evermusic).

## Antrian Pemutar

Untuk melihat antrian pemutar, ketuk tombol antrian di sisi kanan lagu saat ini. Setiap lagu dalam antrian memiliki lebih banyak tindakan — ketuk tiga titik untuk melihatnya.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Antrian Pemutaran Flacbox" image="/docs/guide/flacbox/img/playback_queue.webp" >}}
{{< /cards >}}

## Komentar / Lirik

Untuk melihat komentar trek dan lirik yang disematkan, serta file LRC, ikuti langkah-langkah berikut:

1. Buka **Pengaturan**.
2. Pergi ke **Pemutar Audio**.
3. Pilih **Personalisasi**.
4. Ketuk **Tindakan pada layar utama**.
5. Aktifkan **Lirik**.

Setelah ini, ketuk tombol antrian pemutar di bagian bawah layar beberapa kali untuk beralih dari tampilan artwork / antrian ke tampilan komentar. Instruksi lengkap tersedia [di sini](/docs/howto/how-to-add-and-view-comments-to-your-audio-tracks-on-iphone-ipad-and-mac-with-evermusic-and-flacbox).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Layar Lirik dan Komentar Flacbox" image="/docs/guide/flacbox/img/lyrics-screen.webp" >}}
{{< /cards >}}

## Menu Opsi

Setiap lagu dalam antrian pemutar audio memiliki menu dengan lebih banyak tindakan, dapat diakses dengan mengetuk tombol tiga titik di dekat judul lagu.

- **Putar Berikutnya** — menambahkan lagu ke atas antrian pemutar.
- **Tambahkan ke daftar putar** — menyertakan lagu dalam daftar putar.
- **Tambahkan ke favorit** — menandai lagu sebagai favorit.
- **Unduh** — menyimpan lagu ke file lokal.
- **Edit tag audio** — membuka editor tag audio bawaan.
- **Tampilkan di Folder** — menampilkan folder tempat file audio disimpan.
- **Tampilkan di Finder** — untuk file yang diimpor dari Mac.
- **Buka Di** — mengekspor file audio ke aplikasi lain.
- **Hapus dari antrean** — menghapus lagu yang dipilih dari antrian pemutar audio.
- **Hapus dari penyimpanan cloud** — menghapus lagu dari perpustakaan musik dan cloud storage. **Tindakan ini tidak dapat dibalik.**
- **Hapus dari File Lokal** — menghapus lagu dari perpustakaan musik dan penyimpanan lokal. **Tindakan ini tidak dapat dibalik.**
- **Hapus dari perpustakaan** — menghapus lagu dari perpustakaan musik, sambil menyimpan file di penyimpanan.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Opsi untuk Item dalam Antrian Pemutaran" image="/docs/guide/flacbox/img/options-for-item-in-playback-queue.webp" >}}
{{< /cards >}}

## Tindakan Pemutar Tambahan

Ketuk tombol **Tindakan lainnya** "..." di sisi kiri judul lagu yang sedang diputar untuk melihat tindakan tambahan.

- **Lanjutkan Pemutaran** — lanjutkan dari tempat Anda berhenti.
- **Cari** — cepat temukan trek tertentu dalam antrian pemutar audio.
- **Penanda** — lihat daftar bookmark audio yang dibuat.
- **Lirik** — lihat komentar trek dan lirik yang disematkan.
- **Kecepatan** — sesuaikan kecepatan pemutaran sesuai selera.
- **Terbaru** — akses daftar lagu yang baru diputar.
- **Favorit** — lihat koleksi lagu favorit Anda.
- **Ekualiser audio** — aktifkan equalizer audio.
- **Pengatur waktu tidur** — atur timer untuk menghentikan pemutaran setelah interval tertentu.
- **Simpan Antrian ke Daftar Putar** — simpan antrian pemutar audio saat ini sebagai daftar putar baru.
- **Hapus Antrian** — bersihkan antrian pemutar dan hentikan pemutaran.
- **Pengaturan** — akses pengaturan pemutar audio.
- **Bantuan** — temukan bantuan dan panduan.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Layar Tindakan lainnya Pemutar Audio Flacbox" image="/docs/guide/flacbox/img/audio-player-more-actions-screen.webp" >}}
{{< /cards >}}

## Penanda Audio

Fitur ini memungkinkan Anda membuat beberapa penanda untuk trek di perpustakaan musik Anda, sangat cocok untuk buku audio, kuliah, mix DJ panjang, atau menandai refrain trek favorit.

Untuk membuat penanda baru:

- Mulai putar lagu yang diinginkan.
- Buka layar pemutar.
- Ketuk tombol **Penanda** pada bilah alat mode pemutar.
- Pilih **Tambah Penanda**.
- Pilih waktu penanda dan ketuk **Selesai** di sudut kanan atas.

Mengedit penanda untuk trek saat ini sangat mudah: ketuk Edit di sudut kanan atas untuk masuk ke mode edit. Dalam mode ini, Anda dapat mengatur ulang urutan penanda, menghapusnya, menyesuaikan waktu penanda, dan mengubah judul penanda. Petunjuk lebih terperinci tentang penanda audio tersedia [di sini](/docs/howto/how-to-listen-to-audiobooks-on-iphone-ipad-mac-using-evermusic).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Layar Penanda Audio Flacbox" image="/docs/guide/flacbox/img/audio-bookmarks.webp" >}}
{{< /cards >}}

## Terbaru dan Favorit

Di layar pemutar, ketuk tiga titik untuk mengakses Terbaru dan Favorit. Di kedua bagian tersebut, Anda dapat mencari lagu, memutar semua, mengacak semua, mengekspor daftar, dan mengosongkan daftar. Petunjuk terperinci tentang cara mengekspor daftar lagu tersedia [di sini](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

## Apple CarPlay (iPhone)

Hubungkan iPhone Anda ke mobil melalui USB atau Apple CarPlay nirkabel, dan Flacbox akan muncul di layar beranda CarPlay, siap memutar musik dengan aman saat Anda berkendara. Antarmuka CarPlay mencakup tab khusus untuk Perpustakaan, Koneksi, File lokal, dan Pengaturan, dengan kontrol pemutaran, acak, ulangi, pengelolaan antrean, dan ekualiser audio yang semuanya tersedia tanpa perlu mengambil ponsel Anda. Konfigurasikan pengalaman CarPlay lebih lanjut di Pengaturan → CarPlay: opsi pengurutan, penomoran halaman, skema warna, apakah gambar dimuat, dan opsi untuk menjeda pemutaran secara otomatis saat CarPlay terhubung.

[Baca panduan CarPlay lengkap](/docs/howto/how-to-play-your-own-music-on-iphone-using-carplay/).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox di Apple CarPlay" image="/docs/guide/flacbox/img/carplay-main.webp" >}}
{{< /cards >}}

## Widget Layar Utama (iPhone & iPad)

Flacbox mendukung widget Layar Utama dan Layar Kunci iOS sehingga Anda dapat melihat dan mengontrol pemutaran secara sekilas. Pastikan Widget diaktifkan di Pengaturan → Widget → Aktifkan Widget, lalu tekan lama Layar Utama atau Layar Kunci, ketuk **+**, cari **Flacbox**, dan tambahkan widget. Widget diperbarui selama pemutaran untuk menampilkan sampul, judul, dan artis trek yang sedang diputar.

## Jendela Pemutar Mini (Khusus Mac)

Pengguna Mac dapat menggunakan pemutar mini yang ringkas dan selalu berada di atas. Pindahkan kursor ke tepi kanan bawah jendela Flacbox, perkecil jendela ke ukuran terkecilnya, lalu ketuk tombol ciutkan. Agar tetap berada di atas semua jendela lain, pilih Jendela → Tampilkan Jendela Selalu di Atas di bilah menu. Ini sangat cocok untuk menjaga kontrol musik tetap terlihat saat Anda bekerja di aplikasi lain.

## Pintasan Keyboard (Khusus Mac)

Untuk pengguna Mac, menu pemutaran sistem tersedia di bilah status beserta pintasan keyboard. Misalnya, tekan spasi untuk Putar / Jeda. Pintasan untuk Hentikan, Lagu Berikutnya, Lagu Sebelumnya, Lewati Waktu, Ulangi, Acak, dan Kecepatan Pemutaran juga tersedia.

## Pengaturan Pemutar Audio

Untuk mengakses pengaturan, ketuk tombol Lainnya di layar pemutar dan pilih Pengaturan. Di sini, Anda akan menemukan beberapa bagian yang tercantum di bawah ini.

### Umum

Pengaturan ini mencakup aspek dasar pemutar audio, termasuk antrean pemutaran, keluaran audio, dan penyimpanan status pemutar.

- **Ulangi** — pilih bagaimana pemutar audio berperilaku saat trek selesai:
  - **Semua** — memutar ulang semua trek dalam antrean Anda.
  - **Satu** — hanya mengulangi trek saat ini.
  - **Hentikan** — menjeda pemutaran saat trek saat ini berakhir.
  - **Dinonaktifkan** — membiarkan antrean Anda diputar sampai habis tanpa pengulangan.
- **Acak** — mengacak urutan trek dalam antrean Anda. Nyalakan sakelar (**Diaktifkan**) atau matikan (**Dinonaktifkan**).
- **Mesin pemutaran** — pilih mesin audio yang digunakan untuk pemutaran:
  - **Standar** — menggunakan dekoder sistem bawaan (AVPlayer) dengan akselerasi perangkat keras dan penggunaan baterai yang lebih rendah. Penyesuaian koreksi nada dan laju sampel keluaran audio tidak tersedia dengan mesin ini.
  - **Universal** — menggunakan FFmpeg untuk mendukung berbagai format media, sehingga Anda dapat menyesuaikan koreksi nada dan laju sampel keluaran audio.
  - **Efek Suara** — menggunakan mesin BASS™, menambahkan efek audio, pemrosesan sinyal digital, koreksi nada, dan pengaturan pemutaran lanjutan.
- **Laju sampel keluaran audio** — sesuaikan laju sampel keluaran audio untuk mengoptimalkan kualitas suara, sangat berguna dengan DAC eksternal. Nilai yang tersedia: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz,** dan **384 kHz**.
- **Jumlah saluran keluaran audio** — untuk sistem audio multisaluran dengan DAC eksternal, tentukan jumlah saluran: **Mono, Stereo, Center / Left / Right, Center / Left / Right / Surround, ITU BS.775-1, 5.1 Surround,** dan **SDDS**.
- **Durasi IO Buffer Keluaran Audio yang Disukai** — konfigurasikan durasi buffer input / output untuk pemutaran audio. Nilai tipikal untuk meminimalkan latensi saat memutar audio resolusi tinggi adalah sekitar **5 milidetik (0,005 detik)**. Ukuran buffer yang dapat diterima bergantung pada lingkungan perangkat keras dan perangkat lunak Anda, jadi uji berbagai durasi di perangkat target Anda dan pilih yang paling seimbang antara latensi rendah dan pemutaran tanpa gangguan.
- **Mode keluaran audio (hanya iOS)** — konfigurasikan mode keluaran audio campuran agar audio dari Flacbox berbaur dengan aplikasi lain. Petunjuk terperinci tersedia [di sini](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Simpan posisi pemutaran** — memastikan aplikasi menyimpan dan memulihkan posisi pemutaran lagu di perpustakaan musik Anda.
- **Simpan antrean pemutaran** — menyimpan antrean pemutaran Anda sebelum Anda menutup aplikasi. Untuk melanjutkan pemutaran, ketuk **Lanjutkan pemutaran** di bagian atas folder, album, artis, atau genre mana pun saat Anda membuka kembali aplikasi. Anda juga dapat memulihkan pemutaran untuk file tertentu dengan mengetuk trek tersebut.

Setelah Anda mengaktifkan **Simpan posisi pemutaran** dan **Simpan antrean pemutaran**, buka folder, album, artis, atau genre mana pun dan Anda akan melihat tombol **Lanjutkan pemutaran** di bagian atas layar beserta trek dan posisi terakhir yang tersimpan. Ketuk tombol tersebut untuk melanjutkan tepat dari titik terakhir Anda.

### Personalisasi

Personalisasi memungkinkan Anda menyesuaikan tampilan layar pemutar audio, mengubah kontrol yang tersedia di layar utama, layar kunci, dan bilah status, serta mengonfigurasi kontrol lewati waktu.

- **Gaya layar pemutar audio** — konfigurasikan penempatan elemen pada layar pemutar audio.
- **Gaya Gulir Sampul Album** — konfigurasikan gaya gulir yang disukai untuk sampul album.
- **Elemen Tambahan** — aktifkan elemen ekstra pada layar pemutar audio. **Info Format Audio** menampilkan info audio trek yang sedang diputar di atas sampul; **Penggeser Volume Audio** menampilkan penggeser keluaran audio di bawah kontrol pemutaran.
- **Tindakan pada layar utama** — konfigurasikan tombol mana yang terlihat di layar utama pemutar audio secara default: **Mode Ulangi dan Acak, Trek berikutnya, Trek sebelumnya, Lewati waktu ke belakang, Lewati waktu ke depan, Pengatur waktu tidur, Google Chromecast, AirPlay dan Bluetooth, Ekualiser audio, Cari, Penanda, Lirik, Kecepatan, Tambah Penanda, Tambahkan ke favorit,** dan lainnya.
- **Kontrol pemutaran di layar kunci** — pilih kontrol mana yang muncul di layar kunci. Nilai yang mungkin: **Lewati waktu ke belakang, Lewati waktu ke depan, Tambah Penanda, Tambahkan ke favorit**.
- **Lewati waktu ke depan** / **Lewati waktu ke belakang** — pilih interval waktu untuk setiap tombol lewati waktu.

### Pemuatan file

Selama proses pemuatan file, Anda dapat mengubah jenis jaringan yang digunakan untuk memuat lagu. Opsi yang tersedia: **Wi-Fi**, **Wi-Fi & Data Seluler**.

- **Waktu pemuatan awal** — atur interval waktu buffering. Tingkatkan nilai ini jika koneksi jaringan Anda buruk.
- **Gunakan URL Langsung** — jika diaktifkan, URL langsung digunakan untuk memuat lagu bila server mendukungnya. Ini dapat mempercepat pemuatan lagu, tetapi dapat memengaruhi stabilitas pemutaran.

### Ekualiser audio

Sesuaikan pengaturan ekualiser audio. Anda dapat membaca lebih lanjut tentang cara mengonfigurasi ekualiser audio [di sini](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Kecepatan Pemutaran

Sesuaikan kecepatan pemutaran pemutar audio dari **0,02× hingga 3,00×**. Ketuk ikon konfigurasi di pojok kanan atas untuk beralih ke **mode presisi** untuk penyesuaian yang lebih halus.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Layar Kecepatan Pemutaran Flacbox" image="/docs/guide/flacbox/img/playback-speed.webp" >}}
{{< /cards >}}

### Koreksi nada

Ubah pengaturan koreksi nada menggunakan nilai yang telah ditentukan. Anda juga dapat beralih antara nilai yang telah ditentukan dan mode presisi dengan mengetuk tombol di pojok kanan atas. Koreksi nada tersedia dengan mesin pemutaran **Universal** dan **Efek Suara**, dengan rentang dari **-1000 hingga +1000**.

### Cache pemutaran

Lagu dalam antrean pemutar audio diunduh secara otomatis untuk memastikan pemutaran yang lancar. Jika Anda mengunduh file audio secara manual, Anda dapat menonaktifkan opsi ini untuk menghindari duplikat. Anda juga dapat mengonfigurasi ukuran cache pemutar audio di sini.

### Pengatur waktu tidur

Aktifkan pengatur waktu untuk menghentikan pemutaran secara otomatis setelah periode tertentu, praktis saat Anda ingin tertidur sambil mendengarkan musik. Ketuk ikon konfigurasi di pojok kanan atas untuk **mode presisi** dengan ketelitian per menit.

## Aksesibilitas

Flacbox sepenuhnya dapat diakses dengan **VoiceOver**. Setiap komponen memiliki label dan deskripsi yang dirancang dengan baik. Saat VoiceOver aktif, aplikasi beralih ke **Mode teks** sehingga hanya elemen yang bermakna yang ditampilkan, sehingga navigasi menjadi lebih cepat dan jelas. Anda juga dapat mengaktifkan Mode teks di **Pengaturan → Aksesibilitas → Mode teks**.

### Menyesuaikan Penggeser dengan VoiceOver

1. **Pilih penggeser** — geser ke kiri atau kanan sampai VoiceOver mengumumkannya.
2. **Sesuaikan nilainya** — ketuk dua kali dan tahan penggeser, lalu seret ke atas atau ke bawah untuk mengubah nilai dengan cepat. VoiceOver mengumumkan nilai baru saat Anda menggesernya.

### Menyesuaikan Posisi Trek dalam Daftar dengan VoiceOver

1. Ketuk ikon indikator pengurutan di dekat judul trek untuk memberinya fokus.
2. Ketuk dua kali indikator pengurutan dengan cepat. Pada ketukan kedua, jangan lepaskan jari Anda; tahan hingga Anda mendengar suara yang menandakan sel siap dipindahkan.
3. Pindahkan sel ke posisi barunya.

Komponen lainnya berfungsi seperti biasa, menggunakan pola VoiceOver bawaan sistem.
