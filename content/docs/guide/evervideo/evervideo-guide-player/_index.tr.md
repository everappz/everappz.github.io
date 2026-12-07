---
title: "Medya Oynatıcı"
date: 2020-02-01
lastmod: 2026-06-01
description: "iPhone, iPad ve Mac'te Evervideo medya oynatıcısını nasıl kullanacağınızı öğrenin. Resim İçinde Resim, donanım hızlandırmalı H.264 / HEVC kod çözme, ses ve video ekolayzırlar, gömülü ve harici altyazılar, ses ve video parça seçimi, video ölçekleme ve döndürme, oynatma hızı, uyku zamanlayıcısı, AirPlay 2, Google Chromecast, RTSP akışları ve kompakt her zaman görünür oynatıcı."
keywords: [
  "Evervideo oynatıcı rehberi", "video oynatıcı ayarları", "Evervideo ekolayzır",
  "Resim İçinde Resim iPhone", "PiP video iPad", "PiP video Mac",
  "AirPlay 2 video", "Google Chromecast video",
  "video altyazı iPhone", "harici SRT altyazılar",
  "ASS SSA altyazı oynatıcı", "libass iOS",
  "dil öğrenmek için çift altyazı",
  "video ekolayzır parlaklık kontrast", "ses ekolayzır video oynatıcı",
  "video oynatıcı döndürme kilidi", "video ölçekleme modu iOS",
  "donanım H.264 kod çözücü iPhone", "donanım HEVC kod çözücü iPad",
  "oynatma hızı video", "FFmpeg video oynatıcı iOS",
  "RTSP iPhone oynatıcı", "kompakt video oynatıcı",
  "VR 360 video oynatıcı iPhone"
]
tags: ["rehber", "evervideo", "oynatıcı", "PiP", "altyazılar", "video ekolayzer"]
readingTime: 14
---


Medya Oynatıcı, oynatmayı kontrol ettiğiniz ve Evervideo'nun özelliklerinin çoğuna eriştiğiniz uygulamanın ana ekranıdır. Hem video hem de ses dosyalarını oynatır ve ağır işleri yapan donanım hızlandırmalı H.264 ve HEVC kod çözme ile özel FFmpeg tabanlı bir oynatıcı üzerine kurulmuştur. Nasıl kullanılacağını keşfedelim.

## Medya Oynatıcıya Erişim

Tam ekran oynatıcıya kompakt oynatıcı çubuğundan ulaşabilirsiniz. iPhone'da, kompakt oynatıcı ana ekranın üst kısmında bulunur. iPad ve Mac'te, sol taraftadır (veya ana panelinın üstünde). Tam ekran oynatıcıyı kompakt görünüme geri daraltmak için sağ alt köşedeki kapat düğmesine dokunun veya aşağı kaydırın. Kompakt oynatıcıyı tamamen gizlemek için bir kez daha dokunun ve aşağı kaydırın.

Kitaplığınıza, dosya yöneticinize veya ayarlarınıza göz atarken kompakt oynatıcı görünür kalır; böylece bir sonrakini ararken asla videonuzu kaybetmezsiniz.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo tam ekran medya oynatıcı" image="/docs/guide/evervideo/img/evervideo-media-player-fullscreen.webp" >}}
{{< /cards >}}

## Desteklenen Video ve Ses Formatları

Evervideo, desteklenen cihazlarda donanım hızlandırmalı H.264 ve HEVC kod çözme ile paketlenmiş FFmpeg motoru aracılığıyla pratik olarak her modern kap ve codec'i oynatır.

- **Video kaplar:** MP4, M4V, MKV, MOV, AVI, FLV, WMV, ASF, WebM, TS, M2TS, MTS, MPG, MPEG, OGV, 3GP, 3G2, F4V, RM, RMVB, VOB, DAT — ve çok daha fazlası.
- **Video kodekar:** H.264 (AVC), H.265 (HEVC), VP9, VP8, AV1, MPEG-2, MPEG-4, MJPEG, ProRes, Theora, WMV — artı FFmpeg'in desteklediği pratik olarak her diğer kodek.
- **Ses kodekar:** AAC, MP3, FLAC, ALAC, OGG / Vorbis, OPUS, AC-3, EAC-3, DTS, AMR, WMA, APE, TTA, MPC, WV — ve çok daha fazlası.
- **Altyazı formatları:** SRT, VTT (WebVTT), ASS / SSA ve gömülü metin veya görüntü altyazı parçaları.
- **Yayın protokolleri:** HTTP / HTTPS, HLS (m3u8), RTSP (IP kameraları ve IPTV) ve SMB / WebDAV / FTP / SFTP / NFS / DLNA üzerinden doğrudan dosya akışı.

Bu, MKV kopyalar, güvenlik kamerası RTSP akışları ve AV1 webm web indirmeleri dahil karşılaşabileceğiniz pratik olarak her video dosyasını kapsar.

## Oynatma Kontrolleri

Oynatıcı ekranının altında Oynat, Duraklat, Sonraki ve Önceki düğmeleri görürsünüz. Uygulama ayarlarından etkinleştirebileceğiniz İleri Atla ve Geri Atla (varsayılan 10 saniye) gibi isteğe bağlı düğmeler de vardır. Hızlı ilerleme veya geri sarma için Sonraki / Önceki düğmelerine basılı tutun. Herhangi bir konuma atlamak için oynatma kaydırıcısını sürükleyin.

## Tekrar ve Karıştır

Tekrar düğmesine dokunarak tekrar modları arasında geçiş yapın:

- **Tekrarla: Tümü** — kuyruğunuzdaki her videoyu döngüye alır.
- **Tekrarla: Bir** — yalnızca mevcut videoyu tekrarlar.
- **Tekrarla: Durdur** — kuyruk bittiğinde oynatma durur.
- **Tekrarla: Devre Dışı Bırakıldı** — kuyruktaki hiçbir video tekrarlanmaz.

Kuyruktaki videoların sırasını rastgele yapmak için **Karıştır** düğmesini kullanın.

## Resim İçinde Resim (PiP)

iPhone ve iPad'de Evervideo, Resim İçinde Resim'i (PiP) tam olarak destekler. Oynatıcı ekranındaki PiP simgesine dokunun veya Evervideo'yu arka plana geçirin — video her uygulamanın üzerinde kayan bir pencerede oynatılmaya devam eder. Kayan pencereyi herhangi bir köşeye sürükleyin; yeniden boyutlandırmak için sıkıştırın; temel oynat / duraklat / atla kontrollerini görmek için bir kez dokunun; tam Evervideo'ya dönmek için küçük genişletme düğmesine dokunun.

PiP, Evervideo'nun oynadığı her video formatıyla çalışır; bulut akışlı dosyalar ve RTSP akışları dahil. PiP ayrıca telefonunuz kilitliyken de çalışmaya devam eder (Auto-Lock ayarınıza bağlı olarak).

## Kompakt Oynatıcı

Kompakt oynatıcı, kütüphaneye, dosya yöneticinize veya ayarlara göz atarken uygulamadaki her ekranın üst kısmında görünür kalan kalıcı bir mini oynatıcıdır. Tam ekran oynatıcıya genişletmek için dokunun; tekrar daraltmak için aşağı kaydırın.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo ana ekranda kompakt oynatıcı görünümünden video ayarları" image="/docs/guide/evervideo/img/evervideo-video-settings-from-compact-player-view-on-the-main-screen.webp" >}}
{{< /cards >}}

## AirPlay 2

AirPlay için oynatıcıdaki AirPlay düğmesine dokunun. Evervideo, AirPlay 2'yi destekler; böylece Apple TV, HomePod veya AirPlay 2 uyumlu herhangi bir hoparlöre veya akıllı TV'ye video akışı yapabilirsiniz. Birden fazla AirPlay cihazı olan bir kurulumda, sesi aynı anda birden fazla alıcıya yönlendirebilirsiniz.

## Google Chromecast

Google Cast kullanıcıları için Cast simgesi oynatıcıda görünür. Bir cihaz seçmek ve yayın başlatmak için dokunun. Telefonunuzun ve Cast alıcısının aynı Wi-Fi ağında olduğundan emin olun. Chromecast donanımı tarafından desteklenmeyen bazı codec'ler olabilir — bazı dosyaların kodlama dönüşümüne ihtiyacı olabilir.

## RTSP Canlı Akışları

Evervideo, RTSP kaynaklarını doğrudan oynatabilir — IP kameraları, zil kameraları, IPTV akışları, yayın beslemeleri ve herhangi bir `rtsp://` URL'si. Akışı Dosyalar → Çevrimiçi Bağlantılar → Bağlantı ekle seçeneğinden RTSP bağlantısı olarak ekleyin, ardından izlemeye başlamak için dokunun. RTSP akışları Resim İçinde Resim'de, kompakt oynatıcıda çalışır ve düzenli bir video gibi AirPlay 2 ve Chromecast üzerinden yayın yapar.

## Ses Parçası Seçimi

Birden fazla ses parçası olan videolar için (yorum, alternatif dil dublajları, yönetmen parçaları), oynatıcıdaki Ses ve video ayarları düğmesine dokunun, Ses sekmesini açın ve Ses Parçası'nı seçin — ardından istediğiniz parçayı seçin. Bu, yabancı dil filmleri, birden fazla dublajlı BDMV / MKV dosyaları ve yorum parçalı öğretici içerikler için gereklidir.

## Video Parçası Seçimi

Bazı video dosyaları birden fazla video akışı içerir (çok açılı Blu-ray'ler, alternatif kurgular). Oynatma sırasında aralarında geçiş yapmak için Ses ve video ayarları → Video'da Video Parçası'nı seçin.

## Altyazılar — Dahili ve Harici

Evervideo size altyazılar üzerinde ince taneli kontrol verir:

- **Altyazı parçası** — dosyaya gömülü parçalardan seçin.
- **Altyazı dosyası** — cihazınızdan, iCloud Drive'dan veya bağlı herhangi bir bulut hizmetinden `.srt`, `.vtt`, `.ass` veya `.ssa` dosyalarını yükleyin.
- **Libass rendering** — gelişmiş ASS / SSA stillendirme (yazı tipleri, renkler, konumlar, karaoke efektleri) paketlenmiş libass sayesinde doğru şekilde işlenir.
- **Altyazı yazı tipi boyutu** — altyazıları görüntülemek için kullanılan yazı tipi boyutunu seçin.

Tüm bunları oynatmadan önce Ayarlar → Multimedya Oynatıcı → Altyazılar'dan yapılandırabilir ya da anında değiştirmek için oynatıcıdan Ses ve video ayarları → Altyazılar'ı kullanabilirsiniz.

## Ses Ekolayzırı

Evervideo, video ses parçalarını kulaklıklarınız, hoparlörleriniz veya hi-fi kurulumunuz için ayarlamak amacıyla tam bir ses ekolayzır içerir. Ses görünümündeki ekolayzır simgesine dokunun (veya Ses ve video ayarları → Ses → Ses ekolayzırı), sağ üst köşedeki anahtarla ekolayzırı açın ve ya bir ön ayar seçin ya da kendi ön ayarınızı oluşturmak için bant kaydırıcıları sürükleyin. Özel ön ayarlar, cihazlar arasında paylaşmak veya yedeklemek için dışa ve içe aktarılabilir.

## Video Ekolayzırı

Görüntüyü ayarlamak için Evervideo, özel bir video ekolayzır sağlar — oynatma sırasında gerçek zamanlı olarak parlaklık, kontrast, doygunluk ve tonu ayarlayın. Ses ekolayzırı gibi, özel video ön ayarları da paylaşım veya yedekleme için dışa ve içe aktarılabilir. Güneşli bir günde karanlık bir sahneyi aydınlatmak, soluk içerikteki doygunluğu artırmak veya soğuk renk kaymasını ısıtmak için kullanın.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo video ekolayzır" image="/docs/guide/evervideo/img/evervideo-video-equalizer.webp" >}}
{{< /cards >}}

## Video Ölçekleme Modu

Videonun ekranı nasıl dolduracağını seçin:

- **Ekrana sığdır** — orijinal en boy oranı korunur; gerektiğinde siyah çubuklar eklenir.
- **Ekranı doldur** — gerekirse video kırpılarak tüm ekran doldurulur.
- **Doldurmak için uzat** — video, gerekirse bozularak ekranı dolduracak şekilde gerilir.
- **Orijinal** — yerel çözünürlük 1:1 olarak korunur.

## Video Döndürme

Yanlış yönlendirmeyle kaydedilmiş videolar için **Ses ve video ayarları → Video → Video döndürme modu** seçeneğini seçin ve oynatıcıdan ayrılmadan resmi döndürmek için **0°**, **90°**, **180°** veya **270°** seçin.

## Donanım Kod Çözme (H.264 ve HEVC)

Evervideo, desteklenen cihazlarda H.264 ve HEVC'yi donanımla çözer ve diğer her şey için FFmpeg yazılım kod çözmesini kullanır. Donanım kod çözme daha hızlıdır, daha az batarya kullanır ve daha serin çalışır. Bunu değiştirmek için bir ayar yoktur — Evervideo, kod çözücüyü dosyaya ve cihaza göre otomatik olarak seçer.

## VR 360° Görüntü Alanı

360° küresel videoları izlemek için oynatıcıda **Ses ve video ayarları → Video → Video görüntüleme modu**'nu açın ve **VR Modu**'nu seçin — cihazınızı döndürmek görüş açısını değiştirir. Ekranı bir VR başlığı için bölmek üzere **VR Box Modu**'nu, normal düz görünüme dönmek için **Standart mod**'u seçin. Aynı seçenek **Ayarlar → Multimedya Oynatıcı → Video** bölümünde de mevcuttur.

## Oynatma Hızı

Oynatma hızını değiştirmek için oynatıcı araç çubuğundaki Hız kontrolüne dokunun — analiz için yavaşlatın (0,25× veya 0,5×) veya öğreticiler ve dersler için hızlandırın (1,25×, 1,5×, 2× ve 3×'e kadar). Daha ince ayarlamalar için hassas moda geçmek üzere Hız ekranının sağ üst köşesindeki yapılandırma simgesine dokunun. Parça başına perde düzeltmesi de mevcuttur.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo ana araç çubuğundaki oynatma hızı" image="/docs/guide/evervideo/img/evervideo-media-player-playback-speed-on-main-toolbar.webp" >}}
{{< /cards >}}

## Oynatıcı Kuyruğu

Oynatıcı kuyruğunuzu görmek için oynatıcıdaki kuyruk düğmesine dokunun. Kuyruktaki her videonun daha fazla eylemi vardır — bunları görüntülemek için üç noktaya dokunun. Kuyruktaki bir videoyu yeniden sıralamak için başlığın yanındaki yeniden sıralama göstergesini kullanın ve yeni bir konuma sürükleyin.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo oynatma kuyruğu" image="/docs/guide/evervideo/img/evervideo-playback-queue.webp" >}}
{{< /cards >}}

## Uyku Zamanlayıcısı

Ayarlar → Multimedya Oynatıcı → Uyku Zamanlayıcısı'nı açın, açık konuma getirin ve oynatmanın otomatik olarak durmadan önce ne kadar süre devam etmesini istediğinizi seçin. Ayrıca Ayarlar → Multimedya Oynatıcı → Kişiselleştirme → Ana ekrandaki işlemler aracılığıyla Uyku Zamanlayıcısı düğmesini doğrudan ana oynatıcı ekranına ekleyebilirsiniz.

## Oynatıcı Yer İmleri

Uzun videolarda yerinizi kaydedin — dersler, video üzerindeki sesli kitaplar, öğreticiler, saatlik YouTube indirmeleri — Daha fazla eylem menüsünden Yer İmi Ekle'ye dokunarak. Yer imleri videonun Daha fazla eylem → Yer İmleri listesinde görünür ve oturumlar arasında devam eder.

## Daha Fazla Eylem Menüsü

Ek işlevlere erişmek için oynatıcıdaki **Daha fazla eylem "..."** düğmesine dokunun.

- **Oynatmaya Devam Et** — kuyruğu son konumdan devam ettirin.
- **Ara** — kuyruğunuzda belirli bir videoyu bulun.
- **Yer İmleri** — yer imlerini görüntüleyin ve atlayın.
- **Hız** — oynatma hızını ayarlayın.
- **Son Kullanılanlar** — son oynatılan videolar.
- **Favoriler** — favori olarak işaretlenmiş videolar.
- **Ses Ekolayzırı** — ses ekolayzırını etkinleştirin.
- **Ses ve video ayarları** — varsayılan olarak ana oynatıcı ekranındaki bir düğme (ana ekrandan kaldırırsanız Daha fazla eylem menüsüne taşınır). **Video**, **Ses**, **Altyazılar**, **Cihazlar** ve **Genel** sekmeleri video ekolayzırını, ses / video / altyazı parçası seçimini, altyazı dosyasını ve yazı tipi boyutunu, video döndürme modunu ve video ölçekleme modunu içerir.
- **Resim İçinde Resim'i Etkinleştir** — PiP moduna girin.
- **AirPlay** / **Chromecast** — bir cihaza gönderin.
- **Uyku Zamanlayıcısı** — oynatmayı durdurmak için bir zamanlayıcı ayarlayın.
- **Kuyruğu Oynatma Listesine Kaydet** — mevcut kuyruğu yeni bir oynatma listesi olarak kaydedin.
- **Kuyruğu Sil** — kuyruğu temizleyin ve oynatmayı durdurun.
- **Ayarlar** — doğrudan oynatıcı ayarlarına atlayın.
- **Yardım** — rehberlik açın.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo oynatıcı Daha Fazla Eylem ekranı" image="/docs/guide/evervideo/img/evervideo-media-player-more-actions.webp" >}}
{{< /cards >}}

## Oynatıcı Ayarları

Oynatıcının tam ayarlar ağacı [Ayarlar rehberinde](/docs/guide/evervideo/evervideo-guide-settings/) belgelenmiştir. En çok kullanılan bölümler:

- **Genel** — Tekrarla, Karıştır, Dosya yükleniyor, Oynatma konumunu kaydet, Oynatma kuyruğunu kaydet.
- **Video** — Video parçası, video ekolayzırı, video ölçekleme modu, video döndürme modu, video görüntüleme modu, tercih edilen kare hızı.
- **Ses** — Ses ekolayzır, örnekleme hızı, kanallar, IO tampon süresi, karma mod.
- **Altyazılar** — Altyazı parçası, altyazı dosyası, altyazı yazı tipi boyutu.
- **Cihazlar** (iOS) — AirPlay / Chromecast.
- **Kişiselleştirme** — Multimedya oynatıcı ekran stili (Üst hizalı / Ortaya hizalı / Alt hizalı / Minimal), ana ekrandaki işlemler, kilit ekranındaki oynatma kontrolleri, ileri atla / geri atla.
- **Oynatma Önbelleği** — daha düzgün akış için disk önbelleği.
- **Uyku Zamanlayıcısı** — otomatik durdurma.

## Erişilebilirlik

Evervideo, VoiceOver ile tamamen erişilebilirdir. Her bileşenin iyi tasarlanmış bir etiketi ve açıklaması vardır. VoiceOver etkin olduğunda, uygulama Metin Moduna geçer; böylece yalnızca anlamlı öğeler gösterilir — bu da gezinme hızını ve netliği artırır. Metin Modunu Ayarlar → Erişilebilirlik → Metin Modu'ndan da etkinleştirebilirsiniz.

### VoiceOver ile Kaydırıcıları Ayarlama

1. **Kaydırıcıyı seçin** — VoiceOver onu ilan edene kadar sola veya sağa kaydırın.
2. **Değeri ayarlayın** — kaydırıcıya çift dokunun ve basılı tutun, ardından değeri hızlıca değiştirmek için yukarı veya aşağı sürükleyin. VoiceOver ilerledikçe yeni değeri ilan eder.

Diğer bileşenler, sistem tarafından sağlanan VoiceOver kalıplarını kullanarak beklendiği gibi çalışır.
