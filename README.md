# Bài 2: Xử Lý Bẫy Ô Nhiễm Standard Output (Stdio Pollution)

## 1. Phân tích nguyên nhân kỹ thuật

Giao thức MCP sử dụng **Stdio Transport** hoạt động bằng cách truyền nhận các thông điệp định dạng JSON-RPC qua 2 luồng:
- Client ghi request JSON vào `stdin` của Server.
- Server ghi response JSON ra `stdout` (System.out).

Mặc định, Spring Boot khi khởi động sẽ in một cái Banner (bằng ký tự ASCII) và rất nhiều dòng Log (bắt đầu bằng thời gian, mức độ INFO...) ra `stdout`.
Khi ứng dụng MCP Client (như Claude Desktop) lắng nghe `stdout` của ứng dụng Spring Boot, nó mong đợi nhận được một chuỗi JSON hợp lệ. Thay vào đó, nó nhận được dòng chữ `  .   ____          _            __ _ _`. Vì đây không phải là JSON hợp lệ, trình phân tích (parser) của Client lập tức văng lỗi: `Failed to parse JSON-RPC message` và ngắt kết nối. Hiện tượng này gọi là **Stdio Pollution (Ô nhiễm đầu ra tiêu chuẩn)**.

## 2. Giải pháp khắc phục (Đã áp dụng trong mã nguồn)

- **Vá mã nguồn Java:** Tắt hoàn toàn Banner bằng `app.setBannerMode(Banner.Mode.OFF)` trong hàm `main`.
- **Vá Logback (`logback-spring.xml`):** Chuyển tất cả log từ `System.out` sang `System.err`. MCP Client chỉ đọc JSON từ `stdout` và bỏ qua luồng báo lỗi `stderr`. Nhờ đó, luồng `stdout` hoàn toàn "sạch" và chỉ chứa JSON-RPC, trong khi lập trình viên vẫn đọc được log trên luồng `stderr` để debug bình thường (thường hiển thị màu đỏ trên IDE console).
