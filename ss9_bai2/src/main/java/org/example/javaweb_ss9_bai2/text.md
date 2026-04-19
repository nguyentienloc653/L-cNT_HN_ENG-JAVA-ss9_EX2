# Phần 1 - Phân tích logic

Đoạn code hiện tại bị lỗi vì cách sử dụng @CookieValue:

@GetMapping("/home")
public String homePage(@CookieValue("guest_name") String guestName, Model model)

Theo mặc định, @CookieValue(required = true), nghĩa là Spring bắt buộc Cookie phải tồn tại.

Luồng chạy khi khách truy cập lần đầu:

1. Trình duyệt chưa có cookie "guest_name"
2. Spring cố gắng inject giá trị vào biến guestName
3. Không tìm thấy cookie → Spring ném Exception:
   MissingRequestCookieException
4. Request bị dừng ngay lập tức và trả về lỗi 400

=> Controller method chưa kịp chạy

Vì vậy:

if (guestName == null)

không bao giờ được thực thi, vì chương trình đã bị lỗi trước khi vào được hàm.

## Kết luận

- @CookieValue mặc định required = true
- Nếu cookie không tồn tại → lỗi 400
- Do đó logic kiểm tra null bên trong method là vô dụng