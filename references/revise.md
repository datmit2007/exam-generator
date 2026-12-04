# Bước 3 — Sửa đề Markdown

## Đọc và xác minh

Đọc bản đề được chỉ định, báo cáo kiểm định hoặc phản hồi cụ thể của người dùng, `exam-context.md` nếu có và nguồn cần thiết để xác minh. Trong quy trình đầy đủ, Reviser làm việc từ `exam.md`, `review.md` và bản đặc tả trong ngữ cảnh độc lập. Nếu có nhiều bản đề/báo cáo, đối chiếu số câu và nội dung để xác định đúng bản được kiểm định.

Nếu thiếu đề hoặc chưa biết cần sửa theo nhận xét nào, hỏi phần thiếu. Có thể sửa theo phản hồi trực tiếp của người dùng mà không cần một file review riêng. Khi thiếu nguồn chỉ ảnh hưởng đến một số nhận xét, xử lý phần đủ căn cứ và báo rõ phần phụ thuộc chưa làm được.

## Sửa có căn cứ

- Xác minh lại từng nhận xét và đáp án tự giải trong báo cáo dựa trên đề và nguồn liên quan. Không sửa theo nhận xét sai hoặc chưa đủ chứng cứ. Giữ các câu tốt; chỉ chỉnh hoặc thay câu khi cần. Gợi ý tùy chọn chỉ áp dụng nếu cải thiện rõ và không làm thay đổi yêu cầu đã chốt.
- Giữ phạm vi, số câu/ý, cấu trúc, mức khó, dạng câu, điểm số và cách cung cấp đáp án của lượt tạo, trừ điều chỉnh được người dùng yêu cầu.
- Nếu thay câu, bảo toàn vai trò của nó trong phân bố chủ đề, khối lượng và profile độ khó của toàn đề. Một câu được sửa hoặc thay không được vô tình tụt hoặc tăng mức đáng kể so với vai trò cần giữ, trừ khi review hoặc người dùng yêu cầu điều chỉnh chính độ khó. Tránh sửa thành câu dễ hơn chỉ để loại bỏ lỗi.
- Cập nhật đồng bộ lời dẫn, ngữ liệu chung, bảng/code, các lựa chọn, mô tả hình và đáp án. Câu dùng chung dữ kiện phải được kiểm tra cùng nhóm; đánh số lại phải cập nhật mọi tham chiếu liên quan.
- Với câu mở/tự luận, sửa cả ý chính và tiêu chí chấp nhận các cách trả lời hợp lệ. Với trắc nghiệm, xác nhận số lựa chọn đúng theo dạng câu thực tế.

## Rà soát và đầu ra

Sau khi sửa, giải/đánh giá lại toàn bộ đề để chốt đáp án cuối, tập trung vào câu thay đổi và các phần phụ thuộc. Đối chiếu với báo cáo để bảo đảm không sót lỗi đã xác minh. Kiểm tra lại độ bao phủ, mức khó và tính nguyên bản của câu thay thế. Dùng thang hiệu chuẩn và profile mục tiêu trong `exam-context.md` để đánh giá lại độ khó thực tế của các câu đã thay đổi và kiểm tra phân bố toàn đề trước khi xuất. Nếu gọi riêng bước sửa và thiếu context, dùng thang trong báo cáo khi có.

Xuất `exam-final.md` hoàn chỉnh, gồm tiêu đề, mọi câu/ý và phần đáp án theo yêu cầu đã chốt. Nếu đề đầu vào có dòng bàn giao `Mức khó yêu cầu`, bỏ dòng này khỏi bản đề cuối và vẫn giữ mục tiêu độ khó khi sửa. Hình giữ dạng block mô tả text tại đúng câu. Đọc lại chính file cuối để kiểm tra thứ tự và đồng bộ đáp án.

Mặc định đặt **BẢNG ĐÁP ÁN** sau toàn bộ câu hỏi cho phần khách quan, ghi số câu/ý và đáp án tương ứng. Với tự luận hoặc câu mở, dùng **GỢI Ý ĐÁP ÁN** ngắn, gồm kết quả, ý chính hoặc tiêu chí chấp nhận và điểm theo ý nếu thang điểm đã xác định. Đề hỗn hợp dùng cả hai phần khi cần. Thực hiện yêu cầu chỉ giao đề, tách đáp án hoặc cung cấp lời giải chi tiết theo cách đã chốt.

Giữ nguyên bản trước đó; nếu đã có bản final và cần sửa tiếp, dùng tên phiên bản rõ ràng hoặc cập nhật đúng file khi người dùng yêu cầu. Chỉ cập nhật `exam-context.md` khi các quyết định của lượt thực sự thay đổi; không thêm file cấu hình môn. Báo ngắn những nhận xét bị bác hoặc phần chưa xử lý vì thiếu căn cứ, nếu có, ngoài file đề.

Trong quy trình đầy đủ, Reviser chuyển sang [export-pdf.md](export-pdf.md) sau khi chốt và kiểm tra bản Markdown cuối cùng. Khi gọi riêng Revise, bàn giao Markdown.
