
# SingBox TV

Ứng dụng Tizen cho Smart TV Samsung, dùng để chọn và kết nối tới máy chủ SingBox. Sau khi kết nối, TV mở giao diện phát karaoke và nghe nhạc YouTube.

Máy chủ SingBox nằm ở repo riêng.

## Tính năng

- Quét máy chủ trong mạng LAN của TV.
- Lưu danh sách máy chủ, đặt tên, sửa và xóa.
- Nhập địa chỉ thủ công, kết nối một lần mà không lưu.
- Kiểm tra trạng thái online hoặc không phản hồi của từng máy.
- Quay lại màn hình chọn máy bằng nút Đổi máy chủ hoặc phím Back.

## Yêu cầu

- Tizen Studio (có VS Code extension nếu dùng VS Code)
- TV Samsung hỗ trợ Tizen 2.3 trở lên
- Máy chủ SingBox đang chạy trong cùng mạng với TV

## Cài đặt

1. Clone repo:
   ```bash
   git clone <url-repo>
   ```
2. Mở thư mục `singbox-tizen` bằng Tizen Studio hoặc VS Code.
3. Tạo chứng chỉ ký app trong Tizen Studio (Certificate Manager). Chứng chỉ không được đưa lên git.

## Chạy và cài

- **Simulator:** chọn project, bấm Run as > Tizen Web Simulator Application.
- **TV thật:** bật Developer Mode trên TV, kết nối bằng Device Manager, rồi chọn Run as > Tizen Web Application.

Khi mở app, chọn **Làm mới** để quét mạng LAN. Nếu không thấy máy chủ, dùng **Nhập địa chỉ** hoặc **+ Thêm máy chủ**.

## Cấu trúc

```
singbox-tizen/
  config.xml          cấu hình app và quyền truy cập mạng
  index.html          màn hình chọn máy chủ
  main.js             (để trống)
  css/
  icon.png
  tizen_web_project.yaml
```

## Lưu ý

- Ứng dụng cần quyền `network.get` để đọc IP của TV và quét đúng dải mạng. Nếu build báo lỗi quyền, kiểm tra tên quyền theo tài liệu của model TV.
- Không commit file chứng chỉ (`.p12`, `.pwd`) và thư mục `Debug/`.
- Máy chủ render miễn phí có thể ngủ, lần kết nối đầu có thể mất 30 đến 60 giây.
