---
id: adr-002-distilled-openagentd-patterns
title: 'ADR 002: Chắt lọc 6 mẫu thiết kế cốt lõi từ OpenAgentd v1 và chuyển sang Lightweight Harness'
type: decision
status: approved
tags:
- decision
- adr
- architecture
- second-brain
- openagentd-sunset
created_at: '2026-12-13T17:45:00+07:00'
updated_at: '2026-12-13T17:45:00+07:00'
writer: antigravity
source_refs:
- OpenAgentd/app/services/vault_gatekeeper.py
- OpenAgentd/app/services/vault_ingest.py
- OpenAgentd/app/services/vault_search.py
- OpenAgentd/app/services/hermes_skill_drafting.py
- OpenAgentd/app/services/hermes_approval.py
- OpenAgentd/app/agent/permission.py
- OpenAgentd/.agent/memory/CONTEXT_SNAPSHOT.md
relations:
- '[[ADR-001-second-brain-architecture]]'
last_summarized_at: null
---

# ADR 002: Chắt lọc 6 mẫu thiết kế cốt lõi từ OpenAgentd v1 và chuyển sang Lightweight Harness

## Bối cảnh (Context)
Sau khi hoàn thành các chặng Wave A/B-min/C/D trên `OpenAgentd` v1 (xem [[ADR-001-second-brain-architecture]]), thực tế vận hành trên máy Dell Latitude 5421 (16GB RAM, Windows native) cho thấy:
- Toàn bộ kho tri thức thực tế nằm ở `ObsidianVault` (Markdown cục bộ), còn cơ sở dữ liệu SQLite của `OpenAgentd` chỉ chứa các phiên smoke-test, không có ghi chú cá nhân độc lập.
- Việc duy trì đồng thời backend Python (`uv` + FastAPI + SQLite + Alembic) và frontend Bun/Vite (`~1.85 GB` trên đĩa, tiêu tốn RAM nền) tạo ra gánh nặng bảo trì không cần thiết khi bản thân các công cụ Agentic IDE / CLI hiện tại đã đóng vai trò điều phối (orchestrator) trực tiếp tốt hơn.

Tuy nhiên, `OpenAgentd` v1 đã kiểm chứng thành công 6 mẫu kiến trúc (architectural patterns) rất có giá trị. Quyết định này ghi nhận việc **chắt lọc toàn bộ 6 mẫu thiết kế cốt lõi** sang hệ sinh thái gọn nhẹ (Lightweight Harness + CLI không phụ thuộc) trước khi gỡ bỏ `OpenAgentd`.

## 6 Mẫu Thiết kế Chắt lọc (Distilled Patterns)

### 1. Vault Gatekeeper (Cổng ghi đơn luồng & bảo vệ cấu trúc Vault)
*Nguồn: `vault_gatekeeper.py`, `vault_ingest.py`, `vault_search.py`*
- **Whitelist 7 thư mục gốc v7**: Chỉ chấp nhận ghi vào `00-inbox`, `10-sources`, `20-topics`, `30-projects`, `40-people`, `50-decisions`, `90-archive`. Cấm ghi trực tiếp vào `_index.md` và cấm path traversal (`..`, đường dẫn tuyệt đối).
- **An toàn tên file Windows**: Kiểm tra slug theo regex `^[A-Za-z0-9][A-Za-z0-9._-]*$` và chặn toàn bộ tên thiết bị dành riêng của Windows (`CON`, `PRN`, `AUX`, `NUL`, `COM1-9`, `LPT1-9`).
- **Ghi nguyên tử (Atomic Write)**: Luôn ghi ra file tạm trong cùng thư mục rồi `rename` đè lên đích để tránh hỏng file giữa chừng.
- **Chuẩn hóa Frontmatter & Bảo toàn Footer `_index.md`**: Mọi note đều có đủ các trường YAML v7 (`id`, `title`, `type`, `status`, `tags`, `created_at`, `updated_at`, `source_refs`, `relations`, `last_summarized_at`, `writer`). Khi cập nhật `_index.md`, chèn link mới phía trên khối footer `---` / `[[MAP_OF_CONTENT|...]]`.
- **Triển khai v2**: Đóng gói thành CLI Node.js ESM zero-dependency (`vault-gatekeeper.mjs`) hỗ trợ `audit`, `write`, `propose`, `search`.

### 2. Propose-First Drafting (Đề xuất trước, duyệt sau)
*Nguồn: `hermes_approval.py`, `hermes_skill_drafting.py`*
- Agent hoặc sidecar **không bao giờ tự ý ghi thẳng** vào khu vực tri thức bền vững hay kỹ năng hệ thống (`SKILL.md`, quy tắc cấu hình).
- Mọi đề xuất kiến thức, quy tắc hoặc kỹ năng mới đều được viết dưới dạng bản nháp có cấu trúc vào `00-inbox/proposal-<kind>-<slug>.md` với `status: proposed`, nêu rõ lý do (`rationale`) và nội dung dự kiến để người dùng duyệt trước khi nâng cấp lên trạng thái chính thức.

### 3. Blocking Permission Gate & Cô lập API Key
*Nguồn: `app/agent/permission.py`, `CONTEXT_SNAPSHOT.md`*
- **Last-match-wins Ruleset (`allow` / `deny` / `ask`)**: Cho phép các lệnh đọc/kiểm tra an toàn, chặn cứng (`deny`) các lệnh phá hủy hệ thống, và bắt buộc dừng hỏi (`ask`) với các lệnh thay đổi trạng thái hoặc chứa toán tử nối lệnh (`;`, `&&`, `||`, `|`, xuống dòng).
- **Cô lập khóa API**: Giữ khóa API của trình điều phối tách biệt hoàn toàn với `browser-harness` để tránh đụng trần hạn ngạch (rate limit) và cô lập bán kính ảnh hưởng khi cần xoay khóa (key rotation).

### 4. Windows Shell Hardening (Tối ưu và phòng thủ trên Windows PowerShell 5.1)
*Nguồn: `CONTEXT_SNAPSHOT.md`, kinh nghiệm sửa lỗi CI/runtime Windows*
- Vận hành native 100% trên Windows/PowerShell 5.1, không đưa WSL vào đường dẫn tới hạn.
- Tránh các lệnh Unix dễ treo pipe (`grep`, `head`, `tail`, `less`) và tránh toán tử `&&`/`||` không tương thích PowerShell 5.1.
- Dùng `cmd /c "rmdir /s /q ..."` khi dọn thư mục lồng sâu trên Windows; luôn dùng cờ không tương tác cho lệnh CLI.

### 5. Continuity Packet (Gói tiếp nối ngữ cảnh giữa các phiên)
*Nguồn: `.agent/memory/CONTEXT_SNAPSHOT.md`*
- Duy trì một tài liệu tiếp nối ngắn gọn, có tính thẩm quyền ở đầu file (nay chuẩn hóa qua `.agents/HANDOVER.md` và chuỗi `ADR`), ghi rõ những gì **đã hoàn thành (không làm lại)**, trạng thái thực tế đã kiểm chứng bằng công cụ, ranh giới phân biệt sự thật với giả thuyết, và danh sách việc kế tiếp cụ thể.

### 6. Sunsetting `OpenAgentd` v1 để chuyển sang Lightweight Harness
- Gỡ bỏ submodule `OpenAgentd` (~1.85 GB) và thư mục dữ liệu cục bộ rỗng `%USERPROFILE%\.local\share\openagentd`.
- Giữ nguyên hai tài sản cốt lõi có giá trị thực tế lâu dài: **`ObsidianVault`** (Single Source of Truth) và **`browser-harness`** (MCP trình duyệt Brave/Playwright).
- Thay thế tầng điều phối nặng bằng Agentic IDE / CLI harness + công cụ CLI không phụ thuộc (`vault-gatekeeper.mjs`), giảm tối đa chi phí bảo trì và tài nguyên máy.

## Hệ quả (Consequences)
- **Tích cực**: Giải phóng ~1.85 GB ổ cứng, loại bỏ hai tiến trình server chạy nền (FastAPI + Vite/Bun), giữ nguyên 100% kỷ luật kiến trúc của Second Brain.
- **Đánh đổi**: Không còn Web Cockpit UI riêng của `OpenAgentd`; mọi tương tác điều phối thực hiện trực tiếp qua Agentic IDE/CLI và Obsidian Desktop.

---
[[MAP_OF_CONTENT|Xem Bản Đồ Tri Thức (MAP_OF_CONTENT)]] | [[50-decisions/_index|Quay lại danh sách Quyết định]]
