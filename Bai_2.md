# BÀI 2: TỐI ƯU HÓA PROMPT ĐẶC TẢ YÊU CẦU CHỨC NĂNG (DẠNG TỐI ƯU PROMPT)

> [!NOTE]  
> **Môn học:** IT212 - Prompt Engineering / Kỹ nghệ yêu cầu  
> **Bài làm:** Bài 2 - Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng (Dạng Tối ưu Prompt)

---

## 1. NỘI DUNG PROMPT TỐI ƯU (Đạt chuẩn cấu trúc 5 thành phần)

```text
[ROLE]
Bạn là một System Analyst chuyên nghiệp với kinh nghiệm lâu năm trong việc thiết kế hệ thống bảo mật cao cho các dự án Thương mại điện tử (E-commerce).

[OBJECTIVE]
Viết tài liệu Yêu cầu Chức năng (Functional Requirements Document - FRD) chi tiết và có tính bảo mật cao cho Module Đăng nhập (Login Module) của hệ thống "Shop AI".

[CONTEXT]
Hệ thống Shop AI áp dụng cơ chế xác thực không trạng thái (stateless authentication) qua giao thức JWT (JSON Web Token) kết hợp phân quyền dựa trên vai trò RBAC (Role-Based Access Control). Cấu trúc token gồm Access Token (thời hạn 15 phút) và Refresh Token (thời hạn 7 ngày) được lưu trữ an toàn trong HTTP-only Cookie nhằm chống tấn công Cross-Site Scripting (XSS).

[CONSTRAINTS & EDGE CASES]
Tài liệu FRD bắt buộc phải mô tả chi tiết quy trình xử lý nghiệp vụ, trạng thái dữ liệu và phản hồi của hệ thống đối với 3 trường hợp ngoại lệ sau:
1. Người dùng nhập sai mật khẩu quá 5 lần: Thiết kế cơ chế khóa tài khoản tạm thời (lockout duration), bộ đếm số lần sai (failed attempts counter), cơ chế tự động mở khóa và thông báo cảnh báo qua email.
2. Token JWT hết hạn trong phiên làm việc: Đặc tả cơ chế Silent Refresh Token để gia hạn phiên làm việc mượt mà mà không bắt người dùng đăng nhập lại, và cơ chế Force Logout (cưỡng bức đăng xuất) chuyển hướng về trang Login khi cả Access và Refresh Token đều hết hạn.
3. Đăng nhập tài khoản ở trạng thái khóa (Inactive): Hệ thống phải từ chối cấp JWT token ngay từ tầng xác thực nếu cờ trạng thái tài khoản là 'Inactive', trả về mã HTTP Status phù hợp kèm thông báo lỗi chi tiết, đồng thời ghi log hệ thống để phục vụ audit bảo mật.

[FORMAT]
Trình bày tài liệu bằng Tiếng Việt, định dạng Markdown chuẩn, bao gồm các mục:
1. Tổng quan chức năng.
2. Luồng xử lý chính (Happy Path).
3. Đặc tả xử lý 3 trường hợp ngoại lệ và Edge Cases yêu cầu phía trên.
4. Thiết kế API Payload mẫu (Request/Response JSON) đại diện cho các kịch bản.
```

---

## 2. TÀI LIỆU FUNCTIONAL REQUIREMENTS DO AI SINH RA

```markdown
# TÀI LIỆU ĐẶC TẢ YÊU CẦU CHỨC NĂNG: MODULE ĐĂNG NHẬP (SHOP AI)

## 1. Tổng Quan Chức Năng
Module Đăng nhập cung cấp cơ chế xác thực danh tính người dùng thông qua Email và Mật khẩu. Sau khi xác thực thành công, hệ thống cấp phát cặp mã thông báo xác thực JWT (Access Token và Refresh Token) đồng thời phân quyền truy cập tài nguyên dựa trên vai trò (RBAC).

## 2. Luồng Xử Lý Chính (Happy Path)
*   **Bước 1:** Người dùng nhập Email và Mật khẩu tại giao diện Đăng nhập và nhấn "Gửi".
*   **Bước 2:** Hệ thống tiếp nhận yêu cầu, kiểm tra tài khoản trong Database:
    *   Xác thực email tồn tại và tài khoản đang ở trạng thái `Active`.
    *   So khớp mật khẩu đã mã hóa (sử dụng bcrypt).
*   **Bước 3:** Hệ thống sinh Access Token (chứa userId, email, roles trong claims, hết hạn sau 15 phút) và Refresh Token (hết hạn sau 7 ngày).
*   **Bước 4:** Hệ thống thiết lập Refresh Token vào HTTP-Only Cookie. Access Token được trả về trong Response Body hoặc HTTP-Only Cookie (tùy cấu hình Client).
*   **Bước 5:** Hệ thống trả về mã HTTP `200 OK` kèm thông tin cơ bản của User và chuyển hướng người dùng về trang Dashboard tương ứng với vai trò của họ.

## 3. Đặc Tả Xử Lý Trường Hợp Ngoại Lệ & Edge Cases

### Exception 1: Người dùng nhập sai mật khẩu quá 5 lần
*   **Logic Nghiệp Vụ:**
    *   Hệ thống duy trì một bộ đếm `failed_login_attempts` và mốc thời gian `last_failed_attempt` trong bản ghi User.
    *   Mỗi lần đăng nhập sai mật khẩu, bộ đếm tăng lên 1. Nếu đăng nhập đúng, bộ đếm reset về 0.
    *   Khi bộ đếm đạt giá trị 5 trong vòng 10 phút:
        *   Cập nhật trạng thái tài khoản thành `LOCKED_TEMPORARY`.
        *   Thiết lập thời gian mở khóa tự động `lockout_until = Thời gian hiện tại + 15 phút`.
        *   Hệ thống gửi một Email cảnh báo bảo mật tự động đến địa chỉ email của User thông báo về việc tài khoản bị khóa tạm thời do phát hiện hành vi đăng nhập bất thường.
    *   Trong thời gian khóa (15 phút), mọi yêu cầu đăng nhập từ tài khoản này đều bị từ chối ngay lập tức mà không cần kiểm tra mật khẩu.
    *   Sau 15 phút, hệ thống tự động cho phép đăng nhập lại. Nếu đăng nhập thành công, trạng thái chuyển về `Active` và bộ đếm reset về 0.

### Exception 2: Token JWT hết hạn (Expired) trong phiên làm việc
*   **Logic Nghiệp Vụ (Silent Refresh & Force Logout):**
    *   Khi Access Token hết hạn (Response trả về `401 Unauthorized` kèm error code `ACCESS_TOKEN_EXPIRED`):
        *   Ứng dụng phía Client (Web/Mobile) tự động gọi ngầm API `/api/v1/auth/refresh` bằng phương thức POST.
        *   Hệ thống đọc Refresh Token từ HTTP-Only Cookie. Nếu Refresh Token còn hạn và hợp lệ:
            *   Hệ thống tạo Access Token mới và trả về cho Client (`Silent Refresh`). Phiên làm việc được tiếp tục mà không làm gián đoạn trải nghiệm người dùng.
    *   Nếu Refresh Token cũng đã hết hạn hoặc không hợp lệ (Response trả về `401 Unauthorized` kèm error code `REFRESH_TOKEN_EXPIRED` hoặc `SESSION_EXPIRED`):
        *   Hệ thống thu hồi toàn bộ token hiện tại trên Database/Redis (nếu có lưu whitelist/blacklist).
        *   Client thực hiện xóa sạch bộ nhớ tạm thời của phiên làm việc (Clear Session storage / Local storage).
        *   Chuyển hướng bắt buộc (Force Logout) người dùng về trang Đăng nhập kèm thông báo: *"Phiên làm việc đã hết hạn. Vui lòng đăng nhập lại."*

### Exception 3: Tài khoản ở trạng thái khóa (Inactive) cố gắng đăng nhập
*   **Logic Nghiệp Vụ:**
    *   Khi người dùng gửi Email và Mật khẩu chính xác, hệ thống truy vấn thông tin User từ Database.
    *   Hệ thống kiểm tra trường trạng thái `status`. Nếu giá trị là `Inactive` hoặc `Banned`:
        *   Hệ thống từ chối cấp phát cặp token JWT (không sinh Access/Refresh Token).
        *   Hệ thống trả về HTTP Status Code `403 Forbidden` kèm thông điệp lỗi: *"Tài khoản đã bị vô hiệu hóa. Vui lòng liên hệ bộ phận hỗ trợ kỹ thuật."*
        *   **Audit Logging:** Hệ thống ghi nhận một bản ghi log mức độ `WARN` chứa các thông tin: `[Timestamp] - [Login Failed] - [Reason: Account Inactive] - [Email: user@example.com] - [IP Address] - [User Agent]`.

## 4. Thiết Kế API Payload Mẫu

### Request Đăng nhập chung (POST /api/v1/auth/login)
```json
{
  "email": "user@shopai.com",
  "password": "Password123!"
}
```

### Response Exception 1: Nhập sai mật khẩu lần thứ 5 (HTTP 423 Locked)
```json
{
  "status": 423,
  "error": "LOCKED",
  "message": "Tài khoản của bạn đã bị khóa tạm thời trong 15 phút do nhập sai mật khẩu quá 5 lần. Một email hướng dẫn đã được gửi tới địa chỉ của bạn.",
  "timestamp": "2026-06-30T15:00:00Z",
  "details": {
    "lockoutUntil": "2026-06-30T15:15:00Z"
  }
}
```

### Response Exception 2: Refresh Token hết hạn (HTTP 401 Unauthorized)
```json
{
  "status": 401,
  "error": "SESSION_EXPIRED",
  "message": "Phiên làm việc đã hết hạn. Vui lòng đăng nhập lại để tiếp tục sử dụng hệ thống.",
  "timestamp": "2026-06-30T15:05:00Z"
}
```

### Response Exception 3: Đăng nhập tài khoản bị khóa Inactive (HTTP 403 Forbidden)
```json
{
  "status": 403,
  "error": "ACCOUNT_DISABLED",
  "message": "Tài khoản của bạn đang ở trạng thái vô hiệu hóa. Vui lòng liên hệ với bộ phận Quản trị viên của Shop AI để được hỗ trợ giải quyết.",
  "timestamp": "2026-06-30T15:10:00Z"
}
```
```
