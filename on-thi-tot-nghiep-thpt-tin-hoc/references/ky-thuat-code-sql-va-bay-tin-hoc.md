# Kỹ thuật đọc Code, SQL, HTML/CSS và Bẫy thường gặp môn Tin học

## 1. Phân bổ thời gian gợi ý trong 50 phút
- **20–22 phút đầu:** Giải quyết gọn 24 câu Phần I. Câu tình huống dài hoặc cần đọc code đánh dấu lại xử lý sau.
- **22–24 phút tiếp theo:** Giải 4 câu Phần II Đúng/Sai (2 câu chung + 2 câu thuộc đúng 1 định hướng CS hoặc ICT). Đọc kỹ từng dòng mã và kiểm tra từng mệnh đề độc lập.
- **4–5 phút cuối:** Kiểm tra lại chắc chắn không tô nhầm sang phần định hướng còn lại và đã tô đủ 16 ô Đúng/Sai.

## 2. Kỹ thuật đọc nhanh mã nguồn trong đề thi
- **Với câu hỏi SQL (CSDL quan hệ):**
  1. Kiểm tra tên bảng và các cột có khớp chính xác với mô tả đề bài không.
  2. Kiểm tra điều kiện nối bảng ở mệnh đề `INNER JOIN ... ON A.Khoa = B.Khoa` (rất hay bẫy sai tên cột khóa hoặc thiếu bảng trung gian).
  3. Kiểm tra điều kiện lọc `WHERE` (chuỗi ký tự phải đặt trong dấu nháy đơn hoặc nháy kép, số không đặt trong dấu nháy; phân biệt `AND` với `OR`).
- **Với câu hỏi HTML và CSS:**
  1. Kiểm tra cặp thẻ đóng/mở và tên thuộc tính chuẩn (ví dụ thẻ ảnh dùng `src`, thẻ liên kết `a` dùng `href`, không nhầm lẫn hai thuộc tính này).
  2. Kiểm tra bộ chọn CSS: dấu chấm `.ten-class` chọn class, dấu thăng `#ten-id` chọn id, không có dấu đứng trước là chọn tên thẻ; kiểm tra độ ưu tiên (inline style mạnh hơn id, id mạnh hơn class, class mạnh hơn tên thẻ).
  3. Với mô hình hộp (Box Model): tổng chiều rộng hiển thị thực tế (nếu mặc định `box-sizing: content-box`) gồm `width + padding trái/phải + border trái/phải` (margin là khoảng cách bên ngoài).
- **Với câu hỏi Python (Thuật toán và Lập trình):**
  1. Lập bảng nhỏ ghi giá trị biến qua từng vòng lặp (trace tay 3–4 bước đầu) thay vì đoán nhẩm kết quả.
  2. Kiểm tra kỹ chỉ số bắt đầu từ `0` của danh sách (`list`), hàm `range(a, b)` chỉ chạy đến `b - 1` (không bao gồm `b`).
  3. Kiểm tra lề thụt đầu dòng (indentation) và câu lệnh `return` nằm trong hay ngoài vòng lặp.

## 3. Các bẫy đánh tráo khái niệm hay gặp
- **Bẫy Mạng máy tính:**
  - **Switch** kết nối các thiết bị trong cùng một mạng LAN dựa trên địa chỉ MAC; **Router** định tuyến gói tin giữa các mạng khác nhau dựa trên địa chỉ IP; **Access Point** phát sóng Wi-Fi mở rộng kết nối không dây cho mạng LAN; **Modem** chuyển đổi tín hiệu số và tín hiệu truyền từ nhà mạng.
  - Nhầm tốc độ truyền mạng tính bằng **bps** (bit/giây) với dung lượng lưu trữ tính bằng **Byte** (1 Byte = 8 bit).
  - Trong mạng LAN quy mô nhỏ tại nhà/trường học, thứ tự kết nối hợp lí ra Internet là từ máy tính -> Switch (hoặc Wi-Fi AP) -> Router/Modem -> Internet (đề hay đảo sai thứ tự Modem trước Switch nội bộ hoặc gán sai vai trò).
- **Bẫy Cơ sở dữ liệu:**
  - Chọn hệ quản trị CSDL **phân tán** cho trường hợp chỉ lưu dữ liệu trên **một máy chủ duy nhất** (một máy chủ là CSDL tập trung).
  - Trong bảng quan hệ nhiều-nhiều (như Sinh viên - Môn học, Nhân viên - Dự án), bảng trung gian thường lấy **cặp 2 khóa ngoại kết hợp làm khóa chính ghép**; đề hay bẫy nói chỉ 1 cột đơn lẻ trong bảng trung gian là khóa chính (sai vì bị trùng lặp dữ liệu).
- **Bẫy Trí tuệ nhân tạo (AI):**
  - **Học có giám sát (Supervised learning):** Dữ liệu huấn luyện **đã được gán nhãn** trước (dùng cho phân loại, dự đoán giá).
  - **Học không giám sát (Unsupervised learning):** Dữ liệu huấn luyện **chưa gán nhãn**, máy tự tìm cấu trúc/phân cụm.
  - Hệ thống AI tự động từ chối nhóm người yếu thế thường do **dữ liệu huấn luyện bị thiên lệch (bias)** trong lịch sử, không phải do lỗi phần cứng máy chủ.
