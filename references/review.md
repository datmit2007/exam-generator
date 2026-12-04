# Bước 2 — Kiểm định Markdown/text

### Blind review phương án trắc nghiệm

Bắt đầu bằng việc đọc `exam-options.md`. Thực hiện và lưu kết quả blind review vào `review-blind.md` trước khi tiếp nhận nội dung đề bài, bản đặc tả, tài liệu nguồn và đáp án.

Đánh giá khả năng nhận diện đáp án hoặc loại trừ phương án chỉ dựa trên các lựa chọn. Xem xét cấu trúc, độ dài, ký hiệu, độ chính xác số liệu, giọng văn, mức độ quả quyết, điều kiện đi kèm và mức độ đầy đủ của lập luận. Mức độ kiểm tra tùy thuộc vào bản chất của phương án.

Ghi rõ câu/ý, phương án được dự đoán hoặc loại trừ và căn cứ đối với những trường hợp phát hiện dấu hiệu. Chỉ đưa ra dự đoán khi có căn cứ.

Với đề có sẵn, agent điều phối chuẩn bị `exam-options.md` từ bản đề cần kiểm định trước khi Reviewer tiếp nhận nội dung. Bỏ qua blind review nếu đề không có phương án trắc nghiệm.

## Đầu vào và phạm vi

Đọc toàn bộ đề bài cần kiểm định, `exam-context.md` nếu có, yêu cầu hiện tại, toàn bộ nội dung các nguồn đã chọn và tài liệu bổ trợ liên quan theo `sources.md`. Trực tiếp mở và xem tất cả ảnh học thuật liên quan trong phạm vi nguồn đã chốt. Ghi nhận những phần nguồn chưa thể đọc hoặc xác minh. Trong quy trình đầy đủ, Reviewer nhận các đầu vào từ agent cha trong ngữ cảnh độc lập.

Xác định mức khó và profile mục tiêu từ `exam-context.md`. Yêu cầu mới rõ ràng của người dùng được ưu tiên. Nếu đề đầu vào có dòng `Mức khó yêu cầu`, dùng làm thông tin bổ sung. Nếu dòng này và context mâu thuẫn mà chưa rõ yêu cầu nào đã chốt, hỏi lại. Nếu không có thông tin mức khó ở bất kỳ đầu vào nào, vẫn kiểm tra nội dung và chỉ hỏi mức khó khi cần kết luận đề đạt mục tiêu. Phần tổng quan báo cáo ghi mục tiêu độ khó đã dùng hoặc giới hạn đánh giá khi thiếu căn cứ.

Nếu `exam-context.md` có thang hiệu chuẩn 1–5, dùng chính thang đó làm chuẩn đánh giá và không tự tạo một cách hiểu mới về các mức. Nếu context không có thang nhưng đủ nguồn để đánh giá độ khó, tái dựng thang theo nguyên tắc trong generate.md trước khi kết luận đề có đạt mức mục tiêu hay không.

Nếu người dùng giao đề có sẵn không có context, khôi phục yêu cầu từ prompt và nguồn; không bắt buộc chạy lại bước tạo. Đề cần kiểm định là đầu vào bắt buộc. Khi thiếu nguồn, vẫn kiểm tra được nội dung nội tại nhưng phải phân biệt phần chưa đủ căn cứ kết luận về phạm vi, phong cách hoặc độ khó so với chuẩn.

## Cách kiểm định

Tự giải hoặc đánh giá từng câu từ đề bài với các điều kiện thực tế. Nếu đề có sẵn kèm đáp án, giải từ phần câu hỏi trước rồi mới đối chiếu đáp án được cung cấp và ghi chênh lệch có căn cứ. Kiểm định cả chất lượng ra đề, phạm vi, tính mới và độ khó. Nếu gặp nội dung chuyên sâu chưa chắc chắn, chủ động xác minh bằng nguồn uy tín trên internet.

- Kiểm tra đủ dữ kiện, mô hình/quy ước, ký hiệu, đơn vị, độ chính xác, ngữ liệu, bảng/code và mô tả hình. Câu phải làm được với kiến thức/công cụ được phép.
- Với trắc nghiệm, kiểm tra từng lựa chọn, số đáp án đúng theo dạng câu và cơ sở chuyên môn của phương án nhiễu. Xác định phần lời dẫn yêu cầu thí sinh chọn và rà những vế giải thích theo generate.md.
- Đối chiếu kết quả blind review với lời dẫn và đáp án tự giải. Xem xét sự khác biệt giữa các phương án để phân biệt dấu hiệu về cách viết với khác biệt cần thiết về chuyên môn, đồng thời kiểm tra những dấu hiệu phát sinh từ quan hệ giữa lời dẫn và phương án. Nếu dấu hiệu giúp đoán đúng hoặc loại phần lớn lựa chọn mà chưa cần vận dụng kiến thức đang được kiểm tra, nêu rõ lựa chọn, căn cứ và hướng xử lý.
- Với câu trắc nghiệm có lựa chọn ghép, thử bỏ qua lần lượt từng thành phần mà câu chủ đích đánh giá. Nếu phần còn lại đã đủ để chọn duy nhất đáp án, xác định phần bị bỏ qua có vai trò gì. Với thành phần là mục tiêu đánh giá, chỉnh lời dẫn hoặc bộ lựa chọn để thí sinh thực sự phải xét đến nó. Với thành phần chỉ bổ trợ, cân nhắc rút gọn cả lời dẫn và lựa chọn. Ghi nhận lỗi khi đường tắt làm mất một phần năng lực mà câu định kiểm tra. Với bài tự luận hoặc câu có chấm điểm theo ý, đánh giá từng yêu cầu theo vai trò trong lời giải và cấu trúc đề đã chốt.
- Với tự luận/câu mở: kiểm tra độ rõ của yêu cầu, tiêu chí/ý đáp án, cách trả lời thay thế hợp lệ và điểm nếu có. Không bác đáp án chỉ vì nó khác cách giải dự kiến.
- Kiểm tra thực chất mức khó: đòi hỏi suy luận gì, có vượt phạm vi không, có chỉ tăng độ dài tính toán hay đánh đố câu chữ không. Đánh giá từng câu hoặc nhóm câu theo thang đã hiệu chuẩn, xét độ sâu suy luận, mức tự lựa chọn phương pháp, mức kết hợp kiến thức, độ mới của tình huống và xử lý điều kiện/trường hợp; không coi việc tăng tải tính toán đơn thuần là tăng mức tương ứng. Đánh giá tương đối với mốc đã ghi trong context; không áp chuẩn ngang đề gốc khi người dùng đã chọn chặn 10.
- Đánh giá phạm vi theo kiến thức và kỹ năng thực sự cần để giải, không theo việc câu hỏi, bối cảnh hoặc dạng bài đã xuất hiện trong slides/đề mẫu hay chưa. Chấp nhận câu mới khai thác kiến thức trong phạm vi; nếu có kiến thức bổ sung ngoài phạm vi, kiểm tra đề đã cung cấp đủ để suy luận và trọng tâm đánh giá vẫn thuộc học phần/phạm vi đã chốt.
- Đối chiếu tính nguyên bản với nguồn đã đọc; chỉ ra câu nguồn cụ thể khi nhận xét về trùng lặp. Không tuyên bố mới so với mọi đề từng tồn tại.
- Xem toàn đề về số phần/câu/ý, khối lượng đọc và viết, chủ đề, kiểu suy luận, điểm số, câu tùy chọn, phụ thuộc giữa câu, phân bố độ khó thực tế so với profile mục tiêu và thời gian nếu biết.

Chủ động xem xét vấn đề khác phát sinh từ môn/dạng đề thực tế. Danh sách trên không giới hạn phạm vi kiểm định. Chỉ nêu nhận xét có căn cứ; không tạo lỗi hoặc đề xuất thay đổi cho đủ số lượng. Phân biệt lỗi cần sửa, đề xuất cải thiện và điểm chưa xác minh. Phần đạt yêu cầu được ghi nhận ngắn gọn.

## Đầu ra

Xuất `review.md`, gồm:

1. Tổng quan, phiên bản/file đề đang kiểm định và các giới hạn nguồn còn có ảnh hưởng.
2. Nhận xét theo từng câu/ý/nhóm ngữ liệu, kể cả mô tả hình. Câu đạt ghi ngắn; câu có vấn đề nêu vị trí, căn cứ, ảnh hưởng và hướng xử lý. Không cần chép lại đề hoặc lời giải dài. Ghi mức khó của mỗi câu theo thang đã hiệu chuẩn khi có đủ căn cứ.
3. Đáp án tự giải cho mọi câu/ý. Ghi lựa chọn hoặc kết quả theo dạng câu. Với tự luận và câu mở, ghi kết quả, ý chính hoặc tiêu chí chấp nhận, kèm điểm theo ý nếu đã xác định. Nêu căn cứ ngắn khi cần xác minh. Nếu câu thiếu dữ kiện, có nhiều đáp án ngoài chủ ý hoặc chưa thể kết luận, ghi rõ vấn đề và các kết quả có căn cứ.
4. Đánh giá toàn đề về cấu trúc, bao phủ, độ khó, thời lượng nếu có, tính nguyên bản và đáp án.
5. Danh sách ưu tiên: lỗi làm câu không hợp lệ hoặc ngoài phạm vi trước, rồi vấn đề chất lượng, sau đó gợi ý tùy chọn.
6. Kết quả blind review và các vấn đề được xác minh sau khi đối chiếu với đáp án tự giải.

Chỉ phân tích và viết báo cáo. Không sửa file đề, không xuất đề thay thế, không dựng hình hoặc PDF. Không đánh dấu toàn đề “đạt” khi vẫn còn phần quan trọng chưa kiểm tra.
