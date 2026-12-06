# Hướng dẫn chi tiết Agent Console

Tài liệu tra cứu cho từng màn và từng thao tác của Agent Console. Phần giới thiệu và cách bắt đầu nằm ở [README.md](../README.md); mô hình an toàn ở [SECURITY_MODEL.md](SECURITY_MODEL.md).

## Các màn

| Mục | Nguồn | Sửa được |
| --- | --- | --- |
| Tổng quan | Số tệp từng nhóm, việc cần chú ý, tệp sửa gần đây, các mục khai ở `overviewSections`, trạng thái git, công cụ đang dùng | Không |
| Agent | Thư mục agent của từng công cụ, ví dụ `.claude/agents/*.md`, `.github/agents/*.agent.md` | Có; tạo agent mới được, từ trang trống hoặc từ mẫu gợi ý; thiết lập cả loạt agent mẫu cùng mục giao việc trong `CLAUDE.md` (xem [Thiết lập agent cho dự án](#thiết-lập-agent-cho-dự-án)) |
| Skill | Thư mục skill của từng công cụ, ví dụ `.claude/skills/<tên>/`, `.agents/skills/<tên>/`: `SKILL.md` và tệp phụ của từng skill | Có, trừ tệp bị khoá; tạo skill mới và thêm tệp phụ được; cài skill từ chợ skill |
| Plugin | `enabledPlugins` và `extraKnownMarketplaces` trong `.claude/settings.json`, `.claude/settings.local.json`; plugin đã cài trên máy đọc từ `~/.claude/` | Bật, tắt, gỡ khai báo; thêm plugin từ chợ plugin (xem [Plugin](#plugin)) |
| Guardrail | `permissions.allow\|ask\|deny` và `hooks` trong `.claude/settings.json`, `.claude/settings.local.json`; `defaultMode`, `additionalDirectories` và `~/.claude/settings.json` chỉ xem | Thêm, gỡ quy tắc quyền và hook lệnh; không sửa tại chỗ (xem [Guardrail](#guardrail)) |
| Quy tắc | Các tệp trong `ruleFiles`, cùng thư mục quy tắc `.cursor/rules/` và `.github/instructions/` | Có, trừ tệp bị khoá |
| Tài liệu | `docs/**/*.md`, chia tab theo đường dẫn: tab Chung là tệp nằm ngay trong `docs/`, mỗi thư mục con cấp một là một tab | Có, trừ tệp bị khoá; tạo được tài liệu mới kèm quy tắc sử dụng (xem [Quy tắc sử dụng tài liệu](#quy-tắc-sử-dụng-tài-liệu)) và bộ tài liệu mẫu SDLC (xem [Bộ tài liệu SDLC](#bộ-tài-liệu-sdlc)) |
| Memory | `~/.claude/projects/<dự án>/memory/*.md` (ngoài repo) | Có; tạo mới được |
| Ghi chú thay đổi | `changes/**/*.md` | Có; tạo ghi chú mới được |
| Phiên bản | Bản phát hành gom từ `changes/`: ghi chú chưa chốt ở `changes/unreleased/` (kèm số bản kế tiếp dự kiến) và các bản đã chốt. Tab **Lịch sử git**: commit của nhánh đang đứng và thay đổi cục bộ chưa commit, kèm diff từng tệp. | Chỉ commit (xem [Commit](#commit)) |
| Phiên bản Agent Console | Chỉ khi chạy từ mã nguồn, không có ở bản đóng gói. Màn riêng, mở từ số bản ở cuối cột trái: bản console đang chạy và các bản của chính console, đọc từ `CHANGES.md` cạnh `server.js`. Không liên quan tới dự án đang mở | Không |

Mỗi tệp có ba chế độ: Đọc (markdown đã dựng, kèm mục lục), Nguồn (có số dòng) và Sửa (soạn thảo kèm xem trước, `Ctrl+S` để lưu). Ô tìm ở đầu trang tìm trong mọi tệp trên; phím `/` đưa con trỏ vào ô tìm.

## Công cụ được hỗ trợ

Console quản lý tệp markdown mà mỗi công cụ đọc từ trong dự án. Một dự án dùng nhiều công cụ cùng lúc được: mỗi tệp mang nhãn công cụ của nó, và thẻ **Công cụ** ở trang Tổng quan cho biết công cụ nào đang có tệp trong dự án.

| Công cụ | Tệp quy tắc | Agent | Skill |
| --- | --- | --- | --- |
| Claude Code (Anthropic) | `CLAUDE.md` | `.claude/agents/<tên>.md`; cần `name` trùng tên tệp, `description`, `model` | `.claude/skills/<tên>/SKILL.md` |
| Codex (OpenAI) | `AGENTS.md`, `AGENTS.override.md` | Không quản lý: agent của Codex là tệp TOML trong `.codex/agents/` | `.agents/skills/<tên>/SKILL.md` |
| Gemini CLI (Google) | `GEMINI.md` | `.gemini/agents/<tên>.md`; cần `name`, `description` | `.gemini/skills/<tên>/SKILL.md` |
| GitHub Copilot | `.github/copilot-instructions.md`, `.github/instructions/**/*.instructions.md` | `.github/agents/<tên>.agent.md`; cần `description` | `.github/skills/<tên>/SKILL.md` |
| Cursor | `.cursor/rules/**/*.mdc` (và `.md`) | `.cursor/agents/<tên>.md`; không khoá nào bắt buộc | `.cursor/skills/<tên>/SKILL.md` |

- `AGENTS.md` và `.agents/skills/` là quy ước chung: Cursor, GitHub Copilot và Gemini CLI cũng đọc. Console xếp chúng dưới Codex.
- Hộp **Agent mới**, **Skill mới** và ô **Cài vào** ở chợ skill cho chọn công cụ nhận tệp. Console chọn sẵn công cụ bạn dùng lần trước, rồi tới công cụ dự án đang có tệp.
- Ô **Model** của agent gợi ý vài model của công cụ đang chọn nhưng nhận tên bất kỳ. Chỉ Claude Code bắt buộc có model; công cụ khác để trống thì dùng model mặc định của nó.
- Ngoài phạm vi: tệp cấu hình không phải markdown (`.codex/config.toml`, `.gemini/settings.json`, lệnh `.toml` của Gemini CLI, `.cursor/mcp.json`), tệp ở thư mục người dùng (`~/.codex`, `~/.gemini`, `~/.copilot`, `~/.cursor`), và `AGENTS.md` hay `GEMINI.md` nằm trong thư mục con. Memory theo từng dự án, màn Plugin và màn Guardrail chỉ có cho Claude Code.
- Danh sách công cụ nằm ở `providers.js`; thêm một công cụ là thêm một mục khai thư mục ở đó.

## Nhập dự án khác

Không cần chạy lại console để đổi dự án. Có hai cách nhập: chọn thư mục trên máy, hoặc clone từ GitHub/GitLab.

### Từ thư mục trên máy
 Nhấn **Nhập dự án** ở cột trái (ngay dưới tên console): đi tới thư mục gốc của dự án (hoặc dán đường dẫn rồi nhấn Enter) và nhấn **Nhập thư mục này**. Thư mục có `.claude/`, `CLAUDE.md` hoặc `AGENTS.md` được gắn nhãn "Dự án Claude"; thư mục khác vẫn nhập được.

- Dự án đã nhập nằm trong danh sách ở hộp **Đổi dự án** và được nhớ qua các lần chạy. **Gỡ** chỉ bỏ dự án khỏi danh sách, không xoá tệp nào.
- Console quản lý một dự án tại một thời điểm, chung cho mọi tab. Tab còn mở dự án cũ sẽ bị từ chối khi lưu; tải lại trang rồi làm tiếp.
- Dự án được nhập dùng cấu hình mặc định trung lập. Muốn khai khoá, nhãn hay tệp quy tắc riêng thì đặt `console.config.json` ở gốc dự án đó (khoá `root` và `port` trong tệp này bị bỏ qua); tệp được đọc lại mỗi lần mở dự án.
- Memory của dự án được nhập lấy ở `~/.claude/projects/<dự án>/memory/`.
### Từ GitHub hoặc GitLab

Trong hộp **Nhập dự án**, chọn thẻ **GitHub / GitLab**, dán địa chỉ repo, chọn nhánh và thư mục sẽ chứa repo (mặc định là thư mục cha của dự án đang mở) rồi nhấn **Clone và nhập**. Console chạy `git clone` vào `<thư mục>/<tên repo>` rồi mở thư mục đó làm dự án.

- Nhận địa chỉ `https://…` và SSH (`git@máy-chủ:nhóm/repo.git`, `ssh://…`), kể cả GitLab tự dựng. Địa chỉ chép từ trình duyệt có đuôi `/tree/<nhánh>` hay `/-/tree/…` vẫn dùng được; console chỉ lấy phần repo.
- Ô **Nhánh** tự đọc danh sách nhánh của repo khi bạn rời ô địa chỉ (hoặc nhấn **Tải nhánh**). Để nguyên thì clone nhánh mặc định của repo; địa chỉ có `/tree/<nhánh>` thì nhánh đó được chọn sẵn. Không đọc được danh sách (sai địa chỉ, thiếu quyền) thì ô chỉ còn nhánh mặc định.
- Repo riêng tư dùng thông tin đăng nhập git sẵn có trên máy (trình quản lý thông tin đăng nhập hoặc khoá SSH). Console không nhận và không lưu token; địa chỉ có nhúng tên đăng nhập hay token bị từ chối.
- Thư mục đích đã tồn tại thì không clone đè; nếu đó chính là repo cần mở thì nhập bằng cách chọn thư mục.
- Clone lỗi (sai địa chỉ, thiếu quyền, quá 10 phút) thì phần dở dang bị xoá và dự án đang mở giữ nguyên. Submodule không được tải.
- Cần cài `git` trên máy.

### Ghi chú

- Trình duyệt không cho trang web biết đường dẫn thật của thư mục, nên hộp chọn thư mục do máy chủ liệt kê: nó chỉ trả tên thư mục con (bỏ thư mục ẩn), không trả tệp.

## Mẫu agent

Hộp **Agent mới** có hai nhóm mẫu gợi ý để chọn nhanh:

- **Theo việc**: Viết code, Rà soát mã, Viết test, Gỡ lỗi, Khảo sát mã, Lập kế hoạch, Viết tài liệu, Rà soát bảo mật.
- **Theo chức năng**: Frontend, Backend, Cơ sở dữ liệu, DevOps, Mobile, UI/UX, Kiểm thử (QA), Phân tích yêu cầu, Phân tích dữ liệu.

Chọn một mẫu thì tên, model, công cụ và mô tả được điền sẵn, thân tệp có sẵn các mục Phạm vi, Quy tắc, Báo cáo của vai trò đó.

- Mọi ô vẫn sửa được trước khi tạo. Đổi sang mẫu khác chỉ ghi đè ô bạn chưa tự sửa.
- **Trống** tạo agent theo `agentTemplate` của dự án (hoặc mẫu chung của console).
- Ô **Công cụ** ghi dòng `tools` trong frontmatter; bỏ trống thì agent dùng mọi công cụ. Mẫu chỉ đọc (Rà soát mã, Khảo sát mã, Lập kế hoạch, Rà soát bảo mật, UI/UX, Kiểm thử, Phân tích dữ liệu) không có công cụ sửa tệp.
- Danh sách mẫu nằm ở `public/agent-presets.js`. Mỗi mẫu có thêm trường `rule`: một câu (chứa tên mẫu) mà nút **Thiết lập agent** ghi vào `CLAUDE.md` (xem [Thiết lập agent cho dự án](#thiết-lập-agent-cho-dự-án)).

## Thiết lập agent cho dự án

Nút **Thiết lập agent** ở màn Agent tạo một loạt agent mẫu trong một lần và ghi cách giao việc cho chúng vào `CLAUDE.md`. Dự án chưa có agent Claude nào thì đây là nút chính của màn; có rồi thì nó là nút phụ cạnh **Agent mới**.

- **Dùng:** nhấn **Thiết lập agent**, chọn mẫu rồi nhấn **Thiết lập**. Hộp liệt kê mẫu theo hai nhóm như hộp Agent mới; nhóm **Theo việc** được chọn sẵn. Mẫu đã có tệp hiện nhãn "Đã có", mẫu bị khoá hiện "Chỉ xem"; cả hai không chọn được.
- **Console ghi:** `.claude/agents/<tên>.md` cho từng mẫu đã chọn, và mục `## Giao việc cho agent` ở cuối `CLAUDE.md` ở gốc dự án. Mục này viết bằng tiếng Việt kể cả khi giao diện đang là English, và chỉ liệt kê mẫu thực sự có tệp agent trong dự án (kể cả tệp có từ trước trùng tên mẫu).
- `CLAUDE.md` chưa có thì được tạo mới, tiêu đề là tên dự án.
- Giữ kiểu xuống dòng (LF hoặc CRLF) và BOM của `CLAUDE.md` đã có.
- **Không ghi, và báo lại trong hộp kết quả:**
  - Tệp agent đã có: không bị đè.
  - Tệp agent hoặc `CLAUDE.md` đang bị khoá.
  - `CLAUDE.md` đã có mục `Giao việc cho agent`: giữ nguyên, kể cả khi bạn chọn thêm agent mới (thêm dòng cho agent đó bằng tay).
  - `CLAUDE.md` không nằm trong `ruleFiles` của dự án.
  - `CLAUDE.md` lẫn cả hai kiểu xuống dòng: hãy thêm mục bằng trình soạn thảo.
- Không tạo được agent nào và `CLAUDE.md` cũng không được ghi thì console trả lỗi và không đổi gì.
- **Việc của bạn sau đó:** console không commit. Xem thay đổi, commit rồi push bằng git để cả nhóm có agent. Claude Code chỉ nạp agent mới ở phiên mở sau đó, nên mở phiên mới.
- Màn Tổng quan, mục "Cần chú ý", nhắc khi dự án có agent Claude mà `CLAUDE.md` chưa có mục giao việc; màn Agent cũng ghi dòng nhắc kèm.

## Tần suất dùng agent

Màn Agent có hai cột **Tần suất** và **Sử dụng lần cuối**, đếm từ nhật ký phiên của Claude Code trên máy (`~/.claude/projects/<thư mục phiên>/*.jsonl`).

- Một lần dùng là một lần Claude gọi agent qua công cụ Agent (tên cũ: Task) với đúng tên agent, kể cả khi agent được một agent khác gọi. Rê chuột lên ô Tần suất để xem số lần trong 30 ngày qua.
- Phiên nào được tính: phiên mở ở thư mục dự án, ở thư mục con của dự án, và ở một git worktree của dự án (ứng dụng Claude trên máy thường chạy phiên trong worktree). Console nhận ra phiên qua thư mục làm việc ghi trong nhật ký, không chỉ qua tên thư mục phiên.
- Phiên chạy trên cloud (claude.ai/code) hoặc trên máy khác không để lại nhật ký ở máy này nên không đếm được. Claude Code tự dọn nhật ký cũ nên con số có thể thấp hơn thực tế. Agent chạy bằng `claude --agent <tên>` không được tính.
- Agent của Codex, Gemini CLI, Copilot và Cursor hiện "—" vì console không đọc nhật ký của các công cụ đó.
- Dòng phía trên bảng ghi số phiên và số lần gọi đã đếm, các lần gọi agent không có tệp trong dự án (agent có sẵn của Claude Code như Explore, general-purpose, hoặc agent của plugin), và mục **Thư mục phiên đã đọc** để đối chiếu khi số liệu không như mong đợi.
- Số liệu được đọc lại mỗi lần mở màn Agent, không cần nhấn Tải lại. Nhật ký chỉ được đọc lại khi tệp đổi; console không ghi gì vào các thư mục này.

## Chợ skill

Màn **Skill** có thẻ **Chợ skill**: xem skill công khai của các nhà cung cấp model rồi cài vào dự án đang mở.

- Nguồn có sẵn là kho skill chính thức trên GitHub của Anthropic (`anthropics/skills`), OpenAI (`openai/skills`), Google (`google/skills`, `google-gemini/gemini-skills`), Microsoft (`microsoft/skills`), Hugging Face (`huggingface/skills`) và Vercel (`vercel-labs/agent-skills`). **Thêm nguồn…** nhận địa chỉ một kho git bất kỳ có thư mục chứa `SKILL.md`.
- Chọn nguồn rồi nhấn **Tải danh sách skill**: console clone nông bản mới nhất của kho về `~/.agent-console/market/` và liệt kê mọi thư mục có `SKILL.md`. Danh sách được nhớ; **Tải lại nguồn** lấy bản mới.
- Nhấn tên một skill để đọc `SKILL.md` và xem các tệp sẽ chép. **Cài vào dự án** chép cả thư mục vào thư mục skill của công cụ chọn ở ô **Cài vào** (mặc định `.claude/skills/<tên>/`) và không commit. Tình trạng "Đã cài", "Có bản cập nhật" tính riêng theo công cụ đang chọn. Tên thư mục được đổi về chữ thường, số và gạch nối.
- Skill trùng tên với skill đã có thì không cài đè; xoá hoặc đổi tên thư mục cũ bằng git rồi cài lại. Một skill tối đa 500 tệp và 20 MB.
- Skill cài từ chợ có thêm tệp `.skill-source.json` trong thư mục của nó, ghi kho nguồn, đường dẫn, commit và dấu vân tay nội dung lúc cài. Tệp này đi theo git; xoá nó thì console coi skill là tự viết.
- **Kiểm tra bản mới:** mở một nguồn đã tải, console hỏi kho ở xa (`git ls-remote`) và gắn nhãn "Kho có bản mới" nếu kho đã có commit mới hơn bản đã tải. Console không tự tải; nhấn **Tải bản mới** để lấy.
- **Cập nhật skill đã cài:** ở thẻ Trong dự án, skill cài từ chợ hiện nhãn nguồn, "Đã sửa tại chỗ" nếu nội dung khác lúc cài, và "Có bản mới" nếu kho đã tải có bản khác. **Kiểm tra cập nhật** tải lại những kho mà các skill đó lấy từ đó (chỉ khi kho có commit mới) rồi so lại. **Xem và cập nhật** mở skill ở chợ để đọc bản mới; **Cập nhật skill** thay cả thư mục skill bằng bản mới và không commit, nên tệp bạn tự thêm vào thư mục đó cũng mất. Skill đã sửa tại chỗ thì console hỏi lại trước khi ghi đè. Xem thay đổi ở màn Phiên bản trước khi commit.
- **Ghi skill vào quy tắc:** khi cài một skill mới từ chợ, hoặc tạo skill bằng nút Skill mới, console thêm một dòng về skill đó vào mục `## Skill của dự án` trong tệp quy tắc của công cụ nhận skill: `CLAUDE.md` (Claude Code), `AGENTS.md` (Codex), `GEMINI.md` (Gemini CLI), `.github/copilot-instructions.md` (GitHub Copilot). Dòng gồm tên skill, mô tả trong `SKILL.md` (cắt ở 240 ký tự) và kho nguồn nếu cài từ chợ; trang cài hiện nguyên văn dòng này trước khi bạn bấm. Bỏ dấu ở ô chọn thì không ghi. Console chỉ thêm: tệp hoặc mục chưa có thì tạo, skill đã được nhắc trong mục thì giữ nguyên, và không bao giờ sửa hay xoá dòng có sẵn, nên gỡ skill thì tự bỏ dòng đó. Cập nhật skill đã cài không đụng tới quy tắc. Tệp quy tắc bị khoá, nằm ngoài `ruleFiles`, hoặc lẫn hai kiểu xuống dòng thì skill vẫn được cài và console báo lý do chưa ghi. Cursor không có tệp quy tắc cố định nên không ghi.
- Skill viết cho công cụ của nhà cung cấp khác (ví dụ Codex, Gemini CLI) cùng định dạng `SKILL.md` nhưng có thể nhắc tới công cụ mà Claude Code không có; đọc trước khi cài.
- Cần cài `git` và có mạng tới máy chủ của kho.

## Plugin

Màn **Plugin** quản lý plugin Claude Code của dự án đang mở. Plugin là một gói lệnh, agent, skill, hook và máy chủ MCP; dự án không chứa plugin mà chỉ khai tên plugin trong settings, rồi Claude Code tự tải và cài khi mở dự án.

### Trong dự án

- Liệt kê plugin khai ở khoá `enabledPlugins` của `.claude/settings.json` (**Chung cho nhóm**, đi theo git) và `.claude/settings.local.json` (**Riêng máy này**). Mỗi dòng có tình trạng bật hay tắt, đã cài trên máy hay chưa (đọc `~/.claude/plugins/installed_plugins.json`), và thành phần plugin mang theo.
- Một plugin khai ở cả hai tệp thì tệp riêng máy được ưu tiên; dòng còn lại mang nhãn "Bị ghi đè".
- **Bật / Tắt** đổi giá trị của khai báo. **Gỡ** bỏ khai báo khỏi tệp; không xoá gì trong thư mục plugin của Claude Code.
- Plugin bật ở mức người dùng (`~/.claude/settings.json`) hiện ở nhóm riêng, chỉ xem. **Tắt cho dự án này** ghi `false` vào `.claude/settings.local.json`, plugin vẫn bật ở dự án khác.
- **Marketplace dự án khai** là khoá `extraKnownMarketplaces`: nơi Claude Code tìm plugin. Gỡ được khi không còn plugin nào cùng tệp dùng nó. **Thêm vào chợ** đưa kho đó vào chợ plugin của console để xem các plugin của nó.
- Plugin đã có dòng quy tắc sử dụng trong `CLAUDE.md` mang nhãn "Có quy tắc" (nhấn để mở tệp). Plugin đã khai mà chưa có dòng thì có nút **Ghi quy tắc**; cần marketplace của plugin đã tải về chợ plugin để có mô tả.
- Gỡ plugin đến khi không còn khai ở tệp nào thì console bỏ dòng quy tắc của nó; mục chỉ còn tiêu đề và câu dẫn do console viết thì bỏ cả mục. Console chỉ bỏ dòng có dạng nó viết ("…: plugin \`id\`."); dòng người dùng tự viết trong mục được giữ nguyên, kể cả khi có nhắc tới id của plugin.
- Dự án có `.claude-plugin/plugin.json` hoặc `.claude-plugin/marketplace.json` thì màn hiện thêm thẻ "Dự án này là một plugin" (chỉ xem).

### Chợ plugin

- Nguồn có sẵn là các marketplace của Anthropic trên GitHub: `anthropics/claude-plugins-official`, `anthropics/claude-code`, `anthropics/knowledge-work-plugins` và `anthropics/skills`. **Thêm nguồn…** nhận địa chỉ một kho git bất kỳ có `.claude-plugin/marketplace.json`.
- **Tải danh sách plugin** clone nông kho về `~/.agent-console/market/plugins/` rồi đọc `marketplace.json`. Console báo "Kho có bản mới" khi kho ở xa đã có commit mới hơn; nó không tự tải lại.
- Nhấn tên một plugin để xem lệnh, agent, skill, hook, máy chủ MCP và LSP của nó cùng README. Hook và máy chủ MCP hiện nguyên lệnh sẽ chạy. Plugin có nguồn là một kho khác thì chỉ có mô tả; console không tải kho đó.
- **Thêm vào dự án** ghi `"<plugin>@<marketplace>": true` vào `enabledPlugins` và nguồn của marketplace vào `extraKnownMarketplaces` của tệp settings bạn chọn, và không commit. Console không cài plugin: Claude Code hỏi cài khi người dùng mở dự án và tin thư mục, hoặc cài bằng lệnh `/plugin` trong Claude Code.
- Marketplace cùng tên đã khai từ một kho khác thì console không ghi đè.
- Ô **Ghi quy tắc sử dụng plugin vào CLAUDE.md** thêm một dòng vào mục "## Plugin của dự án" của `CLAUDE.md` ở gốc dự án (tạo tệp và mục nếu chưa có): mô tả plugin, id `plugin@marketplace`, và các lệnh `/plugin:lệnh`, agent, skill, sự kiện hook, máy chủ MCP của plugin, để Claude biết khi nào dùng. Ô mặc định bật khi thêm vào `.claude/settings.json` (chung cho nhóm) và tắt khi chọn `.claude/settings.local.json` (riêng máy), vì `CLAUDE.md` đi theo git. Plugin có nguồn là kho khác thì dòng chỉ có mô tả. Dòng đã có thì giữ nguyên, kể cả khi bạn đã sửa lời.
- API: `POST /api/plugin-market/install` nhận thêm `rules: true`; `POST /api/plugins/rules` với `{ "root": "<gốc dự án>", "id": "<plugin>@<marketplace>" }` ghi dòng cho plugin đã khai.

### Ghi settings

- Màn Plugin chỉ đổi hai khoá `enabledPlugins` và `extraKnownMarketplaces` (màn [Guardrail](#guardrail) đổi `permissions` và `hooks` của cùng hai tệp); các khoá khác, kiểu thụt dòng, kiểu xuống dòng và BOM của tệp được giữ. Chú thích trong tệp (nếu có) thì không: tệp không phải JSON thuần bị từ chối, không ghi đè.
- Khoá khai ở `locks` của cấu hình console áp cho cả hai tệp settings, ví dụ `{ "match": ".claude/settings.json", "reason": "Chỉ sửa qua PR." }`. Khoá này áp cho cả màn Plugin lẫn màn Guardrail.

## Guardrail

Màn **Guardrail** xem và sửa hàng rào của Claude Code trong dự án đang mở: quy tắc quyền `permissions.allow`, `ask`, `deny` và `hooks` trong `.claude/settings.json` (**Chung cho nhóm**, đi theo git) và `.claude/settings.local.json` (**Riêng máy này**).

### Dùng

- **Quyền:** bảng liệt kê quy tắc kèm loại (allow, ask, deny) và tệp khai. Deny thắng ask, ask thắng allow. **Thêm quy tắc** nhận loại, tệp đích và quy tắc dạng `Công cụ` hoặc `Công cụ(mẫu)`, ví dụ `Bash(npm run test:*)`. **Gỡ** bỏ đúng chuỗi quy tắc đó khỏi tệp; gỡ quy tắc deny thì console hỏi lại.
- **Hook:** bảng liệt kê sự kiện, matcher, lệnh và timeout. **Thêm hook** nhận sự kiện (ví dụ `PreToolUse`), matcher (bỏ trống là mọi lần), lệnh và timeout (giây, không bắt buộc); chỉ thêm được hook kiểu lệnh. Hook cùng sự kiện và matcher được gom vào một nhóm. **Gỡ** bỏ đúng hook đó và dọn nhóm hoặc sự kiện rỗng. Hook kiểu khác do tay thêm vào tệp vẫn hiện (rút gọn) và gỡ được.
- Hộp thêm hook mặc định chọn **Riêng máy này** và có cảnh báo: hook là lệnh chạy trên máy mỗi người mở dự án. Chọn **Chung cho nhóm** thì lệnh đi theo git tới cả nhóm.
- **Chỉ xem:** `defaultMode` và `additionalDirectories` của hai tệp dự án, cùng mọi quy tắc, hook, `defaultMode`, `additionalDirectories` ở `~/.claude/settings.json` (mức người dùng, áp cho mọi dự án; đổi thư mục bằng `--claude-dir`).
- **Rủi ro:** quy tắc allow quá rộng (`Bash` trần, `Bash(*)`, `Bash(**)`, `Bash(:*)`, `*`) và `defaultMode: bypassPermissions` mang nhãn "Rủi ro" (rê chuột để đọc lý do). Màn Tổng quan nhắc số mục rủi ro ở "Cần chú ý". Đây là gợi ý để đọc lại, không phải kiểm tra đầy đủ: quy tắc rộng khác (ví dụ `Bash(rm:*)`) không được gắn nhãn.
- **Mẫu gợi ý:** hai hộp thêm có ô **Mẫu gợi ý** ở đầu. Mẫu quy tắc gồm ba nhóm: deny (không đọc `.env`, `secrets/`; chặn lệnh bắt đầu bằng `rm -rf`, `git push --force`, `git reset --hard`), ask (hỏi trước khi push, commit, cài hoặc phát hành gói npm) và allow (xem trạng thái, diff, lịch sử git và chạy test không cần hỏi). Mẫu hook: chạy lint sau mỗi lần sửa tệp, chạy test khi Claude làm xong, đưa trạng thái git vào đầu phiên. Quy tắc Bash so theo phần đầu câu lệnh, nên cùng việc đó viết cách khác (ví dụ `git push -f`, `rm -fr`) không bị mẫu chặn; thêm quy tắc riêng nếu cần. Chọn mẫu chỉ điền sẵn các ô, chưa ghi gì; lệnh trong mẫu hook giả định dự án dùng npm, nên đổi cho khớp dự án trước khi thêm. Danh sách mẫu nằm ở `public/guardrail-presets.js`.
- Không có nút sửa tại chỗ: muốn đổi một quy tắc hoặc hook thì gỡ rồi thêm lại. Số quy tắc và hook của dự án hiện ở thanh điều hướng.

### Giới hạn khi kiểm dữ liệu

- **Quy tắc:** một dòng, tối đa 500 ký tự, không chứa ký tự điều khiển, xuống dòng Unicode hay ký tự vô hình (zero-width, bidi, ký tự định dạng); phải khớp `Công cụ` hoặc `Công cụ(mẫu)` (tên công cụ bắt đầu bằng chữ cái hoặc `_`, chỉ gồm chữ, số, `_`, `*`, `.`, `-`). Quy tắc đã có trong cùng danh sách thì báo trùng.
- **Sự kiện:** tên dạng `PreToolUse` (chỉ chữ cái, bắt đầu bằng chữ hoa, 3 đến 41 ký tự). Console không kiểm sự kiện có tồn tại hay không.
- **Matcher:** tối đa 200 ký tự; **lệnh:** bắt buộc, tối đa 2000 ký tự; cả hai trên một dòng và không có ký tự điều khiển hay ký tự vô hình. **Timeout:** số nguyên từ 1 đến 3600 giây.
- Console không kiểm lệnh có chạy được hay có an toàn không.
- Các giới hạn trên chỉ áp khi thêm. Quy tắc và hook có sẵn trong tệp (sửa tay, hoặc do người khác commit) mà không qua được các kiểm tra này vẫn hiện và vẫn gỡ được; mục chứa ký tự điều khiển hay ký tự vô hình mang nhãn "Có ký tự ẩn". Hook không phải kiểu lệnh hiện dạng JSON rút gọn, giá trị của khoá `headers` và `env` không được gửi ra trình duyệt.
- Tệp settings sai dạng (không phải JSON thuần, `permissions` hoặc `hooks` không phải đối tượng, danh sách không phải mảng) thì console báo lỗi và không ghi đè; sửa bằng trình soạn thảo. Phần tử sai dạng trong tệp được bỏ qua khi hiện. Tệp bị khoá, hay liên kết tượng trưng, hay `.claude/` trỏ ra ngoài dự án cũng bị từ chối như màn Plugin. Kiểu thụt dòng, xuống dòng và BOM của tệp được giữ.

### Console không làm

- Không commit và không chạy lệnh nào: hook do Claude Code chạy khi người dùng mở dự án. Xem thay đổi ở màn Phiên bản, commit bằng nút Commit hoặc git.
- Không sửa `defaultMode`, `additionalDirectories` và không ghi gì vào `~/.claude/settings.json`.
- Không đụng các khoá settings khác ngoài `permissions` và `hooks`.
- Chỉ hỗ trợ Claude Code; công cụ khác không có màn này.

### API

Mọi yêu cầu ghi cần `Origin` của chính trang và `root` là gốc dự án đang mở; `scope` là `project` hoặc `local`.

- `GET /api/guardrails`: quy tắc, hook, chế độ quyền, phần mức người dùng và số mục rủi ro.
- `POST` và `DELETE /api/guardrails/permission` với `{ "root": "<gốc dự án>", "scope": "local", "list": "deny", "rule": "Bash(rm:*)" }`.
- `POST /api/guardrails/hook` với `{ "root": "<gốc dự án>", "scope": "local", "event": "PreToolUse", "matcher": "Bash", "command": "node check.js", "timeout": 10 }`; `matcher` và `timeout` không bắt buộc.
- `DELETE /api/guardrails/hook` với `{ "root": "<gốc dự án>", "scope": "local", "event": "PreToolUse", "matcher": "Bash", "hash": "<mã 16 ký tự lấy từ GET>" }`.

## Quy tắc sử dụng tài liệu

Tài liệu nằm trong `docs/` chỉ có ích khi công cụ biết lúc nào phải đọc. Vì vậy khi thêm tài liệu từ console, console ghi luôn một dòng quy tắc vào `CLAUDE.md`:

- Nút **Tài liệu mới** ở màn Tài liệu tạo một tệp markdown trong `docs/`. Tên tệp gồm chữ không dấu, số, gạch nối, gạch dưới, kết thúc bằng `.md`, sâu nhiều nhất bốn cấp (ví dụ `api/AUTH.md`); thư mục con chưa có được tạo cùng lúc. Ô **Khi nào dùng tài liệu này** là câu quy tắc, dài nhiều nhất 300 ký tự; bỏ trống thì chỉ tạo tài liệu.
- Hộp **Bộ tài liệu SDLC** có ô chọn **Ghi quy tắc sử dụng từng tài liệu vào CLAUDE.md**, ghi câu quy tắc mặc định của mỗi tài liệu vừa tạo (khai ở trường `rule` trong `scaffold.js`).

Mỗi tài liệu là một dòng trong mục `## Tài liệu của dự án` (hoặc `## Project documents`):

```markdown
## Tài liệu của dự án
Tài liệu của dự án nằm trong `docs/`. Việc khớp một dòng dưới đây thì đọc tài liệu tương ứng trước khi làm, và sửa tài liệu trong cùng thay đổi nếu nội dung của nó không còn đúng.

- `docs/api/AUTH.md`: Trước khi thêm hoặc đổi điểm vào của API.
```

- `CLAUDE.md` chưa có thì được tạo; chưa có mục thì mục được thêm vào cuối tệp; đã có mục thì dòng mới nối vào cuối mục. Console không sửa hay xoá dòng đã có, và tài liệu đã có dòng trong mục thì không ghi thêm.
- `CLAUDE.md` bị khoá, không nằm trong `ruleFiles`, hoặc lẫn hai kiểu xuống dòng thì tài liệu vẫn được tạo, quy tắc không được ghi và console báo lý do.
- Console không gỡ dòng quy tắc khi tài liệu bị xoá hay đổi tên; sửa mục này ở màn Quy tắc.

## Bộ tài liệu SDLC

Nút **Bộ tài liệu SDLC** ở màn Tài liệu chép bảy tài liệu mẫu vào `docs/` của dự án đang mở, để dự án mới có sẵn khung cho từng giai đoạn:

| Tệp | Nội dung |
| --- | --- |
| `docs/SDLC.md` | Quy trình phát triển: các giai đoạn, ai quyết ở mỗi bước, bốn bước làm một thay đổi (khảo sát, lập kế hoạch, thực hiện, kiểm và ghi lại). Dẫn tới sáu tệp còn lại |
| `docs/BRD.md` | Yêu cầu nghiệp vụ: vấn đề, mục tiêu, người dùng, phạm vi, rủi ro |
| `docs/FSD.md` | Đặc tả chức năng: luồng chính, trường hợp biên, tiêu chí nghiệm thu |
| `docs/ARCHITECTURE.md` | Kiến trúc: thành phần, công nghệ, bảo mật, quyết định khó đảo ngược |
| `docs/TEST_PLAN.md` | Kế hoạch kiểm thử: các lớp kiểm thử, ma trận nghiệm thu, điều kiện phát hành |
| `docs/RELEASE.md` | Quy trình phát hành: số bản, ghi chú thay đổi, các bước chốt bản, quay lại bản cũ |
| `docs/RUNBOOK.md` | Sổ tay vận hành: nơi chạy, việc thường ngày, xử lý sự cố |

- Hộp cho chọn ngôn ngữ của tài liệu (Tiếng Việt hoặc English) và chọn từng tệp. Tệp đã có hoặc đang khoá không chọn được và không bao giờ bị đè.
- Tên dự án và ngày tạo được điền sẵn vào tài liệu; phần còn lại là bảng và mục trống để nhóm điền.
- Tệp tạo ra chưa được commit, và sửa tiếp được ngay ở màn Sửa như mọi tài liệu khác.
- Đây là bộ mẫu do Agent Console soạn, không phải tài liệu chính thức của Anthropic hay nhà cung cấp nào. Bốn bước làm một thay đổi dựa theo cách làm việc mà hướng dẫn của Claude Code khuyến nghị.
- Bản tiếng Anh ghi nhóm thay đổi là Added, Changed, Fixed, Removed; màn Phiên bản của console tính số bản kế tiếp theo nhóm tiếng Việt `Thêm`.
- Bộ mẫu nằm ở `templates/sdlc/<vi|en>/`; danh sách tệp khai ở `scaffold.js`.

## Bản phát hành

Màn Phiên bản gom ghi chú thay đổi thành từng bản:

- **Chưa chốt bản**: mọi tệp trong `changes/unreleased/`, gộp theo nhóm (`### Tóm tắt`, `Summary`, `Thêm`, `Đổi`, `Sửa`, `Xoá`, `Giới hạn`; nhóm khác xếp sau). Mỗi dòng dẫn về ghi chú nguồn. Ghi chú chưa viết mục nào thì không tính.
- **Đã chốt**: mỗi mục `## [x.y.z] - YYYY-MM-DD` trong `CHANGES.md` ở gốc dự án, và mỗi thư mục con khác của `changes/` (tên thư mục là số bản, ví dụ `changes/v1.2.0/`). Bản mới xếp trước.
- Mục `## Chưa chốt` (hoặc `## [Unreleased]`) của `CHANGES.md` được gộp vào phần chưa chốt, đứng trước các ghi chú rời.
- **Bản kế tiếp dự kiến**: tính từ bản mới nhất; ghi chú chưa chốt có nhóm Thêm thì tăng số giữa, không thì tăng số cuối. Console chỉ gợi ý, không tự chốt bản, không sửa `CHANGES.md`.

## Commit

Nút **Commit** ở khung Git góc trái, ở thẻ Thay đổi cục bộ và ở màn Thay đổi cục bộ mở hộp commit cho dự án đang mở:

- Hộp liệt kê mọi tệp có thay đổi theo `git status`, không riêng tệp `.md` hay tệp sửa từ console, và chọn sẵn tất cả. Bỏ chọn tệp nào thì tệp đó ở lại ngoài commit, kể cả khi đã `git add` từ trước.
- Commit vào nhánh đang đứng, với tên và email trong cấu hình git của máy. Hook commit của dự án vẫn chạy; commit hỏng thì hộp hiện thông báo của git.
- Console **không push**, không đổi nhánh, không amend. Commit vừa tạo mang nhãn "Chưa push" ở Lịch sử git cho tới khi push bằng git.
- Thay đổi chưa lưu ở màn Sửa không vào commit; lưu trước rồi commit.

## Quy ước khi ghi

- Console ghi thẳng vào tệp trên đĩa và **không tự commit**. Commit bằng nút Commit (xem [Commit](#commit)) hoặc bằng git; push bằng git. Khung Git ở góc trái liệt kê tệp chưa commit.
- Tệp bị khoá và nhãn tình trạng của tài liệu khai trong tệp cấu hình; muốn mở khoá một tệp thì sửa tệp cấu hình rồi chạy lại console.
- Lưu bị từ chối nếu nội dung tệp trên đĩa đã khác lúc mở (so bằng băm nội dung), vì nhiều phiên cùng sửa một thư mục. Tải lại rồi sửa tiếp.
- Tệp agent phải có frontmatter với `name` trùng tên tệp, `description` và `model`.
- Tệp `SKILL.md` phải có frontmatter với `description`; `name` nếu ghi thì phải trùng tên thư mục skill.
- Giữ nguyên kiểu xuống dòng (LF hoặc CRLF) và BOM của tệp gốc. Tệp lẫn cả hai kiểu xuống dòng thì console không lưu.
- Tạo mới chỉ cho agent (một tệp nằm ngay trong thư mục agent của một công cụ, đúng đuôi của công cụ đó, ví dụ `.claude/agents/<tên>.md` hay `.github/agents/<tên>.agent.md`; thư mục được tạo nếu chưa có), skill (`<thư mục skill của công cụ>/<tên>/SKILL.md` và tệp phụ `.md` nằm ngay trong thư mục của một skill đã có), memory và ghi chú thay đổi (`changes/unreleased/YYYY-MM-DD-<phiên>-<việc>.md`); tên chỉ gồm chữ thường không dấu, số và gạch nối.
- Nút **Thiết lập agent** là chỗ duy nhất console tạo `CLAUDE.md` (khi dự án chưa có) và nối thêm mục `Giao việc cho agent` vào cuối tệp đó; không bao giờ đè mục đã có.
- Không xoá hay đổi tên tệp từ console; làm bằng git.

## Tham số dòng lệnh

Dùng được cho cả `node server.js` lẫn bản đóng gói.

| Tham số | Ý nghĩa |
| --- | --- |
| `--root <đường dẫn>` | Thư mục dự án cần quản lý |
| `--config <tệp>` | Tệp cấu hình khác thay cho `console.config.json` cạnh `server.js` |
| `--port <số>` | Đổi cổng |
| `--memory <đường dẫn>` | Đổi thư mục memory của dự án mở lúc khởi động |
| `--projects <tệp>` | Tệp lưu danh sách dự án đã nhập; mặc định `~/.agent-console/projects.json` |
| `--market <thư mục>` | Nơi lưu bản tải của chợ skill và chợ plugin (thư mục con `plugins/`); mặc định thư mục `market/` cạnh tệp danh sách dự án |
| `--claude-dir <thư mục>` | Thư mục của Claude Code, chỉ đọc, để biết plugin nào đã cài trên máy; mặc định `~/.claude` |
| `--open`, `--no-open` | Mở (hoặc không mở) trình duyệt sau khi khởi động. Chạy bằng `node server.js` thì mặc định không mở; bản đóng gói mặc định mở |

## Cấu hình

Mọi khoá đều không bắt buộc.

| Khoá | Ý nghĩa |
| --- | --- |
| `root` | Thư mục dự án, tính từ thư mục chứa tệp cấu hình. `--root` thắng; không có cả hai thì lấy thư mục đang đứng |
| `projectName` | Tên hiện trên giao diện; mặc định là tên thư mục dự án |
| `port` | Cổng mặc định |
| `ruleFiles` | Tệp quy tắc ở vị trí cố định, tính từ gốc dự án; mặc định là tệp quy tắc của mọi công cụ được hỗ trợ (`CLAUDE.md`, `AGENTS.md`, `AGENTS.override.md`, `GEMINI.md`, `.github/copilot-instructions.md`) cùng `README.md`. Khai khoá này thì danh sách của bạn thay hẳn mặc định |
| `locks` | Tệp chỉ xem: `{ "match": "<glob>", "reason": "<lý do>" }` |
| `docStatus`, `statusLabels` | Gắn nhãn tình trạng cho tài liệu: `{ "match": "<glob>", "status": "<mã>" }` và bảng mã → chữ hiển thị |
| `docsNote` | Câu giới thiệu ở trang Tài liệu |
| `overviewSections` | Mục ở trang Tổng quan: lấy gạch đầu dòng dưới một tiêu đề `## ...` của một tệp trong `ruleFiles` (`file`, `heading`, `title`, `note`, `empty`) |
| `updateCheck` | `false` để console không hỏi kho phát hành xem có bản mới. Chỉ đọc từ cấu hình dùng lúc khởi động, không đọc từ `console.config.json` của dự án được nhập |
| `agentTemplate` | Thân tệp khi tạo agent mới mà không chọn mẫu gợi ý; `{name}` và `{project}` được thay |

## Ngôn ngữ

Ô chọn ở cuối cột trái đổi giao diện giữa Tiếng Việt và English. Lựa chọn được nhớ trong trình duyệt; lần đầu mở, console theo ngôn ngữ của trình duyệt.

- Tiếng Việt là ngôn ngữ gốc: chuỗi giao diện viết thẳng trong `public/app.js` qua hàm `t('...')`, và chính chuỗi đó là khoá tra. Bản dịch tiếng Anh nằm ở `public/i18n-en.js`; test báo lỗi khi một chuỗi chưa có bản dịch.
- Chưa dịch: thông báo lỗi do máy chủ trả về, nội dung mẫu agent (mô tả và thân tệp), và các nhãn khai trong cấu hình (`statusLabels`, `docsNote`, `overviewSections`, lý do khoá).

## Cập nhật console

- Console hỏi kho phát hành (một yêu cầu GET tới API công khai của GitHub, không kèm thông tin nào về máy hay dự án) khi mở trang, nhiều nhất 6 giờ một lần. Có bản mới hơn thì số bản ở cuối cột trái mang nhãn "Có bản x.y.z". Ở bản đóng gói, nhấn vào đó mở thẳng trang tải của bản mới; chạy từ mã nguồn thì màn **Phiên bản Agent Console** hiện nút **Tải bản mới**.
- Console không tự thay tệp của chính nó. Người dùng tải tệp mới về và chép đè tệp cũ; danh sách dự án và bản tải của chợ nằm ở `~/.agent-console/` nên được giữ.
- Tắt việc hỏi bản mới bằng `"updateCheck": false` trong tệp cấu hình dùng lúc khởi động.
