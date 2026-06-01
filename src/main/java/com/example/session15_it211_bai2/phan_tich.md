Hãy phân tích sự khác biệt cơ bản giữa cơ chế bảo vệ CSRF dành cho ứng dụng web truyền thống (session-based) và ứng dụng
REST API (stateless/token-based).
Giải thích tại sao việc vô hiệu hóa CSRF một cách mù quáng (ví dụ: áp dụng cho cả ứng dụng web truyền thống) có thể dẫn
đến những lỗ hổng bảo mật nghiêm trọng.

1.
    * Ứng dụng Web truyền thống (Session-based):
      Cơ chế: Dựa vào Session và Cookie để quản lý trạng thái người dùng
      . Trình duyệt có đặc điểm tự động gửi kèm cookie (chứa Session ID) trong mọi yêu cầu gửi đến server
      Bảo vệ: Để chống lại việc hacker lợi dụng cơ chế tự động gửi cookie này để giả mạo yêu cầu, Spring Security sử
      dụng
      CSRF Token
      . Đây là một mã xác thực duy nhất được server tạo ra và nhúng vào các Form (thường là trường ẩn - hidden field)
      . Server chỉ xử lý yêu cầu nếu mã token gửi lên khớp với mã đã cấp
    * Ứng dụng REST API (Stateless/Token-based):
      Cơ chế: Hoạt động theo kiểu Stateless, nghĩa là máy chủ không lưu trữ bất kỳ thông tin trạng thái phiên làm việc
      nào
      của client
      Bảo vệ: Client thường gửi thông tin xác thực (ví dụ: thông qua chuỗi JSON hoặc Token trong Header) thay vì dựa vào
      cookie tự động của trình duyệt
      . Do không phụ thuộc vào cơ chế tự động gửi cookie để xác thực, rủi ro bị tấn công CSRF thấp hơn rất nhiều, dẫn
      đến
      việc nhà phát triển thường chọn vô hiệu hóa CSRF để đơn giản hóa giao tiếp API

2. Tại sao vô hiệu hóa CSRF "mù quáng" lại nguy hiểm?
  Việc vô hiệu hóa CSRF mà không hiểu rõ bản chất ứng dụng (đặc biệt là với web truyền thống) có thể dẫn đến những lỗ
  hổng nghiêm trọng vì:
  Hành động ngoài ý muốn: Hacker có thể lừa người dùng đã đăng nhập nhấn vào một liên kết độc hại trên một trang web
  khác
  . Nếu CSRF bị tắt, trình duyệt của người dùng sẽ tự động gửi cookie xác thực kèm theo yêu cầu giả mạo của hacker, và
  server sẽ thực hiện các hành động nhạy cảm (như đổi mật khẩu, chuyển tiền, xóa dữ liệu) mà người dùng không hề hay
  biết
  Mất đi lớp phòng thủ mặc định: Spring Security mặc định kích hoạt bảo vệ CSRF để đảm bảo an toàn cho mọi ứng dụng
  . Việc tắt nó chỉ được khuyến nghị khi ứng dụng của bạn là hoàn toàn "stateless" và có cơ chế bảo vệ thay thế phù hợp
