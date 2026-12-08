# 4 · Case study 2 — Sự cố chatbot AI "Ed" tại Sở Giáo dục Los Angeles (LAUSD) và AllHere Education

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Sở Giáo dục Thống nhất Los Angeles (LAUSD) và công ty công nghệ giáo dục AllHere Education · chatbot AI "Ed" |
| 2. Thời gian, địa điểm / bối cảnh | Ký hợp đồng năm 2023, ra mắt công khai ngày 20/03/2024, ngừng hoạt động ngày 14/06/2024 (cựu CEO bị truy tố liên bang tháng 11/2024) · Los Angeles, California, Mỹ · trợ lý AI cá nhân cho học sinh và phụ huynh |
| 3. AI được dùng để làm gì | Làm trợ lý học tập và định hướng cá nhân (AI tutor/advisor) tích hợp hồ sơ học sinh (điểm số, chuyên cần, bài tập), gợi ý kế hoạch học tập và tài nguyên hỗ trợ sức khỏe tâm thần cho học sinh và phụ huynh |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Sự cố **đã xảy ra**: chưa đầy 3 tháng sau khi ra mắt, AllHere sụp đổ tài chính, cho nghỉ việc phần lớn nhân sự và nộp đơn phá sản (Chapter 7), buộc LAUSD phải tắt khẩn cấp chatbot "Ed"; đồng thời xuất hiện tố cáo nội bộ về rủi ro định tuyến dữ liệu định danh cá nhân (PII) của học sinh qua máy chủ bên thứ ba và cáo buộc gian lận tài chính với người sáng lập |
| 5. Số liệu có nguồn | Hợp đồng 5 năm trị giá **6 triệu USD** giữa LAUSD và AllHere; LAUSD đã thanh toán khoảng **3 triệu USD** (một nửa giá trị hợp đồng) trước khi chatbot bị đóng cửa chưa đầy 3 tháng sau ngày ra mắt (20/03/2024 – 14/06/2024) [1]. Hệ thống hướng tới học khu lớn thứ hai nước Mỹ với quy mô hơn **500.000** học sinh [1]. |
| 6. Nguồn | [1] AI Incident Database · "Incident 793: AllHere's Chatbot 'Ed' Fails and Costs Los Angeles Unified School District $6 Million" · truy cập 08/12/2026 · https://incidentdatabase.ai/cite/793 |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo hồ sơ AI Incident Database [1]): LAUSD ký hợp đồng 5 năm trị giá 6 triệu USD với AllHere cho chatbot "Ed", đã chi khoảng 3 triệu USD, chatbot ra mắt tháng 03/2024 và bị đóng cửa tháng 06/2024 khi AllHere sụp đổ và phá sản; cựu CEO bị truy tố liên bang về gian lận chứng khoán, gian lận chuyển khoản và đánh cắp danh tính. **Nhận định của tôi:** việc triển khai vội vàng chatbot tích hợp hồ sơ học sinh khi chưa thẩm định kỹ năng lực tài chính và quản trị dữ liệu của nhà cung cấp làm tăng rủi ro gián đoạn học tập và rò rỉ dữ liệu trẻ em. **Chưa có bằng chứng:** nguồn [1] ghi nhận lo ngại của người tố giác về việc dữ liệu PII học sinh đi qua máy chủ bên thứ ba/nước ngoài, nhưng chưa công bố số lượng học sinh cụ thể bị lộ dữ liệu thực tế. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi học sinh hoặc phụ huynh nhập câu hỏi và dữ liệu cá nhân vào chatbot "Ed" đang kết nối với hồ sơ điểm số, chuyên cần của học khu trong bối cảnh thiếu kiểm soát luồng dữ liệu và tính liên tục của nhà cung cấp. |
| 2. Stakeholder bị ảnh hưởng | Học sinh và phụ huynh (người dùng trực tiếp); giáo viên và ban giám hiệu các trường thuộc LAUSD; người nộp thuế/ngân sách giáo dục công (bên chịu thiệt hại tài chính dù không trực tiếp dùng chatbot). |
| 3. Failure mode | Rò dữ liệu (Privacy leak) — có căn cứ từ lo ngại/tố cáo nội bộ về việc định tuyến prompt chứa PII học sinh qua máy chủ bên thứ ba trong [1] — và gián đoạn vận hành/mất lớp kiểm duyệt con người (human moderation) khi nhà cung cấp sụp đổ đột ngột [1]. |
| 4. Layer bắt đầu lỗi | Safety system và hạ tầng tích hợp nhà cung cấp (giả thuyết, dựa trên mô tả trong [1] về việc định tuyến dữ liệu PII qua máy chủ bên thứ ba và ngừng lớp kiểm duyệt con người khi AllHere cho nhân viên nghỉ việc; nguồn không công bố kiến trúc kỹ thuật chi tiết). |
| 5. Harm xảy ra là gì? | LAUSD và ngân sách công: thiệt hại tài chính khoảng 3 triệu USD đã thanh toán và mất hệ thống hỗ trợ (đã xảy ra [1]). Học sinh và phụ huynh: gián đoạn công cụ hỗ trợ học tập đột ngột (đã xảy ra) và nguy cơ lộ thông tin định danh cá nhân PII của trẻ em (nguy cơ được cảnh báo trong [1]). Giáo viên: mất công cụ theo dõi chuyên cần/học tập như kế hoạch (đã xảy ra). |
| 6. Harm lens | Financial loss (thiệt hại tài chính công) · Privacy loss (nguy cơ mất quyền riêng tư dữ liệu học sinh) · Opportunity loss (gián đoạn hỗ trợ học tập) |
| 7. Severity | Cao: sự cố gây thiệt hại ngân sách công khoảng 3 triệu USD đã chi, buộc đóng cửa hệ thống toàn học khu và làm dấy lên cảnh báo về an toàn dữ liệu cá nhân của học sinh [1]. |
| 8. Scale | Phạm vi toàn học khu LAUSD (học khu lớn thứ hai nước Mỹ với quy mô hơn 500.000 học sinh) và thiệt hại tài chính công khoảng 3 triệu USD đã thanh toán trên hợp đồng 5 năm trị giá 6 triệu USD [1]. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Nguồn [1] cung cấp rõ mức độ thiệt hại (3 triệu USD đã chi, đóng cửa hệ thống sau chưa đầy 3 tháng) và phạm vi học khu (>500.000 học sinh) cho trường 7–8; nhưng không công bố số lượt người dùng thực tế, tỷ lệ xảy ra sự cố PII (Probability) hay tần suất sự cố theo thời gian (Frequency) vì đây là sự cố sụp đổ nhà cung cấp dẫn tới tắt hệ thống, nên trường 9–10 ghi `Chưa đủ dữ liệu để đánh giá`. |
