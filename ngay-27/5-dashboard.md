# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Giữ chân tuần 4 · hiện 20% (đợt 3) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt ngày đầu | 34,0% (4.080 ÷ 12.000) | ≥ 35% · 25–35% · < 25% | NGÀNH | O1 | VÀNG |
| BÁO SỚM | L2 | Giữ chân tuần 4 | 20% (đợt 3; đợt 1–2: 37% / 34%) | ≥ 30% · 22–30% · < 22% | NGÀNH | G3 | ĐỎ |
| VẬN HÀNH | O1 | Chuyển đổi dùng thử → trả tiền | 5,1% | ≥ 5% · 3–5% · < 3% | NGÀNH | G1 | XANH |
| VẬN HÀNH | O2 | Chi phí AI trên mỗi người trả tiền (gộp cả người miễn phí) | 64.900đ ((610 × 28.000 + 9.000 × 2.500) ÷ 610) | ≤ 29.000đ · 29.000–52.000đ · > 52.000đ | TỰ TÍNH | G2 | ĐỎ |
| VẬN HÀNH | O3 | Tỷ lệ người trả tiền dùng nặng | chưa có số | ≤ 10% · 10–11,6% · > 11,6% | TỰ TÍNH | G2 | XÁM |
| KẾT QUẢ | G1 | Số tháng hoàn vốn CAC | 12,3 tháng (420.000 ÷ 34.115) | ≤ 6 · 6–9 · > 9 tháng | TỰ TÍNH |  | ĐỎ |
| KẾT QUẢ | G2 | Lãi gộp sau chi phí AI trên doanh thu | 34,5% (20.810.000 ÷ 60.390.000) | ≥ 70,7% · 40–70,7% · < 40% | TỰ TÍNH |  | ĐỎ |
| KẾT QUẢ | G3 | Tỷ lệ rời bỏ hàng tháng | chưa có số | ≤ 5,6% · 5,6–7% · > 7%/tháng | TỰ TÍNH |  | XÁM |

## 5 luật (⏹ = luật ngừng)

1. Luật 1 · L2 ⏹: NẾU L2 < 22% TRONG 2 đợt đăng ký liên tiếp (mỗi đợt ≥ 1.000 người) THÌ dừng chiến dịch quảng cáo trả phí và dồn ngân sách sửa onboarding 7 ngày đầu KHÔNG THÌ không đổ thêm quảng cáo.
2. Luật 2 · O2 ⏹: NẾU O2 > 52.000đ TRONG 4 tuần liên tiếp (mẫu ≥ 300 người trả tiền) THÌ cắt gói miễn phí xuống 1 cuộc họp mỗi tháng và đặt trần 300 phút KHÔNG THÌ không giảm giá gói trả tiền.
3. Luật 3 · L1: NẾU L1 < 25% TRONG 2 tuần liên tiếp (mẫu ≥ 1.000 đăng ký mới) THÌ rút onboarding còn 1 bước và gọi 10 người chưa kích hoạt KHÔNG THÌ không mua thêm lượt cài đặt.
4. Luật 4 · O3 ⏹: NẾU O3 > 11,6% TRONG 2 tháng liên tiếp (mẫu ≥ 300 người trả tiền) THÌ ngừng bán gói không giới hạn, tách gói theo số phút KHÔNG THÌ không tăng giá gói để bù chi phí AI.
5. Luật 5 · O1: NẾU O1 < 3% TRONG 3 tuần liên tiếp (mẫu ≥ 2.000 người dùng thử mới) THÌ đưa paywall lên sau cuộc họp đầu tiên KHÔNG THÌ không kéo dài gói miễn phí.

- GUARDRAIL: Khi cắt gói miễn phí để hạ O2, O1 không được giảm dưới 4,5% trong 2 tháng liền; giảm thì việc cắt gói không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2 — vì O2 = 64.900đ vượt ngưỡng đỏ 52.000đ suốt 4 tuần của tháng đầu, mẫu 610 người trả tiền ≥ 300.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L1 | ≥ 35% kích hoạt ngày đầu | Báo cáo cohort kích hoạt ngày 1 xuất từ bảng sự kiện | FIX: rút onboarding còn 1 bước và chạy lại 2 tuần |
| Ngày 60 (12/02/2027) | O2 | ≤ 52.000đ/người trả tiền | Hoá đơn nhà cung cấp mô hình tháng 2 kèm ảnh chụp số người trả tiền | PIVOT: bỏ gói miễn phí, chuyển sang dùng thử 7 ngày |
| Ngày 90 (14/03/2027) | G2 | ≥ 40% lãi gộp | Báo cáo lãi gộp tháng 3, doanh thu trừ hoá đơn AI | KILL: đóng sản phẩm, dừng gia hạn và hoàn tiền phần còn lại |

- KILL CRITERIA: Nếu đến 14/03/2027 mà O2 vẫn > 52.000đ và G2 < 25% trong 2 tháng liên tiếp thì đóng sản phẩm.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O3 · Tỷ lệ người trả tiền dùng nặng | Gắn sự kiện đếm số phút biên bản theo từng tài khoản rồi xuất báo cáo tháng | 15/01/2027 |
| G3 · Tỷ lệ rời bỏ hàng tháng | Xuất lịch sử gia hạn từ cổng thanh toán và đợi đủ 2 chu kỳ tháng | 15/02/2027 |
