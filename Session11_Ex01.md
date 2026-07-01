# Bài làm: Lựa chọn Prompt tối ưu để sinh class `PaymentValidator`

## Đáp án lựa chọn

**Chọn: Phương án B**

---

# Phân tích lý do lựa chọn

Phương án B là phương án tối ưu vì đáp ứng đầy đủ cấu trúc của một Prompt chất lượng theo mô hình **5 thành phần**:

## 1. Role (Vai trò)

Prompt chỉ định rõ AI:

> "Đóng vai Senior Java Developer"

Điều này giúp AI:

- Sinh mã theo tư duy của lập trình viên có kinh nghiệm.
- Tuân thủ các best practice của Java.
- Tạo mã nguồn có chất lượng cao hơn thay vì chỉ tạo đoạn code đơn giản.

---

## 2. Task (Nhiệm vụ)

Prompt mô tả rất rõ nhiệm vụ:

> "Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng."

AI biết chính xác cần:

- Sinh đúng một class
- Tên class là `PaymentValidator`
- Chức năng duy nhất là kiểm tra số thẻ bằng thuật toán Luhn

Không có sự mơ hồ về yêu cầu.

---

## 3. Context (Ngữ cảnh)

Prompt bổ sung đầy đủ bối cảnh:

> "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán."

Điều này giúp AI hiểu:

- Đây là code production.
- Không phải ví dụ học tập.
- Mục tiêu là kiểm tra dữ liệu trước khi gọi Payment API.
- Có thể ưu tiên tính ổn định và khả năng tái sử dụng.

Ngữ cảnh đầy đủ giúp giảm nguy cơ AI sinh những đoạn code không phù hợp.

---

## 4. Constraints (Ràng buộc)

Đây là phần quan trọng nhất.

Prompt yêu cầu rõ:

- Java 17
- Thuật toán Luhn
- Nếu chuỗi rỗng → `IllegalArgumentException`
- Nếu chứa chữ cái → `IllegalArgumentException`

Các ràng buộc giúp:

- AI không tự ý dùng phiên bản Java khác.
- Không thay thế Luhn bằng thuật toán khác.
- Thống nhất cách xử lý lỗi.
- Mã nguồn phù hợp chuẩn của dự án.

Việc có nhiều ràng buộc làm giảm đáng kể khả năng AI "đoán" yêu cầu.

---

## 5. Output Format (Định dạng đầu ra)

Prompt quy định:

> "Chỉ trả về mã nguồn Java trong một code block, không giải thích."

Lợi ích:

- Dễ copy vào IDE.
- Không có văn bản thừa.
- Phù hợp khi dùng AI để sinh mã trực tiếp.

Đầu ra nhất quán giúp tăng hiệu quả sử dụng.

---

# Vì sao phương án B là tốt nhất?

- Có đầy đủ 5 thành phần của Prompt Engineering.
- Mục tiêu rõ ràng.
- Ngữ cảnh đầy đủ.
- Có ràng buộc kỹ thuật cụ thể.
- Có định dạng đầu ra rõ ràng.
- Giảm nguy cơ AI sinh mã sai yêu cầu hoặc thêm nội dung không cần thiết.
- Phù hợp với môi trường phát triển phần mềm thực tế.

---

# Phân tích phương án A

Prompt:

> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

## Hạn chế

### Thiếu Role

Không quy định AI đóng vai trò gì.

Hậu quả:

- AI có thể sinh code theo phong cách tutorial.
- Không đảm bảo chuẩn production.

---

### Thiếu Context

Không biết:

- Dùng trong hệ thống nào.
- Dùng cho API hay ứng dụng desktop.
- Có yêu cầu xử lý ngoại lệ hay không.

Điều này khiến AI phải tự suy đoán.

---

### Thiếu Constraints

Không quy định:

- Java phiên bản nào.
- Có cần validate chuỗi rỗng không.
- Có cần xử lý chữ cái không.
- Có cần exception không.

AI có thể:

- Trả về `true/false`
- Hoặc bỏ qua các trường hợp lỗi.

---

### Thiếu Output Format

AI có thể:

- Giải thích thuật toán.
- Viết thêm ví dụ.
- Sinh nhiều class.

Làm kết quả không đúng mong muốn.

---

## Rủi ro Hallucination

Do thiếu ngữ cảnh, AI có thể:

- Tự thêm hàm `main()`.
- Tự thêm ví dụ sử dụng.
- Dùng Regex không được yêu cầu.
- Bỏ qua xử lý ngoại lệ.
- Sinh code theo Java cũ.

Đây là các biểu hiện của việc AI phải tự suy đoán yêu cầu.

---

# Phân tích phương án C

Prompt:

> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

## Sai lệch nhiệm vụ

Yêu cầu thực tế chỉ cần:

- Class `PaymentValidator`

Nhưng prompt lại yêu cầu thêm:

- Database SQL
- JDBC
- Hướng dẫn cài đặt
- Lưu thông tin thẻ

Điều này làm AI mở rộng phạm vi ngoài yêu cầu.

---

## Sai lệch Context

Việc lưu thông tin thẻ tín dụng không liên quan đến bài toán validate bằng thuật toán Luhn.

AI sẽ dành tài nguyên để sinh:

- SQL
- JDBC
- Hướng dẫn cài đặt

Trong khi đây không phải mục tiêu của bài toán.

---

## Nguy cơ Hallucination

Do yêu cầu quá rộng, AI có thể:

- Tự thiết kế bảng dữ liệu không phù hợp.
- Tự chọn MySQL hoặc PostgreSQL mà không được chỉ định.
- Sinh cấu trúc SQL không đúng chuẩn dự án.
- Đưa ra hướng dẫn kết nối JDBC không cần thiết.
- Sinh nhiều thành phần ngoài phạm vi bài tập.

Kết quả là đầu ra dài, khó kiểm soát và không tập trung vào nhiệm vụ chính.

---

# Kết luận

- **Phương án B** là lựa chọn tối ưu vì đáp ứng đầy đủ **5 thành phần của Prompt Engineering**:
  - Role
  - Task
  - Context
  - Constraints
  - Output Format
- Prompt giúp AI hiểu đúng yêu cầu, giảm hallucination và tạo mã nguồn đúng chuẩn dự án.
- **Phương án A** thiếu vai trò, ngữ cảnh, ràng buộc và định dạng đầu ra nên AI dễ suy đoán sai yêu cầu.
- **Phương án C** mở rộng phạm vi ngoài nhiệm vụ, gây sai lệch ngữ cảnh và tăng nguy cơ AI sinh nội dung không cần thiết.