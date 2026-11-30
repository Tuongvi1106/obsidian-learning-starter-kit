---
title: Hub Giai đoạn 1 — Nền tảng Cốt lõi (Core Trunk)
type: hub
track: core-trunk
level: practical
status: in-progress
confidence: high
domain: QA & Quality Engineering
created: 2026-11-25
updated: 2026-11-25
---

# 🌱 Giai đoạn 1: Nền tảng Cốt lõi (Core Trunk Hub — Tầng 1)

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ **🌱 00-hub-core-trunk**  
> **Lộ trình:** [`docs/roadmap.md`](../../docs/roadmap.md) | **Hồ sơ chuẩn đầu ra:** [`docs/scope-benchmark.md`](../../docs/scope-benchmark.md)  
> **Trần độ sâu:** `🌱 Tư duy Kiểm thử` + `💡 Thực hành Vận dụng & Tránh lỗi` (Mọi kiến thức vượt trần được chuyển vào `🎒 Backlog` để giải quyết tại các Track chuyên sâu).

---

## 🎯 Mục tiêu Giai đoạn

Trang bị đầy đủ **80% khối lượng kiến thức và kỹ năng thực tế** cần thiết để một QA Fresher tự tin đảm nhiệm công việc kiểm thử phần mềm tại doanh nghiệp:
1. Nắm chắc tư duy kiểm thử chuẩn quốc tế ISTQB CTFL và các kỹ thuật thiết kế Test Case Black-box.
2. Viết tài liệu kiểm thử chuẩn doanh nghiệp (Test Plan, Test Scenario, Test Case) và quản lý lỗi trên Jira.
3. Sử dụng thành thạo SQL để truy vấn và kiểm tra tính toàn vẹn của dữ liệu Backend.
4. Kiểm thử API thực chiến với Postman và viết script assertions tự động.
5. Xây dựng tư duy lập trình, bắt locator bền vững và hiểu kiến trúc Page Object Model (POM) làm tiền đề cho Automation Testing.

---

## 📋 Danh mục 5 Học phần Nền tảng (Tầng 2)

```mermaid
flowchart LR
    M1["[[00-index-nen-tang-kiem-thu|Module 01: Nền tảng Kiểm thử & STLC (ISTQB)]]"]
    M2["[[00-index-viet-document-quan-ly-bug|Module 02: Viết Document & Quản lý Lỗi]]"]
    M3["[[00-index-sql-database-testing|Module 03: SQL & Database Testing]]"]
    M4["[[00-index-api-testing-postman|Module 04: API Testing với Postman]]"]
    M5["[[00-index-tu-duy-lap-trinh-automation|Module 05: Tư duy Lập trình & Nền tảng Automation]]"]

    M1 --> M2 --> M3 --> M4 --> M5
```

### 1. [[00-index-nen-tang-kiem-thu|Module 01: Nền tảng Kiểm thử Phần mềm & STLC/SDLC (Chuẩn ISTQB CTFL)]]
- **Vị trí lưu trữ:** `wiki/00-core-trunk/01-nen-tang-kiem-thu/`
- **Nội dung:** Bản chất lỗi (Error/Defect/Failure), 7 nguyên lý kiểm thử, các cấp độ test (Unit/Integration/System/UAT), kỹ thuật Phân vùng tương đương, Phân tích giá trị biên, Bảng quyết định, Chuyển đổi trạng thái.
- **Tiến độ:** Đã hoàn thành 5 bài học nền tảng (`concept-*`, `compare-*`), 1 Backlog (`backlog-*`) và 3 hồ sơ nguồn (`source-*`). Đạt độ phủ 1.1, 1.2, 1.4, 1.5.

### 2. [[00-index-viet-document-quan-ly-bug|Module 02: Kỹ năng Viết Document & Quy trình Quản lý Lỗi Chuẩn Doanh nghiệp]]
- **Vị trí lưu trữ:** `wiki/00-core-trunk/02-viet-document-quan-ly-bug/`
- **Nội dung:** Đọc hiểu SRS/User Story, ma trận RTM, thiết kế Test Case chuẩn format, Test Plan, Bug Life Cycle, viết Bug Report chuyên nghiệp trên Jira.

### 3. [[00-index-sql-database-testing|Module 03: SQL & Kiểm thử Dữ liệu Backend (Database Testing)]]
- **Vị trí lưu trữ:** `wiki/00-core-trunk/03-sql-database-testing/`
- **Nội dung:** Cú pháp SQL căn bản đến nâng cao (`SELECT`, `WHERE`, `JOIN` đa bảng, `GROUP BY`), kỹ thuật Data Setup và kiểm tra tính toàn vẹn (Data Integrity).

### 4. [[00-index-api-testing-postman|Module 04: Kiểm thử API Thực chiến với Postman (Manual & Tự động hóa nhẹ)]]
- **Vị trí lưu trữ:** `wiki/00-core-trunk/04-api-testing-postman/`
- **Nội dung:** Kiến trúc RESTful, HTTP request/response, Status codes, Authentication (Bearer Token, OAuth), Postman Collections, biến môi trường, viết script assertion JS và Newman CLI.

### 5. [[00-index-tu-duy-lap-trinh-automation|Module 05: Tư duy Lập trình & Nền tảng Automation Testing (Bao quát 2 Hệ sinh thái)]]
- **Vị trí lưu trữ:** `wiki/00-core-trunk/05-tu-duy-lap-trinh-automation/`
- **Nội dung:** Tư duy OOP cho Tester, cấu trúc Web/DOM, chiến lược CSS Selector & XPath nâng cao chống gãy, cơ chế chờ (Waits), kiến trúc Page Object Model (POM).
