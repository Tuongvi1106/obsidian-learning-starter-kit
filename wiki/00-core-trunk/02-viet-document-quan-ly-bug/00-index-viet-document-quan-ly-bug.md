---
title: Bảng Danh mục Module 02 — Kỹ năng Viết Document & Quản lý Lỗi Chuẩn Doanh nghiệp
type: index
track: core-trunk-hoc-phan-2
level: practical
status: in-progress
confidence: high
domain: QA & Quality Engineering
created: 2026-11-25
updated: 2026-11-25
---

# 📋 Bảng Danh mục Module 02 — Viết Document & Quản lý Lỗi Chuẩn Doanh nghiệp

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ **📋 00-index-viet-document-quan-ly-bug**  
> **Lộ trình:** [`docs/roadmap.md`](../../../docs/roadmap.md)  
> **Trần độ sâu:** `🌱 Tư duy Kiểm thử` + `💡 Thực hành Vận dụng & Tránh lỗi`

---

## 🧭 Lộ trình Kiến thức của Học phần (Curriculum Scope)

- [ ] **2.1 Phân tích Tài liệu Yêu cầu:** Đọc hiểu SRS, User Story, Acceptance Criteria (AC); kỹ thuật đặt câu hỏi làm rõ (Clarification Questions) cho BA/PO.
- [ ] **2.2 Ma trận RTM (Requirement Traceability Matrix):** Thiết lập quan hệ 2 chiều giữa User Story, Test Case và Defect để đảm bảo 100% test coverage.
- [ ] **2.3 Thiết kế Test Scenario:** Bao quát toàn bộ luồng chính (Happy Path), luồng phụ (Alternative Path) và luồng ngoại lệ (Exception Path).
- [ ] **2.4 Viết Test Case Chi tiết Chuẩn Doanh nghiệp:** Tiêu chuẩn các trường thông tin (Test ID, Description, Pre-conditions, Test Data, Steps, Expected Results); phân bổ Positive, Negative và Edge cases.
- [ ] **2.5 Xây dựng Test Plan Thực chiến:** Entry Criteria (khi nào bắt đầu test), Exit Criteria (khi nào dừng test), Scope in/out, đánh giá rủi ro và ước lượng nỗ lực (Estimation).
- [ ] **2.6 Vòng đời Lỗi (Bug Life Cycle):** Trạng thái lỗi từ New, Assigned, Open, Fixed, Retest, Verified, Closed, Reopened, Deferred, Rejected.
- [ ] **2.7 Nghệ thuật Viết Bug Report trên Jira:** Tiêu đề súc tích, các bước tái hiện (Steps to Reproduce), kết quả thực tế vs mong muốn, screenshot/video, logs đính kèm, phân loại Severity vs Priority.
- [ ] **2.8 Test Summary Report & Đóng gói Kiểm thử:** Báo cáo tổng kết chất lượng, tỷ lệ Pass/Fail, thống kê lỗi tồn đọng trước khi Go-live.

---

## 📚 Bảng 1: Danh mục Bài học Cốt lõi (`concept-*` & `compare-*`)

| STT | Bài viết | Phân loại | Tầng độ sâu | Tóm tắt nội dung | Trạng thái |
|:---:|---|:---:|:---:|---|:---:|
| 1 | `concept-phan-tich-yeu-cau-va-rtm` | `concept` | `🌱 Foundation` | Kỹ năng đọc hiểu User Story/AC và lập ma trận truy xuất RTM | *Chờ ingest* |
| 2 | `concept-thiet-ke-test-case-chuan-doanh-nghiep` | `concept` | `💡 Practical` | Format viết test case chuyên nghiệp bao phủ positive/negative/edge | *Chờ ingest* |
| 3 | `concept-test-plan-entry-exit-criteria` | `concept` | `💡 Practical` | Cấu trúc Test Plan thực tế, tiêu chí bắt đầu & kết thúc kiểm thử | *Chờ ingest* |
| 4 | `concept-vong-doi-loi-va-bug-report-jira` | `concept` | `💡 Practical` | Bug Life Cycle và cách viết Bug Report chuẩn trên Jira bắt bug chính xác | *Chờ ingest* |
| 5 | `compare-severity-vs-priority` | `comparison` | `💡 Practical` | Phân biệt mức độ nghiêm trọng (Severity) và độ ưu tiên sửa lỗi (Priority) | *Chờ ingest* |

---

## 🎒 Bảng 2: Danh mục Chủ đề Chuyên sâu Vượt trần (`backlog-*`)

| STT | Chủ đề Chuyên sâu | Track Đích | Tầng Độ Sâu | Lý do Hoãn & Ghi chú |
|:---:|---|:---:|:---:|---|
| 1 | `backlog-automated-test-management-jira-xray-zephyr` | **Track 4** | `👑 Expert` | Quản lý quy trình kiểm thử đồng bộ với CI/CD qua plugin Jira Xray/Zephyr |

---

## 📂 Bảng 3: Hồ sơ Tài liệu Nguồn (`source-*`)

| STT | Mã Nguồn | Tên Tài liệu | Nguồn Gốc | Ngày Đưa Vào |
|:---:|---|---|---|:---:|
| 1 | `source-jira-agile-testing-guide` | Atlassian Jira & Agile Testing Best Practices | Atlassian Guide | 2026-11-25 |
| 2 | `source-ieee-829-test-documentation` | IEEE 829 Standard for Software and System Test Documentation | IEEE Standard | 2026-11-25 |
