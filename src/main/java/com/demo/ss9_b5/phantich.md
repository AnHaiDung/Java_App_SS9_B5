1. Sơ đồ luồng hoạt động:
- Người dùng bấm chọn ngôn ngữ trên Menu -> Request gửi kèm tham số (ví dụ: ?lang=ja).
- LocaleChangeInterceptor đánh chặn request.
- LocaleResolver nhận diện và cập nhật Locale.
- View truyền vào model, tự động lấy giá trị từ file .properties tương ứng hiển thị lên index.html.

2. quyết định chọn CookieLocaleResolver
- Yêu cầu của Sếp là hệ thống phải "tự nhớ" cấu hình ngôn ngữ ngay cả khi khách hàng quay lại vào hôm sau.
CookieLocaleResolver lưu trạng thái ngôn ngữ xuống trình duyệt của khách hàng, đảm bảo tính bền vững lâu dài.

3. Để hệ thống xử lý URL ?lang=ar mà không bị sập, Spring Boot thực hiện cơ chế Fallback qua các bước sau:
Đánh chặn: LocaleChangeInterceptor nhận yêu cầu thay đổi ngôn ngữ sang ar từ URL.
Tìm kiếm: Hệ thống tìm kiếm file messages_ar.properties trong thư mục tài nguyên.
Kích hoạt Fallback: Do không tìm thấy file messages_ar.properties, Spring Boot tự động bỏ qua yêu cầu Ả Rập và sử dụng Locale mặc định đã được cấu hình trong CookieLocaleResolver.
Kết quả: Hệ thống tự động chuyển về ngôn ngữ mặc định. Trang web vẫn hiển thị nội dung bình thường bằng tiếng Anh thay vì báo lỗi 404 hay trắng trang.