---
name: exam-generator
description: Tạo, kiểm định, sửa và xuất PDF cho đề thi tham khảo giữa kỳ, cuối kỳ hoặc đề luyện tập từ tài liệu Markdown/text, PDF hoặc ảnh. Mặc định chạy đủ bốn bước trong một lần gọi, có thể gọi riêng từng bước. Hỗ trợ trắc nghiệm, tự luận và đề hỗn hợp với độ khó từ ngang mức tham chiếu đến khó hơn rất nhiều.
---

# Exam Generator

Tạo và hoàn thiện đề tham khảo theo tài liệu của học phần. Hướng dẫn và tên file của skill dùng chung cho mọi môn; ngôn ngữ đề theo yêu cầu hoặc tài liệu học phần, mặc định tiếng Việt nếu không rõ.


## Chọn bước

Khi người dùng yêu cầu tạo đề, mặc định thực hiện **Generate → Review → Revise → Export PDF** trong một lần gọi skill. Khi người dùng yêu cầu một bước riêng, chỉ thực hiện bước đó với đầu vào tương ứng. Yêu cầu chỉ tạo đề Markdown dừng ở Generate. Các yêu cầu kiểm định, sửa hoặc xuất PDF từ đề có sẵn dùng bước tương ứng mà không bắt buộc chạy lại các bước trước.

| Bước | Tài liệu cần đọc | Đầu ra của bước |
|---|---|---|
| Generate | [sources.md](references/sources.md) và [generate.md](references/generate.md) | `exam.md`, `exam-context.md` và file trung gian `exam-options.md` nếu đề có phương án trắc nghiệm |
| Review | [sources.md](references/sources.md) và [review.md](references/review.md). Tra [generate.md](references/generate.md) khi cần tiêu chí. | `review.md` gồm đáp án tự giải và kết quả kiểm định, cùng file trung gian `review-blind.md` nếu đề có phương án trắc nghiệm |
| Revise | [revise.md](references/revise.md). Tra [sources.md](references/sources.md) và [generate.md](references/generate.md) khi cần xác minh. | `exam-final.md` |
| Export PDF | [export-pdf.md](references/export-pdf.md) | `exam.pdf` |

## Điều phối toàn bộ quy trình

Agent cha chốt yêu cầu với người dùng, thực hiện Generate và điều phối đến khi có bản PDF đã kiểm tra. Các bước nối tiếp nhau theo đầu ra của từng bước, không cần người dùng gọi lại.

1. **Generate.** Agent cha đọc nguồn, hiệu chuẩn độ khó, viết đề và tự giải, rà soát toàn đề. Nếu tài liệu dài, cân nhắc giao từng phần nguồn hoặc nhóm câu cho sub-agent hỗ trợ phân tích hay soạn nháp. Agent cha đối chiếu kết quả với nguồn, chịu trách nhiệm về toàn bộ đề và hoàn tất các file đầu ra của Generate trước khi gọi Reviewer.
2. **Review.** Gọi một Reviewer với đường dẫn các file đầu vào và hướng dẫn kiểm định. Reviewer thực hiện blind review, sau đó đọc đề, bản đặc tả và tài liệu nguồn để kiểm định chuyên môn theo `review.md`. Agent cha chờ báo cáo hoàn tất và kiểm tra báo cáo áp dụng đúng bản đề trước khi chuyển bước.
3. **Revise.** Gọi một Reviser khác với `exam.md`, `exam-context.md`, `review.md`, nguồn cần xác minh và hướng dẫn sửa, xuất PDF. Reviser xác minh lại nhận xét, sửa đề và hoàn thiện đáp án theo yêu cầu bàn giao. Ghi và kiểm tra `exam-final.md` trước khi xuất.
4. **Export PDF.** Cùng Reviser dùng bản `exam-final.md` đã chốt và các tài nguyên trình bày liên quan để tạo, kiểm tra `exam.pdf`. Agent cha kiểm tra các đầu ra và bàn giao kết quả.

Khởi tạo Reviewer và Reviser riêng biệt với ngữ cảnh mới (`fork_turns: "none"` nếu công cụ hỗ trợ), không kế thừa lịch sử của agent cha. Chỉ truyền nhiệm vụ, đường dẫn tới file đầu vào và hướng dẫn cần đọc, thư mục đầu ra và thông tin cần thiết cho bước được giao. Trong lần bàn giao cho Reviewer, chỉ gửi đường dẫn và hướng dẫn để Reviewer lưu `review-blind.md` trước khi mở đề, bản đặc tả, nguồn hoặc đáp án. Dùng `exam-context.md` làm bản đặc tả chung. Giữ lời giải, đáp án tự rà soát và đánh giá riêng của Generator ngoài phần bàn giao. Bảo đảm mỗi agent mở được nguồn cần dùng. Nếu tệp đính kèm chỉ truy cập được ở phiên chính, dùng bản sao trong thư mục làm việc khi có thể và ghi đường dẫn cùng định danh tệp gốc trong context.

Agent cha xử lý các điểm cần làm rõ với người dùng và chỉ chuyển bước khi có đầu ra cần thiết. Nếu một bước không thể hoàn tất, kể cả khi không thể khởi tạo sub-agent độc lập, giữ các kết quả dùng được và báo rõ bước còn thiếu.

- Ba bước đầu (tạo đề, kiểm định, sửa đề) chỉ tạo đầu ra dạng Markdown/text; chưa dựng hình, dàn LaTeX hay xuất PDF. Vẫn đọc và phân tích tài liệu đầu vào ở dạng Markdown/text, PDF hoặc ảnh đính kèm, bao gồm chữ, công thức, bảng, đồ thị và hình minh họa. Không yêu cầu người dùng cung cấp bản text nếu có thể đọc trực tiếp nguồn. Chỉ yêu cầu bổ sung hoặc làm rõ khi nội dung cần thiết không đọc được hoặc còn mơ hồ; không tự đoán dữ kiện. Hình cần có trong đề được ghi bằng mô tả text để dựng ở bước xuất PDF.
- Bước PDF chuyển nguyên nội dung đã chốt; không giải bài, đánh giá độ khó hay sửa nội dung chuyên môn.

## Nhận đầu vào

Nếu nguồn có ảnh riêng hoặc ảnh được nhúng/liên kết trong Markdown, phải mở và xem trực tiếp toàn bộ ảnh học thuật liên quan trước khi tạo đề hoặc thực hiện kiểm định chuyên môn; đường dẫn tương đối tính từ thư mục chứa file Markdown. Không dùng văn bản, chú thích hay OCR để thay thế việc xem ảnh. Nếu ảnh không đọc được, báo rõ và hỏi khi cần; không tự bỏ qua rồi giao đề chỉ dựa trên phần chữ.

Đọc yêu cầu, ngữ cảnh và tài liệu để xác định những quyết định cần chốt cho lượt hiện tại. Giữ những lựa chọn người dùng đã nói rõ; với phần còn lại, đề xuất phương án có căn cứ để xác nhận hoặc hỏi thêm nếu chưa đủ rõ. Nội dung trao đổi tùy tình huống, có thể liên quan đến phạm vi, cấu trúc, mức khó, vai trò nguồn hoặc vấn đề riêng của học phần, không giới hạn ở các mục này.

Gộp đề xuất và câu hỏi liên quan, trình bày đủ ngắn để người dùng có thể đồng ý toàn bộ hoặc điều chỉnh mà không phải đọc lại nguồn. Chờ trả lời trước khi tạo đề. Không cần xác nhận lại phần đã được người dùng chốt hoặc giao tự quyết; nếu không còn phần cần trao đổi thì tiến hành.

Khi tạo đề, dùng mức khó 1–5 theo yêu cầu người dùng và bảng trong generate.md; nếu chưa có lựa chọn thì hỏi và chờ người dùng chọn trước khi tạo đề, không tự áp dụng mức mặc định. Mức khó 1–5 được hiệu chuẩn cho từng lượt: trước khi tạo đề, dựng cả năm mức cho đúng học phần và nguồn theo generate.md; các bước kiểm định và sửa dùng lại cùng thang từ `exam-context.md` khi có. Người dùng có thể ghi đè số câu, dạng câu, thời lượng, phạm vi, cách trả đáp án cuối cùng hoặc yêu cầu nhiều đề cho một lượt. Không bắt họ điền biểu mẫu hay nhập lại thông tin đã có.

Sử dụng các file, thư mục hoặc đường dẫn người dùng cung cấp cho lượt làm việc. Không tự tìm thư mục đề thi theo cấu trúc cố định hoặc dò nguồn khác trong workspace. Nếu chưa có tài liệu nguồn, yêu cầu người dùng cung cấp trước khi tạo đề. Các bước tiếp theo có thể dùng lại nguồn đã được giao cho cùng lượt tạo; không yêu cầu người dùng thả lại khi vẫn truy cập được. Không tự tạo hay sửa thư mục tài liệu môn.

Ưu tiên yêu cầu hiện tại của người dùng, rồi yêu cầu đã chốt cho lượt đang làm, rồi bằng chứng từ tài liệu. Không mang mặc định của môn này sang môn khác. Nếu yêu cầu chủ ý khác đề chính thức, ghi nhận đó là điều chỉnh của lượt tạo. Nếu các yêu cầu không thể đồng thời đáp ứng, hỏi đúng điểm mâu thuẫn.

## Hợp đồng đầu ra

- Tiêu đề đề chỉ gồm `ĐỀ THI THAM KHẢO GIỮA KỲ <TÊN HỌC PHẦN>`, `ĐỀ THI THAM KHẢO CUỐI KỲ <TÊN HỌC PHẦN>` hoặc `ĐỀ LUYỆN TẬP <TÊN HỌC PHẦN>`, tùy loại đề đã chốt. Không tự thêm mã môn, trường, năm học, mã đề, mức khó, lời giới thiệu hay tuyên bố kiểm định. Yêu cầu rõ ràng của người dùng có thể thay đổi mẫu này.
- `exam.md` chỉ gồm tiêu đề, hướng dẫn làm bài cần thiết, ngữ liệu và các phần/câu theo cấu trúc đã chốt. Lưu mức khó và thông tin bàn giao trong `exam-context.md`. Reviewer ghi đáp án kiểm định trong `review.md`. Reviser tạo đề và đáp án cuối theo [revise.md](references/revise.md).
- `exam-context.md` là bản đặc tả của một lượt tạo do Generator lập. Ghi đủ yêu cầu đã chốt, thang hiệu chuẩn cả năm mức, profile mục tiêu, nguồn và giới hạn liên quan theo [generate.md](references/generate.md).
- Lưu đầu ra vào nơi người dùng chỉ định. Nếu chưa có, dùng folder output của chat nếu có; nếu không thì `outputs/exams/<môn>/<loại-đề>/<lượt>/` trong workspace được phép ghi. Mỗi lượt có folder riêng; không ghi vào nguồn hay ghi đè kết quả của lượt khác.
- Khi bàn giao, gửi link các đầu ra theo yêu cầu và thông báo ngắn những giới hạn còn ảnh hưởng đến kết quả. Với yêu cầu chỉ nhận đề, giữ báo cáo có đáp án làm tài liệu kiểm định nội bộ. Giữ ghi chú kỹ thuật và tệp biên dịch phụ ngoài phần đề.
