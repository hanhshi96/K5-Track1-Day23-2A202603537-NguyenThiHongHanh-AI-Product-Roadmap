# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn điểm gợi ý theo khung năng lực kèm trích dẫn đoạn trong CV | Đọc CV, tự chấm và quyết định mọi CV | Không cần: điểm xuất phát | Tuân thủ: báo ứng viên và nhân sự là có AI hỗ trợ. Dữ liệu: ẩn danh PII xong (việc 2). Con người: chuyên viên tuyển dụng đã được hướng dẫn | 100% | Chuyên viên tuyển dụng |
| Mức 1 · Hỗ trợ có duyệt | Tự chấm CV vị trí đơn giản (bán hàng, thu ngân) đã qua cổng | Duyệt mẫu và mọi CV AI không chắc | Chỉ số: tỷ lệ AI khớp kết luận nhân sự ≥ 85% và ≥ 95% gợi ý có trích dẫn đúng. Cỡ mẫu: bộ đề ≥ 200 hồ sơ CV (bộ đề chuẩn từ việc 1). Người xác nhận: trưởng bộ phận nhân sự, ghi ngày và bộ đề đã dùng | Dữ liệu: bộ đề 200 CV. Hạ tầng: nhật ký từng lượt chấm. Con người: quy định rõ ai duyệt | 60% | Chuyên viên tuyển dụng |
| Mức 2 · Tự động một phần | Tự xếp CV hiển nhiên đạt hoặc không đạt, chuyển ca không chắc cho người | Xử lý ca chuyển lên, kiểm tra ngẫu nhiên | Chỉ số: 0 CV đạt bị loại nhầm và chênh lệch tỷ lệ đạt giữa các nhóm ≤ 5 điểm phần trăm. Cỡ mẫu: 300 hồ sơ CV đạt (lỗi thật dưới 1%). Người xác nhận: trưởng bộ phận nhân sự và người phụ trách tuân thủ | Tuân thủ: phân loại rủi ro xong, trước Mức 2 (Luật Trí tuệ nhân tạo, Điều 9). Hạ tầng: hàng chờ duyệt, bảng giám sát. Dữ liệu: có đồng ý xử lý dữ liệu cá nhân của ứng viên | 20% | Trưởng bộ phận nhân sự |
| Mức 3 · Tự động có giám sát | Xử lý trọn lô CV trong phạm vi vị trí đã duyệt | Theo dõi bảng số liệu, xử lý ngoại lệ, có quyền dừng hệ thống | Chỉ số: 0 CV đạt bị loại nhầm và chênh lệch tỷ lệ đạt giữa các nhóm ≤ 5 điểm phần trăm. Cỡ mẫu: 1.000 hồ sơ CV đạt (lỗi thật dưới 0,3%). Người xác nhận: giám đốc nhân sự | Con người: người có quyền dừng, kế hoạch giữ kỹ năng cho người duyệt. Hạ tầng: cảnh báo tự động | 5% | Trưởng bộ phận nhân sự |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 2.000 đồng (một việc là một CV)
- Chi phí hạ tầng, công cụ khác mỗi việc: 500 đồng
- Số phút mỗi lần duyệt: 3
- Chi phí một giờ của người duyệt: 60.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 8.000 đồng
- Nguồn các số trên: ước lượng của nhóm (giá trị mỗi việc không phải doanh thu mà là phút tiết kiệm ÷ 60 × chi phí giờ, tức 8 phút ÷ 60 × 60.000 đồng), chưa có CS9 và chưa đo thực tế; tự tin thấp. Chi phí mô hình theo giá mô hình cỡ vừa, một CV khoảng vài nghìn từ; lương chuyên viên tuyển dụng khoảng 10 triệu/tháng chia khoảng 168 giờ; xem CV thủ công khoảng 8 phút.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 5.500 | 31% |
| Mức 1 | 60% | 4.300 | 46% |
| Mức 2 | 20% | 3.100 | 61% |
| Mức 3 | 5% | 2.650 | 67% |

- Kết luận từ bảng C: Biên đạt mức cần thiết (≥ 60%) từ Mức 2 (61%). Mức 0 và Mức 1 (biên 31% và 46%) phải là chặng ngắn, chỉ để thu bằng chứng và đạt cổng. Mức 2 là đích của 12 tháng này. Mức 3 (67%) chỉ cải thiện thêm 6 điểm phần trăm mà đòi hỏi 1.000 CV đạt và rủi ro pháp lý cao hơn, nên không đặt làm mục tiêu trong năm. Biên Mức 2 chỉ vượt ngưỡng 1 điểm phần trăm, rất nhạy với số phút xem CV thủ công, nên phải đo lại con số này khi phỏng vấn nhân sự.
