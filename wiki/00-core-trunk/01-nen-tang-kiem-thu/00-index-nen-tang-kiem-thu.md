---
title: Bảng Danh mục Module 01 — Nền tảng Kiểm thử Phần mềm & STLC (ISTQB CTFL)
type: index
track: core-trunk-hoc-phan-1
level: practical
status: in-progress
confidence: high
domain: QA & Quality Engineering
created: 2026-11-25
updated: 2026-11-27
---

# 📋 Bảng Danh mục Module 01 — Nền tảng Kiểm thử Phần mềm & STLC (ISTQB CTFL)

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ **📋 00-index-nen-tang-kiem-thu**  
> **Lộ trình:** [`docs/roadmap.md`](../../../docs/roadmap.md)  
> **Trần độ sâu:** `🌱 Tư duy Kiểm thử` + `💡 Thực hành Vận dụng & Tránh lỗi`

---

## 🧭 Lộ trình Kiến thức của Học phần (Curriculum Scope)

- [x] **1.1 Bản chất Kiểm thử:** Khái niệm, vai trò; phân biệt *Error (Sai sót)*, *Defect/Bug (Khuyết tật/Lỗi)* và *Failure (Sự cố vận hành)* — [[concept-ban-chat-kiem-thu-va-7-nguyen-ly]], [[concept-error-defect-failure]].
- [x] **1.2 Bảy Nguyên lý Kiểm thử Vàng (7 Testing Principles):** Kiểm thử chứng minh sự hiện diện của lỗi, kiểm thử cạn kiệt là bất khả thi, kiểm thử sớm, cụm lỗi 80/20, nghịch lý thuốc trừ sâu... — [[concept-ban-chat-kiem-thu-va-7-nguyen-ly]].
- [ ] **1.3 Vòng đời STLC & Mô hình SDLC:** Waterfall, V-Model, Agile/Scrum; các pha trong STLC từ phân tích yêu cầu đến đóng gói kiểm thử.
- [x] **1.4 Cấp độ Kiểm thử (Levels of Testing):** Unit Test, Integration Test, System Test, Acceptance Test (UAT); Tháp kiểm thử (*Test Pyramid*) — [[concept-testing-levels-va-test-pyramid]].
- [x] **1.5 Phương pháp & Loại hình Kiểm thử:** Kiểm thử Tĩnh vs Động ([[compare-static-vs-dynamic-testing]]), Verification vs Validation ([[compare-verification-vs-validation]]).
- [ ] **1.6 Kỹ thuật Black-box Test Design Cốt lõi:** Phân vùng tương đương (Equivalence Partitioning) & Phân tích giá trị biên (Boundary Value Analysis 2-value/3-value).
- [ ] **1.7 Kỹ thuật Black-box Nâng cao:** Bảng quyết định (Decision Table Testing) & Chuyển đổi trạng thái (State Transition Testing).
- [ ] **1.8 Kỹ thuật Kiểm thử Theo Kinh nghiệm:** Error Guessing, Checklist-based, Exploratory Testing (Session-based test management).

---

## 📚 Bảng 1: Danh mục Bài học Cốt lõi (`concept-*` & `compare-*`)

| STT | Bài viết | Phân loại | Tầng độ sâu | Tóm tắt nội dung | Trạng thái |
|:---:|---|:---:|:---:|---|:---:|
| 1 | [[concept-ban-chat-kiem-thu-va-7-nguyen-ly]] | `concept` | `🌱 Foundation` | Khái niệm, vai trò cung cấp thông tin rủi ro và 7 nguyên lý kiểm thử vàng ISTQB | ✅ Hoàn thành |
| 2 | [[concept-error-defect-failure]] | `concept` | `🌱 Foundation` | Chuỗi nhân quả Error (con người) ➔ Defect (trong code) ➔ Failure (sự cố runtime) | ✅ Hoàn thành |
| 3 | [[compare-static-vs-dynamic-testing]] | `comparison` | `💡 Practical` | So sánh rà soát tài liệu/code (tĩnh) vs chạy phần mềm thực tế (động) | ✅ Hoàn thành |
| 4 | [[compare-verification-vs-validation]] | `comparison` | `💡 Practical` | Làm đúng quy cách kỹ thuật (Verification) vs làm đúng nhu cầu khách hàng (Validation) | ✅ Hoàn thành |
| 5 | [[concept-testing-levels-va-test-pyramid]] | `concept` | `💡 Practical` | 4 cấp độ kiểm thử (Unit, Integration, System, UAT) và mô hình Tháp kiểm thử | ✅ Hoàn thành |
| 6 | `compare-sdlc-va-stlc-cac-cap-do-test` | `comparison` | `🌱 Foundation` | So sánh chi tiết các pha SDLC vs STLC trong Waterfall và Agile/Scrum | *Chờ ingest* |
| 7 | `concept-ky-thuat-phan-vung-va-gia-tri-bien` | `concept` | `💡 Practical` | Thiết kế test case bằng Equivalence Partitioning & Boundary Value Analysis | *Chờ ingest* |
| 8 | `concept-bang-quyet-dinh-va-chuyen-doi-trang-thai` | `concept` | `💡 Practical` | Áp dụng Decision Table & State Transition cho logic phức tạp | *Chờ ingest* |
| 9 | `compare-smoke-sanity-regression-retest` | `comparison` | `💡 Practical` | Phân biệt rõ các loại kiểm thử dễ nhầm lẫn trong sprint thực tế | *Chờ ingest* |

---

## 🎒 Bảng 2: Danh mục Chủ đề Chuyên sâu Vượt trần (`backlog-*`)

| STT | Chủ đề Chuyên sâu | Track Đích | Tầng Độ Sâu | Lý do Hoãn & Ghi chú |
|:---:|---|:---:|:---:|---|
| 1 | [[backlog-white-box-testing-statement-branch-coverage]] | **Track 2** | `👑 Expert` | Kiểm thử hộp trắng, độ phủ câu lệnh (Statement) & nhánh điều kiện (Branch) |
| 2 | `backlog-risk-based-testing-strategy` | **Track 4** | `👑 Expert` | Chiến lược lượng hóa rủi ro ma trận Probability x Impact cho quy trình phát hành lớn |

---

## 📂 Bảng 3: Hồ sơ Tài liệu Nguồn (`source-*`)

| STT | Mã Nguồn | Tên Tài liệu | Nguồn Gốc | Ngày Đưa Vào |
|:---:|---|---|---|:---:|
| 1 | [[source-istqb-ctfl-v4]] | ISTQB Certified Tester Foundation Level Syllabus v4.0 | ISTQB Official Standard | 2026-11-25 |
| 2 | [[source-geeksforgeeks-software-testing]] | Introduction to Software Testing Basics | GeeksforGeeks | 2026-11-26 |
| 3 | [[source-wikipedia-software-testing]] | Software Testing Overview & Standards | Wikipedia Foundation | 2026-11-26 |
