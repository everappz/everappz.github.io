---
title: "Trình phát phương tiện"
date: 2020-02-01
lastmod: 2026-06-01
description: "Tìm hiểu cách sử dụng trình phát phương tiện Evervideo trên iPhone, iPad và Mac. Hình trong hình, giải mã phần cứng H.264 / HEVC, bộ chỉnh âm thanh và video, phụ đề nhúng và bên ngoài, chọn track âm thanh và video, tỷ lệ và xoay video, tốc độ phát lại, hẹn giờ ngủ, AirPlay 2, Google Chromecast, luồng RTSP và trình phát nhỏ gọn luôn hiển thị trên màn hình."
keywords: [
  "hướng dẫn trình phát Evervideo", "cài đặt trình phát video", "bộ chỉnh Evervideo",
  "Picture-in-Picture iPhone", "PiP video iPad", "PiP video Mac",
  "AirPlay 2 video", "Google Chromecast video",
  "phụ đề video iPhone", "phụ đề SRT bên ngoài",
  "trình phát phụ đề ASS SSA", "libass iOS",
  "phụ đề kép học ngôn ngữ",
  "bộ chỉnh video độ sáng độ tương phản", "bộ chỉnh âm thanh trình phát video",
  "khóa xoay trình phát video", "chế độ tỷ lệ video iOS",
  "bộ giải mã H.264 phần cứng iPhone", "bộ giải mã HEVC phần cứng iPad",
  "tốc độ phát lại video", "trình phát video FFmpeg iOS",
  "trình phát RTSP iPhone", "trình phát video nhỏ gọn",
  "trình phát video VR 360 iPhone"
]
tags: ["hướng dẫn", "evervideo", "trình phát", "PiP", "phụ đề", "bộ chỉnh video"]
readingTime: 14
---


Trình phát phương tiện là màn hình chính của ứng dụng nơi bạn điều khiển phát lại và hầu hết các tính năng của Evervideo. Nó phát cả tệp video và âm thanh và được xây dựng trên công cụ phát tùy chỉnh dựa trên FFmpeg với giải mã phần cứng H.264 và HEVC thực hiện công việc nặng nhọc. Hãy khám phá cách sử dụng nó.

## Truy cập trình phát phương tiện

Bạn có thể đến trình phát toàn màn hình từ thanh trình phát nhỏ gọn. Trên iPhone, trình phát nhỏ gọn nằm ở đầu màn hình chính. Trên iPad và Mac, nó ở phía bên trái (hoặc đầu của bảng điều khiển chính). Để thu gọn trình phát toàn màn hình về chế độ xem nhỏ gọn, nhấn nút đóng ở góc dưới bên phải hoặc vuốt xuống. Để hoàn toàn ẩn trình phát nhỏ gọn, nhấn và vuốt xuống một lần nữa.

Trình phát nhỏ gọn vẫn hiển thị trong khi bạn duyệt thư viện, trình quản lý tệp hoặc cài đặt, vì vậy bạn không bao giờ mất video trong khi tìm kiếm video tiếp theo.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Trình phát phương tiện toàn màn hình Evervideo" image="/docs/guide/evervideo/img/evervideo-media-player-fullscreen.webp" >}}
{{< /cards >}}

## Định dạng video và âm thanh được hỗ trợ

Evervideo phát hầu hết mọi container và codec hiện đại thông qua công cụ FFmpeg được tích hợp, với giải mã phần cứng H.264 và HEVC trên các thiết bị được hỗ trợ.

- **Container video:** MP4, M4V, MKV, MOV, AVI, FLV, WMV, ASF, WebM, TS, M2TS, MTS, MPG, MPEG, OGV, 3GP, 3G2, F4V, RM, RMVB, VOB, DAT — và nhiều hơn nữa.
- **Codec video:** H.264 (AVC), H.265 (HEVC), VP9, VP8, AV1, MPEG-2, MPEG-4, MJPEG, ProRes, Theora, WMV — cộng với hầu hết mọi codec khác mà FFmpeg hỗ trợ.
- **Codec âm thanh:** AAC, MP3, FLAC, ALAC, OGG / Vorbis, OPUS, AC-3, EAC-3, DTS, AMR, WMA, APE, TTA, MPC, WV — và nhiều hơn nữa.
- **Định dạng phụ đề:** SRT, VTT (WebVTT), ASS / SSA và track phụ đề văn bản hoặc hình ảnh nhúng.
- **Giao thức phát trực tuyến:** HTTP / HTTPS, HLS (m3u8), RTSP (camera IP và IPTV), và phát trực tiếp tệp qua SMB / WebDAV / FTP / SFTP / NFS / DLNA.

Điều đó bao gồm hầu hết mọi tệp video bạn có thể gặp — bao gồm rip MKV, luồng RTSP camera an ninh và tải xuống AV1 webm.

## Điều khiển phát lại

Ở cuối màn hình trình phát, bạn sẽ thấy các nút Phát, Dừng, Tiếp theo và Trước. Cũng có các nút tùy chọn như Bỏ qua tiến và Bỏ qua lùi (mặc định 10 giây) mà bạn có thể bật trong cài đặt ứng dụng. Giữ nút Tiếp theo / Trước để tua nhanh hoặc tua lùi. Kéo thanh trượt phát lại để chuyển đến bất kỳ vị trí nào.

## Lặp lại và phát ngẫu nhiên

Nhấn nút lặp lại để chuyển đổi giữa các chế độ:

- **Lặp lại: Tất cả** — phát vòng lặp mọi video trong hàng đợi.
- **Lặp lại: Một** — chỉ lặp lại video hiện tại.
- **Lặp lại: Dừng** — dừng phát khi hàng đợi kết thúc.
- **Lặp lại: Đã vô hiệu hóa** — không video nào trong hàng đợi được lặp lại.

Sử dụng nút **Xáo trộn** để ngẫu nhiên hóa thứ tự video trong hàng đợi.

## Hình trong hình (PiP)

Trên iPhone và iPad, Evervideo hỗ trợ đầy đủ Hình trong hình (PiP). Nhấn biểu tượng PiP trên màn hình trình phát hoặc đơn giản chuyển Evervideo vào nền — video tiếp tục phát trong cửa sổ nổi phía trên tất cả các ứng dụng khác. Kéo cửa sổ nổi đến bất kỳ góc nào; chụm để thay đổi kích thước; nhấn một lần để hiển thị các điều khiển phát / dừng / bỏ qua cơ bản; nhấn nút mở rộng nhỏ để quay lại Evervideo đầy đủ.

PiP hoạt động với mọi định dạng video Evervideo phát, bao gồm các tệp phát trực tuyến từ đám mây và luồng RTSP. PiP cũng tiếp tục chạy khi điện thoại bị khóa (tùy thuộc vào cài đặt Tự động khóa).

## Trình phát nhỏ gọn

Trình phát nhỏ gọn là mini-player liên tục vẫn hiển thị ở đầu mọi màn hình trong ứng dụng khi bạn duyệt thư viện, trình quản lý tệp hoặc cài đặt. Nhấn vào đó để mở rộng thành trình phát toàn màn hình; vuốt xuống để thu gọn lại.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Cài đặt video Evervideo từ trình phát nhỏ gọn trên màn hình chính" image="/docs/guide/evervideo/img/evervideo-video-settings-from-compact-player-view-on-the-main-screen.webp" >}}
{{< /cards >}}

## AirPlay 2

Để dùng AirPlay, nhấn nút AirPlay trên trình phát. Evervideo hỗ trợ AirPlay 2, vì vậy bạn có thể phát trực tuyến video lên Apple TV, HomePod hoặc bất kỳ loa hoặc TV thông minh nào tương thích AirPlay 2. Trong cài đặt với nhiều thiết bị AirPlay, bạn có thể định tuyến âm thanh đến nhiều thiết bị nhận đồng thời.

## Google Chromecast

Đối với người dùng Google Cast, biểu tượng Cast xuất hiện trên trình phát. Nhấn vào đó để chọn thiết bị và bắt đầu truyền. Đảm bảo điện thoại và thiết bị nhận Cast đang cùng mạng Wi-Fi. Không phải mọi codec đều được phần cứng Chromecast hỗ trợ — một số tệp có thể cần chuyển mã.

## Luồng RTSP trực tiếp

Evervideo có thể phát các nguồn RTSP trực tiếp — camera IP, camera chuông cửa, luồng IPTV, nguồn phát sóng và bất kỳ URL `rtsp://` nào. Thêm luồng như kết nối RTSP trong Tệp → Liên kết trực tuyến → Thêm liên kết, sau đó nhấn vào để bắt đầu xem. Luồng RTSP hoạt động trong Hình trong hình, trình phát nhỏ gọn và truyền qua AirPlay 2 và Chromecast giống như video thông thường.

## Chọn track âm thanh

Đối với video có nhiều track âm thanh (bình luận, lồng tiếng ngôn ngữ thay thế, track của đạo diễn), nhấn nút Cài đặt âm thanh và video trên trình phát, mở tab Âm thanh và chọn Rãnh âm thanh — sau đó chọn track bạn muốn. Điều này rất cần thiết cho phim nước ngoài, tệp BDMV / MKV với nhiều bản lồng tiếng và nội dung giáo dục với track bình luận.

## Chọn track video

Một số tệp video bao gồm nhiều luồng video (Blu-ray đa góc, bản cắt thay thế). Chọn Rãnh video trong Cài đặt âm thanh và video → Video để chuyển đổi giữa chúng trong khi phát lại.

## Phụ đề — Nội bộ và Bên ngoài

Evervideo cung cấp cho bạn quyền kiểm soát chi tiết đối với phụ đề:

- **Rãnh phụ đề** — chọn từ các rãnh được nhúng trong tệp.
- **Tệp phụ đề** — tải tệp `.srt`, `.vtt`, `.ass` hoặc `.ssa` từ thiết bị, iCloud Drive hoặc bất kỳ dịch vụ đám mây đã kết nối nào.
- **Hiển thị Libass** — kiểu dáng ASS / SSA nâng cao (phông chữ, màu sắc, vị trí, hiệu ứng karaoke) được hiển thị chính xác nhờ libass được tích hợp.
- **Kích thước phông chữ phụ đề** — chọn cỡ chữ dùng để hiển thị phụ đề.

Bạn có thể cấu hình tất cả những điều này trong Cài đặt → Trình phát đa phương tiện → Phụ đề trước khi phát lại, hoặc sử dụng Cài đặt âm thanh và video → Phụ đề từ trình phát để chuyển đổi trong khi phát.

## Bộ cân bằng âm thanh

Evervideo bao gồm bộ cân bằng âm thanh đầy đủ để điều chỉnh âm thanh video cho tai nghe, loa hoặc hệ thống hi-fi của bạn. Nhấn biểu tượng bộ cân bằng trên thanh âm lượng (hoặc Cài đặt âm thanh và video → Âm thanh → Bộ cân bằng âm thanh), bật bộ chỉnh với công tắc ở góc trên bên phải, và chọn cài đặt sẵn hoặc kéo thanh trượt để tạo cài đặt sẵn của riêng bạn. Các cài đặt sẵn tùy chỉnh có thể được xuất và nhập để chia sẻ chúng trên các thiết bị hoặc sao lưu.

## Bộ cân bằng video

Để điều chỉnh hình ảnh, Evervideo cung cấp bộ cân bằng video chuyên dụng — điều chỉnh độ sáng, độ tương phản, độ bão hòa và sắc độ trong thời gian thực trong khi phát lại. Giống như bộ cân bằng âm thanh, các cài đặt sẵn video tùy chỉnh có thể được xuất và nhập để chia sẻ hoặc sao lưu. Sử dụng nó để làm sáng cảnh tối trong ngày nắng, tăng độ bão hòa trên nội dung phai màu, hoặc làm ấm màu sắc lạnh.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Bộ cân bằng video Evervideo" image="/docs/guide/evervideo/img/evervideo-video-equalizer.webp" >}}
{{< /cards >}}

## Chế độ tỷ lệ video

Chọn cách video lấp đầy màn hình:

- **Vừa với màn hình** — giữ nguyên tỷ lệ khung hình gốc; thanh đen nơi cần thiết.
- **Lấp đầy màn hình** — lấp đầy toàn bộ màn hình, cắt video nếu cần.
- **Kéo giãn để lấp đầy** — kéo giãn video để lấp đầy màn hình, biến dạng nếu cần.
- **Bản gốc** — giữ độ phân giải gốc 1:1.

## Xoay video

Đối với video được quay sai hướng, chọn **Cài đặt âm thanh và video → Video → Chế độ xoay video** và chọn **0°**, **90°**, **180°** hoặc **270°** để xoay hình ảnh mà không cần rời trình phát.

## Giải mã phần cứng (H.264 và HEVC)

Evervideo giải mã H.264 và HEVC bằng phần cứng trên các thiết bị được hỗ trợ và dùng giải mã phần mềm FFmpeg cho mọi định dạng khác. Giải mã phần cứng nhanh hơn, tiêu thụ ít pin hơn và chạy mát hơn. Không có cài đặt nào để chuyển đổi — Evervideo tự động chọn bộ giải mã dựa trên tệp và thiết bị.

## Cổng nhìn VR 360°

Để xem video cầu 360°, mở **Cài đặt âm thanh và video → Video → Chế độ hiển thị video** trên trình phát và chọn **Chế độ VR** — xoay thiết bị sẽ thay đổi góc nhìn. Chọn **Chế độ VR Box** để chia đôi màn hình cho kính VR, hoặc **Chế độ tiêu chuẩn** để quay lại chế độ xem phẳng thông thường. Tùy chọn tương tự cũng có trong **Cài đặt → Trình phát đa phương tiện → Video**.

## Tốc độ phát lại

Nhấn điều khiển Tốc độ trên thanh công cụ trình phát để thay đổi tốc độ phát lại — làm chậm để phân tích (0,25× hoặc 0,5×) hoặc tăng tốc cho hướng dẫn và bài giảng (1,25×, 1,5×, 2× và lên đến 3×). Nhấn biểu tượng cấu hình ở góc trên bên phải của màn hình Tốc độ để chuyển sang chế độ chính xác với các điều chỉnh tinh tế hơn. Cũng có sẵn hiệu chỉnh tông điệu theo từng track.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Tốc độ phát lại Evervideo trên thanh công cụ chính" image="/docs/guide/evervideo/img/evervideo-media-player-playback-speed-on-main-toolbar.webp" >}}
{{< /cards >}}

## Hàng đợi trình phát

Để xem hàng đợi trình phát, nhấn nút hàng đợi trên trình phát. Mỗi video trong hàng đợi có thêm hành động — nhấn ba chấm để xem chúng. Để sắp xếp lại video trong hàng đợi, sử dụng chỉ báo sắp xếp lại gần tiêu đề và kéo đến vị trí mới.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Hàng đợi phát lại Evervideo" image="/docs/guide/evervideo/img/evervideo-playback-queue.webp" >}}
{{< /cards >}}

## Hẹn giờ ngủ

Mở Cài đặt → Trình phát đa phương tiện → Hẹn giờ ngủ, bật nó và chọn thời gian bạn muốn phát lại tiếp tục trước khi tự động dừng. Bạn cũng có thể thêm nút Hẹn giờ ngủ trực tiếp vào màn hình trình phát chính qua Cài đặt → Trình phát đa phương tiện → Cá nhân hóa → Hành động trên màn hình chính.

## Dấu trang trình phát

Lưu vị trí của bạn trong các video dài — bài giảng, sách nói-trên-video, hướng dẫn, tải xuống YouTube dài hàng giờ — bằng cách nhấn Thêm dấu trang từ menu Thêm hành động. Dấu trang xuất hiện trong danh sách Thêm hành động → Dấu trang của video và tồn tại giữa các phiên.

## Menu Thêm hành động

Nhấn nút **Thêm hành động «...»** trên trình phát để truy cập các chức năng bổ sung.

- **Tiếp tục phát lại** — tiếp tục hàng đợi từ vị trí cuối cùng.
- **Tìm kiếm** — tìm video cụ thể trong hàng đợi.
- **Dấu trang** — xem và chuyển đến các dấu trang.
- **Tốc độ** — điều chỉnh tốc độ phát lại.
- **Gần đây** — các video đã phát gần đây.
- **Yêu thích** — các video yêu thích.
- **Bộ cân bằng âm thanh** — kích hoạt bộ cân bằng âm thanh.
- **Cài đặt âm thanh và video** — mặc định là một nút trên màn hình trình phát chính (nút này chuyển vào Thêm hành động nếu bạn xóa nó khỏi màn hình chính). Các tab **Video**, **Âm thanh**, **Phụ đề**, **Thiết bị** và **Chung** của nó chứa bộ cân bằng video, lựa chọn rãnh âm thanh / video / phụ đề, tệp phụ đề và kích thước phông chữ, chế độ xoay video và chế độ co giãn video.
- **Kích hoạt Chế độ Hình trong Hình** — vào chế độ PiP.
- **AirPlay** / **Chromecast** — gửi đến thiết bị.
- **Hẹn giờ ngủ** — đặt bộ hẹn giờ để dừng phát lại.
- **Lưu hàng đợi thành danh sách phát** — lưu hàng đợi hiện tại như danh sách phát mới.
- **Xóa hàng đợi** — xóa hàng đợi và dừng phát lại.
- **Cài đặt** — chuyển thẳng đến cài đặt trình phát.
- **Trợ giúp** — mở hướng dẫn.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Màn hình Thêm hành động trình phát Evervideo" image="/docs/guide/evervideo/img/evervideo-media-player-more-actions.webp" >}}
{{< /cards >}}

## Cài đặt trình phát

Cây cài đặt trình phát đầy đủ được ghi lại trong [hướng dẫn Cài đặt](/docs/guide/evervideo/evervideo-guide-settings/). Các phần được sử dụng nhiều nhất:

- **Chung** — Lặp lại, Xáo trộn, Đang tải tệp, Lưu vị trí phát lại, Lưu hàng đợi phát lại.
- **Video** — Rãnh video, bộ cân bằng video, chế độ co giãn video, chế độ xoay video, chế độ hiển thị video, số khung hình/giây ưu tiên.
- **Âm thanh** — Bộ cân bằng âm thanh, tần số lấy mẫu, kênh, thời lượng bộ đệm IO, chế độ hỗn hợp.
- **Phụ đề** — Rãnh phụ đề, tệp phụ đề, kích thước phông chữ phụ đề.
- **Thiết bị** (iOS) — AirPlay / Chromecast.
- **Cá nhân hóa** — Kiểu màn hình trình phát đa phương tiện (Kiểu căn lề trên / Kiểu canh giữa / Kiểu căn dưới cùng / Phong cách tối giản), hành động trên màn hình chính, điều khiển phát lại trên màn hình khóa, tua tới / tua lùi.
- **Bộ nhớ đệm phát lại** — Bộ nhớ đệm đĩa để phát trực tuyến mượt hơn.
- **Hẹn giờ ngủ** — Dừng tự động.

## Khả năng tiếp cận

Evervideo hoàn toàn có thể tiếp cận với VoiceOver. Mọi thành phần đều có nhãn và mô tả được thiết kế tốt. Khi VoiceOver hoạt động, ứng dụng chuyển sang Chế độ văn bản để chỉ hiển thị các yếu tố có ý nghĩa — cải thiện tốc độ điều hướng và sự rõ ràng. Bạn cũng có thể kích hoạt Chế độ văn bản trong Cài đặt → Trợ năng → Chế độ văn bản.

### Điều chỉnh thanh trượt với VoiceOver

1. **Chọn thanh trượt** — vuốt sang trái hoặc phải cho đến khi VoiceOver thông báo nó.
2. **Điều chỉnh giá trị** — nhấp đúp và giữ thanh trượt, sau đó kéo lên hoặc xuống để thay đổi giá trị nhanh chóng. VoiceOver thông báo giá trị mới khi bạn thay đổi.

Các thành phần khác hoạt động như mong đợi, sử dụng các mẫu VoiceOver do hệ thống cung cấp.
