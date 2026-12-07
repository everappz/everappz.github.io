---
title: "Cài đặt"
date: 2026-08-20
description: "Tìm hiểu đầy đủ về cài đặt của Everdisk: hồ sơ thiết bị (tên và ảnh đại diện), năm máy chủ kết nối, các quyền kiểm soát truy cập, mã hóa SMB (SMB3/AES), chất lượng ảnh và video, cổng tùy chỉnh, hình thu nhỏ DLNA, các tùy chọn mạng và truyền tệp, các tùy chọn trình quản lý tệp, và Premium."
keywords: ["cài đặt Everdisk", "tên và ảnh đại diện thiết bị", "máy chủ kết nối", "chất lượng ảnh video", "cổng tùy chỉnh HTTP WebDAV FTP", "hình thu nhỏ DLNA", "truyền tệp song song", "xóa tệp vĩnh viễn", "bộ nhớ đệm hình thu nhỏ", "Everdisk Premium"]
tags: ["everdisk", "guide", "settings"]
readingTime: 12
---


Tab **Cài đặt** gộp mọi thứ vào năm khu vực - **Chia sẻ**, **Mạng**, **Trình quản lý tệp**, **Trình xem** và **Giao diện** - cùng với Premium, thông báo, trợ giúp, phản hồi và các liên kết pháp lý. Trang này giải thích chi tiết các cài đặt Chia sẻ, Mạng và Trình quản lý tệp; **Trình xem** chọn trình xem nào sẽ mở các tệp PDF, Word, bảng tính, bản trình chiếu và OpenDocument, còn **Giao diện** đặt chế độ sáng/tối và màu nhấn. Trang này giải thích từng cài đặt và giá trị mặc định của nó.

## Premium

Ở đầu Cài đặt, bạn thấy trạng thái Premium của mình, hoặc một nút **Nâng cấp lên Premium**. Everdisk miễn phí để dùng với một vài giới hạn; một lần mua **Premium Lifetime** duy nhất sẽ gỡ bỏ chúng. Xem [Premium](#premium-lifetime) ở cuối trang này.

## Cài đặt chia sẻ

### Chung

- **Tự động bật chia sẻ thiết bị** -  bắt đầu chia sẻ ngay khi bạn mở ứng dụng. *(Premium.)*
- **Chia sẻ thư mục Tài liệu** - chia sẻ thư mục Tài liệu riêng của ứng dụng. Bật theo mặc định.
- **Thông báo trước khi ngắt kết nối** - nhắc bạn mở lại ứng dụng trước khi hệ thống tạm ngưng nó ở chế độ nền. Tắt theo mặc định; hỏi quyền thông báo trong lần đầu tiên.

### Hồ sơ thiết bị

- **Tên thiết bị** - cái tên mà những thiết bị khác nhìn thấy cho bạn trên mạng. Chạm để chỉnh sửa. *(Premium.)*
- **Ảnh đại diện thiết bị** - biểu tượng và màu nền cho thiết bị của bạn. Bạn có thể chọn một biểu tượng, một nền chuyển sắc, hoặc **chọn ảnh đại diện từ Ảnh**. *(Premium.)*
- **Tạo lại tên và ảnh đại diện** và **Tạo lại ảnh đại diện** - nhận một tên và/hoặc ảnh đại diện ngẫu nhiên mới. *(Miễn phí.)*

### Truy cập

- **Tên đăng nhập** và **Mật khẩu** - yêu cầu đăng nhập cho các kết nối Trình duyệt, Máy tính và Ứng dụng khác.
- **Chỉnh sửa tệp** - cho phép các thiết bị đã kết nối tải lên, đổi tên và xóa. Bật theo mặc định.
- **Thiết bị bị chặn** - quản lý những thiết bị bạn đã chặn.

Xem [Truy cập & Quyền riêng tư](/docs/guide/everdisk/everdisk-guide-access) để biết chi tiết.

### Kết nối

Bật hoặc tắt từng máy chủ. Cả năm đều bật theo mặc định, và mỗi cái đều có một nút thông tin (ⓘ) kèm hướng dẫn kết nối:

- **TV và trung tâm media** (DLNA)
- **Trình duyệt** (HTTP)
- **Máy tính** (WebDAV)
- **Ứng dụng và thiết bị khác** (FTP)
- **Máy tính (Nâng cao)** (SMB) - một ổ đĩa mạng cho Mac, Windows và Linux; trên Mac nó tự hiện lên trong thanh bên Finder. Kết nối duy nhất có thể mã hóa.

### Ảnh

- **Định dạng** - Gốc hoặc Tương thích nhất (JPEG).
- **Chất lượng** - Gốc, Cao, Trung bình hoặc Thấp.

Bất cứ giá trị nào khác Gốc đều sẽ chuyển đổi ảnh khi chúng được chia sẻ, và như vậy chậm hơn. Việc chuyển đổi là một tính năng Premium.

### Video

- **Định dạng** - Gốc hoặc Tương thích nhất (H.264 MP4).
- **Chất lượng** - Gốc, Cao, Trung bình hoặc Thấp.

Ý tưởng giống như với Ảnh: Gốc là nhanh nhất, và việc chuyển đổi là Premium. Hãy giảm chất lượng nếu một chiếc TV đời cũ không phát được một video.

### Nâng cao

- **Cổng HTTP** (mặc định 80), **Cổng WebDAV** (mặc định 8080), **Cổng SMB** (mặc định 4455), **Cổng FTP** (mặc định 2121). DLNA tự chọn cổng của nó. *(Việc thay đổi cổng là Premium; người dùng miễn phí có thể xem các giá trị.)*

### Mã hóa SMB

- **Yêu cầu mã hóa SMB** - mã hóa mọi lần truyền SMB bằng **mã hóa SMB3 (AES)** để không ai khác trong mạng đọc được tệp của bạn. Tắt theo mặc định. Nó cần một **tên đăng nhập và mật khẩu** đã đặt ở trên (kết nối có mã hóa không thể ẩn danh) và một máy khách hỗ trợ SMB3, chẳng hạn Finder trên một chiếc Mac hiện đại hoặc Windows 10 trở lên. Các thay đổi có hiệu lực vào lần bắt đầu chia sẻ tiếp theo. *(Premium.)*

### Hình thu nhỏ DLNA

- **Hiển thị hình thu nhỏ** - đăng các hình xem trước cho TV. Bật theo mặc định (miễn phí).
- Chọn những kích thước cần đăng: **Nhỏ (160 px)**, **Vừa (640 px)**, **Lớn (1024 px)**, **Rất lớn (4096 px)**.

## Cài đặt mạng

- **Truyền tệp** - dùng **Wi-Fi** thôi, hoặc **Wi-Fi và Dữ liệu di động**, cho các lượt tải xuống và tải lên. Mặc định là Wi-Fi.
- **Giới hạn truyền song song** - số lượng lượt truyền chạy cùng một lúc. Mặc định là 5.
- **Truyền nền** -  giữ cho các lượt truyền tiếp tục trong khi bạn dùng các màn hình khác. Bật theo mặc định.
- **Hình thu nhỏ cho tệp** - việc lấy hình thu nhỏ cho các tệp trên thiết bị khác sẽ chỉ dùng Wi-Fi hay cũng dùng cả di động. Mặc định là Wi-Fi.

## Cài đặt trình quản lý tệp

- **Xóa vĩnh viễn tệp** - xóa ngay lập tức mà không cần thùng rác. Tắt theo mặc định. Xem [Truy cập & Quyền riêng tư](/docs/guide/everdisk/everdisk-guide-access).
- **Bộ nhớ đệm hình thu nhỏ** - xem các hình thu nhỏ đã lưu vào bộ nhớ đệm chiếm bao nhiêu dung lượng, và **Xóa bộ nhớ đệm hình thu nhỏ**.

## Thông báo

- **Đặt Lại Tất Cả Thông Báo** - đưa trở lại các biểu ngữ mẹo mà bạn đã đóng. Bạn tìm thấy nó trên màn hình Cài đặt chính, trong mục **Thông báo**.

## Phản hồi và pháp lý

Ở dưới cùng, bạn có thể **Đánh giá ứng dụng này**, **Gửi phản hồi**, **Xem thêm ứng dụng**, và mở **Điều khoản và điều kiện** cùng **Chính sách quyền riêng tư**.

## Premium Lifetime

Everdisk miễn phí để dùng. Một lần mua **Premium Lifetime** duy nhất - một khoản thanh toán một lần, không phải gói đăng ký - sẽ mở khóa:

- **Thư mục không giới hạn** - chia sẻ hơn 5 thư mục.
- **Kết nối không giới hạn** - lưu hơn 10 máy chủ trong tab Thiết bị.
- **Chuyển đổi ảnh và video** - chia sẻ ở bất kỳ chất lượng nào khác Gốc.
- **Cấu hình máy chủ nâng cao** - đặt cổng HTTP, WebDAV, SMB và FTP của riêng bạn, và yêu cầu mã hóa SMB3 (AES) cho các lần truyền SMB.
- **Tự động bật chia sẻ** -  bắt đầu chia sẻ tự động khi bạn mở ứng dụng.
- **Tùy chỉnh thiết bị** - một tên thiết bị, biểu tượng ảnh đại diện, nền chuyển sắc, hay ảnh đại diện tùy chỉnh.

Premium gắn với Apple ID của bạn. Dùng **Khôi phục giao dịch mua** để mở khóa nó trên các thiết bị khác của bạn đã đăng nhập bằng cùng Apple ID.

## Các bước tiếp theo

- [Chia sẻ](/docs/guide/everdisk/everdisk-guide-sharing) - màn hình Chia sẻ một cách chi tiết.
- [Truy cập & Quyền riêng tư](/docs/guide/everdisk/everdisk-guide-access) - mật khẩu, chỉnh sửa và chặn.
- [Câu hỏi thường gặp](/docs/faq/everdisk) - giải đáp nhanh cho những câu hỏi phổ biến.
