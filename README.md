# Firmware lò sấy nông sản

Lò sấy (ESP32-S3 + màn hình ESP32 CYD 3.5") tải bản cập nhật từ kho này: trên lò, vào **Menu → Cập nhật → KIỂM TRA**.

| Đường dẫn | Nội dung |
|---|---|
| `manifest.txt` | Bản mới nhất: phiên bản, tên file, cỡ (byte), MD5; mỗi dòng `note=` (tiếng Việt), `note_en=` (tiếng Anh) là một điểm mới hiện trên lò |
| `v<phiên bản>/LoSay_Controller_S3_v<phiên bản>.bin` | Firmware bộ điều khiển ESP32-S3 |
| `v<phiên bản>/LoSay_HMI_CYD35_v<phiên bản>.bin` | Firmware màn hình |

- Kho phải để **công khai** và dùng nhánh `main`; đừng đổi tên hay xóa file mà `manifest.txt` đang trỏ tới.
- Các file `.bin` này chỉ dùng cho cập nhật qua mạng. Lần đầu, hãy nạp cả hai board bằng cáp USB từ mã nguồn.
