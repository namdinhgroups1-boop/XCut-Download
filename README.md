# XCut

Phần mềm dựng phim cho Windows bằng tiếng Việt: cắt ghép, phụ đề, dịch, lồng tiếng và xuất phim siêu mượt, siêu nhanh trong một chương trình.
<img width="1919" height="1044" alt="1" src="https://github.com/user-attachments/assets/955dc09d-8712-4559-9540-bf6c5bd636db" />
<img width="1919" height="1045" alt="2" src="https://github.com/user-attachments/assets/bf513e7b-fe3d-4b7e-9e7e-04295b2db547" />
<img width="1919" height="1044" alt="3" src="https://github.com/user-attachments/assets/0f4cf05e-5543-4115-a661-cc9683394749" />


https://github.com/user-attachments/assets/532836b2-c570-4b96-992c-25522c6f902b




## Tải về

| Bản | Dành cho | Tải |
| --- | --- | --- |
| **Cài đặt** (khuyên dùng) | Đa số người dùng. File nhẹ; lần đầu tự tải thêm khoảng 581 MB | [XCut-Setup.exe](https://github.com/namdinhgroups1-boop/XCut-Download/releases/latest/download/XCut-Setup.exe) |
| **Portable** | Máy không cài được phần mềm. Giải nén là chạy, khoảng 673 MB | [XCut-Portable.zip](https://github.com/namdinhgroups1-boop/XCut-Download/releases/latest/download/XCut-Portable.zip) |

Hai đường dẫn trên luôn là bản mới nhất. Mọi bản đã phát hành: [Releases](https://github.com/namdinhgroups1-boop/XCut-Download/releases). Cách cài từng bước: [hướng dẫn cài đặt](HUONG-DAN-CAI-DAT.md).

## Làm được gì

- **Dựng phim** trên timeline nhiều hàng: cắt, ghép, đổi tốc độ, điểm khóa, chuyển cảnh, hiệu ứng, bộ lọc, làm đẹp khuôn mặt.
- **Phụ đề**: quét chữ có sẵn trên hình, nhập và xuất SRT, dịch sang tiếng Việt theo thể loại phim và cách xưng hô.
- **Lồng tiếng** tiếng Việt với 6 giọng có sẵn, đọc ngay trên máy.
- **Auto**: quét, dịch, lồng tiếng rồi đưa xuống timeline trong một lần bấm.
- **Tách nhạc nền** khỏi giọng nói.
- **Thư viện** nhạc, tiếng động, nhãn dán, phông chữ, sóng nhạc, mẫu chữ; tải thêm ngay trong chương trình.
- **Xuất phim** bằng card NVIDIA, hoặc bằng CPU khi máy không có card phù hợp.

## Máy cần có

- Windows 10 hoặc 11, bản 64 bit.
- Ổ đĩa trống khoảng 2 GB.
- Muốn xuất nhanh: card NVIDIA, driver bản 570 trở lên.
- Mạng để đăng nhập, dịch và tải thư viện.

Cần tài khoản XCut (đăng nhập bằng Google). Một số tính năng có giới hạn mỗi ngày hoặc cần gói Pro; dịch bằng AI dùng Token. Giá và giới hạn hiện hành xem ở [xcut.vn](https://xcut.vn).

## Tự cập nhật

XCut tự hỏi bản mới khi mở. Bạn bấm **Tải và cài**, XCut tải bộ cài, kiểm chữ ký của người phát hành rồi mới chạy. File bị sửa dù một byte cũng không được cài.

## Kiểm tra file tải về

Mỗi bản có file `SHA256SUMS.txt`. Mở PowerShell ở thư mục tải về, gõ:

```powershell
Get-FileHash .\XCut-Setup.exe
```

Dãy chữ số hiện ra phải trùng dòng của file đó trong `SHA256SUMS.txt`.

## Báo lỗi và hỗ trợ

Trong XCut chọn **Trợ giúp > Gửi log lỗi**, hoặc liên hệ qua [xcut.vn](https://xcut.vn). Đừng đăng thông tin tài khoản hay file phim riêng tư lên trang này.

## Bản quyền

XCut là phần mềm thương mại, không phải mã nguồn mở; kho này chỉ để phân phối. Thư viện của bên thứ ba và giấy phép của chúng: [GIAY-PHEP-BEN-THU-BA.md](GIAY-PHEP-BEN-THU-BA.md). Thay đổi qua từng bản: [CHANGELOG.md](CHANGELOG.md).
