# Quy trình

## 1. Hóa đơn đầu vào → bút toán nháp

1. Lấy `invoice_id` từ người dùng hoặc `list_invoices`. Với vai trò intake/reconcile không có `list_invoices`, hỏi người dùng mã hóa đơn đã tải lên trong ứng dụng.
2. Gọi `reconcile_invoice`.
   - `state = complete`: hóa đơn khớp, chuyển bước 3.
   - `state = alert`: trình bày từng mã trong `data.issues` theo bảng dưới, kèm số trên hóa đơn (`net`, `vat`, `gross`). Dừng và đề nghị người dùng xử lý trong ứng dụng.
   - `state = insufficient_data`: hóa đơn không có trong sổ của chi nhánh này.
3. Gọi `draft_invoice` với cùng `invoice_id`.
   - `state = drafted`: báo `data.journal_entry_id`, các dòng Nợ 156, Nợ 1331, Có 331 và số tiền. Nhắc người duyệt kiểm tra chứng từ, phân loại hàng và điều kiện khấu trừ rồi chọn **Duyệt và ghi sổ** trong **Sổ nhật ký**.
   - `state = alert` với `manual_review` hoặc `fx_rounding_review`: cần người xem, không lập nháp.
4. Không gọi `draft_invoice` cho hóa đơn đã có `journal_entry_id` chưa bị từ chối. Sổ sẽ trả lại kết quả cũ hoặc báo trùng.

Bút toán mẫu cho hàng hóa mua vào là `purchase-v1`. Agent không đổi tài khoản hay số tiền. Nếu hàng là dịch vụ, tài sản hay chi phí khác, đề nghị người duyệt **Từ chối** kèm lý do và kế toán **Lập bút toán** thủ công.

### Mã cảnh báo hóa đơn

| Mã | Ý nghĩa | Gợi ý cho người dùng |
|---|---|---|
| `unknown_supplier` | Mã số thuế chưa có trong danh mục đối tác | Thêm đối tác trong **Danh mục**, rồi chạy lại đối soát |
| `unsupported_vat_rate` | Thuế suất ngoài 0, 5, 8, 10% | Kiểm tra hóa đơn. Bản này chỉ hỗ trợ hóa đơn một thuế suất |
| `vat_mismatch` | Tiền thuế khác tiền trước thuế nhân thuế suất | Đối chiếu bản gốc với nhà cung cấp |
| `total_mismatch` | Trước thuế cộng thuế khác tổng thanh toán | Đối chiếu bản gốc |
| `order_receipt_mismatch` | Không khớp đơn hàng hoặc phiếu nhập | Kiểm tra số đơn hàng, số lượng đã nhận, giá |
| `unusual_amount` | Tổng lớn hơn 3 lần trung bình 90 ngày của nhà cung cấp | Xác nhận với bộ phận mua hàng |
| `manual_review` | Chính sách yêu cầu người xem, thường do OCR mà không khớp đơn hàng | Người duyệt kiểm tra bản gốc |
| `fx_rounding_review` | Quy đổi ngoại tệ cần xem lại | Kiểm tra tỷ giá đã nhập |

## 2. Công nợ

1. `get_aging` với `as_of` là ngày người dùng hỏi, mặc định hôm nay. `side = AR` là phải thu 131, `AP` là phải trả 331.
2. Gộp theo `partner_id`, dùng `label` trong `get_session`. Trình bày theo `bucket`: chưa đến hạn (`current`), quá hạn 1–30, 31–60, 61–90, trên 90 ngày. Giữ riêng từng loại tiền, không cộng USD với VND.
3. Khi đối tác gửi số dư xác nhận: gọi `check_debt` cho từng khoản với `expected_minor` theo đơn vị nhỏ nhất. Nếu `state = alert`, báo chênh lệch và các `settlement_ids` để kế toán đối chiếu.
4. Thư xác nhận: `draft_confirmation_letter`. Giao bản nháp cho người dùng tự gửi.
5. Phân bổ thanh toán: `suggest_allocation`. Ghi rõ đây là gợi ý, phiếu thu chi lập trong **Công nợ → Đối chiếu** và cần người duyệt.

## 3. Báo cáo

1. Xác định `from`, `to` theo niên độ.
2. `report` cho phần diễn giải: kết quả, doanh thu, chi phí, dòng tiền, kèm `journal_entry_ids`. `get_report` khi cần bảng cân đối tài khoản hoặc số dư ngoại tệ.
3. Trình bày: bảng tóm tắt, rồi các điểm đáng chú ý (biến động lớn, chênh lệch tỷ giá `fx_effect`, công nợ quá hạn). Mỗi nhận định ghi kèm mã bút toán.
4. Khi có `comparisons` hoặc `prior_errors`, giải thích kết quả năm trước đã nộp, phần điều chỉnh trọng yếu và kết quả sau điều chỉnh.
5. Nhắc rằng đây là báo cáo đối soát nội bộ, chưa phải báo cáo tài chính pháp định.

## 4. Cuối kỳ (chỉ đọc)

Dùng `list_closing_operations` và `get_closing_operation` để trả lời về đánh giá lại ngoại tệ, đối soát ngân hàng, phí ngân hàng, kết chuyển năm, đổi niên độ, mở lại kỳ hoặc năm, xác nhận nộp báo cáo. Khi người dùng muốn thực hiện, hướng dẫn trong ứng dụng:

| Việc | Đường dẫn trong ứng dụng |
|---|---|
| Đánh giá lại ngoại tệ | **Cuối kỳ → Đánh giá lại ngoại tệ** |
| Kết chuyển năm | **Cuối kỳ → Kết chuyển năm**. Để tháng cuối niên độ mở đến khi kết chuyển xong |
| Đối soát sao kê | **Ngân hàng → Nhập sao kê** (CSV `date,reference,amount`) |
| Mở lại tháng đã khóa | **Sổ nhật ký → Mở lại kỳ** |
| Sửa sai sau khi nộp báo cáo | Phiếu **Kết chuyển năm → Điều chỉnh sau nộp** |
| Khóa kỳ, duyệt, từ chối, đảo | Người duyệt làm trong **Sổ nhật ký** |

Mỗi thao tác cần kế toán lập đề nghị và người khác duyệt.

## 5. Kiểm toán

`get_history` cho biết lượt chạy agent (`agent`, `state`, `request_key`, thời điểm), cảnh báo và nhật ký thao tác. Dùng để trả lời "ai lập nháp này", "agent đã chạy gì hôm qua".
