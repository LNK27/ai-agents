# D:\ai-agents — Workspace Agent Instructions

Workspace tổng cho hệ sinh thái **Second Brain v2 (Lightweight Harness)** cục bộ trên Windows của Nam Khánh (`ObsidianVault` + Antigravity Built-in Browser + `agent-desktop` CLI).

> **Lịch sử kiến trúc**: `OpenAgentd` v1 và `browser-harness` đã được gỡ bỏ sau khi chắt lọc 6 mẫu thiết kế cốt lõi vào `ObsidianVault/50-decisions/ADR-002-distilled-openagentd-patterns.md` (xem thêm `ADR-001-second-brain-architecture.md`).

## 1. Điểm bắt đầu bắt buộc (Continuity Packet)
- Đọc `ObsidianVault/MAP_OF_CONTENT.md` và các ADR trong `ObsidianVault/50-decisions/` (`ADR-001`, `ADR-002`) trước khi thay đổi kiến trúc Second Brain.

## 2. Quy tắc công cụ đặc thù của Workspace này
- **Trình duyệt & Desktop**: Dùng Antigravity Built-in Browser cho web app và `agent-desktop` CLI (skill toàn cục) cho ứng dụng Windows desktop.
- **JavaScript / TypeScript**: Dùng `pnpm` theo Global Rules (hoặc Node.js ESM zero-dependency cho CLI gọn nhẹ như `vault-gatekeeper.mjs`).
- **Windows PowerShell 5.1**: Không dùng `&&`, `||`, `grep`, `head`, `tail`. Dùng `Select-String`, `Select-Object`, `git --no-pager`.

## 3. Quy tắc bảo vệ `ObsidianVault/` (`D:\ai-agents\ObsidianVault`)
- **Single Writer & Gatekeeper**: Mọi ghi chú mới từ Agent phải chạy qua `vault-gatekeeper.mjs` trong skill `obsidian-brain` (atomic write, slug an toàn Windows, cập nhật `_index.md` bảo toàn footer `[[MAP_OF_CONTENT|...]]`).
- **Propose-First Drafting**: Mọi đề xuất kiến thức/quy tắc/kỹ năng mới đi qua `00-inbox/proposal-<kind>-<slug>.md` với `status: proposed` để người dùng duyệt trước khi chuẩn hóa.
- **KHÔNG đặt file `.md` thiếu YAML Frontmatter** (như `README.md` hay `AGENTS.md`) vào bên trong `ObsidianVault/`.
- Giữ nguyên đúng **7 thư mục gốc** (xem `ObsidianVault/MAP_OF_CONTENT.md`):
  `00-inbox/`, `10-sources/`, `20-topics/`, `30-projects/`, `40-people/`, `50-decisions/`, `90-archive/`.
- Mọi ghi chú mới phải có đủ YAML Frontmatter (`id`, `title`, `type`, `status`, `tags`, `created_at`, `updated_at`, `writer`), dùng WikiLinks `[[...]]`, và viết theo phong cách tự nhiên.
- **Không commit các file nhạy cảm / tạm thời**: `.env`, API keys.
