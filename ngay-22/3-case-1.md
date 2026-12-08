# 3 · Case study 1 — Thiên lệch của công cụ phát hiện AI với người học tiếng Anh không phải bản ngữ (Nghiên cứu Stanford)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nhóm nghiên cứu Đại học Stanford (Weixin Liang, Mert Yuksekgonul, Yining Mao, Eric Wu, James Zou) kiểm thử 7 công cụ phát hiện văn bản AI (GPT detectors) |
| 2. Thời gian, địa điểm / bối cảnh | Công bố trên tạp chí *Patterns* (Cell Press) tháng 07/2023 (preprint arXiv tháng 04/2023) · Mỹ · bối cảnh đánh giá bài luận học thuật và kiểm tra gian lận AI trong giáo dục |
| 3. AI được dùng để làm gì | Phân loại bài luận đầu vào là do con người viết hay do mô hình AI (như GPT/ChatGPT) tạo ra, chủ yếu dựa trên các chỉ số độ dễ đoán của từ ngữ và cấu trúc câu (như perplexity) |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Nguy cơ và bằng chứng thực nghiệm: 7 công cụ phát hiện AI gắn cờ nhầm hàng loạt bài luận do học viên tiếng Anh không phải bản ngữ (TOEFL) tự viết là văn bản do AI tạo, trong khi gần như không gắn cờ nhầm bài của học sinh bản ngữ Mỹ |
| 5. Số liệu có nguồn | Kiểm thử 7 công cụ phát hiện AI trên 91 bài luận TOEFL do con người viết: tỷ lệ dương tính giả (gắn cờ nhầm là AI) trung bình đạt **61,22%**; **97,8%** bài luận TOEFL bị ít nhất 1 trong 7 công cụ gắn cờ là AI; **19,8%** bị cả 7 công cụ đồng loạt gắn cờ nhầm là AI [1]. |
| 6. Nguồn | [1] Weixin Liang et al. · "GPT detectors are biased against non-native English writers" · Patterns (Cell Press) · 07/2023 · https://www.cell.com/patterns/fulltext/S2666-3899(23)00130-7 <br> [2] Preprint arXiv:2304.02819 · 04/2023 · https://arxiv.org/abs/2304.02819 |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo nghiên cứu trên *Patterns* [1]): 7 trình phát hiện AI gắn cờ nhầm trung bình 61,22% trong 91 bài luận TOEFL của người không phải bản ngữ, 97,8% bị ít nhất 1 công cụ gắn cờ và 19,8% bị cả 7 công cụ gắn cờ; trái lại tỷ lệ dương tính giả trên bài của học sinh bản ngữ Mỹ gần như bằng 0. **Nhận định của tôi:** nếu giảng viên hoặc nhà trường dùng kết quả của các công cụ này làm căn cứ duy nhất để kết luận đạo văn, sinh viên quốc tế sẽ chịu bất công mang tính hệ thống. **Chưa có bằng chứng:** nghiên cứu không thống kê cụ thể bao nhiêu sinh viên ngoài thực tế đã bị kỷ luật oan bởi các công cụ này tại một trường đại học cụ thể. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi bài luận của học sinh/sinh viên không phải bản ngữ được đưa qua công cụ phát hiện AI và bị gắn cờ "do AI tạo" **trước khi** giảng viên xem xét bối cảnh hoặc đối chiếu quá trình làm bài. |
| 2. Stakeholder bị ảnh hưởng | Học sinh/sinh viên quốc tế hoặc người học tiếng Anh không phải bản ngữ (chịu tác động trực tiếp dù không tự vận hành công cụ); giảng viên và hội đồng kỷ luật học thuật; nhà trường và các đơn vị khảo thí. |
| 3. Failure mode | Thiên lệch (Bias / fairness) và Tin AI quá mức (Over reliance) — có căn cứ: nghiên cứu [1] chứng minh kết quả phân loại lệch mạnh giữa nhóm viết tiếng Anh bản ngữ và không phải bản ngữ (61,22% dương tính giả ở bài TOEFL so với gần 0% ở bài học sinh bản ngữ Mỹ); khi giảng viên tin tuyệt đối vào nhãn của công cụ mà không kiểm chứng sẽ dẫn tới kết luận sai. |
| 4. Layer bắt đầu lỗi | Model và Giao diện UX (giả thuyết, dựa trên phân tích cơ chế perplexity và thiếu cảnh báo sai số trong nghiên cứu [1]; nguồn không công bố kiến trúc nội bộ của 7 công cụ thương mại). |
| 5. Harm xảy ra là gì? | Học sinh/sinh viên không phải bản ngữ: bị nghi ngờ oan gian lận học thuật, tổn hại danh dự và tâm lý, nguy cơ bị trừ điểm, đình chỉ học hoặc mất học bổng (nguy cơ cao khi áp dụng ngoài thực tế; trong nghiên cứu [1] là kết quả thực nghiệm trên tập TOEFL). Giảng viên và nhà trường: rủi ro ra quyết định kỷ luật sai, mất uy tín đánh giá công bằng và tốn công xử lý khiếu nại (nguy cơ). |
| 6. Harm lens | Opportunity loss (mất cơ hội học tập/điểm số) · Dignity loss (tổn hại phẩm giá khi bị nghi oan) |
| 7. Severity | Cao: nghiên cứu [1] chỉ ra việc gắn cờ nhầm có thể dẫn tới cáo buộc sai về gian lận học thuật/đạo văn đối với người học quốc tế, ảnh hưởng trực tiếp tới điểm số, danh dự và cơ hội học tập. |
| 8. Scale | 91 bài luận TOEFL được kiểm thử trên 7 công cụ trong nghiên cứu [1], trong đó 97,8% bài bị ít nhất 1 công cụ gắn cờ nhầm. |
| 9. Probability | 61,22% (tỷ lệ dương tính giả trung bình trên 91 bài luận TOEFL qua 7 công cụ theo [1]); 19,8% khả năng bị cả 7 công cụ đồng loạt gắn cờ nhầm [1]. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Trường 7–9 dựa trực tiếp trên số liệu thực nghiệm 91 bài luận TOEFL và 7 công cụ trong bài báo *Patterns* [1]. Trường 10 (Frequency) ghi `Chưa đủ dữ liệu để đánh giá` vì nguồn [1] là nghiên cứu kiểm thử trên tập dữ liệu mẫu, không đo tần suất sự cố theo thời gian trong vận hành thực tế tại các trường học. |
