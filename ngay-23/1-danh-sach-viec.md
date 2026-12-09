# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề chuẩn 200 CV (vị trí bán hàng, thu ngân, quản lý cửa hàng), cho nhân sự chuỗi bán lẻ | Đo được AI chấm đúng đến đâu trước khi dùng thật (nối chỉ số đầu vào 1) | Ta tin rằng bộ đề 200 CV có đáp án do 2 nhân sự gắn nhãn độc lập sẽ cho phép đo độ khớp của AI trước khi bật cho khách | 2 người chấm khớp nhau ≥ 90% trên 200 CV, trước ngày 30 |
| 2 | Phân loại rủi ro tuyển dụng AI và ẩn danh PII (họ tên, ảnh, ngày sinh, giới tính, địa chỉ), cho nhân sự chuỗi bán lẻ | AI chấm CV mà không nhìn thấy thông tin dễ gây phân biệt đối xử | Ta tin rằng bước ẩn danh tự động trước khi chấm sẽ loại bỏ thông tin cá nhân khỏi dữ liệu AI nhìn thấy | 0 trường PII lọt qua khi kiểm tay 100 CV (lỗi thật dưới khoảng 3%), trước ngày 30 |
| 3 | Làm bộ bằng chứng đánh giá và kiểm soát thiên vị, cho nhân sự chuỗi bán lẻ | Biết AI có chấm lệch theo nhóm ứng viên không | Ta tin rằng so sánh tỷ lệ đạt theo giới tính và độ tuổi trên bộ đề sẽ phát hiện thiên vị trước khi AI chạy thật | Chênh lệch tỷ lệ đạt giữa các nhóm ≤ 5 điểm phần trăm trên 200 CV, trước ngày 60 |
| 4 | Gợi ý chấm điểm CV theo khung năng lực riêng của chuỗi, kèm trích dẫn đoạn trong CV, cho nhân sự chuỗi bán lẻ | Nhân sự xem CV nhanh hơn mà vẫn đúng (nối chỉ số đầu vào 1, 2, 3) | Ta tin rằng điểm gợi ý kèm trích dẫn sẽ giúp nhân sự chấm nhanh hơn mà không giảm độ chính xác | Điểm AI khớp kết luận nhân sự ≥ 85% trên 200 CV, 95% gợi ý có trích dẫn đúng, thời gian xem CV giảm ≥ 40%, trước ngày 60 |
| 5 | Tạo bộ câu hỏi phỏng vấn sơ bộ theo lỗ hổng trong CV, cho nhân sự chuỗi bán lẻ | Nhân sự không phải tự soạn câu hỏi cho từng ứng viên | Ta tin rằng câu hỏi tạo từ lỗ hổng trong CV (khoảng trống thời gian, kinh nghiệm chưa rõ) sẽ dùng được ngay trong phỏng vấn sơ bộ | ≥ 80% câu hỏi được nhân sự đánh giá dùng được, không sửa hoặc sửa nhẹ, trên 50 CV, trước ngày 90 |
| 6 | Tự động phân loại nhóm CV đạt hoặc không đạt rõ ràng, cho nhân sự chuỗi bán lẻ | Giảm số CV nhân sự phải xem tay | Ta tin rằng AI tự xử lý được các CV hiển nhiên đạt hoặc hiển nhiên không đạt sẽ giảm khối lượng xem tay mà không loại nhầm người đạt | AI tự xử lý ≥ 40% CV, loại nhầm ứng viên đạt ≤ 3% (kiểm trên 100 CV đạt), trước ngày 90 |
| 7 | Tóm tắt mô tả công việc (JD) và soạn email phản hồi mẫu, cho nhân sự chuỗi bán lẻ | Giảm thời gian làm việc hành chính xung quanh sàng lọc | Ta tin rằng bản nháp tóm tắt JD và email phản hồi sẽ rút ngắn việc soạn thảo cho nhân sự | Nhân sự chỉ sửa < 20% nội dung bản nháp trên 30 email, trước ngày 120 |
| 8 | Phân tích video phỏng vấn sơ bộ để chấm kỹ năng giao tiếp, cho nhân sự chuỗi bán lẻ | Có thêm một nguồn đánh giá ứng viên ngoài CV | Ta tin rằng AI phân tích video phỏng vấn sơ bộ sẽ cho nhân sự thêm căn cứ đánh giá giao tiếp của ứng viên bán hàng | AI khớp đánh giá giao tiếp của nhân sự ≥ 80% và 0 ca chấm lệch theo giọng vùng miền trên 150 video, trước ngày 300 (chỉ xét nếu sau này đổi ý, hiện chọn Không làm) |
| 9 | Chatbot trả lời câu hỏi chung về luật lao động, cho nhân sự chuỗi bán lẻ | Nhân sự tra cứu nhanh quy định thử việc, hợp đồng, bảo hiểm | Ta tin rằng chatbot luật lao động sẽ giúp nhân sự bớt thời gian tra cứu quy định cơ bản | Trả lời đúng điều khoản ≥ 95% trên 100 câu hỏi chuẩn, trước ngày 200 (chỉ xét nếu sau này đổi ý, hiện chọn Không làm) |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 | 4 | 0,8 | 3 | 0,3 | 0,2 | 0,2 | 2,40 | 2 | Tự làm | Dữ liệu riêng, mô hình nền không làm thay được (nuốt 0,2); chưa có bộ đề thì mọi cổng đánh giá khác không đo được |
| 2 | 4 | 4 | 0,8 | 2 | 0,3 | 0,2 | 0,2 | 3,60 | 1 | Tự làm | Dựa trên quy trình riêng của chuỗi; cần xong trước khi AI nhìn thấy CV thật, và là điều kiện để lên Mức 2 |
| 3 | 4 | 3 | 0,5 | 3 | 0,3 | 0,2 | 0,2 | 1,13 | 6 | Tự làm | Dù hạng 6, phải làm cùng việc 1 vì kiểm soát thiên vị cần chạy trên bộ đề; đưa lên tầng Bây giờ (đổi thứ tự) |
| 4 | 5 | 5 | 0,5 | 4 | 0,3 | 0,2 | 0,5 | 1,46 | 4 | Tự làm | Phần khác biệt: khung năng lực riêng của chuỗi; chờ bộ đề (việc 1) xong mới thử được |
| 5 | 4 | 3 | 0,5 | 3 | 0,3 | 0,2 | 0,6 | 0,88 | 7 | Chờ | Điểm thấp nhất, rủi ro bị nuốt 0,6; chờ việc 4 xong. Xem lại ngày 90 |
| 6 | 5 | 4 | 0,5 | 4 | 0,3 | 0,2 | 0,4 | 1,25 | 5 | Chờ | Rủi ro pháp lý cao nếu loại nhầm người đạt; chờ việc 4 đạt cổng. Xem lại ngày 90 |
| 7 | 3 | 2 | 0,8 | 1 | 0,5 | 0,2 | 0,8 | 1,94 | 3 | Mua | Việc chung, rủi ro bị nuốt 0,8; chat AI sẵn có đã làm khá tốt, không đáng tự xây. Đổi cách xử lý dù hạng 3 |
| 8 | 2 | 3 | 0,5 | 5 | 0,1 | 0,1 | 0,5 | 0,25 | 9 | Không làm | Công sức cao nhất (5) mà dữ liệu và bộ đề đều chưa có (0,1); phân tích giọng nói, nét mặt trong tuyển dụng có rủi ro thiên vị và pháp lý cao, lại không nằm trong luồng sàng lọc CV. Không đề xuất lại trước khi Mức 2 ổn định |
| 9 | 3 | 2 | 0,5 | 2 | 0,4 | 0,2 | 0,9 | 0,54 | 8 | Không làm | Rủi ro bị nuốt 0,9: mô hình nền và cổng thông tin pháp luật công đã trả lời tốt; không phải phần khác biệt của sản phẩm, trả lời sai điều luật còn gây rủi ro. Không đề xuất lại trừ khi có đối tác bán sẵn |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 2 (ẩn danh PII, phân loại rủi ro) đứng đầu vì công sức thấp (2) trong khi tác động cao (4) và tự tin 0,8, lại còn rủi ro bị nuốt thấp (0,2) vì dựa trên quy trình riêng của chuỗi.
