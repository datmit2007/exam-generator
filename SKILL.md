---
name: exam-generator
description: Tạo, kiểm định, sửa và xuất PDF cho đề thi tham khảo giữa kỳ, cuối kỳ hoặc đề luyện tập từ tài liệu Markdown/text, PDF hoặc ảnh. Mặc định chạy đủ bốn bước trong một lần gọi, có thể gọi riêng từng bước. Hỗ trợ trắc nghiệm, tự luận và đề hỗn hợp với độ khó từ ngang mức tham chiếu đến khó hơn rất nhiều.
---

# Exam Generator

Hướng dẫn và tên file của skill dùng chung cho mọi môn; ngôn ngữ đề theo yêu cầu hoặc tài liệu học phần, mặc định tiếng Việt nếu không rõ.

## Chọn bước

Khi người dùng yêu cầu tạo đề, mặc định thực hiện **Generate → Review → Revise → Export PDF** trong một lần gọi skill. Nếu chỉ yêu cầu một bước, thực hiện bước đó với đầu vào tương ứng. Yêu cầu chỉ tạo đề Markdown dừng ở Generate.

Đường dẫn trong cột đầu ra là đường dẫn tương đối so với thư mục của lượt. Chỉ tạo tệp và thư mục cần cho các bước thực hiện.

| Bước | Tài liệu cần đọc | Đầu ra của bước |
|---|---|---|
| Generate | [sources.md](references/sources.md) và [generate.md](references/generate.md) | `work/exam.md`, `work/exam-context.md` và `work/exam-options.md` nếu đề có phương án trắc nghiệm |
| Review | [sources.md](references/sources.md) và [review.md](references/review.md). Tra [generate.md](references/generate.md) khi cần tiêu chí. | `work/review.md` gồm đáp án tự giải và kết quả kiểm định, cùng `work/review-blind.md` nếu đề có phương án trắc nghiệm |
| Revise | [revise.md](references/revise.md). Tra [sources.md](references/sources.md) và [generate.md](references/generate.md) khi cần xác minh. | `exam-final.md` |
| Export PDF | [export-pdf.md](references/export-pdf.md) | `exam.pdf` |

## Điều phối toàn bộ quy trình

Agent cha chốt yêu cầu, thực hiện Generate và điều phối toàn bộ quy trình đến khi có bản PDF đã kiểm tra.

1. **Generate.** Agent cha thực hiện Generate theo `generate.md`, có thể sử dụng sub-agent hỗ trợ nhưng chịu trách nhiệm về toàn bộ đề và hoàn tất các file đầu ra trước khi gọi Reviewer.
2. **Review.** Gọi Reviewer thực hiện kiểm định theo `review.md`, bắt đầu bằng blind review nếu đề có phương án trắc nghiệm. Agent cha kiểm tra báo cáo đã hoàn tất và áp dụng đúng bản đề trước khi chuyển bước.
3. **Revise.** Gọi một Reviser khác với `exam.md`, `exam-context.md`, `review.md` và nguồn cần thiết. Reviser thực hiện `revise.md`, hoàn tất và kiểm tra `exam-final.md` trước khi xuất PDF.
4. **Export PDF.** Cùng Reviser xuất và kiểm tra `exam.pdf` từ `exam-final.md` theo `export-pdf.md`. Agent cha kiểm tra đầu ra và bàn giao.

Khởi tạo Reviewer và Reviser riêng biệt với ngữ cảnh mới (`fork_turns: "none"` nếu hỗ trợ), không kế thừa lịch sử agent cha. Chỉ bàn giao nhiệm vụ, đường dẫn đầu vào và đầu ra của bước, hướng dẫn và thông tin cần thiết.

Nếu đề có phương án trắc nghiệm, chỉ bàn giao cho Reviewer nhiệm vụ, hướng dẫn và đường dẫn tệp. Hoàn tất `review-blind.md` chỉ từ `exam-options.md` trước khi tiếp cận nội dung đề, bản đặc tả, nguồn hoặc đáp án. Nếu đề không có phương án trắc nghiệm, bỏ qua blind review. Dùng `exam-context.md` làm bản đặc tả chung. Không bàn giao lời giải, đáp án tự rà soát hoặc đánh giá riêng của Generator.

Bảo đảm các agent truy cập được nguồn. Nếu cần sao chép tệp đính kèm vào thư mục làm việc, ghi đường dẫn bản sao và định danh tệp gốc trong context.

Agent cha xử lý các điểm cần làm rõ với người dùng và chỉ chuyển bước khi có đầu ra cần thiết. Nếu một bước không thể hoàn tất, kể cả khi không thể khởi tạo sub-agent độc lập, giữ các kết quả dùng được và báo rõ bước còn thiếu.

Generate, Review và Revise chỉ tạo đầu ra Markdown/text; hình cần dựng được ghi bằng mô tả text. Chỉ Export PDF mới thực hiện dựng hình và dàn trang, bảo toàn nội dung đã chốt, không giải bài, đánh giá độ khó hay sửa nội dung chuyên môn.

## Nhận đầu vào

Đọc trực tiếp tài liệu nguồn, bao gồm văn bản, công thức, bảng, đồ thị và hình minh họa. Không yêu cầu bản text nếu có thể đọc được nguồn.

Trước khi tạo đề hoặc kiểm định chuyên môn, phải mở và xem trực tiếp toàn bộ ảnh học thuật liên quan, kể cả ảnh riêng hoặc ảnh nhúng/liên kết trong Markdown; đường dẫn tương đối tính từ thư mục chứa file Markdown. Không dùng văn bản, chú thích hay OCR thay thế việc xem ảnh.

Báo rõ nội dung không đọc được; chỉ yêu cầu bổ sung hoặc làm rõ khi thông tin cần thiết không đọc được hoặc còn mơ hồ. Không tự bỏ qua nội dung cần thiết hoặc đoán dữ kiện.

Đọc yêu cầu, ngữ cảnh và tài liệu để xác định các quyết định cần chốt. Giữ lựa chọn người dùng đã xác định hoặc giao tự quyết; với phần còn lại, đề xuất phương án có căn cứ để xác nhận hoặc hỏi làm rõ.

Gộp các đề xuất và câu hỏi liên quan thành nội dung ngắn, đủ căn cứ để người dùng xác nhận hoặc điều chỉnh mà không phải đọc lại nguồn. Trao đổi linh hoạt theo tình huống, không dùng biểu mẫu cố định hay hỏi lại thông tin đã có. Chờ xác nhận trước khi tạo đề nếu còn quyết định chưa chốt.

Khi tạo đề, dùng mức khó 1–5 do người dùng chọn; nếu chưa rõ, hỏi và chờ trả lời, không tự áp mức mặc định. Trước khi tạo đề, hiệu chuẩn cả năm mức cho từng lượt theo học phần, nguồn và `generate.md`. Review và Revise dùng lại thang từ `exam-context.md` khi có. Người dùng có thể ghi đè các lựa chọn thiết kế đề, cách cung cấp đáp án cuối cùng hoặc yêu cầu nhiều đề trong một lượt.

Chỉ dùng nguồn người dùng cung cấp hoặc chỉ định để xác lập thiết kế đề. Không tự dò nguồn khác trong workspace. Sử dụng kiến thức chuyên môn và nguồn ngoài đáng tin cậy để xác minh theo [sources.md](references/sources.md) và giới hạn của người dùng. Nếu chưa có nguồn thiết kế đề, yêu cầu cung cấp trước khi tạo đề. Dùng lại nguồn giữa các bước nếu còn truy cập được, không yêu cầu gửi lại. Không tự tạo hay sửa thư mục tài liệu môn.

Ưu tiên yêu cầu hiện tại của người dùng, rồi yêu cầu đã chốt cho lượt đang làm, rồi bằng chứng từ tài liệu. Không mang mặc định của môn này sang môn khác. Nếu yêu cầu chủ ý khác đề chính thức, ghi nhận đó là điều chỉnh của lượt tạo. Nếu các yêu cầu không thể đồng thời đáp ứng, hỏi đúng điểm mâu thuẫn.

## Hợp đồng đầu ra

- Tiêu đề đề chỉ gồm `ĐỀ THI THAM KHẢO GIỮA KỲ <TÊN HỌC PHẦN>`, `ĐỀ THI THAM KHẢO CUỐI KỲ <TÊN HỌC PHẦN>` hoặc `ĐỀ LUYỆN TẬP <TÊN HỌC PHẦN>`, tùy loại đề đã chốt. Ngay dưới tiêu đề, trình bày hai dòng theo thứ tự với nhãn in đậm **Mức khó:** và **Phạm vi:**. Mức khó được biểu diễn dưới dạng `n/5`, với n là mức khó mục tiêu đã chốt, không kèm mô tả định tính. Phạm vi được mô tả ngắn gọn theo cách phân chia nội dung của học phần. Khi đề dùng ngôn ngữ khác tiếng Việt, chuyển mẫu tiêu đề và các nhãn sang ngôn ngữ của đề, giữ ý nghĩa, thứ tự và định dạng. Chỉ bổ sung thông tin khác khi thực sự cần thiết đối với đề. Không tự thêm mã môn, trường, năm học, mã đề, lời giới thiệu hay tuyên bố kiểm định. Yêu cầu rõ ràng của người dùng có thể thay đổi mẫu này.
- `exam.md` chỉ chứa tiêu đề, các dòng thông tin chính thức dưới tiêu đề theo quy định trên, hướng dẫn làm bài cần thiết, ngữ liệu và câu hỏi theo cấu trúc đã chốt. Không đưa đáp án, lời giải hay thông tin bàn giao vào file này. Reviewer ghi đáp án kiểm định trong `review.md`. Reviser hoàn thiện đề và đáp án cuối theo [revise.md](references/revise.md).
- `exam-context.md` là bản đặc tả của một lượt tạo do Generator lập. Ghi đủ yêu cầu đã chốt, thang hiệu chuẩn cả năm mức, profile mục tiêu, nguồn và giới hạn liên quan theo [generate.md](references/generate.md).
- Lưu đầu ra vào nơi người dùng chỉ định. Nếu chưa có, dùng folder output của chat nếu có; nếu không thì `outputs/exams/<môn>/<loại-đề>/<lượt>/` trong workspace được phép ghi. Mỗi lượt có folder riêng; không ghi vào nguồn hay ghi đè kết quả của lượt khác.
- Đặt `exam-final.md` và `exam.pdf` ngay trong thư mục của lượt tạo. Lưu các tệp Generate và Review vào `work/` theo bảng trên. Lưu tệp biên dịch, hình dựng và tài nguyên phục vụ xuất PDF vào `build/`.
- Bàn giao link đầu ra theo yêu cầu và nêu ngắn các giới hạn còn ảnh hưởng. Nếu người dùng chỉ nhận đề, giữ báo cáo chứa đáp án làm tài liệu kiểm định nội bộ. Không đưa ghi chú kỹ thuật hay tệp biên dịch phụ vào phần đề.
