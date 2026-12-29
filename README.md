# XCut

Phần mềm dựng phim cho Windows bằng tiếng Việt: cắt ghép, phụ đề, dịch, lồng tiếng và xuất phim trong một chương trình.


https://github.com/user-attachments/assets/26ca95af-f9ba-4dde-a31c-c0c56ba1b39a

<img width="1919" height="1043" alt="Screenshot 2026-12-29 185948" src="https://github.com/user-attachments/assets/ce8dad55-3edf-4008-91d0-ebec72afca5f" />
<img width="548" height="385" alt="Screenshot 2026-12-29 190026" src="https://github.com/user-attachments/assets/d70fd6e5-cc0c-4993-be64-2568bcf8bb2c" />
<img width="1919" height="1045" alt="2" src="https://github.com/user-attachments/assets/e24f33d7-f0c7-4207-83b7-0b4bfca13ac7" />



## Tải về

| Bản | Dành cho | Tải |
| --- | --- | --- |
| **Cài đặt** (khuyên dùng) | Đa số người dùng. File nhẹ; lần đầu tự tải thêm khoảng 581 MB | [XCut-Setup.exe](https://github.com/namdinhgroups1-boop/XCut-Download/releases/latest/download/XCut-Setup.exe) |
| **Portable** | Máy không cài được phần mềm. Giải nén là chạy, khoảng 673 MB | [XCut-Portable.zip](https://github.com/namdinhgroups1-boop/XCut-Download/releases/latest/download/XCut-Portable.zip) |

Hai đường dẫn trên luôn là bản mới nhất. Mọi bản đã phát hành: [Releases](https://github.com/namdinhgroups1-boop/XCut-Download/releases). Cách cài từng bước: [hướng dẫn cài đặt](HUONG-DAN-CAI-DAT.md).

## Làm được gì
<img width="1672" height="941" alt="Quảng cáo 1" src="https://github.com/user-attachments/assets/2e21c392-7255-4968-9247-50660ff1ed1c" />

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
