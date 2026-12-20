# Bước 4 — Chuyển nguyên bản Markdown sang PDF

## Giới hạn công việc

Trong quy trình đầy đủ, xuất từ `exam-final.md` đã chốt. Khi gọi riêng Export PDF, dùng bản Markdown người dùng chỉ định mà không bắt buộc có báo cáo kiểm định. Sử dụng các tài nguyên hình và yêu cầu trình bày liên quan; xác định đúng phiên bản trước khi xuất.

Bảo toàn toàn bộ nội dung và thứ tự của bản Markdown đã chốt. Không đọc lại nguồn để kiểm định chuyên môn, giải bài, đánh giá độ khó, sửa câu hỏi hoặc bổ sung nội dung còn thiếu.

Chỉ chuyển đổi định dạng tương đương, dựng hình theo block mô tả và điều chỉnh bố cục. Báo riêng các nghi vấn về nội dung; không tự sửa. Nếu không thể chuyển đổi trung thành vì dữ liệu hoặc mô tả mơ hồ, xác định chính xác phần cần làm rõ.

## Công cụ và phông chữ

Ưu tiên XeLaTeX nếu có sẵn và đáp ứng yêu cầu. Chủ động phát hiện công cụ trong môi trường hiện tại, không phụ thuộc vào hệ điều hành, đường dẫn cài đặt hoặc một bộ công cụ cố định.

Nếu XeLaTeX không có hoặc không phù hợp, tự tìm và sử dụng công cụ tạo PDF khả dụng khác mà không cần hỏi người dùng. Lựa chọn theo khả năng bảo toàn nội dung, công thức, hình ảnh và chất lượng trình bày. Không yêu cầu người dùng cài LaTeX như điều kiện để sử dụng skill.

Tự quyết định công cụ và phương pháp xuất PDF trong phạm vi môi trường được phép sử dụng. Không tự cài đặt phần mềm hệ thống hoặc thay đổi cấu hình máy người dùng. Nếu phương án ban đầu không đáp ứng yêu cầu, chủ động thử phương án khả dụng khác trước khi kết luận không thể xuất PDF.

Ưu tiên Times New Roman cho văn bản và New Computer Modern Math cho công thức. Nếu không khả dụng, tự chọn phông thay thế phù hợp về kiểu chữ, khả năng hiển thị và tính nhất quán. Bảo đảm hỗ trợ đầy đủ hệ chữ và ký hiệu của đề. Nhãn hình dùng phông tương ứng; mã chương trình dùng phông đơn cách và giữ nguyên thụt lề.

## Chuyển đổi và hình

- Dùng công cụ dựng hình phù hợp, ưu tiên vector khi thích hợp. Thay hoàn toàn block mô tả bằng hình đúng nội dung tại vị trí tương ứng. Không bổ sung dữ kiện, kết quả, bước giải, dấu hiệu lộ đáp án hoặc hình trang trí.
- Bảo toàn văn bản Unicode, công thức, ký hiệu chuyên ngành và mã chương trình, kể cả các quy ước trình bày có ý nghĩa chuyên môn. Không chuẩn hóa ký hiệu theo cách làm đổi ý nghĩa.
- Bảo toàn nội dung, cấu trúc và quan hệ giữa các thành phần của bảng; không thay đổi dữ liệu để phù hợp bố cục.

## Bố cục

Khổ A4, bố cục tối giản như đề thi thực tế. Giữ nguyên tiêu đề và thông tin đề từ Markdown, không tự thêm nội dung hoặc thành phần trang trí. Trình bày các dòng thông tin dưới tiêu đề, căn lề trái, mỗi thông tin trên một dòng. Giữ định dạng in đậm của các nhãn **Mức khó:** và **Phạm vi:** hoặc nhãn tương ứng với ngôn ngữ của đề.

Nhãn câu hỏi được trình bày ở một dòng riêng theo dạng `Câu n.`, và nội dung câu hỏi bắt đầu ở dòng kế tiếp. Không chèn dòng trắng bắt buộc giữa nhãn câu và nội dung.

Với bốn lựa chọn ngắn, ưu tiên: cùng một dòng → hai cột hai hàng (A–B trên, C–D dưới) → mỗi lựa chọn một dòng. Chọn theo chiều rộng thực tế, kể cả công thức; với số lựa chọn khác, áp dụng nguyên tắc dễ đọc và đúng thứ tự. Không đổi thứ tự lựa chọn để vừa cột.

Tổ chức dòng, cột và ngắt trang để bảo đảm tính dễ đọc và sự liên tục của các thành phần liên quan. Ưu tiên giữ câu ngắn và hình tương ứng cùng trang; nội dung dài được ngắt tại vị trí tự nhiên. Điều chỉnh bố cục trước khi thu nhỏ chữ. Không tự thêm khoảng trống làm bài; bảo đảm văn bản, công thức, hình và bảng không chồng lấn hoặc tràn lề.

Sau toàn bộ đề, phần đáp án đầu tiên bắt đầu ở trang mới nếu có. Giữ các phần BẢNG ĐÁP ÁN/GỢI Ý ĐÁP ÁN/LỜI GIẢI theo đúng nguồn và thứ tự, không tự thêm phần còn thiếu.

## Kiểm tra bản xuất và bàn giao

Render và quan sát từng trang của chính PDF đã xuất. Đối chiếu với Markdown về tính trung thành và trình bày, không kiểm định chuyên môn:

1. Đủ phần, câu/ý, ngữ liệu, lựa chọn, bảng/code và đáp án; đúng thứ tự, nhãn, số liệu và ký hiệu.
2. Mỗi block hình được thay bằng hình đúng mô tả tại đúng vị trí, không thêm hoặc mất dữ kiện.
3. Phông, dấu, công thức, khoảng cách, lề, ngắt trang và bảng không lỗi; không có chữ cắt, nhãn chồng hoặc dòng tràn.
4. Nếu có phần đáp án, nội dung khớp nguồn, nằm sau toàn đề và bắt đầu ở trang mới. Không chèn lời giải vào phần câu hỏi.

Khắc phục lỗi chuyển đổi và dàn trang, xuất lại PDF và kiểm tra các trang bị ảnh hưởng, kể cả các trang thay đổi do dồn trang. Không sửa Markdown đầu vào. Nếu không thể quan sát PDF, ghi rõ giới hạn kiểm tra và không khẳng định đã kiểm tra đầy đủ.

Bàn giao `exam.pdf` trong thư mục đầu ra của lượt khi xuất thành công. Giữ tệp biên dịch, hình dựng và tài nguyên phục vụ xuất PDF trong thư mục con `build/` của lượt đó. Nếu đã thử các phương án khả dụng mà vẫn không thể tạo PDF đạt yêu cầu, bàn giao nguồn và tệp trung gian sử dụng được, nêu rõ giới hạn; không tuyên bố xuất thành công.
