---
title: "Ayarlar"
date: 2026-08-20
description: "Everdisk ayarlarının eksiksiz bir turu: cihaz profili (ad ve avatar), beş bağlantı sunucusu, erişim denetimleri, SMB şifrelemesi (SMB3/AES), fotoğraf ve video kalitesi, özel portlar, DLNA küçük resimleri, ağ ve aktarım seçenekleri, dosya yöneticisi seçenekleri ve Premium."
keywords: ["Everdisk ayarları", "cihaz adı avatar", "bağlantı sunucuları", "fotoğraf video kalitesi", "özel portlar HTTP WebDAV FTP", "DLNA küçük resimleri", "paralel aktarımlar", "dosyaları kalıcı olarak sil", "küçük resim önbelleği", "Everdisk Premium"]
tags: ["everdisk", "guide", "settings"]
readingTime: 12
---


**Ayarlar** sekmesi her şeyi beş alanda toplar - **Paylaşım**, **Ağ**, **Dosya Yöneticisi**, **Görüntüleyiciler** ve **Görünüm** - ayrıca Premium, bildirimler, yardım, geri bildirim ve yasal bağlantılar. Bu sayfa Paylaşım, Ağ ve Dosya Yöneticisi ayarlarını ayrıntılı olarak açıklar; **Görüntüleyiciler** PDF, Word, elektronik tablo, sunum ve OpenDocument dosyalarını hangi görüntüleyicinin açacağını seçer, **Görünüm** ise açık/koyu modu ve vurgu rengini ayarlar. Bu sayfa her ayarı ve varsayılanını açıklar.

## Premium

Ayarlar'ın en üstünde Premium durumunuzu ya da bir **Premium'a Yükselt** düğmesini görürsünüz. Everdisk birkaç sınırla ücretsiz kullanılır; tek seferlik bir **Premium Lifetime** satın alımı bunları kaldırır. Bu sayfanın sonundaki [Premium](#premium-lifetime) bölümüne bakın.

## Paylaşım ayarları

### Genel

- **Cihaz paylaşımını otomatik başlat** - uygulamayı açar açmaz paylaşmaya başlayın. *(Premium.)*
- **Belgeler Klasörünü Paylaş** - uygulamanın kendi Belgeler klasörünü paylaşın. Varsayılan olarak açık.
- **Bağlantı kesilmeden önce bildir** - sistem uygulamayı arka planda askıya almadan önce size uygulamayı yeniden açmanızı hatırlatın. Varsayılan olarak kapalı; ilk seferinde bildirim izni ister.

### Cihaz Profili

- **Cihaz Adı** - diğer cihazların ağda sizin için gördüğü ad. Düzenlemek için dokunun. *(Premium.)*
- **Cihaz Avatarı** - cihazınız için simge ve arka plan rengi. Bir simge, bir arka plan geçişi seçebilir ya da **Fotoğraflardan bir avatar seçebilirsiniz**. *(Premium.)*
- **Ad ve Avatarı Yeniden Oluştur** ve **Avatarı Yeniden Oluştur** - yeni bir rastgele ad ve/veya avatar alın. *(Ücretsiz.)*

### Erişim

- **Kullanıcı Adı** ve **Parola** - Tarayıcı, Bilgisayar ve Diğer Uygulamalar bağlantıları için oturum açmayı zorunlu kılın.
- **Dosya Düzenleme** - bağlı cihazların yüklemesine, yeniden adlandırmasına ve silmesine izin verin. Varsayılan olarak açık.
- **Engellenen Cihazlar** - engellediğiniz cihazları yönetin.

Ayrıntılar için bkz. [Erişim ve Gizlilik](/docs/guide/everdisk/everdisk-guide-access).

### Bağlantılar

Her sunucuyu açın ya da kapatın. Beşi de varsayılan olarak açıktır ve her birinin bağlantı talimatlarını içeren bir bilgi (ⓘ) düğmesi vardır:

- **TV ve Medya Merkezi** (DLNA)
- **Tarayıcı** (HTTP)
- **Bilgisayar** (WebDAV)
- **Diğer Uygulamalar ve Cihazlar** (FTP)
- **Bilgisayar (Gelişmiş)** (SMB) - Mac, Windows ve Linux için bir ağ sürücüsü; bir Mac'te Finder kenar çubuğunda kendiliğinden görünür. Şifrelenebilen tek bağlantı.

### Fotoğraflar

- **Biçim** - Orijinal ya da En Uyumlu (JPEG).
- **Kalite** - Orijinal, Yüksek, Orta ya da Düşük.

Orijinal dışındaki herhangi bir şey, fotoğrafları paylaşılırken dönüştürür ve bu daha yavaştır. Dönüştürme bir Premium özelliktir.

### Videolar

- **Biçim** - Orijinal ya da En Uyumlu (H.264 MP4).
- **Kalite** - Orijinal, Yüksek, Orta ya da Düşük.

Fotoğraflarla aynı fikir: en hızlısı Orijinaldir ve dönüştürme Premium'dur. Eski bir TV bir videoyu oynatamıyorsa kaliteyi düşürün.

### Gelişmiş

- **HTTP Bağlantı Noktası** (varsayılan 80), **WebDAV Bağlantı Noktası** (varsayılan 8080), **SMB bağlantı noktası** (varsayılan 4455), **FTP Bağlantı Noktası** (varsayılan 2121). DLNA portunu otomatik olarak seçer. *(Portları değiştirmek Premium'dur; ücretsiz kullanıcılar değerleri görebilir.)*

### SMB Şifrelemesi

- **SMB şifrelemesi iste** - her SMB aktarımını **SMB3 şifrelemesiyle (AES)** şifreleyin; böylece ağdaki başka hiç kimse dosyalarınızı okuyamaz. Varsayılan olarak kapalı. Yukarıda ayarlanmış bir **giriş ve parola** (şifreli bağlantılar anonim olamaz) ve SMB3'ü destekleyen bir istemci gerektirir; örneğin modern bir Mac'teki Finder ya da Windows 10 ve sonrası. Değişiklikler bir sonraki paylaşım başlatmanızda etkili olur. *(Premium.)*

### DLNA Küçük Resimleri

- **Küçük Resimleri Göster** - TV'ler için önizleme görüntüleri yayınlayın. Varsayılan olarak açık (ücretsiz).
- Hangi boyutların yayınlanacağını seçin: **Küçük (160 px)**, **Orta (640 px)**, **Büyük (1024 px)**, **Çok Büyük (4096 px)**.

## Ağ ayarları

- **Dosya Aktarımları** - indirmeler ve yüklemeler için yalnızca **Wi-Fi** ya da **Wi-Fi ve Hücresel Veri** kullanın. Varsayılan Wi-Fi.
- **Paralel Aktarım Sınırı** - aynı anda kaç aktarımın çalışacağı. Varsayılan 5.
- **Arka Plan Aktarımları** - diğer ekranları kullanırken aktarımları sürdürün. Varsayılan olarak açık.
- **Dosyalar için Küçük Resimler** - diğer cihazlardaki dosyalar için küçük resimlerin yalnızca Wi-Fi üzerinden mi yoksa hücresel üzerinden de mi getirileceği. Varsayılan Wi-Fi.

## Dosya Yöneticisi ayarları

- **Dosyaları Kalıcı Olarak Sil** - çöp kutusu olmadan anında silin. Varsayılan olarak kapalı. Bkz. [Erişim ve Gizlilik](/docs/guide/everdisk/everdisk-guide-access).
- **Küçük Resim Önbelleği** - önbelleğe alınan küçük resimlerin ne kadar yer kapladığını görün ve **Küçük Resim Önbelleğini Temizle**yin.

## Bildirimler

- **Tüm Bildirim Mesajlarını Sıfırla** - kapattığınız ipucu başlıklarını geri getirin. Bunu ana Ayarlar ekranında, **Bildirimler** altında bulabilirsiniz.

## Geri bildirim ve yasal

En altta **Bu Uygulamayı Değerlendir**, **Geri Bildirim Gönder**, **Daha Fazla Uygulama Al** işlemlerini yapabilir ve **Şartlar ve Koşullar** ile **Gizlilik Politikası**nı açabilirsiniz.

## Premium Lifetime

Everdisk ücretsiz kullanılır. Tek bir **Premium Lifetime** satın alımı - bir abonelik değil, tek seferlik bir ödeme - şunların kilidini açar:

- **Sınırsız Klasör** - 5'ten fazla klasör paylaşın.
- **Sınırsız Bağlantı** - Cihazlar sekmesinde 10'dan fazla sunucu kaydedin.
- **Fotoğraf ve Video Dönüştürme** - Orijinal dışında herhangi bir kalitede paylaşın.
- **Gelişmiş sunucu yapılandırması** - kendi HTTP, WebDAV, SMB ve FTP portlarınızı belirleyin ve SMB aktarımları için SMB3 şifrelemesini (AES) zorunlu kılın.
- **Paylaşımı Otomatik Başlat** - uygulamayı açtığınızda paylaşımı otomatik olarak başlatın.
- **Cihaz Özelleştirme** - özel bir cihaz adı, avatar simgesi, arka plan geçişi ya da fotoğraf avatarı.

Premium, Apple ID'nize bağlıdır. Aynı Apple ID ile oturum açtığınız diğer cihazlarınızda kilidini açmak için **Satın Almaları Geri Yükle**'yi kullanın.

## Sonraki adımlar

- [Paylaşım](/docs/guide/everdisk/everdisk-guide-sharing) - Paylaşım ekranı ayrıntılı olarak.
- [Erişim ve Gizlilik](/docs/guide/everdisk/everdisk-guide-access) - parolalar, düzenleme ve engelleme.
- [SSS](/docs/faq/everdisk) - sık sorulan sorulara hızlı yanıtlar.
