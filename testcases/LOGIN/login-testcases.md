# Test Cases - Login Function

---

## Message Reference

| Code  | Message | Type |
|-------|---------|------|
| **MSG01** | Vui lòng nhập email | Validation |
| **MSG02** | Vui lòng nhập mật khẩu | Validation |
| **MSG03** | Email không đúng định dạng | Validation |
| **MSG04** | Mật khẩu không hợp lệ | Validation |
| **MSG05** | Email hoặc mật khẩu không đúng | Authentication |
| **MSG06** | Tài khoản không tồn tại | Authentication |
| **MSG07** | Tài khoản đã bị khóa | Authorization |
| **MSG08** | Đăng nhập thành công | Success |
| **MSG09** | Có lỗi xảy ra, vui lòng thử lại sau | System |
| **MSG10** | Lỗi kết nối, vui lòng kiểm tra internet | System |
| **MSG11** | Mật khẩu tối thiểu 6 ký tự | Validation |
| **MSG13** | Bạn đã đăng nhập sai quá nhiều lần. Vui lòng đợi 15 phút trước khi thử lại | Security |
| **MSG14** | Tài khoản chưa được kích hoạt | Authentication |

---

## BA Source
- **File 1**: `docs/login-flow.md`
- **File 2**: `docs/mesage.md`

---

## Test Cases

### login-TC-01 - Happy Path - Đăng nhập thành công

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-01 |
| **Test Case Name** | Đăng nhập thành công với thông tin đúng |
| **Sub-case** | SC001 - Positive - Email và password chính xác |
| **Pre-conditions** | - User có email: "kolia.admin@gmail.com" đã đăng ký trong hệ thống<br>- Password: "Admin@123"<br>- Tài khoản status: Active<br>- User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "kolia.admin@gmail.com"<br>2. Nhập password: "Admin@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hệ thống xử lý trong 2-3 giây<br>- Chuyển hướng sang trang Home<br>- Hiển thị thông tin user trên header<br>- Session được lưu<br>- Hiển thị thông báo: **MSG08** - Đăng nhập thành công |
| **Note** | Happy path - Kịch bản chính |

---

### login-TC-02 - Validation - Email để trống

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-02 |
| **Test Case Name** | Validate bắt buộc nhập Email |
| **Sub-case** | SC001 - Validation - Không nhập email |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Để trống trường Email<br>2. Nhập password: "Abc@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Không thực hiện đăng nhập<br>- Hiển thị message lỗi tại trường Email: **MSG01** - Vui lòng nhập email<br>- Focus vào trường Email<br>- Form không submit |
| **Note** | Validate required field |

---

### login-TC-03 - Validation - Password để trống

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-03 |
| **Test Case Name** | Validate bắt buộc nhập Password |
| **Sub-case** | SC001 - Validation - Không nhập password |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Để trống trường Password<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Không thực hiện đăng nhập<br>- Hiển thị message lỗi tại trường Password: **MSG02** - Vui lòng nhập mật khẩu<br>- Focus vào trường Password<br>- Form không submit |
| **Note** | Validate required field |

---

### login-TC-04 - Validation - Cả hai trường đều trống

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-04 |
| **Test Case Name** | Validate bắt buộc nhập cả hai trường |
| **Sub-case** | SC001 - Validation - Không nhập cả email và password |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Để trống cả hai trường Email và Password<br>2. Click button "Đăng nhập" |
| **Expected Output** | - Không thực hiện đăng nhập<br>- Hiển thị message lỗi: **MSG01** tại trường Email<br>- Hiển thị message lỗi: **MSG02** tại trường Password<br>- Focus vào trường Email đầu tiên |
| **Note** | Validate multiple required fields |

---

### login-TC-05 - Validation - Email thiếu ký tự @

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-05 |
| **Test Case Name** | Validate định dạng Email - Thiếu @ |
| **Sub-case** | SC001 - Validation - Email không chứa ký tự @ |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "testgmail.com"<br>2. Nhập password: "Abc@123"<br>3. Click button "Đăng nhập" HOẶC blur khỏi trường Email |
| **Expected Output** | - Hiển thị message lỗi tại trường Email: **MSG03** - Email không đúng định dạng<br>- Không cho phép submit form |
| **Note** | Invalid email format - missing @ |

---

### login-TC-06 - Validation - Email chỉ có ký tự @

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-06 |
| **Test Case Name** | Validate định dạng Email - Chỉ có @ |
| **Sub-case** | SC002 - Validation - Email thiếu phần local part và domain |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "@"<br>2. Nhập password: "Abc@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Email: **MSG03** - Email không đúng định dạng<br>- Không cho phép submit form |
| **Note** | Invalid email format - only @ |

---

### login-TC-07 - Validation - Email thiếu local part

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-07 |
| **Test Case Name** | Validate định dạng Email - Thiếu local part |
| **Sub-case** | SC003 - Validation - Email chỉ có @ và domain |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "@gmail.com"<br>2. Nhập password: "Abc@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Email: **MSG03** - Email không đúng định dạng<br>- Không cho phép submit form |
| **Note** | Invalid email format - missing local part |

---

### login-TC-08 - Validation - Email thiếu domain

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-08 |
| **Test Case Name** | Validate định dạng Email - Thiếu domain |
| **Sub-case** | SC004 - Validation - Email chỉ có local part và @ |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test@"<br>2. Nhập password: "Abc@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Email: **MSG03** - Email không đúng định dạng<br>- Không cho phép submit form |
| **Note** | Invalid email format - missing domain |

---

### login-TC-09 - Validation - Email chứa khoảng trắng

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-09 |
| **Test Case Name** | Validate định dạng Email - Có khoảng trắng |
| **Sub-case** | SC005 - Validation - Email có space ở giữa |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test @gmail.com"<br>2. Nhập password: "Abc@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Email: **MSG03** - Email không đúng định dạng<br>- Không cho phép submit form |
| **Note** | Invalid email format - contains space |

---

### login-TC-10 - Validation - Email có space đầu

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-10 |
| **Test Case Name** | Validate Email với khoảng trắng đầu |
| **Sub-case** | SC006 - Validation - Email bắt đầu bằng space |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: " test@gmail.com" (có space đầu)<br>2. Nhập password: "Abc@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị lỗi: **MSG03** - Email không đúng định dạng<br>- Không cho phép submit form |
| **Note** | Email có space đầu được coi sai định dạng |

---

### login-TC-11 - Validation - Email có space cuối

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-11 |
| **Test Case Name** | Validate Email với khoảng trắng cuối |
| **Sub-case** | SC007 - Validation - Email kết thúc bằng space |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test@gmail.com " (có space cuối)<br>2. Nhập password: "Abc@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị lỗi: **MSG03** - Email không đúng định dạng<br>- Không cho phép submit form |
| **Note** | Email có space cuối được coi sai định dạng |

---

### login-TC-12 - Validation - Email vượt quá 50 ký tự

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-12 |
| **Test Case Name** | Validate độ dài tối đa của Email |
| **Sub-case** | SC008 - Validation - Email có 51 ký tự |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "testaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa@gmail.com" (51 ký tự)<br>2. Nhập password: "Abc@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Chặn không cho nhập quá 50 ký tự (maxlength attribute)<br>- Không cho phép submit form |
| **Note** | Max length validation - Invalid partition |

---

### login-TC-13 - Boundary - Email đúng 50 ký tự

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-13 |
| **Test Case Name** | Boundary Test - Email đúng giới hạn 50 ký tự |
| **Sub-case** | SC009 - Boundary - Email có đúng 50 ký tự |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "testaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa@gmail.com" (50 ký tự)<br>2. Nhập password đúng: "Abc@12345"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Không hiển thị lỗi validation về độ dài<br>- Cho phép submit form<br>- Đăng nhập thành công nếu thông tin đúng |
| **Note** | Boundary test - Max valid value |

---

### login-TC-14 - Validation - Password ngắn hơn 6 ký tự

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-14 |
| **Test Case Name** | Validate độ dài tối thiểu của Password |
| **Sub-case** | SC010 - Validation - Password có 5 ký tự |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Abc@1" (5 ký tự)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Password: **MSG11** - Mật khẩu tối thiểu 6 ký tự<br>- Không cho phép submit form |
| **Note** | Min length validation - Invalid partition |

---

### login-TC-15 - Boundary - Password đúng 6 ký tự

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-15 |
| **Test Case Name** | Boundary Test - Password đúng 6 ký tự |
| **Sub-case** | SC011 - Boundary - Password có đúng 6 ký tự |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Abc@12" (6 ký tự, đúng format)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Không hiển thị lỗi validation về độ dài<br>- Cho phép submit form<br>- Đăng nhập thành công nếu thông tin đúng - **MSG08** |
| **Note** | Boundary test - Min valid value |

---

### login-TC-16 - Validation - Password vượt quá 20 ký tự

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-16 |
| **Test Case Name** | Validate độ dài tối đa của Password |
| **Sub-case** | SC012 - Validation - Password có 21 ký tự |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Abc@123456789012345678" (21 ký tự)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Chặn không cho nhập quá 20 ký tự (maxlength attribute)<br>- Không cho phép submit form |
| **Note** | Max length validation - Invalid partition |

---

### login-TC-17 - Boundary - Password đúng 20 ký tự

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-17 |
| **Test Case Name** | Boundary Test - Password đúng 20 ký tự |
| **Sub-case** | SC013 - Boundary - Password có đúng 20 ký tự |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Abc@123456789012345" (20 ký tự, đúng format)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Không hiển thị lỗi validation về độ dài<br>- Cho phép submit form<br>- Đăng nhập thành công nếu thông tin đúng - **MSG08** |
| **Note** | Boundary test - Max valid value |

---

### login-TC-18 - Validation - Password thiếu chữ hoa

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-18 |
| **Test Case Name** | Validate format Password - Thiếu chữ hoa |
| **Sub-case** | SC014 - Validation - Password không có chữ cái in hoa |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "abc@123" (6 ký tự, không có chữ hoa)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Password: **MSG04** - Mật khẩu không hợp lệ<br>- Không cho phép submit form |
| **Note** | Format validation - missing uppercase |

---

### login-TC-19 - Validation - Password thiếu chữ thường

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-19 |
| **Test Case Name** | Validate format Password - Thiếu chữ thường |
| **Sub-case** | SC015 - Validation - Password không có chữ cái thường |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "ABC@123" (7 ký tự, không có chữ thường)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Password: **MSG04** - Mật khẩu không hợp lệ<br>- Không cho phép submit form |
| **Note** | Format validation - missing lowercase |

---

### login-TC-20 - Validation - Password thiếu số

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-20 |
| **Test Case Name** | Validate format Password - Thiếu số |
| **Sub-case** | SC016 - Validation - Password không có chữ số |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Abc@test" (7 ký tự, không có số)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Password: **MSG04** - Mật khẩu không hợp lệ<br>- Không cho phép submit form |
| **Note** | Format validation - missing number |

---

### login-TC-21 - Validation - Password thiếu ký tự đặc biệt

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-21 |
| **Test Case Name** | Validate format Password - Thiếu ký tự đặc biệt |
| **Sub-case** | SC017 - Validation - Password không có ký tự đặc biệt |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Abc1234" (7 ký tự, không có ký tự đặc biệt)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Password: **MSG04** - Mật khẩu không hợp lệ<br>- Không cho phép submit form |
| **Note** | Format validation - missing special character |

---

### login-TC-22 - Business Rule - Email chưa đăng ký

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-22 |
| **Test Case Name** | Đăng nhập với Email chưa đăng ký |
| **Sub-case** | SC018 - Negative - Email không tồn tại trong hệ thống |
| **Pre-conditions** | - Email: "notexist@gmail.com" chưa đăng ký trong hệ thống<br>- User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "notexist@gmail.com"<br>2. Nhập password: "Test@123" (đúng format)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hệ thống xử lý request trong 1-2 giây<br>- Hiển thị thông báo lỗi: **MSG05** - Email hoặc mật khẩu không đúng<br>- KHÔNG tiết lộ cụ thể là email không tồn tại hay password sai (security best practice)<br>- Giữ nguyên trang đăng nhập |
| **Note** | Negative testing - Invalid credential |

---

### login-TC-23 - Business Rule - Password sai

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-23 |
| **Test Case Name** | Đăng nhập với Password sai |
| **Sub-case** | SC019 - Negative - Password không đúng |
| **Pre-conditions** | - Email: "kolia.admin@gmail.com" đã đăng ký<br>- Password đúng: "Admin@123"<br>- User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "kolia.admin@gmail.com"<br>2. Nhập password: "Wrong@123" (sai)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hệ thống xử lý request trong 1-2 giây<br>- Hiển thị thông báo lỗi: **MSG05** - Email hoặc mật khẩu không đúng<br>- Giữ nguyên trang đăng nhập<br>- Không reveal password đúng/sai ở phần nào |
| **Note** | Negative testing - Invalid credential |

---

### login-TC-24 - Business Rule - Tài khoản bị khóa

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-24 |
| **Test Case Name** | Đăng nhập với tài khoản bị khóa |
| **Sub-case** | SC020 - Authorization - Tài khoản status = Locked/Blocked |
| **Pre-conditions** | - Email: "locked.user@gmail.com" đã đăng ký<br>- Password: "Test@123"<br>- Tài khoản status: Locked/Blocked<br>- User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "locked.user@gmail.com"<br>2. Nhập password: "Test@123" (đúng)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hệ thống xử lý request trong 1-2 giây<br>- Hiển thị thông báo lỗi: **MSG07** - Tài khoản đã bị khóa<br>- Có hướng dẫn liên hệ admin nếu có<br>- Không cho phép đăng nhập<br>- Giữ nguyên trang đăng nhập |
| **Note** | Authorization test - Blocked account |

---

### login-TC-25 - Exception - Lỗi server (500)

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-25 |
| **Test Case Name** | Xử lý lỗi Internal Server Error |
| **Sub-case** | SC021 - Exception - Server trả về lỗi 500 |
| **Pre-conditions** | - User đang ở trang đăng nhập<br>- Server đang gặp lỗi Internal Server Error |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Test@123"<br>3. Click button "Đăng nhập" khi server lỗi 500 |
| **Expected Output** | - Hiển thị thông báo lỗi thân thiện: **MSG09** - Có lỗi xảy ra, vui lòng thử lại sau<br>- Không hiển thị thông tin lỗi kỹ thuật (stack trace, error code)<br>- Có button "Thử lại"<br>- Không làm mất thông tin user đã nhập |
| **Note** | Exception handling - Server error |

---

### login-TC-26 - Exception - Lỗi kết nối mạng

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-26 |
| **Test Case Name** | Xử lý lỗi khi mất kết nối mạng |
| **Sub-case** | SC022 - Exception - Mất kết nối internet khi đăng nhập |
| **Pre-conditions** | - User đang ở trang đăng nhập<br>- Mất kết nối internet hoặc server unreachable |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Test@123"<br>3. Click button "Đăng nhập" khi mất kết nối mạng |
| **Expected Output** | - Hiển thị thông báo lỗi: **MSG10** - Lỗi kết nối, vui lòng kiểm tra internet<br>- Có button "Thử lại"<br>- Không làm mất thông tin user đã nhập<br>- Timeout sau 30 giây nếu không có response |
| **Note** | Exception handling - Network error |

---

### login-TC-27 - UX - Focus vào Email khi load trang

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-27 |
| **Test Case Name** | Kiểm tra focus tự động khi vào trang đăng nhập |
| **Sub-case** | SC023 - UX - Focus vào trường Email đầu tiên |
| **Pre-conditions** | - User vừa chuyển đến trang đăng nhập |
| **Steps** | 1. Mở trang đăng nhập<br>2. Quan sát con trỏ (cursor) |
| **Expected Output** | - Con trỏ (cursor) tự động focus vào trường Email<br>- User có thể gõ phím ngay lập tức mà không cần click vào trường<br>- Border/outline của trường Email hiển thị trạng thái focus |
| **Note** | UX optimization - Auto focus |

---

### login-TC-28 - UX - Submit form bằng phím Enter (thông tin đúng)

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-28 |
| **Test Case Name** | Submit form bằng phím Enter với thông tin đúng |
| **Sub-case** | SC024 - UX - Nhấn Enter khi đã nhập đủ thông tin đúng |
| **Pre-conditions** | - User đang ở trang đăng nhập<br>- Email: "kolia.admin@gmail.com" đã đăng ký<br>- Password đúng: "Admin@123" |
| **Steps** | 1. Nhập email: "kolia.admin@gmail.com"<br>2. Nhập password: "Admin@123"<br>3. Nhấn phím Enter trên bàn phím |
| **Expected Output** | - Form được submit tương tự như click button "Đăng nhập"<br>- Đăng nhập thành công - **MSG08**<br>- Chuyển hướng sang trang Home |
| **Note** | UX - Keyboard shortcut with valid input |

---

### login-TC-29 - UX - Enter key tại trường Email

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-29 |
| **Test Case Name** | Submit form bằng phím Enter từ trường Email |
| **Sub-case** | SC025 - UX - Nhấn Enter khi chưa nhập password |
| **Pre-conditions** | - User đang ở trang đăng nhập<br>- Chỉ nhập email, chưa nhập password |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhấn phím Enter khi đang focus ở trường Email |
| **Expected Output** | - Focus chuyển sang trường Password<br>- KHÔNG submit form (vì chưa đủ thông tin)<br>- User có thể tiếp tục nhập password |
| **Note** | UX - Smart enter key handling (**CLARIFY**: Confirm với BA/Dev về behavior của Enter key) |

---

### login-TC-30 - UX - Button disabled khi loading

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-30 |
| **Test Case Name** | Hiển thị trạng thái loading khi đăng nhập |
| **Sub-case** | SC026 - UX - Button disabled khi đang xử lý |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Test@123"<br>3. Click button "Đăng nhập"<br>4. Quan sát button trong lúc hệ thống xử lý |
| **Expected Output** | - Button "Đăng nhập" bị disabled (không click được)<br>- Hiển thị loading spinner hoặc text "Đang xử lý..."<br>- Không cho phép submit lại (tránh duplicate request)<br>- Button trở lại normal sau khi có response |
| **Note** | UX - Loading state |

---

### login-TC-31 - UX - Icon hiển thị/ẩn Password

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-31 |
| **Test Case Name** | Chức năng toggle hiển thị mật khẩu |
| **Sub-case** | SC027 - UX - Click icon mắt để xem/ẩn password |
| **Pre-conditions** | - User đang ở trang đăng nhập<br>- Có icon "mắt" bên cạnh trường Password |
| **Steps** | 1. Nhập password vào trường Password<br>2. Click icon "mắt" (show/hide password)<br>3. Quan sát hiển thị password<br>4. Click lại icon |
| **Expected Output** | - Mặc định: password hiển thị dạng ****** hoặc ••••••<br>- Click icon mắt lần 1: password hiển thị dạng text rõ (Abc@123)<br>- Click icon mắt lần 2: password về dạng ****** |
| **Note** | UX - Password visibility toggle |

---

### login-TC-32 - UX - Tab key navigation

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-32 |
| **Test Case Name** | Điều hướng giữa các trường bằng phím Tab |
| **Sub-case** | SC028 - UX - Tab qua các trường theo thứ tự |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhấn phím Tab để di chuyển giữa các trường<br>2. Quan sát thứ tự focus |
| **Expected Output** | - Thứ tự focus: Email → Password → Button "Đăng nhập"<br>- Focus hiển thị rõ ràng (outline/box theo design system)<br>- Có thể nhấn Shift+Tab để quay lại trường trước |
| **Note** | Accessibility test - Keyboard navigation |

---

### login-TC-33 - Security - SQL Injection

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-33 |
| **Test Case Name** | Test SQL Injection attack |
| **Sub-case** | SC029 - Security - Nhập SQL code vào email |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "' OR '1'='1"<br>2. Nhập password: "' OR '1'='1"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hệ thống từ chối đăng nhập<br>- Validate client-side: Hiển thị lỗi **MSG03** - Email không đúng định dạng<br>- KHÔNG gửi request đến server (chặn ngay tại form)<br>- Không bị lộ database information<br>- Không login được với malicious input |
| **Note** | Security test - SQL Injection prevention (client-side validate first) |

---

### login-TC-34 - Security - XSS Attack

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-34 |
| **Test Case Name** | Test XSS (Cross-Site Scripting) attack |
| **Sub-case** | SC030 - Security - Nhập script vào email |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "<script>alert('XSS')</script>@gmail.com"<br>2. Nhập password: "Test@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hệ thống từ chối đăng nhập<br>- Hiển thị lỗi validation: **MSG03** - Email không đúng định dạng<br>- Script không được execute<br>- Không hiển thị alert popup |
| **Note** | Security test - XSS prevention |

---

### login-TC-35 - Security - Brute Force Protection

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-35 |
| **Test Case Name** | Kiểm tra giới hạn số lần đăng nhập sai (khi thử lần thứ 6) |
| **Sub-case** | SC031 - Security - Đăng nhập sai quá 5 lần liên tiếp |
| **Pre-conditions** | - Email: "kolia.admin@gmail.com" đã đăng ký<br>- User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "kolia.admin@gmail.com"<br>2. Nhập password sai: "Wrong@123"<br>3. Click button "Đăng nhập"<br>4. Lặp lại bước 2-3 thêm 5 lần (tổng 6 lần) |
| **Expected Output** | - Sau 5 lần sai: Hiển thị cảnh báo về số lần thử còn lại<br>- Lần thử thứ 6: Hiển thị thông báo khóa tạm thời<br>- Hiển thị message: **MSG13** - Bạn đã đăng nhập sai quá nhiều lần. Vui lòng đợi 15 phút trước khi thử lại.<br>- Không cho phép thử lại trong thời gian khóa<br>- Button "Đăng nhập" bị disabled |
| **Note** | Security test - Rate limiting (5 lần sai, khóa 15 phút) |

---

### login-TC-36 - Compatibility - Mobile Browser

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-36 |
| **Test Case Name** | Đăng nhập trên Mobile Browser |
| **Sub-case** | SC032 - Compatibility - Test trên thiết bị di động |
| **Pre-conditions** | - Truy cập trang đăng nhập từ mobile browser |
| **Steps** | 1. Mở trang login trên mobile (iOS Safari / Android Chrome)<br>2. Nhập email: "test01@gmail.com"<br>3. Nhập password: "Test@123"<br>4. Click button "Đăng nhập" |
| **Expected Output** | - Giao diện responsive, hiển thị đúng trên mobile<br>- Input field không bị che bởi mobile keyboard<br>- Button đủ lớn để touch (min 44x44px theo iOS guideline)<br>- Đăng nhập thành công - **MSG08** |
| **Note** | Compatibility test - Mobile browser |

---

### login-TC-37 - Compatibility - Cross Browser Desktop

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-37 |
| **Test Case Name** | Đăng nhập trên các Desktop Browser |
| **Sub-case** | SC033 - Compatibility - Test cross-browser compatibility |
| **Pre-conditions** | - Truy cập từ desktop browser |
| **Steps** | 1. Mở trang login trên Chrome<br>2. Nhập email: "test01@gmail.com"<br>3. Nhập password: "Test@123"<br>4. Click "Đăng nhập"<br>5. Lặp lại trên Firefox, Safari, Edge |
| **Expected Output** | - Giao diện hiển thị đồng nhất trên các browser<br>- Validation hoạt động giống nhau<br>- Đăng nhập thành công trên tất cả browser - **MSG08** |
| **Note** | Compatibility test - Cross browser |

---

### login-TC-38 - Business Rule - Email case insensitive

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-38 |
| **Test Case Name** | Email không phân biệt chữ hoa thường |
| **Sub-case** | SC034 - Business - Đăng nhập với email viết hoa |
| **Pre-conditions** | - User có email: "test@example.com" trong hệ thống<br>- Password: "Test@123"<br>- User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "TEST@EXAMPLE.COM" (viết hoa toàn bộ)<br>2. Nhập password: "Test@123"<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Đăng nhập thành công - **MSG08**<br>- Email được xử lý không case-sensitive<br>- Chuyển hướng sang trang Home |
| **Note** | Business rule - Email case insensitive |

---

### login-TC-39 - Business Rule - Password case sensitive

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-39 |
| **Test Case Name** | Password phân biệt chữ hoa thường |
| **Sub-case** | SC035 - Business - Đăng nhập với password sai chữ hoa thường |
| **Pre-conditions** | - User có email: "test@example.com"<br>- Password đúng: "Test@123"<br>- User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test@example.com"<br>2. Nhập password: "test@123" (viết thường, sai chữ hoa)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Đăng nhập thất bại<br>- Hiển thị lỗi: **MSG05** - Email hoặc mật khẩu không đúng<br>- Giữ nguyên trang đăng nhập |
| **Note** | Business rule - Password MUST be case sensitive |

---

### login-TC-40 - Validation - Password có khoảng trắng đầu

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-40 |
| **Test Case Name** | Validate Password - Có khoảng trắng đầu |
| **Sub-case** | SC036 - Validation - Password có space ở đầu |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: " Abc@12" (có space đầu, 7 ký tự tổng)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Password: **MSG04** - Mật khẩu không hợp lệ<br>- Không cho phép submit form<br>- Password có khoảng trắng không được chấp nhận |
| **Note** | Validation - KHÔNG tự động trim khoảng trắng (theo login-flow.md Section 3.2) |

---

### login-TC-41 - Validation - Password có khoảng trắng cuối

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-41 |
| **Test Case Name** | Validate Password - Có khoảng trắng cuối |
| **Sub-case** | SC037 - Validation - Password có space ở cuối |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Abc@12 " (có space cuối, 7 ký tự tổng)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Password: **MSG04** - Mật khẩu không hợp lệ<br>- Không cho phép submit form<br>- Password có khoảng trắng không được chấp nhận |
| **Note** | Validation - KHÔNG tự động trim khoảng trắng |

---

### login-TC-42 - Validation - Password có khoảng trắng ở giữa

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-42 |
| **Test Case Name** | Validate Password - Có khoảng trắng ở giữa |
| **Sub-case** | SC038 - Validation - Password có space ở giữa |
| **Pre-conditions** | - User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "test01@gmail.com"<br>2. Nhập password: "Abc @12" (có space ở giữa, 7 ký tự tổng)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hiển thị message lỗi tại trường Password: **MSG04** - Mật khẩu không hợp lệ<br>- Không cho phép submit form<br>- Password có khoảng trắng không được chấp nhận |
| **Note** | Validation - Password không được chứa khoảng trắng |

---

### login-TC-24A - Authorization - Tài khoản chưa được kích hoạt

| Field | Value |
|-------|-------|
| **Test Case ID** | login-TC-24A |
| **Test Case Name** | Đăng nhập với tài khoản chưa kích hoạt |
| **Sub-case** | SC020A - Authorization - Tài khoản status = Inactive |
| **Pre-conditions** | - Email: "inactive.user@gmail.com" đã đăng ký nhưng chưa kích hoạt<br>- Password: "Test@123"<br>- Tài khoản status: Inactive<br>- User đang ở trang đăng nhập |
| **Steps** | 1. Nhập email: "inactive.user@gmail.com"<br>2. Nhập password: "Test@123" (đúng)<br>3. Click button "Đăng nhập" |
| **Expected Output** | - Hệ thống xử lý request trong 1-2 giây<br>- Hiển thị thông báo: **MSG14** - Tài khoản chưa được kích hoạt<br>- Có button/link "Gửi lại email kích hoạt"<br>- Không cho phép đăng nhập<br>- Giữ nguyên trang đăng nhập |
| **Note** | Authorization test - Inactive account (khác với Locked account TC-24) |

---

## Summary Matrix

| Category | Test Cases | Coverage |
|----------|------------|----------|
| **Happy Path** | login-TC-01 | Đăng nhập thành công với thông tin đúng |
| **Validation - Email** | login-TC-02, 05, 06, 07, 08, 09, 10, 11, 12, 13 | Required, Format, Space, Max length, Boundary |
| **Validation - Password** | login-TC-03, 14, 15, 16, 17, 18, 19, 20, 21, 40, 41, 42 | Required, Min/max length, Format rules, Space (đầu, giữa, cuối) |
| **Validation - Both empty** | login-TC-04 | Validate multiple required fields |
| **Business Rule** | login-TC-22, 23, 24, 24A, 38, 39 | Email không tồn tại, Password sai, Account locked, Account inactive, Case sensitivity |
| **Exception** | login-TC-25, 26 | Server error, Network error |
| **UX** | login-TC-27, 28, 29, 30, 31, 32 | Auto focus, Enter key, Loading state, Show/hide password, Tab navigation |
| **Security** | login-TC-33, 34, 35 | SQL Injection, XSS, Brute force protection |
| **Compatibility** | login-TC-36, 37 | Mobile browser, Cross-browser desktop |

---

## Test Data Reference

### Dữ liệu test hợp lệ

| Mục đích | Email | Password |
|----------|-------|----------|
| Đăng nhập thành công | kolia.admin@gmail.com | Admin@123 |
| Email max length (50 ký tự) | testaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa@gmail.com | Abc@12345 |
| Password min length (6 ký tự) | test01@gmail.com | Abc@12 |
| Password max length (20 ký tự) | test01@gmail.com | Abc@123456789012345 |

### Dữ liệu test không hợp lệ - Email

| Mục đích | Input | Expected Message |
|----------|-------|------------------|
| Email thiếu @ | testgmail.com | MSG03 |
| Email chỉ có @ | @ | MSG03 |
| Email thiếu local part | @gmail.com | MSG03 |
| Email thiếu domain | test@ | MSG03 |
| Email có khoảng trắng | test @gmail.com | MSG03 |
| Email > 50 ký tự | 51 ký tự | Chặn không cho nhập (maxlength) |

### Dữ liệu test không hợp lệ - Password

| Mục đích | Input | Expected Message |
|----------|-------|------------------|
| Password < 6 ký tự | Abc@1 (5 ký tự) | MSG11 - Mật khẩu tối thiểu 6 ký tự |
| Password > 20 ký tự | 21 ký tự | Chặn không cho nhập (maxlength) |
| Thiếu chữ hoa | abc@123 | MSG04 |
| Thiếu chữ thường | ABC@123 | MSG04 |
| Thiếu số | Abc@test | MSG04 |
| Thiếu ký tự đặc biệt | Abc1234 | MSG04 |

---

*Document Version: 2.1*
*Created Date: 2026-03-20*
*Last Updated: 2026-03-20*
*Author: Tester*
*Based on: docs/login-flow.md, docs/mesage.md*
*Changes: Fixed TC-14 (MSG04→MSG11), TC-24A (MSG06→MSG14), TC-40 (password space); Added TC-41, TC-42; Updated message reference - REMOVED MSG12, MSG15 (maxlength chỉ chặn nhập, không hiển thị message)*
