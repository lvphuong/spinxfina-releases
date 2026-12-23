# SpinxFina desktop

Bộ cài SpinxFina cho macOS và Windows. Mã nguồn nằm ở repo `spinxfina`; repo này chỉ chứa các bản phát hành.

## Tải về

| Hệ điều hành | Tệp |
| --- | --- |
| macOS (Apple silicon và Intel) | [SpinxFina-macOS.pkg](https://github.com/lvphuong/spinxfina-releases/releases/latest/download/SpinxFina-macOS.pkg) |
| Windows 10/11 x64 | [SpinxFina-Windows-x64-setup.exe](https://github.com/lvphuong/spinxfina-releases/releases/latest/download/SpinxFina-Windows-x64-setup.exe) |

Xem mọi phiên bản ở [Releases](https://github.com/lvphuong/spinxfina-releases/releases). Mã SHA-256 của từng tệp nằm trong `SHA256SUMS.txt` của bản phát hành.

## Cài đặt

Lần cài đầu tiên chọn cách lưu sổ cho tài khoản hệ điều hành đó: **Ngoại tuyến** (SQLite trên máy) hoặc **Máy chủ** (API và sổ chung của doanh nghiệp). Cài bản mới đè lên giữ nguyên lựa chọn này.

**macOS.** Mở `SpinxFina-macOS.pkg`. Bộ cài chưa được Apple công chứng, nên lần mở đầu macOS sẽ chặn: vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, bấm **Vẫn mở** ở dòng nhắc SpinxFina. Tại bước tùy chỉnh, giữ ô **Dùng máy chủ** trống để dùng SQLite hoặc đánh dấu để kết nối sổ chung. Ứng dụng được cài vào `~/Applications`.

**Windows.** Chạy `SpinxFina-Windows-x64-setup.exe`. Nếu SmartScreen cảnh báo, chọn **Thông tin thêm → Vẫn chạy**. Chọn **Yes** cho SQLite, **No** cho máy chủ hoặc **Cancel** để hủy. Ứng dụng cài cho người dùng hiện tại, bộ cài kèm WebView2 ngoại tuyến.

## Cập nhật

Ứng dụng chưa tự cập nhật. Tải bộ cài của bản mới và cài đè lên bản cũ. Sổ SQLite giữ nguyên ở:

| Hệ điều hành | Thư mục dữ liệu |
| --- | --- |
| macOS | `~/Library/Application Support/vn.spinxfina.desktop/books/` |
| Windows | `%LOCALAPPDATA%\vn.spinxfina.desktop\books\` |

Nên sao lưu sổ bằng **Sao lưu sổ** trước khi nâng cấp.

## Skill kế toán cho AI agent

[`skills/spinxfina-ke-toan`](skills/spinxfina-ke-toan) là skill theo chuẩn mở [Agent Skills](https://agentskills.io), dùng được với Claude và ChatGPT/Codex. Skill hướng dẫn agent dùng MCP của máy chủ SpinxFina để đọc và đối soát hóa đơn đầu vào, lập bút toán **nháp**, đối chiếu công nợ 131/331, đọc báo cáo và phiếu cuối kỳ. Agent không duyệt, ghi sổ hay khóa kỳ. Những việc đó vẫn do người làm trong ứng dụng.

**Cần có:** máy chủ SpinxFina có endpoint `/mcp` và một khóa truy cập cho agent, nên dùng vai trò `intake`, `reconcile`, `reporter` hoặc `auditor`. Cách kết nối Claude Code, Claude Desktop, Codex và OpenAI API nằm trong [ket-noi.md](skills/spinxfina-ke-toan/references/ket-noi.md).

| Ứng dụng | Cài skill |
| --- | --- |
| Claude (web, desktop) | Tải [spinxfina-ke-toan.zip](https://github.com/lvphuong/spinxfina-releases/raw/main/skills/spinxfina-ke-toan.zip) lên phần Skills trong cài đặt |
| Claude Code | Chép thư mục `skills/spinxfina-ke-toan` vào `~/.claude/skills/` |
| Codex, ChatGPT desktop | Dùng `$skill-installer` với đường dẫn GitHub của thư mục skill, hoặc chép thư mục vào thư mục skills của Codex |

ChatGPT web và Claude.ai web hiện chỉ nhận MCP có OAuth hoặc không xác thực. MCP SpinxFina dùng khóa Bearer nên chưa kết nối trực tiếp được từ hai nơi này. Dữ liệu sổ sẽ được gửi tới nhà cung cấp mô hình bạn chọn, vì vậy hãy dùng sổ thử hoặc dữ liệu đã được đơn vị chấp thuận.
