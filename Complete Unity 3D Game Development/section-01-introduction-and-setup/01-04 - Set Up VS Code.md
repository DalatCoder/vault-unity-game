## Thiết lập Visual Studio Code cho Unity

### Cấu hình External Script Editor trong Unity

**Truy cập cài đặt:**

- Trong Unity, vào menu **Preferences** (góc trên bên trái)
- Tìm mục **External Tools**
- Chọn **External Script Editor**
- Chọn **Visual Studio Code** từ dropdown menu
- Nếu sử dụng text editor khác, hãy chọn phần mềm tương ứng

**Kết quả:**

- Khi double-click vào script, Unity sẽ tự động mở VS Code
- Thiết lập kết nối giữa Unity và code editor


### Tạo Script test để kiểm tra

**Các bước thực hiện:**

- Right-click trong **Assets** area
- Chọn **Create** > **Scripting** > **Empty C\# Script**
- Đặt tên ngay lập tức (ví dụ: "TestDeleteMe")
- Nhấn Enter để xác nhận
- Double-click script để mở VS Code

**Khi mở VS Code lần đầu:**

- Có thể xuất hiện popup "Do you trust the authors?" - chọn Yes
- Cho phép VS Code thực hiện các thiết lập cần thiết
- Đóng các notification không cần thiết


### Cài đặt Extensions quan trọng

**Truy cập Extensions:**

- Click vào biểu tượng **Extensions** ở sidebar trái
- Hoặc nhấn **Ctrl+Shift+X**

**Extensions được khuyến nghị:**

**1. Unity Extension:**

- Tìm kiếm "unity" trong ô search
- Cài đặt extension đầu tiên: "Unity" (integrates Visual Studio Code with Unity)
- Giúp tích hợp VS Code với Unity environment

**2. Unity Code Snippets:**

- Tìm "Unity Code Snippets by Kleber Silva"
- Cài đặt extension này
- Cung cấp code snippets (đoạn mã mẫu) cho Unity

**3. C\# Extensions (tự động cài đặt):**

- **C\# Dev Kit**: Hỗ trợ phát triển C\#
- **C\# Extension**: Cung cấp syntax highlighting và IntelliSense


### Lợi ích của việc cài đặt Extensions

**Code Intelligence:**

- **Auto-completion**: Gợi ý code khi gõ (ví dụ: gõ "start" sẽ hiện gợi ý `Start()` method)
- **Syntax highlighting**: Tô màu cú pháp code
- **Error detection**: Gạch chân đỏ khi có lỗi syntax
- **Unity-specific recognition**: Nhận diện các Unity classes và methods

**Ví dụ tính năng:**

```csharp
// Khi gõ "start", VS Code sẽ gợi ý:
void Start()
{
    // Auto-generated method
}

// Lỗi syntax sẽ được gạch chân đỏ
Asdf // VS Code không nhận diện từ này
```


### Troubleshooting

**Khi VS Code không hoạt động đúng:**

- Kiểm tra discussions/Q\&A của bài học để tìm hướng dẫn troubleshooting
- Có thể cần reset settings hoặc cài đặt lại extensions
- Tham khảo link troubleshooting được cung cấp trong course materials


### Sử dụng Test Project

**Mục đích của test project:**

- Nơi an toàn để thử nghiệm và break things
- Không ảnh hưởng đến project chính đang làm việc
- Có thể quay lại bất cứ lúc nào để test tính năng mới
- Học hỏi cách Unity hoạt động mà không lo hỏng project

**Ghi chú:**

- Test project này chỉ để làm quen, không dùng trong suốt khóa học
- Có thể xóa sau khi hoàn thành việc setup
- Khuyến khích thử nghiệm và khám phá các tính năng


### Workflow hoàn chỉnh

**Quy trình làm việc với scripts:**

1. Tạo script trong Unity (Assets > Create > C\# Script)
2. Double-click script để mở VS Code
3. VS Code tự động load với các extensions đã cài
4. Code với hỗ trợ auto-completion và error checking
5. Save script trong VS Code
6. Quay lại Unity để sử dụng script

***

**Liên kết:** [[Visual Studio Code]], [[Unity Scripts]], [[C\# Programming]], [[Code Editor Setup]], [[Extensions]], [[External Tools]], [[Auto-completion]], [[Syntax Highlighting]], [[Unity Integration]], [[Troubleshooting]]

