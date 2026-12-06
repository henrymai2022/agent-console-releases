# Agent Console

Web app chạy trên máy để xem, tìm và sửa agent, skill, plugin, quy tắc, tài liệu và memory của một dự án dùng công cụ lập trình bằng AI: Claude Code, Codex, Gemini CLI, GitHub Copilot hoặc Cursor.

Kho này chỉ chứa **bản phát hành**: tải về ở trang [Releases](../../releases/latest). Miễn phí, đủ mọi chức năng, không cần đăng ký và không có khoá bản quyền.

*English: Agent Console is a local web app for browsing, searching and editing the agents, skills, plugins, rules, docs and memory of a project that uses Claude Code, Codex, Gemini CLI, GitHub Copilot or Cursor. This repository only hosts the downloads; get the latest build from [Releases](../../releases/latest). It is free and fully featured.*

## Tải về

| Hệ điều hành | Tệp |
| --- | --- |
| Windows (x64) | `agent-console-windows-x64.exe` |
| macOS (Apple Silicon) | `agent-console-macos-arm64` |
| Linux (x64) | `agent-console-linux-x64` |

Mỗi bản kèm `SHA256SUMS.txt` để đối chiếu tệp đã tải.

## Dùng

1. Tải tệp của hệ điều hành bạn dùng. Không cần cài Node hay gì khác.
2. Mở tệp: nhấp đúp trên Windows; trên macOS và Linux chạy `chmod +x <tệp>` một lần rồi chạy tệp từ Terminal.
3. Console mở trình duyệt tại `http://localhost:5190`. Nhấn **Nhập dự án** để chọn thư mục dự án cần quản lý.
4. Đóng cửa sổ dòng lệnh để tắt console.

Chạy từ dòng lệnh thì thêm được tham số, ví dụ `--root <thư mục dự án>`, `--port <số>`, `--no-open`.

## Cần biết

- **Dữ liệu ở lại trên máy bạn.** Console chỉ nghe ở `127.0.0.1` và đọc ghi tệp trong thư mục dự án bạn chọn. Nó chỉ ra mạng khi bạn tải chợ skill, chợ plugin, clone một repo, và khi hỏi kho này xem đã có bản mới chưa.
- **Cảnh báo lần mở đầu.** Tệp chưa được ký số nên Windows SmartScreen và macOS Gatekeeper sẽ cảnh báo. Trên Windows chọn *More info → Run anyway*; trên macOS mở bằng chuột phải → *Open*.
- **Cần `git`** trên máy cho khung Git, Commit, clone, chợ skill và chợ plugin. Phần còn lại chạy được không cần git.
- **Cập nhật:** console báo khi kho này có bản mới hơn. Tải tệp mới về và chép đè tệp cũ; dự án và thiết lập của bạn không nằm trong tệp chạy nên được giữ nguyên.

## Báo lỗi và góp ý

Mở một mục ở tab [Issues](../../issues) của kho này, ghi kèm số bản (xem ở cuối cột trái của console) và hệ điều hành.

Agent Console là công cụ độc lập, không thuộc và không được bảo trợ bởi Anthropic, OpenAI, Google, GitHub hay Cursor. Tên các sản phẩm đó thuộc về chủ sở hữu của chúng.
