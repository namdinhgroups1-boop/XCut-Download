# Hướng dẫn cài đặt XCut

## Cài bằng Setup

1. Tải [XCut-Setup.exe](https://github.com/namdinhgroups1-boop/XCut-Download/releases/latest/download/XCut-Setup.exe).
2. Bấm đúp file vừa tải. Windows có thể hiện bảng xanh **Windows protected your PC** vì bộ cài chưa có chứng chỉ ký số: bấm **More info**, rồi **Run anyway**. Muốn chắc file đúng của XCut thì so mã SHA-256 trước, cách làm ở [README](README.md#kiểm-tra-file-tải-về).
3. Đọc điều khoản, bấm **Cài đặt**. Lần đầu bộ cài tải thêm gói nội dung khoảng 581 MB. Đứt mạng thì bấm Thử lại, máy tải tiếp từ chỗ dở.
4. Mở XCut, bấm **Đăng nhập bằng Google**.

## Cài trên máy không có mạng

1. Ở máy có mạng, tải `XCut-Setup.exe` và gói nội dung `XCut-Noi-Dung-….exe` ở trang [Releases](https://github.com/namdinhgroups1-boop/XCut-Download/releases).
2. Chép cả hai file vào cùng một thư mục trên máy cần cài, rồi chạy `XCut-Setup.exe`.

Vẫn cần mạng một lần để đăng nhập.

## Dùng bản Portable

1. Tải [XCut-Portable.zip](https://github.com/namdinhgroups1-boop/XCut-Download/releases/latest/download/XCut-Portable.zip).
2. Bấm chuột phải, chọn **Extract All** để giải nén ra ổ còn trống khoảng 2 GB. Đừng mở chương trình ngay trong file nén.
3. Chạy `xcut-studio.exe` trong thư mục `XCut`.

## Cập nhật

- **Bản cài đặt:** khi mở mà có bản mới, XCut tự tải, cài rồi mở lại, bạn không phải bấm gì. Bấm **Để lần sau** nếu đang vội. Tự hỏi thì chọn **Trợ giúp > Kiểm tra bản mới**. Dự án và cài đặt giữ nguyên. Bản 2.0.3 trở về trước còn phải bấm **Tải và cài** một lần.
- **Bản Portable:** từ V2.0.4 cũng tự cập nhật ngay trong thư mục của nó. Bản cũ hơn thì tải bản mới rồi giải nén thay thư mục cũ. Dự án nằm trong `Video\XCut`, không nằm trong thư mục này.

## Gỡ cài đặt

Mở **Settings > Apps** của Windows, chọn XCut rồi **Uninstall**. Dự án trong `Video\XCut` không bị xóa.

## Hay gặp

| Hiện tượng | Cách xử lý |
| --- | --- |
| Xuất phim chậm | Cập nhật driver NVIDIA lên bản 570 trở lên |
| Không tải được gói nội dung | Kiểm tra mạng rồi bấm Thử lại, hoặc cài theo cách không có mạng ở trên |
| Phần mềm diệt virus chặn | So mã SHA-256; khớp thì cho phép chạy. Không khớp thì xóa file và tải lại từ trang này |
| Lỗi khác | **Trợ giúp > Gửi log lỗi** trong XCut |
