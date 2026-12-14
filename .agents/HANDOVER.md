---
schema_version: 1
project: ai-agents
updated_at: 2026-12-14T13:00:00+07:00
updated_by: antigravity
status: ready_for_next
git:
  branch: main
  head_commit: c584d12
  working_tree: clean
  touched_files:
    - .agents/HANDOVER.md
  dirty_files_sha256: {}
refs:
  project_doc: AGENTS.md
  decisions_doc: ObsidianVault/50-decisions/ADR-002-distilled-openagentd-patterns.md
---

## 1. Mục tiêu hiện tại (Current Focus)
- Chốt hạ bộ Global Skills tư duy kiến trúc & sơ đồ xuất bản riêng cho Antigravity (`diagram-design`, `codebase-design`, `domain-modeling` — `0 MB` RAM chạy nền) trên nền hệ sinh thái **Second Brain v2 (Lightweight Harness)** tại `D:\ai-agents`, sẵn sàng đóng băng tầng meta-tooling để chuyển sang làm dự án thực tế.

## 2. Trạng thái thực tế & Thay đổi đã kiểm chứng (Verified State)
- **Đã xong & đã kiểm chứng (Phiên 03:04–03:39 14/12/2026)**:
  - **Cài gọn Global Skill `diagram-design` riêng cho Antigravity**: Trích xuất bản tinh gọn từ `cathrynlavery/diagram-design` vào `C:\Users\Latitude 5421\.gemini\config\skills\diagram-design\` (`179` files / `~3.0 MB`, loại bỏ biến thể gallery/CI `-dark`/`-full`/`-animated` và `index.html`, `0` broken links). Chạy `self_check.py` và `verify_geometry.py` trên `assets/example-architecture.html` đều đạt `exit code 0`.
  - **Cài chọn lọc & bản địa hóa `codebase-design` + `domain-modeling` qua `/swarm`**:
    - `C:\Users\Latitude 5421\.gemini\config\skills\codebase-design\`: Gồm `SKILL.md`, `DEEPENING.md`, `DESIGN-IT-TWICE.md` (bỏ `agents/openai.yaml`, bổ sung hướng dẫn dùng `invoke_subagent` trên Antigravity).
    - `C:\Users\Latitude 5421\.gemini\config\skills\domain-modeling\`: Gồm `SKILL.md`, `GLOSSARY-FORMAT.md`, `ADR-FORMAT.md` (bỏ `agents/openai.yaml`, đã vá bỏ chỉ dẫn xóa ADR cũ sang đánh dấu `superseded` và ưu tiên `.agents/DECISIONS.md` / `ObsidianVault/50-decisions/` trước khi fallback về `docs/adr/`).
    - Worker `verifier` nghiệm thu độc lập `22/22` checks pass (`0` lỗi); xác nhận `~/.claude/skills` và `~/.agents/skills` không bị chạm vào (chỉ có `session-handover`).
  - **Đối chiếu thực tế các hạng mục tồn đọng từ phiên 01:20**: Đã xác minh trên đĩa `D:\Antigravity UI` đã có commit baseline `b9204f0` (`working_tree` sạch), `C:\Users\Latitude 5421\.claude\skills` chỉ còn Junction `session-handover` (đã sạch 8 skill DOMYH), và `C:\Users\Latitude 5421\.claude\CLAUDE.md` không còn dòng `hsa_`.
- **Đã xong từ mốc trước (`Second Brain v2` — commits `5047379`, `c584d12`)**:
  - Cài `agent-desktop@1.4.1` thay `windows-mcp`; copy 5 skill video cục bộ cho `D:\Ai-Video`; xóa `D:\tdtu-hub`, `D:\OpenMAIC`, `D:\github`; đóng sổ `D:\session-handover-lab` (`b8a6a3e`); chưng cất `ADR-002` + `vault-gatekeeper.mjs` và gỡ `OpenAgentd` + `browser-harness`; gom 5 file tối ưu Windows sang `D:\Windows-Tools`.

## 3. Quyết định & Giả định (Decisions & Assumptions)
- **USER CONFIRMED**:
  - **Không cài `freellmapi` chạy nền**: Tránh nuôi thêm daemon Node + SQLite + UI đi ngược `ADR-002` và tránh làm gãy tính ổn định tool-call/cost-cap của `worker-delegation` (`dispatch-worker.mjs`); giữ luồng `Antigravity (plan/spec)` + `opencode (DeepSeek)`.
  - **Không cài nguyên gói `mattpocock/skills` (~25 skills) và chưa cài `Graphify`**: Tránh trùng lặp với `session-handover`, `/grill-me`, `rich-elicitation`, `codegraph` và tránh phình input token mỗi lượt chat.
  - **Chỉ cài riêng 3 Global Skills tĩnh cho Antigravity (`0 MB` RAM nền)**: `diagram-design` (vẽ HTML+SVG xuất bản; giữ Mermaid cho tài liệu sống trong Git), `codebase-design` (thiết kế Deep Modules & Seams), và `domain-modeling` (`GLOSSARY.md` + ADR bảo toàn lịch sử `superseded`).
  - Bảo toàn toàn bộ các quyết định `USER CONFIRMED` của mốc `Second Brain v2` (`ADR-002`, `vault-gatekeeper.mjs`, `agent-desktop@1.4.1`).
- **AGENT ASSUMPTION**:
  - Không có.
- **UNKNOWN**:
  - Không có.

## 4. Lỗi chưa giải quyết & Ngõ cụt cấm lặp lại (Blockers & Failed Attempts)
- **Hook `[ECC Safety Gate]` chặn ghi trực tiếp vào `~/.gemini/config/config.json`**: Không sửa file này bằng tool; muốn tắt các plugin thừa đang tốn input token (`chemistry`, `genomics`, `structural-biology`, `gcp-datacloud`, `firebase`, `superpowers`) hoặc kiểm tra lịch cron phải thao tác trực tiếp trên UI Antigravity (Plugins Manager / `sidecar://dashboard`).
- **Tiến trình MCP `harness-mcp-v2` chiếm `~321 MB` RAM nền**: Nếu không có nhu cầu dùng MCP `harness` thường xuyên, cân nhắc tắt trong cấu hình MCP để giải phóng RAM cho máy 16GB.
- **Nhắc nhở bảo mật thủ công trên web**: Người dùng cần tự kiểm tra/rotate bộ key cũ từng lộ trong git history của `tdtu-hub` (Supabase + Telegram BotFather) và Google API key cũ của `browser-use` hồi tháng 8 nếu chưa đổi.

## 5. Việc ĐẦU TIÊN cần làm ở phiên tiếp theo (Immediate Next Action)
1. Vào UI **Plugins Manager** của Antigravity tắt bớt các plugin chuyên ngành không dùng thường xuyên (`chemistry`, `genomics`, `structural-biology`, `gcp-datacloud`, `firebase`...) để cắt giảm "thuế mặt bằng" input token mỗi lượt gọi Carbon/Opus.
2. **Đóng băng việc cài thêm công cụ AI mới**: Mở trực tiếp workspace của một dự án thực tế / đồ án chuyên ngành Tự động hóa để áp dụng bộ khung hiện tại (`codegraph` + `codebase-design` + `domain-modeling` + `worker-delegation`).
