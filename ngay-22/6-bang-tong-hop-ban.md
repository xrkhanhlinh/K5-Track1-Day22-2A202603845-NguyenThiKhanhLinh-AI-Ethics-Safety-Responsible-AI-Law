# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn bên cạnh: Thảo luận nhóm (3 nhóm cùng chọn ngành Giáo dục / AI tutor — điền số bàn cụ thể nếu cần)
- Thành viên và ngành: Nguyễn Thị Khánh Linh — Giáo dục / AI tutor (cùng các thành viên thảo luận nhóm đều chọn ngành Giáo dục / AI tutor)

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Giáo dục / AI tutor (Nguyễn Thị Khánh Linh và các thành viên trong bàn) | Cao (tác động trực tiếp đến điểm số, kỷ luật học tập và dữ liệu trẻ em; thuộc danh mục rủi ro cao QĐ 33/2026) | Opportunity loss · Dignity loss · Privacy loss · Financial loss | Model & Giao diện UX (giả thuyết từ case 1); Hạ tầng tích hợp / Safety system (giả thuyết từ case 2) | Cao: giáo viên/hội đồng khảo thí phải rà soát trước khi kết luận điểm hoặc kỷ luật; kiểm duyệt định kỳ nội dung AI tutor và kiểm soát dữ liệu PII |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả 3 nhóm trong bàn đều chọn **Giáo dục / AI tutor** và thống nhất mức độ high stakes là **Cao** vì AI tác động trực tiếp tới cơ hội học tập, danh dự người học và dữ liệu trẻ em. **Hạn chế:** do cả bàn cùng tập trung vào một ngành nên chưa có đối chiếu trực tiếp với các ngành khác ngoài Giáo dục. | Nghiên cứu Stanford về công cụ phát hiện AI trên bài TOEFL (Linh — Giáo dục); Sự cố chatbot "Ed" tại LAUSD (Linh — Giáo dục) |
| Harm nào hay lặp lại? | Tổn hại hay lặp lại nhất là **mất cơ hội (Opportunity loss)**, **tổn hại phẩm giá (Dignity loss)** và **rủi ro mất quyền riêng tư dữ liệu học sinh (Privacy loss)**. **Hạn chế:** kết luận được rút ra trong phạm vi các case ngành Giáo dục mà bàn đã phân tích. | Nghiên cứu Stanford về công cụ phát hiện AI (Linh — Giáo dục); Sự cố chatbot "Ed" tại LAUSD (Linh — Giáo dục) |
| Layer nào hay bắt đầu lỗi? | Lỗi thường bắt đầu từ **Model / Giao diện UX** (thiếu cảnh báo sai số) và **Safety system / hạ tầng tích hợp** (quản trị dữ liệu bên thứ ba). **Hạn chế:** phần lớn nguồn công khai không công bố kiến trúc kỹ thuật nội bộ nên nhận định về lớp lỗi dừng ở mức giả thuyết từ bằng chứng mô tả trong nguồn. | Nghiên cứu Stanford về công cụ phát hiện AI (Linh — Giáo dục); Sự cố chatbot "Ed" tại LAUSD (Linh — Giáo dục) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Ngành **Giáo dục / AI tutor** cần human-in-the-loop chặt chẽ ở khâu kiểm tra lại kết quả gắn cờ gian lận/chấm điểm trước khi kỷ luật, cùng guardrail bảo vệ PII học sinh và thẩm định nhà cung cấp. **Hạn chế:** cần đối chiếu thêm với các ngành khác để xếp hạng ưu tiên liên ngành. | Nghiên cứu Stanford về công cụ phát hiện AI (Linh — Giáo dục); Sự cố chatbot "Ed" tại LAUSD (Linh — Giáo dục) |
