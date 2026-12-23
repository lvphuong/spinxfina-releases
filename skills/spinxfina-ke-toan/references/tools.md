# Tool MCP của SpinxFina

Mọi tool nhận một object tham số, không nhận trường thừa. Kết quả có `content[0].text` (JSON) và `structuredContent` (object). Danh sách được trả về trong `structuredContent.items`.

## Vai trò và tool

| Vai trò | Tool |
|---|---|
| intake | get_session, read_invoice, draft_invoice |
| reconcile | get_session, get_aging, read_invoice, reconcile_invoice, check_debt |
| reporter | get_session, get_report, get_aging, report |
| auditor | get_session, list_invoices, list_journals, get_report, get_aging, list_closing_operations, get_closing_operation, get_history |
| clerk | tất cả tool đọc, suggest_allocation, draft_confirmation_letter và năm tool agent |
| approver | như auditor, thêm suggest_allocation và draft_confirmation_letter. Không có tool ghi |

## Tool đọc

| Tool | Tham số | Kết quả chính |
|---|---|---|
| `get_session` | không | `actor` (role, branch, ledger_id), `fiscal` (tháng bắt đầu, lịch đổi), `periods[]` (month, locked, regime), `partners[]` |
| `list_invoices` | không | 200 hóa đơn gần nhất: `invoice_id`, `series`, `number`, `issued`, `due`, `currency`, `net`, `vat`, `gross`, `vat_bps`, `order_ref`, `label` (nhà cung cấp), `journal_entry_id`, `status`, `issues` |
| `list_journals` | `limit` 1–200, mặc định 50 | Bút toán mới nhất cùng các phiếu số dư đầu kỳ: `journal_entry_id`, `booked`, `status` (draft, posted, rejected), `entry_kind`, `lines[]` (account, debit, credit, origin_ccy, origin_minor), các liên kết `reverses_id`, `reversed_by`, `settles_id`, `replacement_id` |
| `get_report` | `from`, `to` | `summary` (revenue, expenses, profit, cash_in, cash_out, net_cash, fx_effect, journal_entry_ids), bảng cân đối tài khoản (opening, debit, credit, closing), `foreign_balances[]` (*_minor theo cent, closing_vnd), `comparisons`, `prior_errors` khi có điều chỉnh sau nộp |
| `get_aging` | `as_of` | Khoản 131/331 còn mở: `journal_entry_id`, `invoice_id`, `partner_id`, `side` (AR, AP), `currency`, `outstanding` (chuỗi, đơn vị nhỏ nhất), `due`, `bucket` (current, 1-30, 31-60, 61-90, 90+), `opening_seq`, `reference` |
| `suggest_allocation` | `as_of`, `partner_id`, `side` AR hoặc AP, `currency` VND/USD/EUR, `amount_minor` | `allocations[]` theo hạn sớm nhất trước, `unallocated_minor` |
| `draft_confirmation_letter` | `as_of`, `partner_id` | Nội dung thư và `lines[]` kèm `journal_entry_id` |
| `list_closing_operations` | không | Phiếu cuối kỳ và kiểm soát: `id`, `kind`, `booked`, `status`, `reason`, `reviewed_by`, `filing_id`, `correction_status` |
| `get_closing_operation` | `operation_id` | Chi tiết phiếu, dòng định khoản, liên kết nguồn |
| `get_history` | không | 100 dòng mới nhất của `runs`, `alerts`, `audit` |

## Tool agent

Các tool này nhận thêm `request_key` (UUID, tùy chọn) và trả `{run_id, state, data, request_key}`. Mỗi lần chạy được ghi vào nhật ký agent.

| Tool | Tham số | Hành vi |
|---|---|---|
| `read_invoice` | `invoice_id` | Đọc trường được phép, nguồn, đối tác và bút toán nếu có |
| `reconcile_invoice` | `invoice_id` | Kiểm tra mã số thuế, VAT, tổng, đơn hàng và phiếu nhập, giá trị bất thường. Sai lệch được lưu thành cảnh báo |
| `draft_invoice` | `invoice_id` | Đối soát lại. Nếu đạt, tạo bút toán **nháp** Nợ 156, Nợ 1331 (khi có VAT), Có 331 |
| `check_debt` | `journal_entry_id`, `as_of`, `expected_minor`, `opening_seq` khi khoản nợ nằm trên phiếu số dư đầu kỳ | So số dư còn mở với số đối tác báo. Lệch thì lưu cảnh báo `debt_mismatch` |
| `report` | `from`, `to` | Diễn giải kết quả kỳ theo mẫu, kèm `journal_entry_ids` và `evidence` |

## Lỗi

Lỗi nghiệp vụ trả `isError: true` và `structuredContent` dạng `{error, status, retryable, detail?}`.

| Mã | Ý nghĩa | Cách xử lý |
|---|---|---|
| `invalid_arguments` | Sai kiểu hoặc thiếu tham số | Đọc `detail`, sửa rồi gọi lại |
| `forbidden` | Vai trò không có quyền | Báo vai trò cần thiết |
| `not_found` | Không có mã trong chi nhánh này | Kiểm tra lại bằng tool liệt kê |
| `period_locked_or_missing` | Kỳ đã khóa hoặc chưa tạo | Người duyệt xử lý trong ứng dụng |
| `request_key_reused` | Khóa đã dùng cho tham số khác | Bỏ `request_key` để tạo lần chạy mới |
| `retry_later` | Đang tranh khóa hoặc quá thời gian (`retryable: true`) | Chờ vài giây, gọi lại cùng `request_key` |
| `result_too_large` | Kết quả vượt 256 KiB | Thu hẹp khoảng ngày hoặc giảm `limit` |
| `unknown_tool` (lỗi JSON-RPC) | Tool không thuộc vai trò | Dùng tool trong danh sách của phiên |

Khóa sai hoặc hết hạn làm cả kết nối trả HTTP 401. Khi đó người dùng cần cấp lại khóa trong cấu hình client.
