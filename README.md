# Agent Console

Agent Console là một web app chạy trên máy bạn để xem, tìm và sửa mọi thứ điều khiển trợ lý lập trình AI trong một dự án: agent, skill, plugin, quy tắc, tài liệu và memory. Nó làm việc với Claude Code, Codex, Gemini CLI, GitHub Copilot và Cursor.

Các tệp này thường nằm rải ở `.claude/`, `.github/`, `.cursor/`, `AGENTS.md` và thư mục người dùng, mỗi công cụ một kiểu. Agent Console gom chúng về một chỗ, kiểm định dạng trước khi lưu, và không bao giờ tự commit hay tự gửi dữ liệu của bạn đi đâu.

- **Chạy hoàn toàn trên máy:** máy chủ chỉ nghe ở `127.0.0.1`, không cần tài khoản.
- **Không cần cài đặt:** tải một tệp về là chạy, không cần cài Node hay thư viện nào.
- **Miễn phí:** mọi chức năng đều có sẵn, không có khoá bản quyền và không có phần trả phí.
- **Hai ngôn ngữ:** giao diện có Tiếng Việt và English.

*English: Agent Console is a local web app for browsing, searching and editing the agents, skills, plugins, rules, docs and memory of a project that uses Claude Code, Codex, Gemini CLI, GitHub Copilot or Cursor. It runs entirely on your machine, is free and fully featured, and its interface is available in English. Get the latest build from [Releases](https://github.com/henrymai2022/agent-console-releases/releases).*

## Có gì

| Màn | Bạn làm được gì |
| --- | --- |
| Tổng quan | Xem số agent, skill, tài liệu, việc cần chú ý, tệp sửa gần đây, trạng thái git và công cụ dự án đang dùng |
| Agent | Xem và sửa agent của từng công cụ; tạo agent từ 17 mẫu có sẵn; thiết lập cả loạt agent cho dự án trong một lần; xem agent nào được dùng nhiều |
| Skill | Xem và sửa skill; tạo skill mới; cài skill từ chợ skill của Anthropic, OpenAI, Google, Microsoft, Hugging Face, Vercel hoặc kho git của bạn |
| Plugin | Bật, tắt, gỡ plugin Claude Code của dự án; xem và thêm plugin từ chợ plugin |
| Guardrail | Xem và sửa quy tắc quyền và hook của Claude Code; được cảnh báo khi quy tắc quá rộng |
| Quy tắc | Sửa `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, quy tắc của Copilot và Cursor |
| Tài liệu | Đọc và sửa tài liệu trong `docs/`; tạo bộ bảy tài liệu mẫu cho vòng đời dự án (yêu cầu, đặc tả, kiến trúc, kiểm thử, phát hành, vận hành) |
| Memory | Xem và sửa memory của Claude Code cho dự án |
| Phiên bản | Xem ghi chú thay đổi theo từng bản, lịch sử git, diff từng tệp, và commit ngay trên giao diện |

Mỗi tệp có ba chế độ: Đọc (markdown đã dựng, kèm mục lục), Nguồn (có số dòng) và Sửa (soạn thảo kèm xem trước, `Ctrl+S` để lưu). Ô tìm ở đầu trang tìm trong mọi tệp; phím `/` đưa con trỏ vào ô tìm.

## Bắt đầu

Agent Console là một tệp chạy duy nhất; bạn không cần cài Node hay thư viện nào.

| Hệ điều hành | Tệp |
| --- | --- |
| Windows (x64) | `agent-console-windows-x64.exe` |
| macOS (Apple Silicon) | `agent-console-macos-arm64` |
| Linux (x64) | `agent-console-linux-x64` |

1. Tải tệp của hệ điều hành bạn dùng ở [trang phát hành](https://github.com/henrymai2022/agent-console-releases/releases). Mỗi bản kèm `SHA256SUMS.txt` để đối chiếu tệp đã tải.
2. Mở tệp: nhấp đúp trên Windows; trên macOS và Linux chạy `chmod +x <tệp>` một lần rồi chạy tệp từ Terminal. Console mở trình duyệt tại `http://localhost:5190`.
3. Nhấn **Nhập dự án** ở cột trái để chọn thư mục dự án, hoặc clone một repo từ GitHub hay GitLab.

Đóng cửa sổ dòng lệnh để tắt console.

- **Cảnh báo lần mở đầu:** tệp chưa được ký số nên Windows SmartScreen và macOS Gatekeeper sẽ cảnh báo. Trên Windows chọn *More info → Run anyway*; trên macOS mở bằng chuột phải → *Open*.
- **Cần `git`** trên máy cho khung Git, nút Commit, clone, chợ skill và chợ plugin. Phần còn lại chạy được không cần git.

Chạy từ dòng lệnh thì đổi được dự án mở lúc đầu và cổng. Ví dụ trên Windows:

```powershell
.\agent-console-windows-x64.exe --root D:\du-an-cua-toi --port 5200
```

Mọi tham số dòng lệnh nằm ở [hướng dẫn chi tiết](docs/GUIDE.md#tham-số-dòng-lệnh).

## Công cụ được hỗ trợ

Console quản lý các tệp markdown mà mỗi công cụ đọc từ trong dự án. Một dự án dùng nhiều công cụ cùng lúc được: mỗi tệp mang nhãn công cụ của nó.

| Công cụ | Tệp quy tắc | Agent | Skill |
| --- | --- | --- | --- |
| Claude Code (Anthropic) | `CLAUDE.md` | `.claude/agents/` | `.claude/skills/` |
| Codex (OpenAI) | `AGENTS.md`, `AGENTS.override.md` | Chưa hỗ trợ | `.agents/skills/` |
| Gemini CLI (Google) | `GEMINI.md` | `.gemini/agents/` | `.gemini/skills/` |
| GitHub Copilot | `.github/copilot-instructions.md`, `.github/instructions/` | `.github/agents/` | `.github/skills/` |
| Cursor | `.cursor/rules/` | `.cursor/agents/` | `.cursor/skills/` |

Plugin, Guardrail và Memory hiện chỉ có cho Claude Code. Agent của Codex là tệp TOML nên console chưa quản lý. Chi tiết về định dạng từng công cụ nằm ở [hướng dẫn chi tiết](docs/GUIDE.md#công-cụ-được-hỗ-trợ).

## Dùng thử trong năm phút

1. **Nhập dự án.** Nhấn **Nhập dự án**, chọn thư mục gốc của một dự án. Trang Tổng quan cho biết dự án đang có gì.
2. **Tạo agent.** Ở màn Agent, nhấn **Thiết lập agent** để tạo sẵn một nhóm agent theo việc (viết code, viết test, rà soát mã, gỡ lỗi) và ghi cách giao việc cho chúng vào `CLAUDE.md`.
3. **Cài một skill.** Ở màn Skill, mở thẻ **Chợ skill**, chọn một nguồn, nhấn **Tải danh sách skill**, đọc `SKILL.md` của skill bạn cần rồi nhấn **Cài vào dự án**.
4. **Tạo tài liệu.** Ở màn Tài liệu, nhấn **Bộ tài liệu SDLC** để có khung cho yêu cầu, đặc tả, kiến trúc, kiểm thử, phát hành và vận hành.
5. **Xem lại và commit.** Khung Git ở cột trái liệt kê tệp vừa đổi. Nhấn **Commit**, chọn tệp, ghi nội dung. Console không push; push bằng git.

## An toàn và quyền riêng tư

Agent Console đọc và ghi tệp trên máy bạn, nên đây là những gì nó được và không được làm:

- **Chỉ trên máy bạn.** Máy chủ chỉ nghe ở `127.0.0.1`, và trang web khác mở trong cùng trình duyệt không ghi được tệp qua console.
- **Phạm vi đọc ghi hẹp.** Console chỉ đọc và ghi tệp markdown trong các thư mục nó quản lý, cùng hai tệp settings của Claude Code cho màn Plugin và Guardrail. Đường dẫn ra ngoài dự án bị từ chối.
- **Không tự commit, không push.** Mọi thay đổi nằm trong cây làm việc cho tới khi bạn commit.
- **Không đè tệp có sẵn** khi tạo agent, skill hay tài liệu mẫu. Lưu bị từ chối nếu tệp đã đổi ở nơi khác sau khi bạn mở.
- **Không chạy agent, không gọi model AI nào.** Console không chạy skill, plugin hay hook; nó chỉ quản lý tệp.
- **Ra mạng trong ba trường hợp:** khi bạn clone một repo; khi bạn dùng chợ skill hoặc chợ plugin (tải kho và hỏi kho đó có bản mới chưa, đều bằng `git` trên máy bạn); và khi console hỏi GitHub xem chính nó có bản mới (một yêu cầu không kèm dữ liệu nào về máy hay dự án; tắt được bằng `"updateCheck": false` trong cấu hình).

Hai điều bạn cần tự cẩn thận:

- **Skill và plugin là mã của người khác.** Skill có thể kèm script, plugin có thể kèm hook và máy chủ MCP chạy lệnh trên máy mọi người mở dự án. Chỉ cài từ nguồn bạn tin và đọc nội dung trước khi cài.
- **Hook là lệnh chạy trên máy.** Hook bạn thêm vào `.claude/settings.json` đi theo git tới cả nhóm. Đọc kỹ lệnh trước khi commit.

Danh sách đầy đủ các lớp chặn và giới hạn đã biết nằm ở [mô hình an toàn](docs/SECURITY_MODEL.md).

## Cấu hình

Console chạy được mà không cần cấu hình gì. Khi cần, đặt tệp `console.config.json` ở gốc dự án để:

- khoá tệp thành chỉ xem (`locks`);
- gắn nhãn tình trạng cho tài liệu (`docStatus`, `statusLabels`);
- chọn tệp nào được coi là tệp quy tắc (`ruleFiles`);
- thêm mục vào trang Tổng quan (`overviewSections`);
- đặt mẫu cho agent mới (`agentTemplate`).

```json
{
  "projectName": "Dự án của tôi",
  "locks": [{ "match": "docs/BRD.md", "reason": "Chỉ sửa qua PR." }]
}
```

Bảng đầy đủ các khoá nằm ở [hướng dẫn chi tiết](docs/GUIDE.md#cấu-hình).

Dữ liệu riêng của console (danh sách dự án đã nhập, bản tải của chợ skill và chợ plugin) nằm ở `~/.agent-console/`, ngoài mọi dự án.

## Cập nhật

Khi có bản mới, số bản ở cuối cột trái mang nhãn "Có bản x.y.z"; nhấn vào đó để mở trang tải. Console không tự thay tệp của chính nó: tải tệp mới về và chép đè tệp cũ. Danh sách dự án và bản tải của chợ được giữ.

Thay đổi của từng bản nằm ở [trang phát hành](https://github.com/henrymai2022/agent-console-releases/releases).

## Giới hạn

- Console quản lý một dự án tại một thời điểm, chung cho mọi tab trình duyệt.
- Không xoá hay đổi tên tệp từ console; làm bằng git hoặc trình quản lý tệp.
- Không push, không đổi nhánh, không amend commit.
- Chỉ đọc tệp markdown (và `.mdc` của Cursor); tệp cấu hình `.toml`, `.json` của các công cụ và tệp ở thư mục người dùng nằm ngoài phạm vi, trừ hai tệp settings của Claude Code.
- Bộ dựng markdown đủ cho tiêu đề, danh sách, bảng, trích dẫn và khối mã; không dựng HTML thô, chú thích cuối trang hay ảnh.
- Thông báo lỗi do máy chủ trả về và nội dung mẫu agent chưa có bản tiếng Anh.

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.md): từng màn, từng thao tác, cấu hình và tham số dòng lệnh.
- [Mô hình an toàn](docs/SECURITY_MODEL.md): các lớp chặn và giới hạn đã biết.
- [Thay đổi](https://github.com/henrymai2022/agent-console-releases/releases): ghi chú của từng bản.

## Góp ý và báo lỗi

Báo lỗi và đề xuất ở mục Issues của [kho phát hành](https://github.com/henrymai2022/agent-console-releases/issues). Khi báo lỗi, ghi số bản (cuối cột trái), hệ điều hành và các bước để gặp lại lỗi.

Agent Console là dự án độc lập, không thuộc và không được bảo trợ bởi Anthropic, OpenAI, Google, GitHub hay Cursor. Tên các công cụ là nhãn hiệu của chủ sở hữu tương ứng.
