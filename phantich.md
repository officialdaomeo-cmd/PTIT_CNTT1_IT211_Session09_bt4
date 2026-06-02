1. Môi trường Dev

Mục đích
- Hỗ trợ lập trình viên debug nhanh
- Theo dõi log trực tiếp trên terminal
- Hiển thị chi tiết quá trình chạy ứng dụng

Cấu hình phù hợp
- In log ra Console
- Sử dụng mức DEBUG để thấy đầy đủ thông tin

Lý do
- Dev cần kiểm tra lỗi nhanh trong quá trình code
- Không cần lưu log lâu dài
- Dễ quan sát request, response, query, exception


2. Môi trường Production 
Mục đích
- Lưu log lâu dài để kiểm tra lỗi hệ thống
- Hỗ trợ monitoring và audit
- Tránh đầy ổ cứng server

Cấu hình phù hợp
- Ghi log ra file app.log
- Tự động cắt file khi vượt 10MB
- Giữ log tối đa 30 ngày
- Chỉ ghi từ mức INFO trở lên

Lý do
- Production cần ổn định và tiết kiệm tài nguyên
- DEBUG tạo quá nhiều log không cần thiết
- RollingFileAppender giúp:
    - tránh file log quá lớn
    - tự động nén log cũ
    - quản lý dung lượng ổ cứng hiệu quả