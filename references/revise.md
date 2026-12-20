# Bước 3 — Sửa đề Markdown

## Đọc và xác minh

Đọc bản đề được chỉ định, báo cáo kiểm định hoặc phản hồi của người dùng, `exam-context.md` nếu có và nguồn cần thiết để xác minh. Nếu có nhiều phiên bản, đối chiếu số câu và nội dung để xác định đúng bản đề tương ứng với báo cáo.

Nếu thiếu đề hoặc yêu cầu sửa chưa rõ, hỏi phần cần làm rõ. Có thể sửa theo phản hồi trực tiếp mà không cần báo cáo kiểm định riêng. Khi thiếu nguồn, xử lý phần đủ căn cứ và báo rõ phần chưa thể xử lý.

## Sửa có căn cứ

- Xác minh lại từng nhận xét và đáp án tự giải trong báo cáo dựa trên đề và nguồn liên quan. Không sửa theo nhận xét sai hoặc chưa đủ chứng cứ. Giữ các câu tốt; chỉ chỉnh hoặc thay câu khi cần. Gợi ý tùy chọn chỉ áp dụng nếu cải thiện rõ và không làm thay đổi yêu cầu đã chốt.
- Áp dụng các điều chỉnh người dùng yêu cầu và bảo toàn phần thiết kế còn lại. Khi sửa hoặc thay câu, giữ vai trò của câu trong phân bố chủ đề, khối lượng và profile độ khó của toàn đề. Điều chỉnh độ khó thực tế của câu khi cần theo nhận xét kiểm định đã xác minh để đáp ứng profile mục tiêu. Chỉ đổi mức khó mục tiêu khi người dùng yêu cầu. Không làm câu dễ hơn chỉ để loại bỏ lỗi.
- Cập nhật đồng bộ mọi thành phần bị ảnh hưởng bởi thay đổi, kể cả đáp án. Kiểm tra cùng nhóm các câu dùng chung dữ kiện; cập nhật mọi tham chiếu khi đánh số lại.
- Với câu mở/tự luận, sửa cả ý chính và tiêu chí chấp nhận các cách trả lời hợp lệ. Với trắc nghiệm, xác nhận số lựa chọn đúng theo dạng câu thực tế.
- Với câu trắc nghiệm đã sửa hoặc thay, kiểm tra lại chất lượng phương án và dấu hiệu lộ đáp án theo [generate.md](generate.md) và [review.md](review.md), kể cả đường tắt làm mất một phần năng lực cần đánh giá.

## Rà soát và đầu ra

Sau khi sửa, tự giải hoặc đánh giá lại toàn bộ đề để chốt đáp án cuối, chú trọng các câu thay đổi và phần phụ thuộc. Đối chiếu báo cáo để bảo đảm không sót lỗi đã xác minh; kiểm tra lại độ bao phủ và tính nguyên bản của câu thay thế.

Dùng thang hiệu chuẩn và profile mục tiêu trong `exam-context.md` để đánh giá lại độ khó thực tế của các câu thay đổi và phân bố toàn đề. Khi gọi riêng Revise mà thiếu context, dùng thang trong báo cáo nếu có. Nếu cả context lẫn báo cáo đều thiếu thang, ghi rõ giới hạn đánh giá và chỉ kết luận những điểm đủ căn cứ.

Xuất `exam-final.md` hoàn chỉnh theo hợp đồng đầu ra trong `SKILL.md`, gồm toàn bộ nội dung đề và đáp án theo yêu cầu đã chốt. Bảo toàn các dòng thông tin chính thức dưới tiêu đề; cập nhật khi yêu cầu tương ứng thay đổi. Loại bỏ ghi chú bàn giao nội bộ nếu có. Giữ hình dưới dạng block mô tả text tại đúng vị trí. Đọc lại file cuối để kiểm tra thứ tự, nội dung và sự đồng bộ của đáp án.

Mặc định đặt **BẢNG ĐÁP ÁN** sau toàn bộ câu hỏi cho phần khách quan, ghi số câu/ý và đáp án tương ứng. Với tự luận hoặc câu mở, dùng **GỢI Ý ĐÁP ÁN** ngắn, gồm kết quả, ý chính hoặc tiêu chí chấp nhận và điểm theo ý nếu thang điểm đã xác định. Đề hỗn hợp dùng cả hai phần khi cần. Thực hiện yêu cầu chỉ giao đề, tách đáp án hoặc cung cấp lời giải chi tiết theo cách đã chốt.

Giữ bản trước đó; khi sửa tiếp bản final, tạo phiên bản rõ ràng hoặc cập nhật đúng file theo yêu cầu người dùng. Chỉ cập nhật `exam-context.md` khi quyết định của lượt thay đổi. Báo ngắn ngoài file đề các nhận xét bị bác và phần chưa xử lý vì thiếu căn cứ.

Trong quy trình đầy đủ, Reviser chuyển sang [export-pdf.md](export-pdf.md) sau khi chốt và kiểm tra bản Markdown cuối cùng. Khi gọi riêng Revise, bàn giao Markdown.
