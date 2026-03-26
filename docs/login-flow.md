# USE CASE ĐĂNG NHẬP

---

## 1. Mô tả chức năng

Chức năng đăng nhập cho phép người dùng truy cập vào hệ thống bằng email và mật khẩu đã đăng ký.

---

## 2. Luồng xử lý (Flow)

1. User nhập email và password<br>
2. Click button "Đăng nhập"<br>
3. System kiểm tra:<br>
   - Nếu email trống → MSG01<br>
   - Nếu password trống → MSG02<br>
   - Nếu email sai định dạng → MSG03<br>
   - Nếu email vượt quá 50 ký tự → MSG12<br>
   - Nếu password không hợp lệ → MSG04<br>
   - Nếu password dưới 6 ký tự → MSG11<br>
   - Nếu password vượt quá 20 ký tự → MSG15<br>
   - Nếu thông tin đăng nhập không đúng → MSG05<br>
   - Nếu tài khoản không tồn tại → MSG06<br>
   - Nếu tài khoản chưa được kích hoạt → MSG14<br>
   - Nếu tài khoản bị khóa → MSG07<br>
   - Nếu đăng nhập sai quá 5 lần → MSG13<br>
   - Nếu đúng → chuyển trang Home + MSG08<br>

---

## 3. Thông tin input

### 3.1 Email
- Bắt buộc nhập<br>
- Không phân biệt hoa/ thường
- Đúng định dạng (ví dụ: abc@gmail.com)<br>
- Không có khoảng trắng (đầu, giữa, cuối) → Báo lỗi MSG03 nếu có space<br>
- Tối đa 50 ký tự<br>
- Không cho phép nhập vượt quá 50 ký tự (chặn nhập)<br>

---

### 3.2 Password
- Bắt buộc nhập<br>
- Tối thiểu 6 ký tự<br>
- Tối đa 20 ký tự<br>
- Không tự động trim khoảng trắng đầu/cuối<br>
- Bao gồm:
  - Ít nhất 1 chữ hoa (A-Z)<br>
  - Ít nhất 1 chữ thường (a-z)<br>
  - Ít nhất 1 số (0-9)<br>
  - Ít nhất 1 ký tự đặc biệt (!@#$%^&*()_+-=[]{}|;:'",.<>?/)<br>
- Không cho phép nhập vượt quá 20 ký tự (chặn nhập)<br>

---

## 4. Quy tắc nghiệp vụ

- Đăng nhập thành công khi:
  - Email tồn tại trong hệ thống<br>
  - Password đúng<br>

- Không cho đăng nhập nếu:
  - Sai thông tin<br>
  - Tài khoản không tồn tại<br>
  - Tài khoản chưa được kích hoạt (Inactive)<br>
  - Tài khoản bị khóa (Locked)<br>

- Đăng nhập sai quá 5 lần:
  - Tài khoản bị khóa <br>
  - Sau 15 phút mới được đăng nhập lại<br>


---

## 5. Kết quả hệ thống

### 5.1 Thành công
- Chuyển sang trang Home<br>
- Lưu trạng thái đăng nhập<br>
- Hiển thị thông báo thành công<br>

---

### 5.2 Thất bại
- Không chuyển trang<br>
- Hiển thị message lỗi tương ứng<br>

---

## 6. Trường hợp lỗi (Exception)

- Lỗi server → MSG09<br>
- Lỗi mạng → MSG10<br>

---

## 7. Hành vi UX (UX Behaviors)

### 7.1 Keyboard Navigation
- **Auto focus**: Khi mở trang đăng nhập, cursor tự động focus vào trường Email
- **Tab key**: Thứ tự focus: Email → Password → Button "Đăng nhập"
- **Enter key**:
  - Nhấn Enter tại trường cuối cùng (Password) → Submit form
  - Nhấn Enter tại trường không cuối → Chuyển focus sang trường tiếp theo
  - Form có thể submit bằng Enter thay vì click button

### 7.2 Loading State
- Khi click "Đăng nhập":
  - Button bị disabled (không click được)
  - Hiển thị loading spinner hoặc text "Đang xử lý..."
  - Không cho phép submit lại (tránh duplicate request)
  - Button trở lại normal sau khi có response

### 7.3 Password Visibility
- Có icon "mắt" bên cạnh trường Password
- Mặc định: Password hiển thị dạng ****** hoặc ••••••
- Click icon lần 1: Hiển thị password dạng text rõ
- Click icon lần 2: Ẩn password về dạng ******

### 7.4 Error Display
- Hiển thị lỗi trực tiếp dưới từng trường input
- Focus vào trường có lỗi đầu tiên
- Không làm mất thông tin user đã nhập khi có lỗi

---

## 8. Bảo mật (Security)

### 8.1 Rate Limiting
- Đăng nhập sai quá 5 lần liên tiếp cùng 1 email:
  - Tài khoản bị khóa tạm thời
  - Hiển thị thông báo MSG13
  - Sau 15 phút mới được đăng nhập lại
  - Đếm lại từ đầu sau 15 phút hoặc khi đăng nhập thành công

### 8.2 Security Best Practice
- Không tiết lộ cụ thể là email không tồn tại hay password sai (hiện cùng MSG05)
- Password phân biệt chữ hoa thường (case sensitive)
- Email không phân biệt chữ hoa thường (case insensitive)
- Chặn các tấn công SQL Injection, XSS tại client-side

---
