## Làm quen với giao diện Unity thông qua dự án Zany Vehicle

### Tạo dự án Unity mới

**Các bước thực hiện:**

- Mở Unity Hub và chọn tab "Projects"
- Click "New Project" ở góc trên bên phải
- Chọn phiên bản Unity 6
- Chọn template "Universal 3D" (phù hợp cho hầu hết dự án)
- Đặt tên dự án (ví dụ: "My Zany Vehicle")
- Chọn vị trí lưu trữ trên ổ cứng
- Tắt "Connect to Unity Cloud" (không cần thiết lúc này)
- Click "Create Project" và chờ Unity khởi động


### Giao diện Unity cơ bản

**Layout mặc định:**

- Nếu layout không đúng, vào "Layout" > "Default" ở góc trên bên phải
- Có thể resize các cửa sổ bằng cách kéo giữa các panel
- Có thể di chuyển các tab bằng cách drag \& drop

**4 thành phần chính:**

- **[[Hierarchy]]**: Danh sách tất cả game objects trong scene hiện tại
- **[[Scene View]]**: Không gian 3D để chỉnh sửa và xem game objects
- **[[Inspector]]**: Hiển thị thuộc tính và components của object được chọn
- **[[Project]]**: Thư mục assets được lưu trên ổ cứng


### Hiểu về Game Objects và Components

**Game Objects trong scene mặc định:**

- **Main Camera**: Có [[Camera Component]] để render scene
- **Directional Light**: Có [[Light Component]] để chiếu sáng
- **Global Volume**: Liên quan đến rendering effects

**[[Transform Component]]:**

- Mọi game object đều có Transform Component
- Quản lý 3 thuộc tính: Position (vị trí), Rotation (xoay), Scale (tỷ lệ)


### Điều khiển Navigation trong Scene

**Các cách di chuyển camera:**

- **Middle mouse button**: Pan (di chuyển ngang)
- **Alt + Left mouse**: Orbit (xoay quanh object)
- **Alt + Right mouse**: Zoom in/out
- **Right mouse + WASD**: Fly mode (như FPS game)
- **Q**: Di chuyển xuống
- **E**: Di chuyển lên


### Tạo và chỉnh sửa Game Objects

**Tạo objects mới:**

- Right-click trong Hierarchy > "3D Object" > chọn shape (Cube, Cylinder, v.v.)
- Đổi tên object bằng cách click > pause > click lại

**Transform Tools (công cụ biến đổi):**

- **W**: Move Tool (di chuyển) - trục X (đỏ), Y (xanh lá), Z (xanh dương)
- **E**: Rotate Tool (xoay)
- **R**: Scale Tool (thay đổi kích thước)
- **Hold Ctrl**: Snap to increments (khớp theo độ gia tăng cố định)
- **Gray center handle**: Scale tất cả các trục cùng lúc

**Thao tác với values:**

- Có thể nhập số trực tiếp vào các ô Position/Rotation/Scale
- Hover chuột và drag trái/phải để điều chỉnh
- Right-click Transform > "Reset" để về 0,0,0


### Tạo và sử dụng Materials

**Tạo Material:**

- Right-click trong Project tab > "Create" > "Material"
- Đặt tên có ý nghĩa (ví dụ: "Color One", "Wheel Material")

**Chỉnh sửa Material:**

- Chọn material trong Project tab
- Trong Inspector, tìm "Base Map" (trước đây gọi là Albedo)
- Click vào color swatch để mở Color Picker
- Điều chỉnh Hue (màu sắc), Saturation (độ bão hòa), Value (độ sáng)

**Áp dụng Material:**

- Drag material từ Project tab vào object trong Scene
- Hoặc drag vào tên object trong Hierarchy


### Duplicate Objects

**Cách nhân bản:**

- Chọn object cần duplicate
- Nhấn **Ctrl+D** (Windows) hoặc **Cmd+D** (Mac)
- Object mới sẽ xuất hiện với tên có số đếm (ví dụ: "Wheel 1")


### Thực hành: Tạo Zany Vehicle

**Các bước cơ bản:**

- Tạo Cube làm thân xe (car body)
- Scale và position phù hợp
- Tạo Cylinder làm bánh xe
- Rotate 90 độ trên trục X để bánh xe đứng đúng
- Scale cho phù hợp kích thước
- Duplicate để tạo 4 bánh xe
- Tạo materials với màu sắc khác nhau
- Áp dụng materials cho các parts
- Thêm chi tiết: đèn pha, kính chắn gió, v.v.


### Ghi chú thêm

- Đây là bài tập thực hành, không cần hoàn hảo
- Mục tiêu: Làm quen với giao diện và công cụ cơ bản
- Thời gian thực hiện: 5-10 phút
- Khuyến khích chia sẻ screenshot thành quả
- [[Hierarchy]] có thể trông lộn xộn khi thực hành - điều này bình thường

**Sự khác biệt quan trọng:**

- **Assets** (trong Project tab): Files được lưu trên ổ cứng
- **Game Objects** (trong Hierarchy): Objects tồn tại trong scene hiện tại
- Scene được lưu trong thư mục "Scenes" như một file .unity

***

**Liên kết:** [[Unity Interface]], [[Hierarchy]], [[Scene View]], [[Inspector]], [[Project]], [[Game Objects]], [[Transform Component]], [[Camera Component]], [[Light Component]], [[Materials]], [[Navigation Controls]], [[Transform Tools]], [[Duplicate]]

