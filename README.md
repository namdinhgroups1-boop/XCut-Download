# XCut

Phần mềm dựng phim cho Windows và macOS bằng tiếng Việt: cắt ghép, phụ đề, dịch, lồng tiếng và xuất phim trong một chương trình.
<img width="1672" height="941" alt="XCut-Banner-10x" src="https://github.com/user-attachments/assets/63864680-8889-442e-be84-6ba8a55ca188" />
<img width="1919" height="1043" alt="Screenshot 2026-12-30 204339" src="https://github.com/user-attachments/assets/63d2f8c4-f2fc-4ace-954a-86021895db7c" />
<img width="862" height="434" alt="Screenshot 2026-12-30 204143" src="https://github.com/user-attachments/assets/4f5ded12-9422-4d5f-98a8-dd31bc298014" />
<img width="1919" height="1043" alt="Screenshot 2026-12-30 203852" src="https://github.com/user-attachments/assets/c38ea2b0-878b-42ab-bf5d-e5b92989cd0f" />
<img width="1919" height="1044" alt="Screenshot 2026-12-30 203800" src="https://github.com/user-attachments/assets/78a77504-446e-44a4-9fac-876151cf6165" />
<img width="1919" height="1045" alt="Screenshot 2026-12-30 204609" src="https://github.com/user-attachments/assets/d2495af0-3378-4328-8ce6-0fc47ac82c33" />
<img width="1896" height="989" alt="Screenshot 2026-12-30 204442" src="https://github.com/user-attachments/assets/0ccff764-6c42-4761-b4f9-13eb4546bea7" />
<img width="394" height="603" alt="Screenshot 2026-12-30 204410" src="https://github.com/user-attachments/assets/413af0f0-a43a-4f65-bc43-5b51ce01999a" />
<img width="1045" height="632" alt="Screenshot 2026-12-30 203910" src="https://github.com/user-attachments/assets/860a8153-ce0a-461e-a3da-becab96267d4" />
<img width="548" height="385" alt="Screenshot 2026-12-29 190026" src="https://github.com/user-attachments/assets/19004ced-8881-4925-b6ca-bf2ccaef678f" />

## Tải về

| Bản | Dành cho | Tải |
| --- | --- | --- |
| **Windows** (khuyên dùng) | Đa số người dùng. File nhẹ; lần đầu tự tải thêm khoảng 581 MB | [XCut-Setup.exe](https://github.com/namdinhgroups1-boop/XCut-Download/releases/latest/download/XCut-Setup.exe) |
| **macOS** | Máy Mac chip Apple (M1 trở lên), macOS 14 trở lên. Lần đầu tải thêm khoảng 610 MB | [XCut-macOS.dmg](https://github.com/namdinhgroups1-boop/XCut-Download/releases/latest/download/XCut-macOS.dmg) |
| **Windows Portable** | Máy không cài được phần mềm. Giải nén là chạy, khoảng 673 MB | [XCut-Portable.zip](https://github.com/namdinhgroups1-boop/XCut-Download/releases/latest/download/XCut-Portable.zip) |

Các đường dẫn trên luôn là bản mới nhất. Mọi bản đã phát hành: [Releases](https://github.com/namdinhgroups1-boop/XCut-Download/releases). Cách cài từng bước: [hướng dẫn cài đặt](HUONG-DAN-CAI-DAT.md).

## Làm được gì

- **Dựng phim** trên timeline nhiều hàng: cắt, ghép, đổi tốc độ, điểm khóa, chuyển cảnh, hiệu ứng, bộ lọc, làm đẹp khuôn mặt.
- **Phụ đề**: quét chữ có sẵn trên hình, nhập và xuất SRT, dịch sang tiếng Việt theo thể loại phim và cách xưng hô.
- **Lồng tiếng** tiếng Việt với 6 giọng có sẵn, đọc ngay trên máy.
- **Auto**: quét, dịch, lồng tiếng rồi đưa xuống timeline trong một lần bấm.
- **Tách nhạc nền** khỏi giọng nói.
- **Thư viện** nhạc, tiếng động, nhãn dán, phông chữ, sóng nhạc, mẫu chữ; tải thêm ngay trong chương trình.
- **Xuất phim** bằng card NVIDIA hoặc chip Apple, hoặc bằng CPU khi máy không có card phù hợp.

## Máy cần có

- Windows 10 hoặc 11, bản 64 bit; hoặc máy Mac chip Apple chạy macOS 14 trở lên. Máy Mac chip Intel không dùng được.
- Ổ đĩa trống khoảng 2 GB.
- Muốn xuất nhanh trên Windows: card NVIDIA, driver bản 570 trở lên.
- Mạng để đăng nhập, dịch và tải thư viện.

Cần tài khoản XCut (đăng nhập bằng Google). Một số tính năng có giới hạn mỗi ngày hoặc cần gói Pro; dịch bằng AI dùng Token. Giá và giới hạn hiện hành xem ở [xcut.vn](https://xcut.vn).

## Tự cập nhật

XCut tự hỏi bản mới khi mở. Có bản mới thì XCut tự tải bản đó, kiểm chữ ký của người phát hành, cài rồi mở lại. File bị sửa dù một byte cũng không được cài.

## Kiểm tra file tải về

Mỗi bản có file `SHA256SUMS.txt`. Mở PowerShell ở thư mục tải về, gõ:

```powershell
Get-FileHash .\XCut-Setup.exe
```

Trên máy Mac mở Terminal, gõ `shasum -a 256 ~/Downloads/XCut-macOS.dmg`.

Dãy chữ số hiện ra phải trùng dòng của file đó trong `SHA256SUMS.txt`.

## Báo lỗi và hỗ trợ

Trong XCut chọn **Trợ giúp > Gửi log lỗi**, hoặc liên hệ qua [xcut.vn](https://xcut.vn). Đừng đăng thông tin tài khoản hay file phim riêng tư lên trang này.

## Bản quyền

XCut là phần mềm thương mại, không phải mã nguồn mở; kho này chỉ để phân phối. Thư viện của bên thứ ba và giấy phép của chúng: [GIAY-PHEP-BEN-THU-BA.md](GIAY-PHEP-BEN-THU-BA.md). Thay đổi qua từng bản: [CHANGELOG.md](CHANGELOG.md).
