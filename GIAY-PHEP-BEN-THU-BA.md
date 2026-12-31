# Phần mềm và dữ liệu của bên thứ ba trong XCut

Bản đầy đủ, kèm nguyên văn từng giấy phép, nằm trong thư mục `giay-phep` của XCut sau khi cài. Nguồn từng file nhạc, tiếng động, nhãn dán nằm trong `NGUON.txt` của mỗi gói thư viện.

## Chương trình và thư viện

| Thành phần | Giấy phép | Mã nguồn |
| --- | --- | --- |
| FFmpeg 8.1, bản dựng của BtbN, không có phần GPL. Là file rời, thay bằng bản tự dựng được | LGPL-3.0 | [FFmpeg](https://github.com/FFmpeg/FFmpeg), [FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) |
| FFmpeg 8.1.4 trên macOS, XCut tự dựng từ mã gốc, không có phần GPL. Là file rời trong `Contents/Frameworks` | LGPL-2.1 trở lên | [FFmpeg n8.1.4](https://github.com/FFmpeg/FFmpeg/tree/n8.1.4) |
| dav1d 1.5.5, LAME 3.100, nằm trong FFmpeg của bản macOS | BSD-2-Clause, LGPL-2.0 | [dav1d](https://github.com/videolan/dav1d/tree/1.5.5), [LAME](https://lame.sourceforge.io) |
| X-Dubbing (`xcut-long-tieng.exe`), có espeak-ng 1.52.0. Là chương trình chạy riêng | GPL-3.0 trở lên | File `X-Dubbing-cho-XCut-V…-Source.zip` trong mỗi [bản phát hành](https://github.com/namdinhgroups1-boop/XCut-Download/releases) |
| GPUI 0.3.0, có bản vá | Apache-2.0 | [zed](https://github.com/zed-industries/zed) |
| ONNX Runtime 1.24.4 | MIT | [onnxruntime](https://github.com/microsoft/onnxruntime) |
| DirectML, thư viện chạy của Visual C++ | Điều khoản phân phối lại của Microsoft | |
| Biểu tượng Lucide | ISC | [lucide](https://github.com/lucide-icons/lucide) |
| Biểu tượng của Chú thích: Phosphor Icons, Tabler Icons | MIT | [phosphor](https://github.com/phosphor-icons/core), [tabler](https://github.com/tabler/tabler-icons) |
| Các thư viện Rust | MIT, Apache-2.0, BSD, ISC, Zlib, Unicode-3.0, CDLA-Permissive-2.0 và tương đương; bản macOS có thêm `option-ext` theo MPL-2.0, dùng nguyên bản | Danh sách trong `THU-VIEN-RUST.txt` |

## Mô hình AI

| Mô hình | Giấy phép |
| --- | --- |
| Tách nhạc hai dòng: UVR-MDX-NET-Inst_HQ_3 | MIT |
| Tách nhạc ba dòng: BandIt v2 của Watcharasupat, Wu, Orife; đã đổi sang ONNX và 16 bit | CC BY-SA 4.0 |
| Đọc chữ: PP-OCRv6 của PaddlePaddle | Apache-2.0 |
| Đọc chữ tiếng Việt: AsterNet 1.0 | MIT |
| Tìm tiếng nói: Silero VAD | MIT |
| Tìm khuôn mặt: YuNet của OpenCV Zoo | MIT |
| Năm giọng đọc: piper-pgl-v4 của CakeByVPBank | MIT |
| Giọng VAIS: Piper, học từ bộ tiếng VAIS1000 | MIT, dữ liệu CC BY 4.0 |
| 25 giọng VieNeu-TTS v3 Turbo, Copyright 2025-2026 Pham Nguyen Ngoc Bao; tải ở lần dùng đầu | Apache-2.0 |
| Bộ giải mã âm thanh MOSS-Audio-Tokenizer-Nano của OpenMOSS-Team; tải ở lần dùng đầu | Apache-2.0 |
| Đổi chữ Việt thành âm: sea-g2p 0.13.1 | Apache-2.0 |
| Tám ảnh mẫu của bộ lọc, hiệu ứng, chuyển cảnh: Wikimedia Commons, bộ PD12M của Spawning | CC0 |

## Thư viện nội dung

| Gói | Giấy phép |
| --- | --- |
| Nhãn dán và GIF từ Noto Emoji | Apache-2.0 |
| Nhãn dán 3D từ Fluent Emoji | MIT |
| Phông chữ từ Google Fonts | SIL Open Font License 1.1 |
| Tiếng động từ Freesound (FSD50K), nhạc và tiếng từ OpenGameArt, chất liệu từ Poly Haven | CC0 1.0 |
| Âm thanh, mẫu, bộ lọc do XCut tự làm | Dùng tự do trong phim làm bằng XCut |
