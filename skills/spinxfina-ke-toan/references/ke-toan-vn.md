# Bối cảnh kế toán

## Chế độ kế toán

- **TT99/2025/TT-BTC** áp dụng cho năm tài chính bắt đầu từ 01/01/2026, thay TT200. Sổ mẫu dùng TT200 cho niên độ trước 2026.
- **TT133/2016/TT-BTC** cho doanh nghiệp nhỏ và vừa.
- Chế độ gắn với từng kỳ (`regime` trong `periods` của `get_session`).

## Tài khoản hay gặp

| TK | Nội dung |
|---|---|
| 111, 112 | Tiền mặt, tiền gửi ngân hàng. Tiểu khoản như 1121 theo ngân hàng hoặc loại tiền |
| 131 | Phải thu khách hàng, theo dõi từng chứng từ |
| 1331 | Thuế GTGT được khấu trừ |
| 156 | Hàng hóa |
| 331 | Phải trả người bán, theo dõi từng chứng từ |
| 413 | Chênh lệch tỷ giá (TT133, TT200). TT99 ghi thẳng 515 hoặc 635 |
| 4211, 4212 | Lợi nhuận chưa phân phối năm trước, năm nay |
| 515 | Doanh thu hoạt động tài chính, gồm lãi tỷ giá |
| 635 | Chi phí tài chính, gồm lỗ tỷ giá |
| 642 | Chi phí quản lý doanh nghiệp, gồm phí ngân hàng |
| 911 | Xác định kết quả kinh doanh |

Kết chuyển năm: thu nhập và chi phí qua 911 vào 4212 ngày cuối niên độ, sau đó 4212 chuyển sang 4211 ngày đầu niên độ sau.

## Tiền và tỷ giá

- Hỗ trợ VND, USD, EUR.
- Đơn vị nhỏ nhất: VND là đồng, USD và EUR là cent. `1100000` VND là 1.100.000 ₫, `7001` cent là 70,01 USD.
- `fx_micros` là số VND cho một đơn vị ngoại tệ nhân 1.000.000. `25500000000` nghĩa là 25.500 VND/USD.
- Giá trị ghi sổ luôn bằng VND. Báo cáo tách nguyên tệ (`*_minor`) và giá trị VND (`closing_vnd`).
- Khi trả bằng ngoại tệ, tỷ giá xuất là bình quân gia quyền di động của tài khoản tiền. Chênh lệch vào 515 hoặc 635.

## Niên độ và kỳ

- Niên độ bắt đầu tháng 1, 4, 7 hoặc 10. Mã niên độ là năm bắt đầu: niên độ 2026 bắt đầu tháng 7 kéo dài từ 01/07/2026 đến 30/06/2027.
- Kỳ là tháng. Kỳ `locked` không nhận bút toán ghi sổ mới.
- Có thể có kỳ chuyển tiếp 3, 6 hoặc 9 tháng khi đổi niên độ.

## VAT

- Thuế suất hỗ trợ: 0%, 5%, 8%, 10% (`vat_bps` 0, 500, 800, 1000). Mỗi hóa đơn một thuế suất.
- Ứng dụng chưa kiểm tra chữ ký số hay tra cứu hóa đơn với cơ quan thuế. Điều kiện khấu trừ do kế toán xác nhận.

## Giới hạn của bản thí điểm

- Báo cáo phục vụ đối soát nội bộ, chưa phải bộ báo cáo tài chính hay hồ sơ thuế.
- Chưa tính thuế thu nhập doanh nghiệp.
- Dùng dữ liệu thử hoặc đã ẩn danh khi làm việc với dịch vụ AI.
