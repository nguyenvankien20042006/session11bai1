# BÀI 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn (Lesson 01)

## Đáp án lựa chọn: **Phương án B**

---

## Lý do chọn Phương án B

Phương án B là tối ưu nhất vì nó tuân thủ đầy đủ **5 thành phần cấu trúc của Prompt**:

- **Vai trò (Role):** "Đóng vai Senior Java Developer" → xác định rõ AI phải hành xử như một lập trình viên giàu kinh nghiệm.
- **Mục tiêu (Goal):** Viết class `PaymentValidator` kiểm tra tính hợp lệ của thẻ tín dụng.
- **Ngữ cảnh (Context):** Hệ thống E-commerce, cần validate trước khi gửi API thanh toán.
- **Ràng buộc (Constraints):**
  - Dùng Java 17.
  - Triển khai thuật toán Luhn.
  - Ném ngoại lệ `IllegalArgumentException` nếu thẻ rỗng hoặc chứa chữ cái.
- **Định dạng (Format):** Chỉ trả về mã nguồn Java trong code block, không giải thích.

→ Nhờ cấu trúc đầy đủ, AI sẽ sinh ra mã nguồn chính xác, tuân thủ chuẩn dự án, tránh sai lệch ngữ cảnh hoặc sinh thêm nội dung không cần thiết.

---

## Lý do loại trừ Phương án A

- **Quá sơ sài:** Chỉ yêu cầu viết code ngắn gọn, không có ràng buộc về ngữ cảnh, chuẩn dự án, hay xử lý ngoại lệ.
- **Nguy cơ sai lệch:** AI có thể bỏ qua kiểm tra dữ liệu đầu vào hoặc không ném ngoại lệ đúng chuẩn.
- **Thiếu định dạng:** Không đảm bảo output chỉ là code, dễ sinh thêm giải thích hoặc ví dụ ngoài yêu cầu.

---

## Lý do loại trừ Phương án C

- **Sai trọng tâm:** Yêu cầu thêm database SQL và hướng dẫn JDBC, trong khi bài toán chỉ cần class `PaymentValidator`.
- **Nguy cơ hallucination:** AI có thể bịa ra cấu trúc database hoặc hướng dẫn cài đặt không chính xác.
- **Sai lệch ngữ cảnh:** Làm phức tạp yêu cầu, không phù hợp với mục tiêu validate thẻ tín dụng bằng Luhn.

---

## Kết luận

- **Phương án B** là lựa chọn tối ưu vì:
  - Tuân thủ chuẩn cấu trúc Prompt (5 thành phần).
  - Đảm bảo mã nguồn chính xác, đầy đủ ràng buộc.
  - Tránh rủi ro sai lệch ngữ cảnh hoặc sinh nội dung thừa.
- **Phương án A và C** bị loại vì thiếu ràng buộc, sai trọng tâm, và tiềm ẩn nguy cơ hallucination.
