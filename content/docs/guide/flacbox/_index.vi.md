---
date: 2020-01-01
title: 'Flacbox'
description: 'Tìm hiểu cách sử dụng Flacbox — trình phát nhạc đám mây hỗ trợ FLAC, DSD, ALAC và FFmpeg cho iPhone, iPad và Mac. Kết nối iCloud Drive, Google Drive, Dropbox, OneDrive, MEGA, Box, pCloud, Synology, QNAP, NAS, WebDAV, SMB và DLNA. Phát trực tuyến và tải xuống âm thanh độ phân giải cao, chỉnh sửa siêu dữ liệu, nghe sách nói, scrobble lên Last.fm, sử dụng Apple CarPlay và widget màn hình chính, và tùy chỉnh bộ chỉnh âm 10 dải.'
keywords: [
  "hướng dẫn sử dụng Flacbox", "cách dùng Flacbox", "trình phát nhạc hi-res iPhone", "trình phát FLAC iPhone",
  "trình phát DSD iOS", "trình phát ALAC Mac", "ứng dụng nhạc lossless", "trình phát nhạc đám mây iPhone",
  "trình phát FLAC ngoại tuyến Mac", "quản lý thư viện nhạc", "trình chỉnh sửa thẻ âm thanh",
  "CarPlay FLAC player", "ứng dụng Chromecast âm thanh", "AirPlay 2 nhạc",
  "Flacbox widget", "Flacbox CarPlay", "FFmpeg trình phát nhạc iOS",
  "trình phát sách nói iPhone", "đánh dấu âm thanh iOS", "ứng dụng chỉnh cao độ",
  "tốc độ lấy mẫu đầu ra âm thanh", "DAC ngoài iPhone", "USB DAC Mac",
  "ứng dụng nhạc Synology", "ứng dụng nhạc QNAP", "trình phát nhạc NAS iPhone",
  "trình phát nhạc WebDAV", "phát trực tuyến SMB", "trình phát nhạc DLNA",
  "nhạc iCloud Drive", "Google Drive FLAC", "Dropbox FLAC player",
  "truyền nhạc Wi-Fi Drive", "nhập playlist M3U", "scrobbling Last.fm"
]
tags: ["flacbox", "hướng dẫn", "hi-res", "FLAC", "FFmpeg", "đám mây", "CarPlay", "widget"]
---


### Chào mừng đến với Hướng dẫn Flacbox

Flacbox là trình phát nhạc độ phân giải cao cho iPhone, iPad và Mac, cho phép bạn biến bộ nhớ đám mây, NAS và máy chủ phương tiện yêu thích thành dịch vụ phát trực tuyến cá nhân.

Flacbox kết nối với danh sách nguồn phong phú — tất cả trong một ứng dụng:

- **Lưu trữ đám mây cá nhân:** iCloud Drive · Google Drive · Dropbox · OneDrive · Box · MEGA · pCloud · Yandex Disk · MediaFire · WD My Cloud Home · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).
- **Máy chủ tự host:** Plex · Jellyfin · Emby · Subsonic (và mọi máy chủ tương thích Subsonic — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (và ownCloud qua API chia sẻ) · Synology Drive · QNAP.
- **NAS và giao thức chia sẻ file:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP / FTPS · SFTP (mật khẩu hoặc xác thực khóa công khai) · NFS · DLNA / UPnP (phát và tải xuống). Hoạt động với Apple Time Capsule, Synology, QNAP, WD My Cloud, bất kỳ máy chủ Linux Samba / NFS / SSH, hoặc thư mục dùng chung trên Mac hay Windows PC.
- **Lưu trữ đối tượng tương thích S3:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces và bất kỳ endpoint S3-API nào khác.
- **Khám phá mạng nội bộ:** phần Thiết bị có sẵn tự động liệt kê mọi dịch vụ Bonjour / mDNS trên Wi-Fi — Plex, Jellyfin, Emby, Synology, QNAP, router AirPort có ổ đĩa đính kèm, Time Capsule — chỉ cần chạm để kết nối mà không cần nhập địa chỉ IP.

Trong khi hầu hết các ứng dụng nhạc chỉ dùng engine âm thanh tích hợp của Apple, Flacbox tích hợp **FFmpeg** cùng với các codec hệ thống để bạn có thể phát những định dạng iOS không hỗ trợ sẵn: WMA, OGG, OPUS, APE, DSD, DSF, DFF, TTA, MPC, WV, cùng nhóm MP3 / AAC / M4A / WAV / AIFF / ALAC / FLAC thông thường. Kết hợp với tần số lấy mẫu đầu ra có thể cấu hình (44.1 / 48 / 64 / 88.2 / 96 kHz), đầu ra đa kênh (Mono → 5.1 → SDDS → ITU BS.775-1), tinh chỉnh bộ đệm IO và hiệu chỉnh cao độ, Flacbox mang đến cho audiophile khả năng kiểm soát mà hầu hết các ứng dụng nhạc phổ thông không có.

### Tận hưởng phát trực tuyến mượt mà và phát ngoại tuyến

Flacbox có bộ đệm thông minh cho phát trực tuyến mượt mà và trình quản lý tải xuống tích hợp để bạn có thể tải toàn bộ Danh sách phát, Nghệ sĩ, Album, Thư mục hoặc từng bản nhạc về thiết bị để dùng ngoại tuyến. Khi sắp hết dung lượng, bạn có thể xóa các tệp đã lưu bộ nhớ đệm chỉ với một lần chạm và tiếp tục phát trực tuyến từ đám mây. Chế độ ngoại tuyến cho thư mục, danh sách phát, album và nghệ sĩ cũng tự động đồng bộ các bản nhạc mới ngay khi chúng xuất hiện trên đám mây, nhờ vậy bộ sưu tập ngoại tuyến của bạn luôn được cập nhật.

### Thư viện nhạc được tổ chức tự động

Khi bạn nhập các bản nhạc, Flacbox quét siêu dữ liệu và sắp xếp chúng vào một Thư viện nhạc gọn gàng, được nhóm theo Bài hát, Bài hát chưa phát, Album, Nghệ sĩ album, Nghệ sĩ, Thể loại và Nhà soạn nhạc. Dùng tính năng tìm kiếm tích hợp để tìm mọi thứ trong vài giây, lọc theo nguồn (đám mây trực tuyến / ngoại tuyến / thiết bị) và chọn giữa bố cục thư viện Đơn giản / Dạng tab. Với các thư viện có nhiều tuyển tập “nhiều nghệ sĩ”, Flacbox cung cấp các chế độ xem Tất cả album / Album độc quyền / Album solo riêng để hiển thị đúng kết quả mà không bị nhiễu.

### Sửa siêu dữ liệu và gắn thẻ nhạc

Nếu bạn gặp thẻ bị hỏng hoặc mã hóa lộn xộn (một vấn đề thường gặp với các tệp được rip hoặc tệp cũ), trình chỉnh sửa thẻ ID3 tích hợp có thể làm sạch chúng, thủ công hoặc bằng tra cứu MusicBrainz tự động. Bạn cũng có thể chuẩn hóa mã hóa ký tự bị lỗi (rất hữu ích cho các thẻ tiếng Nga, tiếng Nhật hoặc tiếng Trung đến từ PC Windows), tìm ảnh bìa album còn thiếu và tự động ghi thay đổi trở lại tệp gốc trên đám mây. Để chỉnh sửa hàng loạt chuyên sâu hơn, hãy cài đặt ứng dụng đồng hành Evertag của chúng tôi.

### Dễ dàng chuyển từ Mac, PC hoặc NAS

Chuyển nhạc giữa máy tính và iPhone hoặc iPad bằng bất kỳ công cụ nào sau đây: SMB, WebDAV, DLNA, Wi-Fi Drive (kéo và thả trong bất kỳ trình duyệt máy tính nào), iTunes / Finder File Sharing qua cáp Lightning hoặc USB-C, ổ USB flash hoặc ổ iXpand Flash Drive. Bạn có Apple Time Capsule, WD My Cloud, Synology, QNAP hoặc bất kỳ NAS nào hỗ trợ SMB / WebDAV / DLNA / FTP / SFTP? Hãy kết nối một lần và phát trực tuyến toàn bộ thư viện mà không chiếm dung lượng thiết bị.

### Tùy chỉnh âm thanh với Bộ chỉnh âm

Flacbox có bộ cân bằng 10 dải với các preset theo phong cách iPod (Acoustic, Bass Booster, Classical, Dance, Rock, Pop, Jazz và nhiều preset khác), bộ tiền khuếch đại và khả năng lưu preset của riêng bạn. Dù bạn đang tinh chỉnh cho một cặp tai nghe IEM audiophile, HomePod mini hay dàn âm thanh trên xe, bạn đều có thể định hình âm thanh đúng như ý muốn.

### Thân thiện với sách nói

Flacbox là một trình phát sách nói tuyệt vời: nhiều dấu trang cho mỗi bản nhạc, tốc độ phát điều chỉnh chi tiết (0.02× đến 3.00×), tiếp tục phát lại để nghe tiếp đúng chỗ bạn đã dừng, các nút tua thời gian có thể tùy chỉnh và hẹn giờ ngủ giảm dần âm lượng nhẹ nhàng khi đến giờ đi ngủ. Các điểm đánh dấu chương M4B và tệp dài được hỗ trợ đầy đủ.

### Phát nhạc ở mọi nơi — kể cả trên xe và màn hình chính

Phát nhạc lên Apple TV / HomePod qua AirPlay 2, gửi đến loa Google Chromecast và TV hỗ trợ Cast, và mang mọi thứ theo trên đường với Apple CarPlay. Dùng widget trên Màn hình chính của iPhone và iPad để xem nhanh bản nhạc đang phát, và scrobble Last.fm để lưu giữ lịch sử nghe nhạc của bạn trên nhiều ứng dụng.

### Quyền riêng tư và bảo mật

Flacbox chỉ sử dụng SDK chính thức và đăng nhập dựa trên OAuth của từng nhà cung cấp đám mây, mật khẩu của bạn không bao giờ đến được ứng dụng. Token truy cập được mã hóa trong iOS Keychain, mọi hoạt động truyền tải đều được bảo vệ bằng TLS, và việc thu hồi quyền truy cập trong tài khoản đám mây hoặc xóa Flacbox khỏi thiết bị sẽ xóa mọi thứ ngay lập tức. Bảo vệ thư viện bằng mật mã tùy chọn để tăng thêm một lớp riêng tư.

### Bắt đầu với Flacbox

Hướng dẫn này đưa bạn qua mọi phần của Flacbox trên iPhone, iPad và Mac, từ kết nối dịch vụ đám mây, sắp xếp thư viện, chuyển tệp và quản lý danh sách phát, đến tinh chỉnh bộ cân bằng và cấu hình engine âm thanh. Dùng các thẻ bên dưới để đi thẳng đến phần bạn cần.

{{< cards cols="2">}}

{{< ls-card icon="map" link="/docs/guide/flacbox/flacbox-guide-navigation" title="Điều hướng" subtitle="Thanh tab trên iPhone, Menu trái trên iPad và Mac, mini player, widget, CarPlay." >}}

{{< ls-card icon="cloud" link="/docs/guide/flacbox/flacbox-guide-connections" title="Kết nối" subtitle="iCloud, Google Drive, Dropbox, OneDrive, NAS, WebDAV, SMB, DLNA." >}}

{{< ls-card icon="collection" link="/docs/guide/flacbox/flacbox-guide-music-library" title="Thư viện nhạc" subtitle="Bài hát, Album, Nghệ sĩ, Thể loại, Nhạc sĩ — đồng bộ, tìm kiếm, chỉnh sửa siêu dữ liệu." >}}

{{< ls-card icon="music-note" link="/docs/guide/flacbox/flacbox-guide-playlists" title="Danh sách phát" subtitle="Tạo, nhập M3U / M3U8 / CUE, sắp xếp lại và xuất sang M3U / CSV / TXT." >}}

{{< ls-card icon="folder" link="/docs/guide/flacbox/flacbox-guide-local-files" title="File cục bộ" subtitle="Nhạc ngoại tuyến, USB drive, Wi-Fi Drive, trình quản lý file, thư mục ngoại tuyến." >}}

{{< ls-card icon="play" link="/docs/guide/flacbox/flacbox-guide-player" title="Trình phát âm thanh" subtitle="Đầu ra hi-res, bộ chỉnh âm, cao độ, đánh dấu, AirPlay, Chromecast, tốc độ, bộ hẹn giờ ngủ." >}}

{{< ls-card icon="adjustments" link="/docs/guide/flacbox/flacbox-guide-settings" title="Cài đặt" subtitle="Bộ máy âm thanh, thư viện, trình quản lý file, CarPlay, widget, cá nhân hóa, ngôn ngữ, sao lưu." >}}

{{< ls-card icon="question-mark-circle" link="/docs/faq/flacbox" title="FAQ" subtitle="Tìm câu trả lời cho 50 câu hỏi phổ biến nhất về Flacbox." >}}

{{< /cards >}}
