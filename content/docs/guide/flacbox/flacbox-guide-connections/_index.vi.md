---
title: "Kết nối"
date: 2020-02-01
description: "Tìm hiểu cách kết nối dịch vụ đám mây và thiết bị NAS với Flacbox. Phát trực tuyến nhạc độ phân giải cao từ iCloud Drive, Dropbox, Google Drive, OneDrive, MEGA, Box, pCloud, Synology Drive, Yandex Disk và nhiều hơn nữa. Sử dụng SMB, WebDAV, DLNA, FTP / SFTP, Wi-Fi Drive, iTunes / Finder File Sharing và USB flash drive."
keywords: [
  "thiết lập đám mây Flacbox", "kết nối Google Drive với Flacbox", "phát trực tuyến SMB",
  "WebDAV iOS player", "ứng dụng nhạc DLNA", "phát trực tuyến âm thanh NAS", "Wi-Fi Drive iPhone",
  "chuyển file sang iPhone", "iTunes File Sharing Flacbox", "kết nối NAS với iPhone",
  "ứng dụng nhạc Synology Drive", "ứng dụng nhạc QNAP", "ứng dụng nhạc Bluesound",
  "Flacbox pCloud", "Flacbox MEGA", "Flacbox OneDrive", "Flacbox Yandex Disk",
  "Flacbox HiDrive", "Flacbox MediaFire", "ứng dụng nhạc scrobbling Last.fm",
  "nhạc iXpand Flash Drive", "USB DAC iPhone"
]
tags: ["hướng dẫn", "flacbox", "kết nối", "đám mây", "NAS"]
readingTime: 12
---


Trên màn hình này, bạn có thể kết nối với tất cả nguồn lưu trữ nhạc. Bạn có thể tích hợp các dịch vụ đám mây phổ biến như Dropbox, Google Drive, iCloud Drive, OneDrive, MEGA, Box, pCloud, Yandex Disk, Synology Drive và nhiều dịch vụ khác, cũng như Mac, PC hoặc NAS qua các giao thức chuẩn. Cho dù bộ sưu tập của bạn nằm trên dịch vụ Dropbox hay NAS cá nhân như Synology, QNAP, Buffalo, Apple Time Capsule hoặc WD My Cloud Home, Flacbox đều kết nối tất cả từ một màn hình duy nhất.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Màn hình Kết nối Flacbox" image="/docs/guide/flacbox/img/connections-main.webp" >}}
{{< /cards >}}

## Kết nối với Lưu trữ Đám mây

- Mở tab **Kết nối**.
- Chọn **Kết nối một dịch vụ lưu trữ đám mây** từ menu.
- Chọn dịch vụ đám mây từ danh sách.
- Nhập thông tin đăng nhập trên trang ủy quyền chính thức của nhà cung cấp, sau đó nhấn **Xong**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Thêm Dịch vụ Lưu trữ Đám mây" image="/docs/guide/flacbox/img/add-cloud-storage.webp" >}}
{{< /cards >}}

Nếu gặp sự cố, hãy kiểm tra kết nối internet và thông tin đăng nhập. Phiên bản Premium của ứng dụng cho phép thêm không giới hạn dịch vụ; phiên bản miễn phí hỗ trợ tối đa ba dịch vụ.

## Dịch vụ Đám mây, Máy chủ Phương tiện và Giao thức được Hỗ trợ

Flacbox hỗ trợ danh sách nguồn nhạc đặc biệt phong phú. Tất cả bên dưới đều có thể truy cập từ một màn hình **Kết nối một dịch vụ lưu trữ đám mây**.

**Lưu trữ đám mây cá nhân:** iCloud Drive · Dropbox · OneDrive · Google Drive · MEGA · Box · pCloud · Yandex Disk · WD My Cloud Home · MediaFire · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).

**Máy chủ tự host:** Plex · Jellyfin · Emby · Subsonic (và mọi máy chủ tương thích Subsonic — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (và ownCloud qua API chia sẻ) · Synology Drive · QNAP.

**NAS và giao thức chia sẻ file:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP · FTPS · SFTP (SSH File Transfer Protocol, mật khẩu hoặc xác thực khóa công khai) · NFS · DLNA / UPnP (phát và tải xuống).

**Lưu trữ đối tượng tương thích S3:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces và bất kỳ endpoint S3-API nào khác.

**Khám phá mạng nội bộ:** phần Thiết bị có sẵn tự động liệt kê mọi dịch vụ Bonjour / mDNS trên Wi-Fi — chỉ cần chạm để kết nối mà không cần nhập địa chỉ IP.

Mỗi kết nối sử dụng **SDK chính thức hoặc giao thức mở** của dịch vụ, với ủy quyền dựa trên OAuth khi được hỗ trợ. Bạn có thể kết nối nhiều tài khoản của cùng một dịch vụ (ví dụ: hai tài khoản Google Drive, một Dropbox cá nhân cùng với một Dropbox công việc, hoặc cả máy chủ Plex lẫn Jellyfin) và duyệt chúng song song trên màn hình Kết nối.

## Bảo mật và Quyền riêng tư

Chúng tôi chỉ sử dụng SDK chính thức và kết nối bảo mật để tương tác với các dịch vụ đám mây đã kết nối. Ứng dụng không thể truy cập tên đăng nhập và mật khẩu của bạn, và mọi hoạt động truyền tải đều được mã hóa TLS.

Khi bạn nhập tên đăng nhập và mật khẩu, ứng dụng hiển thị trang ủy quyền chính thức do nhà cung cấp dịch vụ đám mây cung cấp, và toàn bộ quá trình ủy quyền diễn ra bên ngoài ứng dụng. Sau khi ủy quyền thành công, nhà cung cấp dịch vụ đám mây gửi một auth-token đến ứng dụng, và token đó được dùng để thực hiện các lệnh gọi API.

Auth-token là một khóa kỹ thuật số cho phép ứng dụng bên thứ ba thay mặt bạn tương tác với bộ nhớ đám mây. Token được lưu trên thiết bị trong bộ nhớ hệ thống bảo mật của Apple (Keychain), được mã hóa khi lưu trữ và được bảo vệ bằng mật mã thiết bị hoặc khóa sinh trắc học. Bạn có thể tải tệp từ các dịch vụ đám mây đã kết nối về thiết bị; các tệp đó được đặt trong thư mục Documents của ứng dụng và có thể được xóa bất cứ lúc nào bằng trình quản lý tệp tích hợp.

Ứng dụng không chia sẻ bất kỳ thông tin nào từ các tài khoản đám mây được kết nối của bạn với Everappz, nhà quảng cáo hoặc bất kỳ bên thứ ba nào. Bạn có thể thu hồi quyền truy cập vào tài khoản đám mây bất kỳ lúc nào bằng cách mở trang cài đặt tài khoản trong trình duyệt web.

## Thu hồi Auth-Token

Để thu hồi auth-token, hãy đăng nhập vào tài khoản đám mây trên trình duyệt web và đi tới trang bảo mật hoặc trang ứng dụng đã kết nối. Tại đó, bạn có thể thấy mọi ứng dụng bên thứ ba đã kết nối với tài khoản đám mây và xóa bất kỳ ứng dụng nào nếu bạn không còn muốn sử dụng. Hướng dẫn chi tiết cho tài khoản Google có [tại đây](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account).

Bạn cũng có thể ngắt kết nối tài khoản đám mây bên trong ứng dụng — khi đó, auth-token sẽ bị xóa ngay lập tức khỏi thiết bị. Nếu bạn gỡ cài đặt ứng dụng, tất cả dữ liệu đã tải xuống và token truy cập sẽ tự động bị xóa.

## Ngắt kết nối Lưu trữ Đám mây hoặc Thay đổi Cấu hình

- **Truy cập tùy chọn lưu trữ đám mây** — tìm dịch vụ đã kết nối trong màn hình **Kết nối**.
- **Chạm nút «...»** bên cạnh tiêu đề dịch vụ để mở các tùy chọn bổ sung:
  - **Đổi tên** — thay đổi tên dịch vụ đám mây như hiển thị trong danh sách của bạn.
  - **Cài đặt** — chỉnh sửa cấu hình hoặc dữ liệu xác thực. Đôi khi bạn có thể cần ủy quyền lại dịch vụ đám mây đã kết nối nếu token ủy quyền đã hết hạn.
  - **Ngắt kết nối** — cắt hoàn toàn kết nối giữa ứng dụng và dịch vụ đám mây. Thao tác này xóa tất cả bài hát liên quan đến dịch vụ đó khỏi thư viện nhạc của ứng dụng, nhưng vẫn giữ nguyên chúng trên máy chủ.

## Kết nối với Máy tính hoặc NAS

Bạn cũng có thể kết nối máy tính, NAS cá nhân hoặc các thiết bị mạng khác bằng giao thức SMB, DLNA hoặc WebDAV. Đây là cách dễ nhất để đưa thư viện nhạc gia đình hiện có, dù nằm trên Mac, PC Windows, Synology hay NAS, vào Flacbox mà không cần sao chép gì.

## Kết nối với Máy tính qua SMB

- Nhấn **Kết nối một dịch vụ lưu trữ đám mây → SMB**.
- Nhập địa chỉ IP của máy tính và tên thư mục chia sẻ theo định dạng `smb://computer-ip-address/shared-folder-name`.
- Chọn phiên bản giao thức: **Tự động**, **SMB1** hoặc **SMB2**.
- Nhập thông tin đăng nhập và mật khẩu (nếu cần).
- Nhấn **Xong**.

Nếu kết nối thành công, bạn sẽ thấy bộ nhớ đã kết nối trong phần **Lưu trữ Đám mây**. Hướng dẫn đầy đủ về cách kết nối Mac hoặc PC qua SMB có sẵn [tại đây](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/).

## Kết nối với NAS qua WebDAV

Tất cả các bước giống với SMB, ngoại trừ trường URL. URL phải có định dạng `http://server-name` hoặc `https://server-name` nếu máy chủ hỗ trợ SSL. WebDAV hoạt động với **Synology, QNAP, Nextcloud, ownCloud** và nhiều máy chủ khác, ở bất cứ đâu có endpoint WebDAV.

Hướng dẫn đầy đủ về cách kết nối NAS qua WebDAV có sẵn [tại đây](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac).

## Kết nối với Máy tính hoặc NAS qua DLNA

Bạn cũng có thể chia sẻ thư viện nhạc nằm trên PC Windows hoặc NAS cá nhân bằng giao thức DLNA / UPnP và truy cập thư viện đó trong ứng dụng như mô tả [tại đây](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone). DLNA là giao thức phổ biến, được hỗ trợ rộng rãi, nhưng chỉ cho phép phát hoặc tải nhạc xuống; bạn không thể tải tệp lên hoặc tạo thư mục mới trên máy chủ DLNA.

## Kết nối với NAS hoặc Máy chủ qua FTP, FTPS hoặc SFTP

Flacbox cũng hỗ trợ các giao thức truyền tệp cổ điển. Để kết nối máy chủ qua FTP hoặc FTPS, hãy chạm **Kết nối một dịch vụ lưu trữ đám mây → FTP**, nhập URL máy chủ theo dạng `ftp://server-name` (hoặc `ftps://server-name` cho kết nối mã hóa), cung cấp tên đăng nhập và mật khẩu, rồi chạm **Xong**. Với **SFTP** (SSH File Transfer Protocol), hãy chọn **SFTP** và cung cấp mật khẩu hoặc cặp khóa SSH. Cả hai đều hoạt động với thiết bị NAS, máy chủ Linux và bất kỳ máy chủ nào có dịch vụ FTP / FTPS / SSH.

## Kết nối với NFS Share

Flacbox hỗ trợ **NFS** (Network File System), rất tiện cho máy chủ Linux, máy chủ BSD và các thiết bị NAS ưu tiên chia sẻ thư viện nhạc qua NFS thay vì SMB. Chọn **NFS** trong menu **Kết nối một dịch vụ lưu trữ đám mây**, nhập địa chỉ máy chủ và đường dẫn được xuất, rồi chạm **Xong**.

## Kết nối Plex Media Server

Flacbox có thể kết nối trực tiếp với Plex Media Server và duyệt thư viện nhạc theo Nghệ sĩ, Album, Thể loại và Danh sách phát. Chạm **Kết nối một dịch vụ lưu trữ đám mây → Plex**, đăng nhập bằng tài khoản Plex, chọn máy chủ, và thư viện sẽ xuất hiện cùng với các dịch vụ đám mây của bạn. Các máy chủ Plex trong cùng mạng cục bộ cũng được tự động phát hiện trong mục **Thiết bị có sẵn**.

## Kết nối Máy chủ Jellyfin hoặc Emby

Cả máy chủ đa phương tiện **Jellyfin** (mã nguồn mở) và **Emby** (thương mại) đều hoạt động nguyên bản trong Flacbox. Chạm **Kết nối một dịch vụ lưu trữ đám mây → Jellyfin** hoặc **Emby**, nhập URL máy chủ (dạng như `http://server-ip:8096`) và thông tin đăng nhập, và thư viện nhạc của bạn đã sẵn sàng để phát trực tuyến. Tương tự Plex, các thư viện trong mạng cục bộ được tự động liệt kê trong **Thiết bị có sẵn**.

## Kết nối Máy chủ Subsonic hoặc Navidrome

Flacbox hỗ trợ Subsonic API, nghĩa là ứng dụng hoạt động với chính **Subsonic**, **Navidrome** và mọi máy chủ tương thích Subsonic khác, bao gồm Airsonic, Funkwhale, Gonic, Logitech Media Server (LMS), Ampache. Chạm **Kết nối một dịch vụ lưu trữ đám mây → Subsonic**, nhập URL máy chủ và thông tin đăng nhập, và thư viện sẽ xuất hiện trên màn hình Kết nối. Đây là cách dễ nhất để Flacbox truy cập bộ sưu tập nhạc tự lưu trữ mà không cần mở thư mục chia sẻ bên dưới.

## Kết nối với Lưu trữ Đối tượng Tương thích S3

Dành cho người tự lưu trữ và audiophile dùng bộ nhớ đối tượng trên đám mây, Flacbox có trình kết nối tương thích S3. Chạm **Kết nối một dịch vụ lưu trữ đám mây → S3 storage**, sau đó nhập URL endpoint, khu vực, khóa truy cập, khóa bí mật và tên bucket. Tính năng này hoạt động với AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces và mọi dịch vụ khác cung cấp endpoint S3-API.

## Thiết bị có sẵn

Mục này hiển thị mọi thiết bị trong mạng cục bộ mà bạn có thể kết nối từ Flacbox qua tính năng khám phá Bonjour. Để thiết lập kết nối, hãy làm theo các bước sau:

- Mở ứng dụng và đi đến phần **Thiết bị có sẵn** trong Kết nối.
- Nhấn vào thiết bị bạn muốn kết nối.
- Nếu cần, nhập thông tin đăng nhập để hoàn tất kết nối.

Đây là cách nhanh nhất để tìm thư mục chia sẻ SMB, WebDAV, DLNA trong mạng gia đình mà không cần nhập địa chỉ IP thủ công.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Thiết bị có sẵn trên Mạng nội bộ" image="/docs/guide/flacbox/img/available-devies.webp" >}}
{{< /cards >}}

## Wi-Fi Drive

Wi-Fi Drive là công nghệ tiện lợi cho phép truyền tệp không dây từ máy tính sang thiết bị iOS qua bất kỳ trình duyệt máy tính nào. Để dùng tính năng này hiệu quả, hãy đảm bảo thiết bị và máy tính được kết nối cùng một mạng Wi-Fi. Dưới đây là hướng dẫn từng bước cách sử dụng Wi-Fi Drive.

### Bật Wi-Fi Drive

- Mở ứng dụng và đi đến tab **Kết nối**.
- Chọn **Kết nối bằng Wi-Fi** để truy cập màn hình Wi-Fi Drive chính.
- (Tùy chọn) Đặt tên người dùng và mật khẩu cho máy chủ web nhúng để bảo vệ quyền truy cập.
- Nhấn **Khởi động Wi-Fi Drive** để bật Wi-Fi Drive.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Wi-Fi Drive" image="/docs/guide/flacbox/img/wifi-drive.webp" >}}
{{< /cards >}}

### Truy cập Wi-Fi Drive trên Máy tính

- Trên máy tính (máy để bàn hoặc laptop), hãy mở trình duyệt web (như Chrome, Firefox hoặc Safari).
- Trong thanh địa chỉ của trình duyệt, nhập URL do ứng dụng cung cấp.

### Truyền File Không dây

Khi trang web tương ứng với thiết bị iOS mở ra trong trình duyệt, bạn có thể dễ dàng kéo và thả file từ máy tính lên trang web. File sẽ bắt đầu truyền đến thiết bị iOS và có thể truy cập bên trong Flacbox.

Bạn cũng có thể gắn Wi-Fi Drive trực tiếp trong Finder trên macOS (Đi → Kết nối với máy chủ…) hoặc File Explorer trên Windows (Map Network Drive…) và dùng iPhone hoặc iPad như một ổ đĩa mạng thông thường.

Hướng dẫn chi tiết về cách truyền file không dây qua Wi-Fi Drive có sẵn [tại đây](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## iTunes / Finder File Sharing

iTunes File Sharing (nay là Finder File Sharing trên macOS Catalina trở lên) là một cách khác để chuyển tệp từ máy tính sang thiết bị bằng cáp Lightning hoặc USB-C.

- Kết nối thiết bị với máy tính bằng cáp và chạy **Finder** trên Mac (hoặc **iTunes** trên Windows).
- Mở **Vị trí → Thiết bị đã kết nối → Tệp** và tìm ứng dụng Flacbox.
- Nhấn vào biểu tượng ứng dụng để xem tất cả thư mục chia sẻ.
- Sao chép file từ máy tính vào thư mục chia sẻ bằng kéo thả.

Hướng dẫn chi tiết về cách sử dụng Finder File Sharing có sẵn [tại đây](/docs/howto/how-to-play-local-itunes-files-on-my-iphone/).

## Kết nối USB Flash Drive

Nếu bạn có thẻ SD hoặc ổ USB, bạn có thể kết nối bằng đầu đọc Lightning to USB / SD Card Reader hoặc ổ USB-C (trên iPad và iPhone 15 / 16 / 17 / Pro). Ứng dụng hỗ trợ đầu đọc thẻ được Apple chứng nhận và iXpand Flash Drive. Với iXpand Flash Drive, hãy cắm vào cổng Lightning và mở ứng dụng; bạn sẽ thấy thông báo Đã kết nối thiết bị ngoài và thông tin thiết bị. Chạm vào biểu tượng ổ flash để truy cập thư mục nhạc và chạm vào bất kỳ tệp âm thanh nào để bắt đầu phát.

Hướng dẫn chi tiết về cách kết nối USB flash drive với iPhone có sẵn [tại đây](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it).

## Trình quản lý File

Sau khi đã kết nối một dịch vụ lưu trữ đám mây, hãy chạm vào biểu tượng của dịch vụ để xem tất cả tệp và thư mục có sẵn. Bạn có thể dùng trình quản lý tệp tích hợp để làm việc với các tệp này: tải xuống, đổi tên, di chuyển, tải lên, xóa và nhiều thao tác khác. Khi bạn bắt đầu tải xuống, tệp sẽ xuất hiện trong hàng đợi chuyển tệp. Để mở hàng đợi chuyển tệp, hãy đi tới tab Tệp cục bộ và chạm vào biểu tượng mũi tên xoay ở góc trên bên trái. Tất cả tệp và thư mục đã tải xuống có trong mục Tệp cục bộ.

## Thanh Công cụ Trên cùng

Thanh công cụ trên cùng, nằm thuận tiện bên dưới thanh điều hướng, cung cấp một số hành động hữu ích để truy cập dễ dàng. Bạn có thể hiển thị hoặc ẩn nó bằng cử chỉ vuốt xuống đơn giản.

- **Tìm kiếm** — tìm kiếm nhanh trong thư mục hiện tại, giúp dễ dàng định vị các tệp hoặc thư mục cụ thể.
- **Tiếp tục phát lại** — nếu được bật trong cài đặt ứng dụng, tính năng này khôi phục hàng đợi của trình phát âm thanh và vị trí phát gần nhất cho thư mục hiện tại. Một cách tiện lợi để tiếp tục từ chỗ bạn đã dừng.
- **Phát tất cả** — quét thư mục hiện tại và các thư mục con, sau đó thêm tất cả tệp âm thanh tìm thấy vào một hàng đợi phát mới. Hữu ích khi bạn muốn phát mọi bản nhạc trong một thư mục.
- **Xáo trộn tất cả** — giống Phát tất cả, nhưng xáo trộn các tệp trước khi thêm vào hàng đợi của trình phát âm thanh. Rất phù hợp để khám phá lại một thư mục nhạc cũ.

## Tùy chọn Thư mục

Khi mở một thư mục, bạn sẽ thấy một bộ hành động tiện lợi bằng cách chạm nút **«...»** ở góc trên bên phải.

- **Chọn** — kích hoạt chế độ chọn tệp. Chế độ này cho phép bạn chọn một hoặc nhiều tệp trong thư mục và thực hiện hành động trên toàn bộ lựa chọn.
- **Thư mục mới** — tạo thư mục mới trong thư mục hiện tại. Rất hữu ích để giữ thư viện có cấu trúc rõ ràng.
- **Bật chế độ ngoại tuyến** — bật chế độ ngoại tuyến cho thư mục hiện tại. Chế độ ngoại tuyến không chỉ đơn giản là tải xuống: nó chủ động theo dõi thư mục để phát hiện thay đổi. Nếu bạn thêm tệp mới trực tuyến, chúng sẽ tự động xuất hiện trên thiết bị.
- **Tải lên tệp** — tải tệp từ thiết bị lên thư mục trực tuyến, giúp bạn truy cập chúng từ bất cứ đâu qua cùng dịch vụ đám mây.
- **Tìm kiếm** — tìm các tệp cụ thể trong thư mục hiện tại.
- **Sắp xếp** — sắp xếp tệp theo tên, kích thước, ngày sửa đổi hoặc theo siêu dữ liệu. Chế độ sắp xếp mặc định giống thứ tự trên máy chủ, nhưng bạn có thể thay đổi theo ý thích.
- **Lưới / Danh sách** — chuyển đổi giữa chế độ xem bảng và chế độ xem hình thu nhỏ. Chế độ xem bảng hiển thị danh sách gọn gàng; chế độ hình thu nhỏ hiển thị ảnh xem trước lớn để nhận diện trực quan nhanh chóng.

## Chỉnh sửa File Trực tuyến

Khi cần quản lý nhiều tệp trong bộ nhớ đám mây, hãy dùng **Chế độ chọn** để thao tác nhanh hơn:

- **Kích hoạt Chế độ Chọn** — nhấn nút **«...»** ở góc trên bên phải và chọn **Chọn**.
- **Chọn tệp** — hộp kiểm xuất hiện bên cạnh mọi tệp và thư mục. Chạm để chọn một hoặc nhiều mục.
- **Thực hiện hành động** — sau khi đã chọn tệp hoặc thư mục, bạn có thể dùng Phát tiếp theo, Phát sau, Thêm vào thư viện, Thêm vào danh sách phát, Sao chép, Tải lên, Di chuyển, Đổi tên và Xóa.

Nếu bạn muốn coi bộ nhớ đám mây đã kết nối là chỉ đọc (để tránh xóa nhầm), hãy đặt Cài đặt → Trình quản lý tệp → Chỉnh sửa tệp trực tuyến → Tắt để ẩn mọi thao tác phá hủy khỏi giao diện.

## Hành động File

Nhấn biểu tượng **«...»** bên cạnh tiêu đề file để hiển thị menu hành động:

- **Phát tiếp theo** — chèn tệp vào đầu hàng đợi phát, để tệp được phát ngay sau bản nhạc hiện tại.
- **Phát sau** — thêm file vào cuối hàng đợi phát.
- **Thêm vào thư viện** — đưa tệp vào thư viện nhạc, được sắp xếp theo nghệ sĩ, album, thể loại hoặc nhà soạn nhạc.
- **Thêm vào danh sách phát** — thêm file vào danh sách phát hiện có hoặc tạo mới.
- **Chỉnh sửa thẻ âm thanh** — mở trình chỉnh sửa thẻ tích hợp để sửa siêu dữ liệu. Với tệp trực tuyến, bản nhạc được tải xuống tạm thời, chỉnh sửa, rồi tải lên lại sau khi bạn xác nhận.
- **Thêm vào danh sách yêu thích** — thêm file vào yêu thích để truy cập nhanh.
- **Tải xuống** — tải file hoặc thư mục về thiết bị để dùng ngoại tuyến.
- **Đổi tên** — đổi tên file trực tiếp trên bộ nhớ từ xa.
- **Di chuyển** — chuyển file sang thư mục khác trong lưu trữ đám mây.
- **Mở trong** — xuất tệp sang một ứng dụng tương thích khác. Tệp được tải về thiết bị, sau đó bảng Chia sẻ của hệ thống sẽ xuất hiện.
- **Xóa** — xóa vĩnh viễn file khỏi lưu trữ đám mây. **Không thể hoàn tác hành động này.**

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Thêm Hành động cho File trong Lưu trữ Đám mây Đã kết nối" image="/docs/guide/flacbox/img/more-actions-for-file-in-connected-cloud-storage.webp" >}}
{{< /cards >}}

Nếu danh sách hành động vượt quá không gian màn hình, bạn chỉ cần cuộn xuống trong menu hành động để truy cập thêm các tùy chọn.

## Hành động Thư mục

Với mỗi thư mục trong bộ nhớ đám mây, bạn có nhiều hành động bằng cách chạm biểu tượng **«...»** bên cạnh tiêu đề thư mục. Nếu không thấy tất cả hành động, hãy cuộn xuống để xem thêm.

- **Phát tất cả** — thay thế hàng đợi phát hiện tại bằng mọi mục trong thư mục đã chọn.
- **Phát tiếp theo** — thêm toàn bộ thư mục vào đầu hàng đợi.
- **Phát sau** — thêm nội dung thư mục vào cuối hàng đợi.
- **Thêm vào thư viện** — đưa nội dung thư mục vào thư viện nhạc.
- **Thêm vào danh sách phát** — thêm toàn bộ thư mục vào danh sách phát. Bạn cũng có thể tạo danh sách phát mới; tên của danh sách được tự động điền từ tên thư mục.
- **Thêm vào danh sách yêu thích** — thêm thư mục vào mục yêu thích để truy cập nhanh.
- **Bật chế độ ngoại tuyến** — không chỉ tải xuống đơn giản, tùy chọn này liên tục theo dõi thư mục để tìm tệp mới và tự động tải chúng xuống khi chúng xuất hiện trực tuyến.
- **Tải xuống** — tải xuống tất cả nội dung thư mục để truy cập ngoại tuyến.
- **Đổi tên** — đổi tên thư mục trực tiếp trên bộ nhớ từ xa.
- **Di chuyển** — chuyển thư mục đến vị trí khác trong lưu trữ đám mây.
- **Thêm vào kho lưu trữ** — đóng gói nội dung thư mục thành một file ZIP duy nhất (tính năng Premium).
- **Xóa** — xóa vĩnh viễn thư mục và nội dung của nó. **Không thể hoàn tác hành động này.**

## Truy cập Nhanh

Mục Truy cập nhanh nằm ở đầu màn hình. Mục này giúp bạn truy cập nhanh các tệp yêu thích và mới mở gần đây từ các dịch vụ đám mây đã kết nối. Mỗi khi bạn mở một tệp hoặc thư mục từ đám mây, mục đó sẽ được thêm vào danh sách Mở gần đây. Để xóa danh sách này, hãy mở Gần đây, chạm nút Thêm hành động và chọn Xóa danh sách. Bạn cũng có thể đánh dấu các thư mục nằm sâu là Yêu thích để truy cập nhanh mà không cần duyệt qua cấu trúc thư mục.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Liên kết Trực tuyến và Truy cập Nhanh" image="/docs/guide/flacbox/img/online-links.webp" >}}
{{< /cards >}}

## Dịch vụ Khác

Mục này hiển thị các tính năng bổ sung giúp nâng cao trải nghiệm của bạn. Hiện tại, ứng dụng hỗ trợ scrobble **Last.fm**: khi được kết nối, thống kê phát nhạc của bạn tự động được gửi đến tài khoản Last.fm. Sau đó, bạn có thể truy cập hồ sơ Last.fm để xem phân tích thói quen nghe nhạc và nhận đề xuất nhạc cá nhân hóa. Hướng dẫn thiết lập chi tiết có [tại đây](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Kết nối Last.fm" image="/docs/guide/flacbox/img/last-fm-connect.webp" >}}
{{< /cards >}}
