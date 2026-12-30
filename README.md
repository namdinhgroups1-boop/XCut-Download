# XCut

Phần mềm dựng phim cho Windows bằng tiếng Việt: cắt ghép, phụ đề, dịch, lồng tiếng và xuất phim trong một chương trình.
<img width="1919" height="1043" alt="Screenshot 2026-12-30 203852" src="https://github.com/user-attachments/assets/b4f920fd-f828-4bfb-937e-a940764153b1" />
<img width="1045" height="632" alt="Screenshot 2026-12-30 203910" src="https://github.com/user-attachments/assets/5bf37d4a-6d18-4d9c-b007-892d57e92576" />
<img width="862" height="434" alt="Screenshot 2026-12-30 204143" src="https://github.com/user-attachments/assets/86231091-9e8a-4f57-8093-737635fe69ac" />
<img width="1919" height="1043" alt="Screenshot 2026-12-30 204339" src="https://github.com/user-attachments/assets/516b3ff3-7608-4e03-9cce-3a488a14d97d" />
<img width="394" height="603" alt="Screenshot 2026-12-30 204410" src="https://github.com/user-attachments/assets/33aec46d-250d-40f6-beb9-fd85beb130f6" />
<img width="1896" height="989" alt="Screenshot 2026-12-30 204442" src="https://github.com/user-attachments/assets/f5372cab-7909-46a4-8cb6-b35fde85d7de" />
<img width="1919" height="1045" alt="Screenshot 2026-12-30 204609" src="https://github.com/user-attachments/assets/b71b2a37-0eaa-4936-9719-a4cca2ed59b5" />
<img width="1919" height="1044" alt="Screenshot 2026-12-30 203800" src="https://github.com/user-attachments/assets/63230858-2a42-46fd-980a-472e41722747" />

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

XCut tự hỏi bản mới khi mở. Có bản mới thì XCut tự tải bộ cài, kiểm chữ ký của người phát hành, cài rồi mở lại. File bị sửa dù một byte cũng không được cài.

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
