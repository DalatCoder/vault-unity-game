## Cài đặt Unity Hub, Unity Editor và Visual Studio Code

### Tải xuống Unity Hub

Unity Hub là công cụ quản lý tất cả các phiên bản Unity và dự án của bạn.

**Các bước thực hiện:**

- Truy cập `unity.com/download`
- Click vào nút download lớn để tải Unity Hub installer
- Chạy file installer và làm theo hướng dẫn cài đặt
- Có thể yêu cầu tạo tài khoản Unity (miễn phí)
- Đăng nhập vào Unity Hub sau khi cài đặt xong


### Cài đặt Unity Editor

**Phiên bản được khuyến nghị:**

- Sử dụng Unity 6 hoặc phiên bản mới hơn
- Nếu gặp vấn đề, có thể quay lại sử dụng Unity 6 để đảm bảo tương thích

**Cách cài đặt:**

- Trong Unity Hub, vào tab "Installs"
- Click "Install Editor" ở góc trên bên phải
- Chọn "Official Releases"
- Tìm Unity 6 (có thể có nhãn LTS - Long Term Support)
- Click "Install"

**Tùy chọn cài đặt bổ sung:**

- **WebGL Build Support**: Được khuyến nghị để xuất game chạy trên web browser
- **Microsoft Visual Studio Community**: Không bắt buộc vì khóa học sử dụng VS Code
- **Android/iOS Build Support**: Không cần thiết cho khóa học này
- Có thể quay lại cài đặt thêm các module này sau


### Cài đặt Visual Studio Code

**Lý do chọn VS Code:**

- Giao diện giống nhau trên Windows và Mac
- Đảm bảo màn hình của học viên giống với giảng viên

**Cách cài đặt:**

- Truy cập trang web Visual Studio Code
- Download phiên bản phù hợp với hệ điều hành
- Chạy installer và làm theo hướng dẫn
- Cài đặt VS Code sẽ được hướng dẫn chi tiết trong bài học tiếp theo


### Hiểu về Game Engine và Code Editor

**Game Engine (Unity):**

- Một trong nhiều game engine khác (Unreal, Godot, Game Maker...)
- Giao diện trực quan để tạo game
- Cung cấp các hệ thống có sẵn:
    - [[Physics System]] (hệ thống vật lý)
    - [[Rendering System]] (hệ thống đồ họa)
    - [[Audio System]] (hệ thống âm thanh)
- Giúp tiết kiệm thời gian phát triển đáng kể

**Code Editor (Visual Studio Code):**

- Nơi viết code để điều khiển game engine
- Cung cấp các tính năng hỗ trợ:
    - Syntax highlighting (tô màu cú pháp)
    - Error checking (kiểm tra lỗi)
    - Code suggestions (gợi ý code)


### Cách kết nối Unity và VS Code

**Quy trình làm việc:**

- Viết code trong Visual Studio Code
- Tạo các file C\# (gọi là [[Scripts]])
- Lưu scripts vào hard drive
- Unity đọc và thực thi các scripts này
- Scripts chứa các lệnh điều khiển game objects

**Ví dụ:**

```csharp
// Script yêu cầu Unity di chuyển đối tượng forward 10 units
transform.Translate(Vector3.forward * 10);
```


### Ghi chú thêm

- Thời gian download phụ thuộc vào tốc độ internet
- Có thể cài đặt thêm các module Unity sau khi cần thiết
- LTS (Long Term Support) là phiên bản được Unity cam kết hỗ trợ lâu dài

***

**Liên kết:** [[Unity Hub]], [[Unity Editor]], [[Visual Studio Code]], [[Game Engine]], [[Code Editor]], [[Scripts]], [[Physics System]], [[Rendering System]], [[Audio System]], [[C\# Programming]]

