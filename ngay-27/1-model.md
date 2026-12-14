# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Từng cá nhân tự trả bằng thẻ qua App Store/Google Play khi hết hạn mức miễn phí, hôm nay 610 người trả tiền gói 99.000đ/tháng.
- Ai dùng: Cũng chính người đó: người tự cài app và tự ghi biên bản cuộc họp của mình, không có phòng mua hàng hay quản trị viên nào ở giữa.
- Chạm người dùng cuối: Không có trung gian. Chúng tôi chạm trực tiếp người dùng trong app Keeply mỗi lần họ ghi biên bản, thấy được cohort, email đăng ký và lịch sử thanh toán của chính họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến từ chính người dùng cá nhân trả 99.000đ/tháng bằng thẻ, người dùng thật là người tự cài app và tự ghi biên bản họp, và chúng tôi chạm trực tiếp họ trong app nên có dữ liệu hành vi của chính người trả tiền.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Đăng ký mới | Đo được hôm nay | Bảng sự kiện đăng ký của app, xuất theo tuần; Khối 2 có 12.000 đăng ký tháng đầu |
| Kích hoạt ngày đầu (ghi xong biên bản đầu tiên) | Đo được hôm nay | Bảng sự kiện "biên bản hoàn tất" nối với ngày đăng ký; Khối 2 có 4.080 người (34%) |
| Dùng thử → trả tiền | Đo được hôm nay | Cổng thanh toán App Store/Google Play đối chiếu bảng đăng ký; Khối 2 có 5,1% |
| Người trả tiền đang hoạt động cuối tháng | Đo được hôm nay | Cổng thanh toán (610 người trả tiền) và bảng sự kiện (9.000 người miễn phí) trong Khối 2 |
| Giữ chân theo tuần (còn ghi biên bản) | Đo được hôm nay | Bảng sự kiện ghi biên bản theo tuần, tính theo đợt đăng ký; Khối 2 có đường W0–W7 của 3 đợt |
| Chi phí AI mỗi người trả tiền | Đo được hôm nay | Hoá đơn nhà cung cấp mô hình + tổng đài chia cho số người trả tiền; Khối 1 có 28.000đ, Khối 2 có số người để chia lại |
| Tỷ lệ rời bỏ hàng tháng | Chưa đo được, làm được trong 2 tuần | Cần xuất lịch sử gia hạn từ cổng thanh toán và đợi đủ 2 chu kỳ tháng; chưa có trong tháng đầu |
| Tỷ lệ người trả tiền dùng nặng | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện đếm số phút biên bản theo từng tài khoản rồi xuất báo cáo tháng; hiện chỉ có giả định 10% trong Khối 1 |
| LTV/CAC | Chưa biết cách đo | Chưa có churn thật nên chưa tính được vòng đời; LTV cũng phải tính trên lãi gộp chứ không phải doanh thu, nên cần ít nhất 2 chu kỳ gia hạn |
| NPS | Chưa biết cách đo | Chưa có khảo sát trong app, và tôi chưa viết được NPS báo trước cho chỉ số nào ở tầng dưới nên chưa đưa vào dashboard |
