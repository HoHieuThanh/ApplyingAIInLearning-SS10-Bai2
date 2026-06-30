[VAI TRÒ]
Hãy đóng vai trò là một Chuyên gia phân tích nghiệp vụ phần mềm cao cấp (Senior System Analyst) có chuyên môn sâu về An toàn thông tin và Quản lý định danh & truy cập (IAM).

[MỤC TIÊU]
Viết tài liệu Đặc tả yêu cầu chức năng (Functional Requirement - FR) chi tiết cho module "Đăng nhập" của dự án "Shop AI". Tài liệu phải đặc tả chính xác cách hệ thống xử lý các luồng đăng nhập, xác thực danh tính và giải quyết triệt để các trường hợp ngoại lệ để đội ngũ Lập trình (Dev) và Kiểm thử (QA) không bị mơ hồ.

[NGỮ CẢNH]
Hệ thống "Shop AI" sử dụng chuẩn bảo mật JSON Web Token (JWT) để quản lý phiên làm việc và Phân quyền dựa trên vai trò (RBAC) để cấp quyền truy cập. Luồng đăng nhập bao gồm việc kiểm tra thông tin tài khoản, cấp Access Token/Refresh Token và xác thực các vai trò (roles) đang hoạt động của người dùng trong cơ sở dữ liệu.

[RÀNG BUỘC & BẪY DỮ LIỆU]
Bạn phải đặc tả chi tiết, rõ ràng hành vi của hệ thống, mã lỗi (status code) và thông báo hiển thị cho 3 trường hợp ngoại lệ (Edge Cases) nghiêm trọng sau:
1. Phòng chống Brute-force: Khi người dùng nhập sai mật khẩu quá 5 lần liên tiếp, tài khoản phải tự động bị khóa tạm thời trong 15 phút. Hãy đặc tả sự thay đổi trạng thái của tài khoản và cơ chế đếm ngược thời gian.
2. Xử lý Token hết hạn: Cách hệ thống xử lý khi JWT Access Token bị hết hạn (expired) ngay trong lúc người dùng đang thực hiện phiên làm việc (áp dụng cơ chế xoay vòng Refresh Token để cấp mới Access Token một cách mượt mà không bắt người dùng đăng nhập lại, hoặc hủy phiên nếu Refresh Token cũng hết hạn/không hợp lệ).
3. Truy cập tài khoản bị khóa: Khi một tài khoản đang ở trạng thái khóa (Inactive/Suspended) cố tình thực hiện đăng nhập (kể cả khi nhập đúng tên đăng nhập và mật khẩu), hệ thống phải từ chối và hiển thị thông báo lỗi bảo mật phù hợp.

[ĐỊNH DẠNG]
Trình bày kết quả bằng ngôn ngữ kỹ thuật, định dạng Markdown chuyên nghiệp theo cấu trúc sau:
1. Mã và Tên yêu cầu chức năng (Ví dụ: FR-AUTH-01: Đăng nhập người dùng)
2. Mô tả tổng quan (Description)
3. Tiền điều kiện (Pre-conditions) & Hậu điều kiện (Post-conditions)
4. Luồng xử lý chuẩn (Happy Path)
5. Luồng xử lý ngoại lệ (Exception Flows - Phải tách thành các mục riêng biệt cho 3 trường hợp bẫy dữ liệu đã nêu ở phần Ràng buộc).