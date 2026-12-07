---
date: 2020-01-01
title: 'Flacbox'
description: 'تعرّف على كيفية استخدام Flacbox — مشغّل موسيقى سحابي عالي الدقة يدعم FLAC وDSD وALAC ومدعوم بـ FFmpeg لأجهزة iPhone وiPad وMac. اتصل بـ iCloud Drive وGoogle Drive وDropbox وOneDrive وMEGA وBox وpCloud وSynology وQNAP وNAS وWebDAV وSMB وDLNA. بثّ الصوت عالي الدقة وحمّله، وحرّر البيانات الوصفية، واستمع إلى الكتب الصوتية، وسجّل السماع على Last.fm، واستخدم Apple CarPlay وعناصر واجهة الشاشة الرئيسية، وخصّص المعادل ذا الـ 10 أحزمة.'
keywords: [
  "دليل مستخدم Flacbox", "كيفية استخدام Flacbox", "مشغل موسيقى عالي الدقة iPhone", "مشغل FLAC iPhone",
  "مشغل DSD iOS", "مشغل ALAC Mac", "تطبيق موسيقى بدون ضغط", "مشغل موسيقى سحابي iPhone",
  "مشغل FLAC غير متصل Mac", "مدير مكتبة موسيقى", "محرر علامات صوتية",
  "مشغل FLAC CarPlay", "تطبيق صوت Chromecast", "موسيقى AirPlay 2",
  "عناصر واجهة Flacbox", "Flacbox CarPlay", "مشغل موسيقى FFmpeg iOS",
  "مشغل كتب صوتية iPhone", "إشارات مرجعية صوتية iOS", "تطبيق تصحيح النغمة",
  "معدل عينة الإخراج الصوتي", "DAC خارجي iPhone", "USB DAC Mac",
  "تطبيق موسيقى Synology", "تطبيق موسيقى QNAP", "مشغل موسيقى NAS iPhone",
  "مشغل موسيقى WebDAV", "بث موسيقى SMB", "مشغل موسيقى DLNA",
  "موسيقى iCloud Drive", "Google Drive FLAC", "مشغل FLAC Dropbox",
  "نقل الموسيقى Wi-Fi Drive", "استيراد قائمة M3U", "تسجيل Last.fm"
]
tags: ["flacbox", "دليل", "عالي الدقة", "FLAC", "FFmpeg", "سحابي", "CarPlay", "عناصر واجهة"]
---


### مرحباً بك في دليل Flacbox

Flacbox هو مشغّل موسيقى عالي الدقة لأجهزة iPhone وiPad وMac يتيح لك تحويل التخزين السحابي المفضّل لديك وأجهزة NAS وخوادم الوسائط إلى خدمة بث شخصية.

يتصل Flacbox بقائمة واسعة جداً من المصادر، كلها في تطبيق واحد:

- **التخزين السحابي الشخصي:** iCloud Drive · Google Drive · Dropbox · OneDrive · Box · MEGA · pCloud · Yandex Disk · MediaFire · WD My Cloud Home · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).
- **الخوادم الذاتية:** Plex · Jellyfin · Emby · Subsonic (وكل خادم متوافق مع Subsonic — Airsonic وFunkwhale وGonic وLogitech Media Server وAmpache) · Navidrome · Nextcloud (وownCloud عبر الـ API المشتركة) · Synology Drive · QNAP.
- **بروتوكولات NAS ومشاركة الملفات:** SMB (SMB1 وSMB2 وتلقائي) · WebDAV (HTTP / HTTPS) · FTP / FTPS · SFTP (بكلمة مرور أو مصادقة مفتاح عام) · NFS · DLNA / UPnP (التشغيل والتنزيل). يعمل مع Apple Time Capsule وSynology وQNAP وWD My Cloud وأي مضيف Linux Samba / NFS / SSH، أو مجلد مشترك على Mac أو Windows PC.
- **تخزين الكائنات المتوافق مع S3:** AWS S3 وBackblaze B2 وWasabi وCloudflare R2 وMinIO وDigitalOcean Spaces وأي نقطة نهاية S3-API أخرى.
- **اكتشاف الشبكة المحلية:** يسرد قسم الأجهزة المتاحة تلقائياً كل خدمة Bonjour / mDNS على شبكة Wi-Fi الخاصة بك — Plex وJellyfin وEmby وSynology وQNAP وأجهزة توجيه AirPort المتصلة بمحركات أقراص وTime Capsule — حتى تتمكن من النقر للاتصال دون كتابة عنوان IP.

حيث تقتصر معظم تطبيقات الموسيقى على محرك الصوت المدمج في Apple، يتضمن Flacbox **FFmpeg** إلى جانب برامج الترميز النظامية حتى تتمكن من تشغيل صيغ لا يدعمها iOS افتراضياً — WMA وOGG وOPUS وAPE وDSD وDSF وDFF وTTA وMPC وWV، بالإضافة إلى عائلة MP3 / AAC / M4A / WAV / AIFF / ALAC / FLAC العادية. بالإضافة إلى معدل عينة إخراج صوتي قابل للتهيئة (44.1 / 48 / 64 / 88.2 / 96 كيلوهرتز)، وإخراج متعدد القنوات (أحادي → 5.1 → SDDS → ITU BS.775-1)، وضبط مخزن IO، وتصحيح النغمة، يمنح Flacbox عشاق الصوت تحكماً لا توفره معظم تطبيقات الموسيقى الاستهلاكية.

### استمتع بالبث السلس والتشغيل غير المتصل

يتميّز Flacbox بتخزين مؤقت ذكي للبث السلس ومدير تنزيل مدمج يتيح لك سحب قوائم التشغيل أو الفنانين أو الألبومات أو المجلدات أو المسارات الفردية إلى جهازك للاستخدام غير المتصل. عندما ينخفض التخزين، امسح الملفات المؤقتة بنقرة واحدة واستمر في البث من السحابة. يقوم وضع عدم الاتصال للمجلدات وقوائم التشغيل والألبومات والفنانين أيضاً بمزامنة المسارات الجديدة تلقائياً فور ظهورها في السحابة، لذا تظل مجموعتك غير المتصلة دائماً محدّثة.

### مكتبة موسيقى منظّمة تلقائياً

عند استيراد المسارات الصوتية، يقوم Flacbox بمسح بياناتها الوصفية وتنظيمها في مكتبة موسيقى نظيفة — مجمّعة حسب الأغاني والأغاني غير المشغّلة والألبومات وفناني الألبوم والفنانين والأنواع والملحّنين. استخدم البحث المدمج للعثور على أي شيء في ثوانٍ، والتصفية حسب المصدر (سحابي عبر الإنترنت / غير متصل / الجهاز)، والاختيار بين تخطيطات المكتبة العادية / بالتبويبات. للمكتبات التي تحتوي على تجميعات 'فنانون متعددون'، يوفر Flacbox عروض جميع الألبومات / الألبومات الحصرية / الألبومات الفردية لإظهار النتائج الصحيحة دون ضوضاء.

### إصلاح البيانات الوصفية ووضع علامات على موسيقاك

إذا واجهت علامات تالفة أو ترميزات فوضوية (إشكالية شائعة في الملفات المحوّلة أو القديمة)، يمكن لمحرر علامات ID3 المدمج تنظيفها — يدوياً أو عبر بحث تلقائي في MusicBrainz. يمكنك أيضاً تطبيع ترميزات الأحرف المعطوبة (رائع للعلامات السيريلية أو اليابانية أو الصينية الواردة من أجهزة Windows)، والبحث عن أغلفة الألبومات المفقودة، وكتابة التغييرات مجدداً إلى الملف الأصلي في السحابة تلقائياً. للتحرير الجماعي الأعمق، ثبّت تطبيق Evertag المرافق لدينا.

### نقل سهل من Mac أو PC أو NAS

انقل الموسيقى بين حاسوبك وiPhone أو iPad باستخدام أي من هذه الأدوات: SMB وWebDAV وDLNA وWi-Fi Drive (سحب وإفلات في أي متصفح سطح مكتب) ومشاركة ملفات iTunes / Finder عبر كابل Lightning أو USB-C ومحركات أقراص USB أو iXpand Flash Drives. هل لديك Apple Time Capsule أو WD My Cloud أو Synology أو QNAP أو أي NAS آخر يعرض SMB / WebDAV / DLNA / FTP / SFTP؟ اتصل مرة واحدة وابثّ مكتبتك بالكامل دون استهلاك أي مساحة تخزين على الجهاز.

### خصّص صوتك بالمعادل

يتضمن Flacbox معادلاً بـ 10 أحزمة مع إعدادات مسبقة بأسلوب iPod (Acoustic وBass Booster وClassical وDance وRock وPop وJazz وغيرها)، ومضخم تمهيدي، وإمكانية حفظ إعداداتك المسبقة الخاصة. سواء كنت تضبط صوتاً لزوج من سماعات IEM الاحترافية أو HomePod mini أو نظام صوت السيارة، يمكنك تشكيل الصوت بالطريقة التي تفضّلها تماماً.

### مناسب للكتب الصوتية

يُعدّ Flacbox مشغّل كتب صوتية رائعاً — إشارات مرجعية متعددة لكل مسار، وسرعة تشغيل دقيقة (0.02× إلى 3.00×)، واستئناف التشغيل لمواصلة حيث توقفت بالضبط، وأزرار قفز قابلة للتخصيص، ومؤقت نوم يخفت تدريجياً عند النوم. يتم دعم علامات فصول M4B والملفات الطويلة بالكامل.

### بثّ في أي مكان — بما في ذلك سيارتك وشاشتك الرئيسية

بثّ الموسيقى إلى Apple TV / HomePod عبر AirPlay 2، وأرسلها إلى مكبّرات صوت Google Chromecast والتلفزيونات المدعومة للبثّ، وخذ كل شيء على الطريق مع Apple CarPlay. استخدم عناصر واجهة الشاشة الرئيسية على iPhone وiPad لرؤية المسار الحالي في لمحة، وتسجيل Last.fm للحفاظ على سجل الاستماع عبر التطبيقات.

### الخصوصية والأمان

يستخدم Flacbox فقط حزم SDK الرسمية وعمليات تسجيل الدخول القائمة على OAuth من كل مزوّد سحابي — لا تصل كلمة مرورك أبداً إلى التطبيق. تُحفظ رموز الوصول مشفّرة في iOS Keychain، وجميع عمليات النقل محمية بـ TLS، ويؤدي إلغاء الوصول في حسابك السحابي أو إزالة Flacbox من الجهاز إلى حذف كل شيء فوراً. احمِ مكتبتك برمز مرور اختياري لطبقة إضافية من الخصوصية.

### البدء مع Flacbox

يرشدك هذا الدليل عبر كل جزء من Flacbox على iPhone وiPad وMac — من توصيل الخدمات السحابية وتنظيم مكتبتك ونقل الملفات وإدارة قوائم التشغيل، إلى ضبط المعادل وتهيئة محرك الصوت. استخدم البطاقات أدناه للانتقال مباشرةً إلى القسم الذي تحتاجه.

{{< cards cols="2">}}

{{< ls-card icon="map" link="/docs/guide/flacbox/flacbox-guide-navigation" title="التنقل" subtitle="شريط التبويبات على iPhone، القائمة الجانبية على iPad وMac، المشغّل المصغّر، عناصر الواجهة، CarPlay." >}}

{{< ls-card icon="cloud" link="/docs/guide/flacbox/flacbox-guide-connections" title="الاتصالات" subtitle="iCloud وGoogle Drive وDropbox وOneDrive وNAS وWebDAV وSMB وDLNA." >}}

{{< ls-card icon="collection" link="/docs/guide/flacbox/flacbox-guide-music-library" title="مكتبة الموسيقى" subtitle="الأغاني والألبومات والفنانون والأنواع والملحّنون — مزامنة وبحث وتحرير بيانات وصفية." >}}

{{< ls-card icon="music-note" link="/docs/guide/flacbox/flacbox-guide-playlists" title="قوائم التشغيل" subtitle="إنشاء واستيراد M3U / M3U8 / CUE وإعادة الترتيب والتصدير إلى M3U / CSV / TXT." >}}

{{< ls-card icon="folder" link="/docs/guide/flacbox/flacbox-guide-local-files" title="الملفات المحلية" subtitle="الموسيقى غير المتصلة ومحركات USB وWi-Fi Drive ومدير الملفات والمجلدات غير المتصلة." >}}

{{< ls-card icon="play" link="/docs/guide/flacbox/flacbox-guide-player" title="مشغّل الصوت" subtitle="إخراج عالي الدقة والمعادل وتصحيح النغمة والإشارات المرجعية وAirPlay وChromecast والسرعة ومؤقت النوم." >}}

{{< ls-card icon="adjustments" link="/docs/guide/flacbox/flacbox-guide-settings" title="الإعدادات" subtitle="محرك الصوت والمكتبة ومدير الملفات وCarPlay وعناصر الواجهة والتخصيص واللغة والنسخ الاحتياطي." >}}

{{< ls-card icon="question-mark-circle" link="/docs/faq/flacbox" title="الأسئلة الشائعة" subtitle="اعثر على إجابات لأكثر 50 سؤالاً شائعاً حول Flacbox." >}}

{{< /cards >}}
