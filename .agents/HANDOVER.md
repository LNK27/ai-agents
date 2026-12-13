---
schema_version: 1
project: ai-agents
updated_at: 2026-12-14T01:20:00+07:00
updated_by: antigravity
status: ready_for_next
git:
  branch: main
  head_commit: 5047379
  working_tree: clean
  touched_files:
    - .agents/HANDOVER.md
  dirty_files_sha256: {}
refs:
  project_doc: AGENTS.md
  decisions_doc: ObsidianVault/50-decisions/ADR-002-distilled-openagentd-patterns.md
---

## 1. Mục tiêu hiện tại (Current Focus)
- Hoàn tất chuyển đổi hệ sinh thái Second Brain tại `D:\ai-agents` sang kiến trúc **Lightweight Harness v2** (gỡ `OpenAgentd` + `browser-harness`, chưng cất tinh hoa sang `ADR-002` + `vault-gatekeeper.mjs` trong skill `obsidian-brain`, cài `agent-desktop@1.4.1` thay `windows-mcp`, dọn dẹp các dự án tồn đọng trên ổ `D:\` và chốt mốc commit sạch).

## 2. Trạng thái thực tế & Thay đổi đã kiểm chứng (Verified State)
- **Đã xong & đã kiểm chứng**:
  - **Nâng cấp `agent-desktop@1.4.1`**: Cài toàn cục qua `pnpm add -g --allow-build=agent-desktop agent-desktop@1.4.1`, kiểm chứng `version` (`1.4.1`), `status` (`ok: true`), `list-windows` (`ok: true`, xác nhận bản vá PR #786 / Issue #562 hoạt động chuẩn), lưu Global Skill tại `C:\Users\Latitude 5421\.gemini\config\skills\agent-desktop\SKILL.md`, và gỡ `windows-mcp` khỏi `C:\Users\Latitude 5421\.gemini\config\mcp_config.json`.
  - **Kích hoạt 5 skill làm video cục bộ cho `D:\Ai-Video`**: Đã copy `video`, `social`, `motion-figure`, `blueprint-figure`, `isometric-explainer` sang `D:\Ai-Video\.agents\skills\` và `D:\Ai-Video\.claude\skills\` (giữ nguyên `notebooklm` và `claude-skills/`).
  - **Dọn dự án cũ (0 commit chưa push)**: Đã xóa `D:\tdtu-hub` (`428.85 MB`), `D:\OpenMAIC` (`3.02 GB`), `D:\github\Claude-Usage-Checker` (`0.81 MB`) và thư mục rỗng `D:\github`.
  - **Đóng sổ `D:\session-handover-lab`**: Đã backup handover cũ, commit `b8a6a3e` (`docs(handover): close session-handover-lab benchmark sandbox`), `git status` sạch và `node --test` pass `13/13`.
  - **Ổn định `D:\Antigravity UI`**: Thêm xoay vòng log 512 KB (`node-engine/config.mjs`), chống trùng log + reconnect cooldown 3s cho WebSocket (`node-engine/daemon.mjs`), chạy `git init -b main` (chưa tạo commit baseline), `node --test tests/engine.test.mjs` pass `28/28`, restart daemon `PID 19568` (`RUNNING`, `1/1 window themed`, `quotaStatus: "ok"`).
  - **Chưng cất & gỡ `OpenAgentd` + `browser-harness` (~2.33 GB)**:
    - Vét cả 2 file `openagentd.db` (0 ghi chú cá nhân sót) và xác nhận `0` commit chưa push trên cả 2 repo.
    - Viết `ObsidianVault/50-decisions/ADR-002-distilled-openagentd-patterns.md`, cập nhật `50-decisions/_index.md`, `MAP_OF_CONTENT.md`, dọn file smoke-test `00-inbox/smoke-live-20260819-053136.md`.
    - Cài `vault-gatekeeper.mjs` vào `C:\Users\Latitude 5421\.gemini\config\plugins\personal-workflow\skills\obsidian-brain\scripts\vault-gatekeeper.mjs` và nâng cấp `obsidian-brain/SKILL.md` (`5/5` unit tests pass, `audit "D:\ai-agents\ObsidianVault"` trả `ok: true` với 7 folders / 12 notes / 0 lỗi).
    - Gỡ sạch 2 submodule `OpenAgentd` & `browser-harness` (kèm `.gitmodules`), cập nhật `D:\ai-agents\AGENTS.md`, chạy lại `codegraph --no-color index "D:\ai-agents"` (`0.18 MB`, `[OK] Index is up to date`).
  - **Gom 5 file tối ưu Windows & Commit mốc `Second Brain v2`**:
    - Đã chuyển `CHAY_TOI_UU_MANG.bat`, `CHAY_TOI_UU_SSD_RAM.bat`, `backup_ax201.reg`, `optimize_network.ps1`, `optimize_ssd_ram.ps1` ra `D:\Windows-Tools`.
    - Bổ sung pattern chặn 5 file này vào `D:\ai-agents\.gitignore`.
    - Đã commit mốc kiến trúc `5047379` (`refactor(architecture): migrate Second Brain to Lightweight Harness v2`) tại local (chưa `git push`).
- **Đang ở local (chưa push)**:
  - Nhánh `main` của `D:\ai-agents` đang đi trước `origin/main` ở local (chưa `git push`). `D:\Antigravity UI` mới `git init` (chưa tạo commit baseline).

## 3. Quyết định & Giả định (Decisions & Assumptions)
- **USER CONFIRMED**:
  - Cài `agent-desktop@1.4.1` (CLI + Global Skill) thay thế `windows-mcp` để tiết kiệm ~85 MB RAM nền.
  - Kích hoạt 5 skill làm video cục bộ cho `D:\Ai-Video`, tạm gác các việc khác của `D:\Ai-Video` để tính sau.
  - Xóa hoàn toàn `D:\tdtu-hub`, `D:\OpenMAIC`, `D:\github\Claude-Usage-Checker`.
  - Commit đóng sổ sandbox `D:\session-handover-lab` (`b8a6a3e`).
  - Gia cố ổn định `D:\Antigravity UI` và bọc `git init`.
  - Duyệt `/learn` nâng cấp skill `obsidian-brain` kèm `vault-gatekeeper.mjs` (chuẩn 7 thư mục + Propose-First), viết `ADR-002`, và gỡ bỏ hoàn toàn cả `OpenAgentd` lẫn `browser-harness` (`ADR-001` phần D1/D2/D5/D10 được kế thừa/thay thế bởi `ADR-002`).
  - Gom 5 file tối ưu mạng/SSD Windows sang `D:\Windows-Tools`, thêm pattern chặn vào `.gitignore` và commit mốc `Second Brain v2 (Lightweight Harness)` cho `D:\ai-agents`.
- **AGENT ASSUMPTION**:
  - Không có giả định kỹ thuật chưa được duyệt trong các phần đã triển khai.
- **UNKNOWN**:
  - Không còn.

## 4. Lỗi chưa giải quyết & Ngõ cụt cấm lặp lại (Blockers & Failed Attempts)
- **Hook `[ECC Safety Gate]` chặn ghi trực tiếp vào `~/.gemini/config/config.json`**: Không thử sửa file này bằng tool; muốn tắt lịch cron `check-vercel-agent-desktop` hoặc tắt plugin thừa (`firebase`, `gcp-datacloud`, `superpowers`) phải thao tác trực tiếp trên UI (`sidecar://dashboard` / Plugins Manager).
- **Nhắc nhở bảo mật thủ công trên web**: Người dùng cần tự kiểm tra/rotate bộ key cũ từng lộ trong git history của `tdtu-hub` (Supabase + Telegram BotFather) và Google API key cũ của `browser-use` hồi tháng 8 nếu chưa đổi.

## 5. Việc ĐẦU TIÊN cần làm ở phiên tiếp theo (Immediate Next Action)
1. Chờ người dùng chốt có tạo commit baseline cho `D:\Antigravity UI` và xác nhận xóa vĩnh viễn 8 thư mục skill DOMYH (`4.36 MB`) trong `C:\Users\Latitude 5421\.claude\skills` (giữ nguyên Junction `session-handover`) + dọn dòng ép gọi MCP `hsa_*` trong `C:\Users\Latitude 5421\.claude\CLAUDE.md`.
2. Chạy `git push` cho `D:\ai-agents` khi người dùng yêu cầu.
