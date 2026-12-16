# Trạm 3 · Chi phí và giá

Tất cả số dưới là **mô hình tình huống giả định B**, không phải kết quả kinh doanh thật. File nguồn: [3-cost-price.xlsx](3-cost-price.xlsx), tỷ giá giả định 26.000đ/USD.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---:|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 6.356,43đ/biên bản | cost, B40 |
| Giá sàn (3 ×) | 19.069,29đ/biên bản | price, B23 |
| Giá trần (cách đã chọn) | 44.117,65đ/biên bản | price, B30 |
| Giá bán đề xuất | 25.000đ/biên bản | price, B6 |
| Biên lãi gộp | 74,57% | price, B21 |
| Ngưỡng sống còn | 54,03% hoàn thành | price, B34 |
| Eval hiện tại | 85% proxy mở/chia sẻ từ đề, **chưa phải eval thật** | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---:|---|
| Chi phí AI một job, không cache (USD) | 0,1325 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,1325 | cost, B20 |
| Cache tiết kiệm | 0%; bài B không dùng token cache | cost, B21 |
| Tổng chi phí một tháng | 1.815.396đ | cost, B38 |
| Chi phí mỗi job thử | 5.402,96đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): khách hàng duyệt biên bản và xử lý ca chuyển người; startup vẫn chịu QA nội bộ khoán 200.000đ/tháng. Đây là giả định phân ranh trách nhiệm cần xác nhận hợp đồng.

## Giá trần: chọn cách nào

- Lý do chọn: chi phí ghi chép thủ công 25,2 triệu/tháng; trần 50–70% là 12,6–17,64 triệu/tháng. Giá trị thời gian tiết kiệm cũng 25,2 triệu/tháng; trần 10–25% là 2,52–6,3 triệu/tháng. Hai cách chênh đáng kể; chọn trần nhân công 12,6 triệu vì khách có thể đối chiếu giờ công. Giá 7,14 triệu/tháng ở mức 85% hoàn thành vẫn thấp hơn trần đó.

## Ngưỡng sống còn

- Một câu: với giá 25.000đ/biên bản và chi phí tháng 1.815.396đ, cần ít nhất 1.815.396/(336×25.000×0,4) = 54,03% job hoàn thành để đạt biên 60%; mức 85% trong đề cao hơn 30,97 điểm phần trăm nhưng chưa phải eval thật. Nếu eval thật thấp, kiểm chất lượng và giá trước khi bán.
