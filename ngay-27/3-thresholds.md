# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

Khối 1 dùng để suy ngưỡng: giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ · 10% người trả tiền dùng nặng tốn 85.000đ/người · chi phí AI mỗi người dùng miễn phí 2.500đ · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng (theo [docs/02](../docs/02-bon-de.md)).

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt ngày đầu | ≥ 35% | 25–35% | < 25% | NGÀNH: mức đèn bộ chỉ số B2C, deck Day 27 (RevenueCat State of Subscription Apps) · kiểm tra 14/12/2026 | Dưới 25% là mức đèn đỏ của bộ chỉ số B2C vì người mới chưa thấy giá trị trước khi hết hứng đăng ký. |
| L2 | Giữ chân tuần 4 | ≥ 30% | 22–30% | < 22% | NGÀNH: mức đèn bộ chỉ số B2C, deck Day 27 (RevenueCat State of Subscription Apps) · kiểm tra 14/12/2026 | Dưới 22% là đuôi retention yếu của app subscription; đợt 3 rơi xuống 20% ngay sau chiến dịch quảng cáo lớn. |
| O1 | Chuyển đổi dùng thử → trả tiền | ≥ 5% | 3–5% | < 3% | NGÀNH: mức đèn bộ chỉ số B2C, deck Day 27 (RevenueCat State of Subscription Apps) · kiểm tra 14/12/2026 | Freemium B2C thường chuyển đổi 2–5%; dưới 3% thì chi phí nuôi người dùng miễn phí không bao giờ được trả lại. |
| O2 | Chi phí AI trên mỗi người trả tiền (gộp cả người miễn phí) | ≤ 29.000đ | 29.000–52.000đ | > 52.000đ | TỰ TÍNH: xem phép tính O2 | 29.000đ là mức giữ hoàn vốn CAC 6 tháng; 52.000đ là mức hoàn vốn 9 tháng, bằng đúng runway còn lại. |
| O3 | Tỷ lệ người trả tiền dùng nặng | ≤ 10% | 10–11,6% | > 11,6% | TỰ TÍNH: xem phép tính O3 | Vượt 11,6% người dùng nặng thì chi phí AI trung bình vượt 29.000đ và phá mục tiêu hoàn vốn 6 tháng. |
| G1 | Số tháng hoàn vốn CAC | ≤ 6 tháng | 6–9 tháng | > 9 tháng | TỰ TÍNH: xem phép tính G1 | Công ty đặt mục tiêu hoàn vốn CAC ≤ 6 tháng; quá 9 tháng là dài hơn quỹ runway còn lại. |
| G2 | Lãi gộp sau chi phí AI trên doanh thu | ≥ 70,7% | 40–70,7% | < 40% | TỰ TÍNH: xem phép tính G2 | 70,7% là biên cần để hoàn vốn 6 tháng; dưới 40% thì hoàn vốn vượt 9 tháng runway. |
| G3 | Tỷ lệ rời bỏ hàng tháng | ≤ 5,6%/tháng | 5,6–7%/tháng | > 7%/tháng | TỰ TÍNH: xem phép tính G3 | Trên 5,6%/tháng thì LTV/CAC rơi dưới 3, mục tiêu tối thiểu của công ty. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O2

- Số người miễn phí trên mỗi người trả tiền = 9.000 ÷ 610 ≈ 14,75 người.
- Chi phí AI gộp mỗi người trả tiền = 28.000 + 14,75 × 2.500 = 64.885 ≈ 64.900đ.
- Muốn hoàn vốn CAC ≤ 6 tháng: lãi gộp mỗi người trả tiền ≥ 420.000 ÷ 6 = 70.000đ.
- Vậy chi phí AI gộp tối đa cho đèn xanh = 99.000 − 70.000 = 29.000đ.
- Mốc đỏ là hoàn vốn quá 9 tháng: lãi gộp < 420.000 ÷ 9 = 46.667đ, tức chi phí AI gộp > 99.000 − 46.667 = 52.333đ; làm tròn xuống thành mốc đỏ 52.000đ cho dễ nhớ.

### O3

- Chi phí AI của 90% người dùng nhẹ = 28.000 − 0,10 × 85.000 = 28.000 − 8.500 = 19.500đ cho 0,9 người.
- Vậy mỗi người dùng nhẹ tốn 19.500 ÷ 0,9 = 21.667đ/tháng.
- Chi phí AI trung bình theo tỷ lệ dùng nặng h: 21.667 + h × (85.000 − 21.667) = 21.667 + h × 63.333.
- Giữ chi phí AI trung bình ≤ 29.000đ: h ≤ (29.000 − 21.667) ÷ 63.333 ≈ 11,6%.

### G1

- Lãi gộp mỗi người trả tiền theo chi phí AI gộp = 99.000 − 64.885 = 34.115đ/tháng.
- Số tháng hoàn vốn CAC = 420.000 ÷ 34.115 ≈ 12,3 tháng.
- Mục tiêu của công ty là ≤ 6 tháng; 9 tháng là mốc quỹ runway còn lại, nên đỏ khi > 9 tháng.

### G2

- Doanh thu thuê bao tháng = 610 × 99.000 = 60.390.000đ.
- Chi phí AI tháng = 610 × 28.000 + 9.000 × 2.500 = 17.080.000 + 22.500.000 = 39.580.000đ.
- Lãi gộp = 60.390.000 − 39.580.000 = 20.810.000đ, biên = 20.810.000 ÷ 60.390.000 ≈ 34,5%.
- Ngưỡng xanh: lãi gộp cần 70.000 ÷ 99.000 ≈ 70,7% để hoàn vốn 6 tháng.
- Ngưỡng đỏ: biên 40% chỉ cho hoàn vốn 420.000 ÷ (99.000 × 0,40) ≈ 10,6 tháng, dài hơn runway 9 tháng.

### G3

- LTV cần để LTV/CAC ≥ 3 = 3 × 420.000 = 1.260.000đ.
- Lãi gộp mục tiêu mỗi tháng = 99.000 − 29.000 = 70.000đ.
- Số tháng phải ở lại = 1.260.000 ÷ 70.000 = 18 tháng.
- Vậy tỷ lệ rời bỏ tối đa = 1 ÷ 18 ≈ 5,6%/tháng.
