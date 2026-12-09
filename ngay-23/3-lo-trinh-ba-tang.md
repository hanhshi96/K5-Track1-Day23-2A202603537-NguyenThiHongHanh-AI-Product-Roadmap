# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Việc 2 (ẩn danh PII, phân loại rủi ro), việc 1 (bộ đề 200 CV), việc 3 (kiểm soát thiên vị), rồi thử việc 4 (chấm điểm CV kèm trích dẫn) ở Mức 0 | Việc 4 lên Mức 2: AI tự xếp CV hiển nhiên đạt hoặc không đạt | Mức 3 và việc 5, 6 (đang chờ). Việc video phỏng vấn và chatbot luật lao động: bỏ vì rủi ro cao và chưa có đầu vào |
| 2. Giả thuyết | Bộ đề, ẩn danh và kiểm soát thiên vị là nền để đo AI trước khi cho AI xem CV thật; AI chấm kèm trích dẫn sẽ giúp nhân sự xem CV nhanh hơn mà không giảm độ chính xác | AI tự xử lý được CV rõ ràng mà không loại nhầm người đạt | Khi Mức 2 chạy ổn định, giảm người duyệt xuống 5% sẽ nâng biên mà vẫn an toàn |
| 3. Chỉ số và ngưỡng | 2 người chấm khớp ≥ 90% trên 200 CV; 0 trường PII lọt trên 100 CV; chênh lệch thiên vị ≤ 5 điểm phần trăm; AI khớp nhân sự ≥ 85% và thời gian xem CV giảm ≥ 40% | AI tự xử lý ≥ 40% CV; 0 CV đạt bị loại nhầm trên 300 CV đạt (lỗi thật dưới 1%) | 0 CV đạt bị loại nhầm trên 1.000 CV đạt (lỗi thật dưới 0,3%) |
| 4. Mức tự động | Từ Mức 0 lên Mức 1 | Từ Mức 1 lên Mức 2; duyệt giảm còn 20% | Từ Mức 2 lên Mức 3; duyệt còn 5% |
| 5. Cổng đánh giá | AI khớp kết luận nhân sự ≥ 85% và ≥ 95% gợi ý có trích dẫn đúng, trên bộ đề 200 CV; trưởng bộ phận nhân sự xác nhận | 0 CV đạt bị loại nhầm và thiên vị ≤ 5 điểm phần trăm, trên 300 CV đạt; trưởng bộ phận nhân sự và người phụ trách tuân thủ xác nhận | 0 CV đạt bị loại nhầm trên 1.000 CV đạt; giám đốc nhân sự xác nhận |
| 6. Điều kiện cần | Dữ liệu: CV được phép dùng và đã ẩn danh. Hạ tầng: nhật ký từng lượt chấm. Tuân thủ: báo người dùng có AI hỗ trợ. Con người: chuyên viên tuyển dụng duyệt 60% CV | Tuân thủ: phân loại rủi ro xong (Điều 9). Hạ tầng: hàng chờ duyệt, bảng giám sát. Dữ liệu: có đồng ý xử lý dữ liệu cá nhân của ứng viên | Con người: người có quyền dừng hệ thống. Hạ tầng: cảnh báo tự động |
| 7. Căn cứ kinh tế | Ước lượng, chưa có CS9: biên Mức 0 là 31% và Mức 1 là 46% (bảng C Nhiệm vụ 3), thấp hơn mức cần 60%; hai mức này phải ngắn, chỉ để thu bằng chứng | Biên Mức 2 là 61% (bảng C), đạt mức cần thiết 60% nhưng chỉ vượt 1 điểm phần trăm, cần đo lại số phút xem CV thủ công | Biên Mức 3 là 67% (bảng C), chỉ hơn Mức 2 sáu điểm phần trăm; chỉ xét lại khi Mức 2 ổn định |
| 8. Điều kiện dừng | NẾU vào ngày 60 độ khớp của AI dưới 85% trên 200 CV, hoặc còn ít nhất 1 trường PII lọt trên 100 CV kiểm, THÌ dừng không cho AI xem CV thật, ở lại Mức 0 và sửa khung năng lực hoặc bước ẩn danh | NẾU AI loại nhầm 1 CV đạt trong 300 CV đạt khi chạy Mức 2, THÌ lùi về Mức 1 | Điều kiện để xem lại hoặc bỏ: Mức 2 ổn định, có đủ 1.000 CV đạt, và biên Mức 3 đáng để mạo hiểm; nếu không thì giữ Mức 2 làm đích |

- Ngày giao của tầng Bây giờ: ngày 60
- Ngày ra quyết định của tầng Tiếp theo: ngày 90
