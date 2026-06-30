# TÀI LIỆU ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENT)
## MODULE: ĐĂNG NHẬP (USER AUTHENTICATION & IAM) - DỰ ÁN SHOP AI

---

### 1. Mã và Tên yêu cầu chức năng (Requirement Code & Name)
*   **Mã yêu cầu:** `FR-AUTH-01`
*   **Tên yêu cầu:** Đăng nhập hệ thống (User Authentication)
*   **Mức độ ưu tiên:** High (Bắt buộc)
*   **Phiên bản:** 1.0
*   **Người thực hiện:** Senior System Analyst

---

### 2. Mô tả tổng quan (Description)
Yêu cầu này đặc tả chức năng xác thực danh tính người dùng khi truy cập vào hệ thống "Shop AI" thông qua thông tin định danh (Username/Email và Mật khẩu). Hệ thống sử dụng chuẩn bảo mật **JSON Web Token (JWT)** để quản lý phiên làm việc dưới dạng Stateless Session và cơ chế **Phân quyền dựa trên vai trò (RBAC - Role-Based Access Control)** để xác định quyền hạn truy cập tài nguyên sau khi đăng nhập thành công.

Chức năng cũng tích hợp các cơ chế bảo mật nâng cao bao gồm:
*   **Phòng chống Brute-force:** Tự động khóa tài khoản tạm thời khi phát hiện hành vi dò mật khẩu.
*   **Xoay vòng Refresh Token (Refresh Token Rotation - RTR):** Đảm bảo phiên làm việc được duy trì liên tục, an toàn mà không bắt người dùng đăng nhập lại nhiều lần.
*   **Từ chối truy cập tài khoản bị khóa:** Ngăn chặn ngay lập tức mọi cố gắng đăng nhập của tài khoản ở trạng thái ngưng hoạt động (Inactive/Suspended).

---

### 3. Tiền điều kiện (Pre-conditions) & Hậu điều kiện (Post-conditions)

#### 3.1. Tiền điều kiện (Pre-conditions)
1.  Người dùng đã đăng ký tài khoản thành công trên hệ thống Shop AI và thông tin tài khoản được lưu trữ trong Cơ sở dữ liệu (CSDL).
2.  Tài khoản người dùng được gán ít nhất một vai trò hợp lệ (ví dụ: `ROLE_CUSTOMER`, `ROLE_MERCHANT`, `ROLE_ADMIN`).
3.  Thiết bị của người dùng có kết nối mạng internet và giao diện đăng nhập (Client Web/App) có thể kết nối với Backend API.

#### 3.2. Hậu điều kiện (Post-conditions)
1.  **Đăng nhập thành công:**
    *   Hệ thống cấp phát một cặp JWT hợp lệ gồm: **Access Token** (thời hạn ngắn: 15 phút) và **Refresh Token** (thời hạn dài: 7 ngày).
    *   Hệ thống reset bộ đếm số lần đăng nhập sai của tài khoản về `0`.
    *   Client nhận được Token, lưu trữ an toàn (ví dụ: HttpOnly Cookie với cờ `Secure`, `SameSite=Strict` hoặc Storage an toàn của Client) và chuyển hướng người dùng đến trang chức năng phù hợp theo vai trò (Role).
    *   Hành động đăng nhập được ghi nhận vào hệ thống Log giám sát (Audit Log).
2.  **Đăng nhập thất bại:**
    *   Không có Token nào được cấp phát.
    *   Hệ thống ghi nhận số lần đăng nhập sai (nếu sai mật khẩu) hoặc từ chối truy cập do tài khoản bị khóa.
    *   Thông báo lỗi hiển thị rõ ràng trên giao diện cho người dùng và ghi nhận nhật ký bảo mật trên Backend.

---

### 4. Luồng xử lý chuẩn (Happy Path)

*   **Endpoint:** `POST /api/v1/auth/login`
*   **Content-Type:** `application/json`

#### 4.1. Biểu đồ tuần tự (Sequence Diagram)
```mermaid
sequenceDiagram
    autonumber
    actor User as Người dùng (Client)
    participant Gateway as API Gateway / Security Filter
    participant AuthService as Authentication Service
    participant UserDB as User Database (MySQL/PostgreSQL)
    participant TokenCache as Token Cache (Redis)

    User->>Gateway: POST /api/v1/auth/login {username, password}
    Gateway->>AuthService: Chuyển tiếp request
    AuthService->>UserDB: Tìm kiếm User theo username/email
    UserDB-->>AuthService: Trả về thông tin User (status, hashed_password, roles)
    
    Note over AuthService: Kiểm tra status == ACTIVE
    Note over AuthService: So khớp mật khẩu sử dụng BCrypt
    
    AuthService->>UserDB: Reset failed_attempts = 0 (nếu > 0)
    AuthService->>AuthService: Tạo JWT Access Token & Refresh Token
    AuthService->>TokenCache: Lưu trữ Refresh Token ID (jti) & Expire time
    
    AuthService-->>Gateway: Trả về HttpStatus 200 OK + JWT Tokens
    Gateway-->>User: Trả về cặp Token + Thông tin User (roles, email...)
```

#### 4.2. Các bước thực hiện chi tiết

| Bước | Tác nhân | Hành động của Hệ thống | Dữ liệu/Kết quả đầu ra | Ghi chú / Ràng buộc kỹ thuật |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Người dùng | Nhập Username (hoặc Email) và Mật khẩu hợp lệ, nhấn nút "Đăng nhập". | `username`, `password` | Client thực hiện kiểm tra định dạng cơ bản trước khi gửi request (Client-side Validation). |
| 2 | Hệ thống (Client) | Gửi HTTP POST request đến API endpoint `/api/v1/auth/login`. | Request payload (JSON). | Xem mục 4.3 để biết chi tiết định dạng dữ liệu gửi. |
| 3 | Hệ thống (Backend) | Tìm kiếm tài khoản trong CSDL theo Username hoặc Email được cung cấp. | Thông tin thực thể User. | Sử dụng câu lệnh truy vấn tối ưu, có đánh index trường `username` và `email`. |
| 4 | Hệ thống (Backend) | Kiểm tra trạng thái tài khoản. Tài khoản đang ở trạng thái hoạt động (`status == 'ACTIVE'`). | Trạng thái hợp lệ. | Nếu trạng thái khác `ACTIVE`, chuyển sang luồng ngoại lệ `EX-AUTH-03`. |
| 5 | Hệ thống (Backend) | So sánh mật khẩu người dùng nhập vào với mật khẩu đã băm (hashed) trong CSDL. | Mật khẩu khớp hoàn toàn. | Sử dụng thuật toán băm an toàn như **BCrypt** hoặc **Argon2id**. Tuyệt đối không lưu mật khẩu dạng plaintext. |
| 6 | Hệ thống (Backend) | Đặt lại bộ đếm đăng nhập sai `failed_attempts` của tài khoản này trong CSDL về `0` (nếu đang lớn hơn 0). | Cập nhật record user. | Đảm bảo tính nhất quán của dữ liệu. |
| 7 | Hệ thống (Backend) | Lấy danh sách các vai trò (Roles) và quyền hạn (Permissions) của User từ CSDL. | Danh sách vai trò: `ROLE_CUSTOMER`... | Thực hiện Eager loading hoặc Join bảng để giảm thiểu số lượng truy vấn CSDL. |
| 8 | Hệ thống (Backend) | Sinh cặp Token: <br>- **Access Token** chứa các claims (sub, roles, email, exp).<br>- **Refresh Token** chứa thông tin định danh phiên làm việc. | Cặp chuỗi JWT. | Cấu hình thời hạn hết hạn tương ứng:<br>- Access Token: 15 phút (900 giây).<br>- Refresh Token: 7 ngày. |
| 9 | Hệ thống (Backend) | Lưu trữ Refresh Token trong Cache (Redis) cùng thời gian hết hạn (TTL) để quản lý phiên làm việc và phục vụ cơ chế thu hồi (Revocation). | Key: `rt:<user_id>:<jti>`, Value: `active` | Lưu trữ trong bộ nhớ đệm giúp truy xuất nhanh và tự giải phóng bộ nhớ khi hết hạn. |
| 10 | Hệ thống (Backend) | Trả về HTTP Status `200 OK` kèm theo cặp Token và thông tin User. | Response Payload (JSON). | Xem mục 4.4 để biết chi tiết định dạng dữ liệu trả về. |
| 11 | Hệ thống (Client) | Nhận response, lưu cặp Token vào bộ nhớ an toàn và chuyển hướng người dùng đến giao diện tương ứng (ví dụ: Trang chủ mua sắm). | Giao diện hệ thống sau đăng nhập. | Đảm bảo Client tự động đính kèm Access Token vào Authorization Header (`Bearer <Token>`) trong các request tiếp theo. |

#### 4.3. Định dạng Request Body (JSON)
```json
{
  "username": "customer_test_01",
  "password": "SecurePassword123!"
}
```

#### 4.4. Định dạng Response Body (JSON) - HttpStatus `200 OK`
```json
{
  "status": "success",
  "code": 200,
  "message": "Đăng nhập thành công.",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJjdXN0b21lcl90ZXN0XzAxIiwiZW1haWwiOiJjdXN0b21lckBzaG9wYWkuY29tIiwicm9sZXMiOlsiUk9MRV9DVVNUT01FUiJdLCJpYXQiOjE3OTIxNjAwMDAsImV4cCI6MTc5MjE2MDkwMH0.Signature",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJjdXN0b21lcl90ZXN0XzAxIiwianRpIjoiYWJjZC0xMjM0LWVmZ2gtNTY3OCIsImV4cCI6MTc5Mjc2NDgwMH0.Signature",
    "token_type": "Bearer",
    "expires_in": 900,
    "user": {
      "id": "usr_998877",
      "username": "customer_test_01",
      "email": "customer@shopai.com",
      "roles": ["ROLE_CUSTOMER"]
    }
  }
}
```

---

### 5. Luồng xử lý ngoại lệ (Exception Flows)

#### 5.1. EX-AUTH-01: Phòng chống Brute-force (Sai mật khẩu liên tiếp)
Nhằm chống lại các cuộc tấn công dò quét mật khẩu, hệ thống phải giới hạn số lần nhập sai liên tiếp và áp dụng cơ chế khóa tạm thời.

##### 5.1.1. Luồng nghiệp vụ
```mermaid
flowchart TD
    A[Bắt đầu Đăng nhập] --> B{Kiểm tra CSDL: Tài khoản bị khóa tạm thời?}
    B -- Đúng --> C[Trả về HttpStatus 423 Locked + Thời gian còn lại]
    B -- Sai --> D{Mật khẩu khớp?}
    D -- Đúng --> E[Reset failed_attempts = 0 <br> Cấp phát Token đăng nhập thành công]
    D -- Sai --> F[Tăng failed_attempts thêm 1]
    F --> G{failed_attempts >= 5?}
    G -- Đúng --> H[Cập nhật status = LOCKED_TEMPORARILY <br> Cập nhật lockout_until = Hiện tại + 15 phút]
    H --> I[Ghi log bảo mật <br> Trả về HttpStatus 423 Locked]
    G -- Sai --> J[Trả về HttpStatus 401 Unauthorized <br> Báo số lần còn lại]
```

##### 5.1.2. Đặc tả chi tiết
*   **Kịch bản 1: Nhập sai mật khẩu dưới 5 lần liên tiếp (Ví dụ: Lần 1 đến lần 4)**
    1.  Người dùng nhập sai mật khẩu.
    2.  Hệ thống thực hiện truy vấn và tăng giá trị cột `failed_attempts` của User trong DB lên `failed_attempts = failed_attempts + 1`.
    3.  Hệ thống trả về HTTP Status `401 Unauthorized`.
    4.  Response JSON thông báo rõ số lần thử còn lại:
        ```json
        {
          "status": "error",
          "code": 401,
          "message": "Thông tin đăng nhập không chính xác. Bạn còn 3 lần thử lại trước khi tài khoản bị khóa tạm thời.",
          "error_code": "INVALID_CREDENTIALS",
          "details": {
            "failed_attempts": 2,
            "remaining_attempts": 3
          }
        }
        ```

*   **Kịch bản 2: Nhập sai mật khẩu lần thứ 5 liên tiếp**
    1.  Người dùng nhập sai mật khẩu lần thứ 5.
    2.  Hệ thống tăng `failed_attempts` lên `5`.
    3.  Hệ thống tự động thay đổi trạng thái tài khoản:
        *   `status` chuyển sang `LOCKED_TEMPORARILY`.
        *   `lockout_until` được gán giá trị: `Thời gian hiện tại + 15 phút` (Ví dụ: `CurrentTime: 2026-06-30T13:47:22Z` -> `lockout_until: 2026-06-30T14:02:22Z`).
    4.  Hệ thống ghi nhận một sự kiện bảo mật (Security Event Alert) vào Audit Log.
    5.  Hệ thống trả về HTTP Status `423 Locked` (Không sử dụng 401 để chỉ rõ trạng thái khóa tài nguyên).
    6.  Response JSON chi tiết:
        ```json
        {
          "status": "error",
          "code": 423,
          "message": "Tài khoản của bạn đã bị khóa tạm thời trong 15 phút do nhập sai mật khẩu quá 5 lần liên tiếp. Vui lòng thử lại sau.",
          "error_code": "ACCOUNT_TEMPORARILY_LOCKED",
          "details": {
            "lockout_until": "2026-06-30T14:02:22Z",
            "lockout_duration_seconds": 900
          }
        }
        ```

*   **Kịch bản 3: Thực hiện đăng nhập khi tài khoản đang bị khóa tạm thời**
    1.  Người dùng gửi request đăng nhập khi tài khoản đang ở trạng thái `LOCKED_TEMPORARILY`.
    2.  Hệ thống kiểm tra điều kiện thời gian: `CurrentTime < lockout_until`.
    3.  Hệ thống từ chối ngay lập tức mà không thực hiện kiểm tra mật khẩu hay làm tăng số lần nhập sai.
    4.  Hệ thống trả về HTTP Status `423 Locked`.
    5.  Response JSON thông báo thời gian mở khóa đếm ngược còn lại:
        ```json
        {
          "status": "error",
          "code": 423,
          "message": "Tài khoản của bạn đang bị khóa tạm thời. Vui lòng đợi thời gian khóa kết thúc.",
          "error_code": "ACCOUNT_TEMPORARILY_LOCKED",
          "details": {
            "lockout_until": "2026-06-30T14:02:22Z",
            "remaining_lockout_seconds": 450
          }
        }
        ```

*   **Kịch bản 4: Đăng nhập sau khi thời gian khóa tạm thời đã kết thúc**
    1.  Người dùng gửi request đăng nhập khi `CurrentTime >= lockout_until`.
    2.  Hệ thống phát hiện tài khoản đã hết thời hạn khóa.
    3.  Hệ thống thực hiện:
        *   Tự động cập nhật `status = ACTIVE`.
        *   Đặt lại `failed_attempts = 0`.
        *   Xóa giá trị `lockout_until = NULL`.
    4.  Hệ thống tiếp tục xử lý đăng nhập theo luồng Happy Path (nếu mật khẩu đúng) hoặc luồng sai mật khẩu bình thường (nếu mật khẩu vẫn sai).

---

#### 5.2. EX-AUTH-02: Xử lý Token hết hạn (Access Token Expiration & Refresh Token Rotation)
Hệ thống sử dụng cơ chế xoay vòng Refresh Token (Refresh Token Rotation - RTR) để duy trì phiên đăng nhập bảo mật và mang lại trải nghiệm mượt mà (Seamless UX), không ngắt quãng trải nghiệm mua sắm của người dùng.

##### 5.2.1. Luồng nghiệp vụ đổi Token (RTR Flow)
```mermaid
sequenceDiagram
    autonumber
    actor Client as Client App (Browser)
    participant Gateway as API Gateway
    participant AuthService as Authentication Service
    participant TokenCache as Token Cache (Redis)

    Client->>Gateway: Gửi request mua sắm + Access Token hết hạn
    Gateway-->>Client: Trả về HttpStatus 401 Unauthorized (TOKEN_EXPIRED)
    
    Note over Client: Interceptor bắt lỗi TOKEN_EXPIRED<br/>Tạm giữ các API request khác
    
    Client->>Gateway: POST /api/v1/auth/refresh {refresh_token}
    Gateway->>AuthService: Chuyển tiếp request làm mới token
    
    AuthService->>AuthService: Xác thực chữ ký & Expirity của Refresh Token
    AuthService->>TokenCache: Kiểm tra Refresh Token ID (jti) có tồn tại và hợp lệ?
    
    alt Refresh Token hợp lệ
        TokenCache-->>AuthService: Hợp lệ (Key active)
        AuthService->>TokenCache: Xóa/Thu hồi Refresh Token ID cũ (Revoke)
        AuthService->>AuthService: Sinh Access Token mới & Refresh Token mới (RTR)
        AuthService->>TokenCache: Lưu trữ Refresh Token ID mới
        AuthService-->>Gateway: Trả về cặp Token mới (200 OK)
        Gateway-->>Client: Trả về cặp Token mới
        Note over Client: Cập nhật Token mới vào Storage
        Client->>Gateway: Tự động gửi lại API request mua sắm với Access Token mới
        Gateway-->>Client: Trả về kết quả mua sắm thành công
    else Refresh Token Không hợp lệ / Hết hạn / Đã từng sử dụng trước đó (Tấn công replay)
        TokenCache-->>AuthService: Không tìm thấy key hoặc đã bị thu hồi
        AuthService->>TokenCache: Hủy toàn bộ phiên làm việc của user đó (Revoke all)
        AuthService-->>Gateway: Trả về HttpStatus 401 Unauthorized (SESSION_EXPIRED)
        Gateway-->>Client: Trả về lỗi SESSION_EXPIRED
        Note over Client: Xóa sạch Token ở storage<br/>Chuyển hướng user về trang /login
    end
```

##### 5.2.2. Đặc tả chi tiết
*   **Trường hợp 2A: Access Token hết hạn nhưng Refresh Token còn hiệu lực**
    1.  Client gửi request kèm theo Access Token đã hết hạn.
    2.  Hệ thống xác thực chữ ký JWT của Access Token và phát hiện claim `exp` đã nhỏ hơn thời gian hiện tại.
    3.  Hệ thống trả về HTTP Status `401 Unauthorized` kèm cấu trúc JSON lỗi đặc thù:
        ```json
        {
          "status": "error",
          "code": 401,
          "message": "Access Token đã hết hạn.",
          "error_code": "TOKEN_EXPIRED"
        }
        ```
    4.  Client nhận diện mã lỗi `TOKEN_EXPIRED`, sử dụng Interceptor tự động gửi yêu cầu làm mới đến endpoint:
        *   `POST /api/v1/auth/refresh`
        *   Payload JSON:
            ```json
            {
              "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJjdXN0b21lcl90ZXN0XzAxIiwianRpIjoiYWJjZC0xMjM0LWVmZ2gtNTY3OCIsImV4cCI6MTc5Mjc2NDgwMH0.Signature"
            }
            ```
    5.  Hệ thống (Backend) tiếp nhận request:
        *   Xác thực tính hợp lệ của Refresh Token (chữ ký, thời gian hết hạn).
        *   Kiểm tra sự tồn tại của ID Refresh Token (`jti` claim) trong Redis Cache: Key `rt:<user_id>:<jti>` phải đang có giá trị `active`.
    6.  Hệ thống thực hiện cơ chế **Xoay vòng Token (Rotation)**:
        *   Thu hồi token cũ bằng cách xóa key `rt:<user_id>:<jti>` cũ khỏi Redis.
        *   Tạo Access Token mới.
        *   Tạo Refresh Token mới với ID mới (`new_jti`).
        *   Lưu key `rt:<user_id>:<new_jti>` mới vào Redis.
    7.  Hệ thống trả về HTTP Status `200 OK` chứa cặp token mới cho Client (Format tương tự phần 4.4).
    8.  Client lưu trữ cặp token mới vào bộ nhớ và thực hiện gửi lại (retry) các request API bị chặn ban đầu bằng Access Token mới mà người dùng không hề nhận biết có sự gián đoạn.

*   **Trường hợp 2B: Refresh Token hết hạn hoặc không hợp lệ**
    1.  Khi Client gửi request làm mới token đến `POST /api/v1/auth/refresh`.
    2.  Hệ thống xác thực Refresh Token và phát hiện token đã hết hạn (`exp` đã qua) hoặc chữ ký không hợp lệ.
    3.  Hệ thống trả về HTTP Status `401 Unauthorized` kèm thông báo lỗi phiên làm việc:
        ```json
        {
          "status": "error",
          "code": 401,
          "message": "Phiên làm việc đã hết hạn hoặc không hợp lệ. Vui lòng đăng nhập lại.",
          "error_code": "SESSION_EXPIRED"
        }
        ```
    4.  Client nhận diện lỗi `SESSION_EXPIRED`, thực hiện dọn dẹp (clear) toàn bộ Token trong Storage của Client và chuyển hướng người dùng về trang Đăng nhập (`/login`).

*   **Trường hợp 2C: Phát hiện Refresh Token đã được sử dụng trước đó (Phòng chống tấn công Replay)**
    Nếu kẻ tấn công đánh cắp được Refresh Token cũ và cố gắng sử dụng lại để đổi lấy Access Token mới, hệ thống phải phát hiện và ngăn chặn lập tức:
    1.  Client (hoặc kẻ tấn công) gửi Refresh Token cũ có ID `abcd-1234-efgh-5678` đã bị xóa/đánh dấu thu hồi trong Redis.
    2.  Hệ thống phát hiện trong Redis không tồn tại Key `rt:<user_id>:abcd-1234-efgh-5678` hoặc Key này đã nằm trong danh sách đen (Blacklist).
    3.  **Hành động khẩn cấp:** Để bảo vệ người dùng, hệ thống lập tức thu hồi toàn bộ tất cả các Refresh Token đang hoạt động của User đó trong Redis (Hủy toàn bộ phiên làm việc của User này ở mọi thiết bị để buộc người dùng chính chủ và kẻ tấn công đều bị log out).
    4.  Hệ thống ghi log cảnh báo bảo mật nghiêm trọng (Security Alert Log) bao gồm: IP, User Agent của request khả nghi.
    5.  Hệ thống trả về HTTP Status `401 Unauthorized` kèm mã lỗi:
        ```json
        {
          "status": "error",
          "code": 401,
          "message": "Cảnh báo bảo mật: Phiên làm việc không an toàn. Vui lòng đăng nhập lại.",
          "error_code": "TOKEN_REUSE_DETECTED"
        }
        ```
    6.  Client nhận phản hồi, xóa sạch Storage và yêu cầu đăng nhập lại bằng xác thực đa nhân tố hoặc mật khẩu mới.

---

#### 5.3. EX-AUTH-03: Truy cập tài khoản bị khóa (Inactive/Suspended Account)
Tài khoản người dùng vì một lý do nào đó đã bị khóa vĩnh viễn (Suspended), khóa tạm thời từ phía quản trị viên hoặc chưa được kích hoạt (Inactive). Hệ thống phải từ chối xác thực ngay lập tức.

##### 5.3.1. Đặc tả chi tiết
*   **Kịch bản 1: Đăng nhập tài khoản bị khóa/đình chỉ (Suspended)**
    1.  Người dùng gửi request đăng nhập với thông tin tài khoản (kể cả khi Username và Mật khẩu hoàn toàn chính xác).
    2.  Hệ thống truy vấn thông tin User trong CSDL và phát hiện thuộc tính trạng thái tài khoản `status = 'SUSPENDED'`.
    3.  Hệ thống chấm dứt luồng xác thực ngay lập tức, không kiểm tra tiếp mật khẩu (để tránh lãng phí tài nguyên và rò rỉ cơ chế so khớp mật khẩu).
    4.  Hệ thống trả về HTTP Status `403 Forbidden` (Từ chối quyền truy cập tài nguyên do vi phạm chính sách trạng thái).
    5.  Response JSON thông báo rõ ràng về trạng thái tài khoản:
        ```json
        {
          "status": "error",
          "code": 403,
          "message": "Tài khoản của bạn đã bị khóa hoặc đình chỉ hoạt động do vi phạm điều khoản dịch vụ. Vui lòng liên hệ bộ phận hỗ trợ khách hàng tại support@shopai.com để biết thêm chi tiết.",
          "error_code": "ACCOUNT_SUSPENDED"
        }
        ```
    6.  Giao diện Client hiển thị popup hoặc thông báo lỗi màu đỏ nổi bật với nội dung tương tự response.

*   **Kịch bản 2: Đăng nhập tài khoản chưa kích hoạt (Inactive)**
    1.  Người dùng gửi request đăng nhập với thông tin tài khoản chưa xác minh email/kích hoạt.
    2.  Hệ thống truy vấn thông tin User trong CSDL và phát hiện thuộc tính trạng thái tài khoản `status = 'INACTIVE'`.
    3.  Hệ thống chấm dứt luồng xác thực ngay lập tức.
    4.  Hệ thống trả về HTTP Status `403 Forbidden`.
    5.  Response JSON thông báo hướng dẫn kích hoạt:
        ```json
        {
          "status": "error",
          "code": 403,
          "message": "Tài khoản của bạn chưa được kích hoạt. Vui lòng kiểm tra email của bạn để hoàn tất quy trình kích hoạt trước khi đăng nhập.",
          "error_code": "ACCOUNT_INACTIVE",
          "details": {
            "registered_email": "c***r@shopai.com"
          }
        }
        ```
    6.  Giao diện Client hiển thị thông báo kèm nút "Gửi lại email kích hoạt".

---

### 6. Bảng tổng hợp mã lỗi và mã trạng thái HTTP (Error Code Mapping)

| Mã lỗi HTTP (Status Code) | Mã lỗi Nghiệp vụ (Error Code) | Thông điệp hiển thị giao diện (User-friendly Message) | Mô tả ngữ cảnh |
| :--- | :--- | :--- | :--- |
| `200 OK` | (Không có) | Đăng nhập thành công / Làm mới token thành công | Đăng nhập hợp lệ hoặc Refresh token thành công. |
| `401 Unauthorized` | `INVALID_CREDENTIALS` | Mật khẩu không chính xác. Bạn còn {N} lần thử lại. | Người dùng nhập sai mật khẩu (lần 1 đến 4). |
| `401 Unauthorized` | `TOKEN_EXPIRED` | Phiên làm việc tạm thời hết hạn. (Hệ thống tự làm mới) | Access Token hết hạn, Client cần gọi API refresh token. |
| `401 Unauthorized` | `SESSION_EXPIRED` | Phiên làm việc đã hết hạn. Vui lòng đăng nhập lại. | Refresh token hết hạn hoặc không hợp lệ. |
| `401 Unauthorized` | `TOKEN_REUSE_DETECTED`| Cảnh báo bảo mật: Phiên làm việc không an toàn. Vui lòng đăng nhập lại. | Phát hiện sử dụng lại Refresh token cũ (Tấn công Replay). |
| `403 Forbidden` | `ACCOUNT_SUSPENDED` | Tài khoản của bạn đã bị khóa hoặc đình chỉ hoạt động. | Tài khoản bị vô hiệu hóa vĩnh viễn hoặc bởi quản trị viên. |
| `403 Forbidden` | `ACCOUNT_INACTIVE` | Tài khoản chưa được kích hoạt. Hãy kiểm tra email. | Tài khoản mới tạo chưa kích hoạt. |
| `423 Locked` | `ACCOUNT_TEMPORARILY_LOCKED` | Tài khoản bị tạm khóa 15 phút do nhập sai quá 5 lần. | Nhập sai mật khẩu liên tiếp lần thứ 5 hoặc cố đăng nhập khi đang bị khóa. |
