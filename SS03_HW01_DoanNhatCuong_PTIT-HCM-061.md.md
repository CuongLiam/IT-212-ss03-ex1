# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

## Đáp án lựa chọn

**Phương án B**

## Phân tích

Em chọn **phương án B** vì prompt này áp dụng đầy đủ **5 thành phần cốt lõi của một Prompt hiệu quả**, giúp AI hiểu đúng yêu cầu và sinh mã nguồn chính xác ngay từ lần đầu.

- **Role (Vai trò):** "Hãy đóng vai trò là một Java Developer chuyên nghiệp." → Giúp AI xác định đúng vai trò và phong cách trả lời.
- **Goal (Mục tiêu):** "Viết class `UserService` xử lý đăng ký tài khoản (`registerUser`)." → Xác định rõ nhiệm vụ cần thực hiện.
- **Context (Bối cảnh):** "Dự án sử dụng Spring Boot 3.x và Java 17." → Cung cấp ngữ cảnh để AI sử dụng đúng công nghệ và cú pháp.
- **Constraint (Ràng buộc):** Phải kiểm tra email bằng `userRepository.existsByEmail()`, nếu trùng thì ném `DuplicateEmailException`, đồng thời mã hóa mật khẩu bằng `PasswordEncoder`. → Giúp AI tuân thủ đúng yêu cầu nghiệp vụ.
- **Format (Định dạng đầu ra):** Yêu cầu trình bày dưới dạng mã nguồn Java kèm chú thích tiếng Việt ở từng bước. → Đảm bảo kết quả dễ đọc, dễ hiểu và đúng định dạng mong muốn.

Nhờ có đầy đủ 5 thành phần trên, Prompt B giúp AI tạo ra kết quả chính xác, giảm thời gian chỉnh sửa và đáp ứng đúng yêu cầu của bài toán.

## Nhược điểm của các phương án còn lại

### Phương án A

Phương án A chỉ nêu yêu cầu chung là viết code đăng ký tài khoản, mã hóa mật khẩu và kiểm tra email. Prompt này thiếu **Role**, thiếu **Context** (phiên bản Java, Spring Boot) và không quy định rõ **Format** đầu ra. Vì vậy AI có thể tạo ra mã nguồn chưa đúng cấu trúc hoặc trình bày không như mong muốn.

### Phương án C

Phương án C có đề cập một số ràng buộc nghiệp vụ nhưng vẫn thiếu **Role** và **Context**, đồng thời phần **Format** quá đơn giản, chỉ yêu cầu trả về code Java mà không yêu cầu chú thích hay cấu trúc cụ thể. Điều này khiến phản hồi của AI dễ thiếu chi tiết hoặc không đáp ứng đầy đủ yêu cầu của dự án.