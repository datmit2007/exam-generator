# Bước 2 — Kiểm định Markdown/text

### Blind review phương án trắc nghiệm

Bắt đầu bằng việc đọc `exam-options.md`. Thực hiện và lưu kết quả blind review vào `review-blind.md` trước khi tiếp nhận nội dung đề bài, bản đặc tả, tài liệu nguồn và đáp án.

Đánh giá khả năng đoán đáp án hoặc loại trừ phương án chỉ từ các lựa chọn. Xem xét cấu trúc, độ dài, ký hiệu, độ chính xác số liệu, giọng văn, mức độ quả quyết, điều kiện và mức độ đầy đủ của lập luận, tùy bản chất phương án.

Ghi rõ câu/ý, phương án được dự đoán hoặc loại trừ và căn cứ đối với những trường hợp phát hiện dấu hiệu. Chỉ đưa ra dự đoán khi có căn cứ.

Với đề có sẵn, agent điều phối chuẩn bị `exam-options.md` từ bản đề cần kiểm định trước khi Reviewer tiếp nhận nội dung. Bỏ qua blind review nếu đề không có phương án trắc nghiệm.

## Đầu vào và phạm vi

Sau blind review nếu có, đọc toàn bộ đề cần kiểm định, `exam-context.md` nếu có, yêu cầu hiện tại và toàn bộ nội dung các nguồn liên quan theo `sources.md`. Trực tiếp mở và xem toàn bộ ảnh học thuật liên quan; ghi nhận nội dung chưa đọc hoặc xác minh được.

Xác định phạm vi, mức khó và profile mục tiêu từ yêu cầu hiện tại, `exam-context.md` và thông tin trên đề. Ưu tiên yêu cầu mới rõ ràng của người dùng. Đối chiếu các dòng **Mức khó:** và **Phạm vi:** (hoặc nhãn tương ứng với ngôn ngữ của đề) với thiết kế đã chốt. Hỏi làm rõ khi có mâu thuẫn chưa giải quyết được.

Nếu thiếu thông tin mục tiêu, vẫn kiểm định nội dung và chỉ hỏi khi cần kết luận mức độ đáp ứng yêu cầu. Ghi rõ mục tiêu đã dùng và giới hạn đánh giá trong báo cáo.

Dùng đúng thang hiệu chuẩn 1–5 trong `exam-context.md`. Nếu chưa có thang nhưng đủ căn cứ, tái dựng theo `generate.md` trước khi đánh giá mức độ đáp ứng mục tiêu.

Đề cần kiểm định là đầu vào bắt buộc. Nếu thiếu context, khôi phục yêu cầu từ prompt và nguồn mà không cần chạy lại Generate. Khi thiếu nguồn, vẫn kiểm định nội dung nội tại và ghi rõ những kết luận về phạm vi, phong cách hoặc độ khó chưa đủ căn cứ.

## Cách kiểm định

Tự giải hoặc đánh giá từng câu theo điều kiện thực tế của đề. Nếu có đáp án được cung cấp, tự giải trước khi đối chiếu và ghi nhận chênh lệch có căn cứ. Chủ động xác minh kiến thức chưa chắc chắn theo `sources.md`.

- Kiểm tra tính đầy đủ, chính xác và nhất quán của câu hỏi cùng các thành phần liên quan. Bảo đảm câu làm được bằng kiến thức và công cụ được phép.
- Với trắc nghiệm, kiểm tra từng lựa chọn, số đáp án đúng theo dạng câu và cơ sở chuyên môn của phương án nhiễu. Xác định phần lời dẫn yêu cầu thí sinh chọn và rà những vế giải thích theo generate.md.
- Đối chiếu kết quả blind review với lời dẫn và đáp án tự giải. Xem xét sự khác biệt giữa các phương án để phân biệt dấu hiệu về cách viết với khác biệt cần thiết về chuyên môn, đồng thời kiểm tra những dấu hiệu phát sinh từ quan hệ giữa lời dẫn và phương án. Nếu dấu hiệu giúp đoán đúng hoặc loại phần lớn lựa chọn mà chưa cần vận dụng kiến thức đang được kiểm tra, nêu rõ lựa chọn, căn cứ và hướng xử lý.
- Với câu trắc nghiệm có lựa chọn ghép, thử bỏ qua lần lượt từng thành phần mà câu chủ đích đánh giá. Nếu phần còn lại đủ để chọn duy nhất đáp án, xác định vai trò của thành phần bị bỏ qua. Với thành phần là mục tiêu đánh giá, đề xuất chỉnh lời dẫn hoặc bộ lựa chọn để thí sinh thực sự phải xét đến nó. Với thành phần chỉ bổ trợ, cân nhắc đề xuất rút gọn cả lời dẫn và lựa chọn. Chỉ ghi nhận lỗi khi đường tắt làm mất một phần năng lực mà câu định kiểm tra.
- Với tự luận và câu mở, kiểm tra độ rõ của yêu cầu, tiêu chí đánh giá, cách trả lời hợp lệ và điểm nếu có. Đánh giá từng ý theo vai trò trong lời giải và cấu trúc đã chốt; không bác đáp án chỉ vì khác cách giải dự kiến.
- Đọc mục 2.1 của `generate.md` và đánh giá độ khó thực tế của từng câu hoặc nhóm câu theo thang đã hiệu chuẩn và các yếu tố tư duy tại mục đó. Kiểm tra việc tăng khó có thực chất, đúng phạm vi và phù hợp mức mục tiêu; không đồng nhất tải tính toán hoặc sự phức tạp của câu chữ với độ khó. Đánh giá tương đối với mốc đã chốt.
- Đánh giá phạm vi theo kiến thức và kỹ năng thực sự cần để giải, áp dụng nguyên tắc phân biệt bối cảnh câu hỏi với kiến thức cần thiết trong `sources.md`. Không coi việc câu hỏi hoặc dạng bài chưa xuất hiện trong nguồn là lỗi.
- Đối chiếu tính nguyên bản với nguồn đã đọc; chỉ ra câu nguồn cụ thể khi nhận xét về trùng lặp. Không tuyên bố mới so với mọi đề từng tồn tại.
- Đánh giá toàn đề về cấu trúc, khối lượng, độ bao phủ, yêu cầu tư duy, sự phụ thuộc giữa các câu và mức độ đáp ứng các điều kiện đã chốt. Đối chiếu phân bố độ khó thực tế với profile mục tiêu.

Chủ động kiểm định các vấn đề đặc thù của học phần và dạng đề, không giới hạn ở các tiêu chí trên. Chỉ nêu nhận xét có căn cứ; không tạo lỗi hoặc đề xuất cho đủ số lượng. Phân biệt lỗi cần sửa, đề xuất cải thiện và điểm chưa xác minh; ghi ngắn gọn phần đạt yêu cầu.

## Đầu ra

Xuất `review.md`, gồm:

1. Tổng quan, phiên bản/file đề được kiểm định, mục tiêu đánh giá và các giới hạn nguồn còn ảnh hưởng.
2. Nhận xét theo từng câu/ý/nhóm ngữ liệu, kể cả mô tả hình. Ghi ngắn gọn phần đạt; với vấn đề phát hiện, nêu vị trí, căn cứ, ảnh hưởng và hướng xử lý. Ghi mức khó từng câu theo thang đã hiệu chuẩn khi đủ căn cứ.
3. Đáp án tự giải cho mọi câu/ý theo dạng câu tương ứng. Với tự luận và câu mở, ghi kết quả, ý chính hoặc tiêu chí chấp nhận, kèm điểm theo ý nếu đã xác định. Nêu căn cứ khi cần; ghi rõ trường hợp thiếu dữ kiện, có nhiều đáp án ngoài chủ ý hoặc chưa thể kết luận.
4. Đánh giá toàn đề về mức độ đáp ứng thiết kế, độ khó, tính nguyên bản và chất lượng đáp án.
5. Danh sách ưu tiên xử lý: lỗi ảnh hưởng tính hợp lệ hoặc phạm vi, vấn đề chất lượng, sau đó là gợi ý tùy chọn.
6. Nếu có blind review, ghi kết quả và các vấn đề được xác minh sau khi đối chiếu với đáp án tự giải.

Nếu phải tái dựng thang độ khó, ghi lại mốc, căn cứ và thang hiệu chuẩn đủ năm mức trong báo cáo để các bước sau sử dụng nhất quán.

Không cần chép lại đề hoặc lời giải dài.

Chỉ phân tích và viết báo cáo. Không sửa file đề, không xuất đề thay thế, không dựng hình hoặc PDF. Không đánh dấu toàn đề “đạt” khi vẫn còn phần quan trọng chưa kiểm tra.
