---
title: Bảng Danh mục Module 05 — Tư duy Lập trình & Nền tảng Automation Testing
type: index
track: core-trunk-hoc-phan-5
level: practical
status: in-progress
confidence: high
domain: QA & Quality Engineering
created: 2026-11-25
updated: 2026-11-25
---

# 📋 Bảng Danh mục Module 05 — Tư duy Lập trình & Nền tảng Automation

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ **📋 00-index-tu-duy-lap-trinh-automation**  
> **Lộ trình:** [`docs/roadmap.md`](../../../docs/roadmap.md)  
> **Trần độ sâu:** `🌱 Tư duy Kiểm thử` + `💡 Thực hành Vận dụng & Tránh lỗi`

---

## 🧭 Lộ trình Kiến thức của Học phần (Curriculum Scope)

- [ ] **5.1 Bản chất của Automation Testing:** Khi nào nên viết kịch bản tự động và khi nào KHÔNG nên? Kim tự tháp kiểm thử (Test Pyramid: Unit ➔ API ➔ UI); bài toán ROI (Return on Investment) của Automation.
- [ ] **5.2 Nền tảng Lập trình Cốt lõi cho QA:** Biến, kiểu dữ liệu, toán tử, cấu trúc rẽ nhánh (`if-else`, `switch-case`), vòng lặp (`for`, `while`), cấu trúc dữ liệu cơ bản (List, Map/Dictionary); đối chiếu giữa cú pháp Java và TypeScript.
- [ ] **5.3 Tư duy Lập trình Hướng đối tượng (OOP) cho Testing:** Bốn tính chất OOP cốt lõi ứng dụng vào kiến trúc kiểm thử: Đóng gói (Encapsulation), Kế thừa (Inheritance), Đa hình (Polymorphism), Trừu tượng (Abstraction).
- [ ] **5.4 Cấu trúc Web & DOM (Document Object Model):** Cây phân cấp DOM, HTML Tags, Attributes (id, class, name, data-*); cơ chế render và tương tác sự kiện của trình duyệt.
- [ ] **5.5 Chiến lược Bắt Locators Bền vững (Locators Strategy):** CSS Selector từ cơ bản đến nâng cao; XPath (Absolute vs Relative XPath, XPath Axes: parent, child, following-sibling...); nghệ thuật chọn locator bền vững, chống gãy (flaky) khi UI thay đổi.
- [ ] **5.6 Cơ chế Chờ trong Automation (Wait Strategies):** Tại sao `sleep` cứng là anti-pattern nguy hiểm? So sánh Implicit Wait, Explicit Wait, Fluent Wait và cơ chế Auto-waiting thông minh.
- [ ] **5.7 Kiến trúc Mẫu Thiết kế Page Object Model (POM):** Phân tách rạch ròi giữa định nghĩa đối tượng trang (Locators & Actions) và kịch bản kiểm thử (Test Logic); cách tổ chức BasePage và Component Objects.

---

## 📚 Bảng 1: Danh mục Bài học Cốt lõi (`concept-*` & `compare-*`)

| STT | Bài viết | Phân loại | Tầng độ sâu | Tóm tắt nội dung | Trạng thái |
|:---:|---|:---:|:---:|---|:---:|
| 1 | `concept-kim-tu-thap-kiem-thu-va-roi-automation` | `concept` | `🌱 Foundation` | Bản chất automation, Test Pyramid và chiến lược tự động hóa hiệu quả | *Chờ ingest* |
| 2 | `concept-oop-trong-kiem-thu-tu-dong` | `concept` | `🌱 Foundation` | Ứng dụng 4 nguyên lý OOP (Class, Object, Inheritance, Encapsulation) vào test | *Chờ ingest* |
| 3 | `concept-chien-luoc-locators-css-xpath-chong-gay` | `concept` | `💡 Practical` | Kỹ thuật bắt CSS Selector & XPath bền vững cho UI Automation | *Chờ ingest* |
| 4 | `concept-co-che-cho-va-auto-waiting` | `concept` | `💡 Practical` | Phân tích các cơ chế chờ, loại bỏ Thread.sleep và flaky test | *Chờ ingest* |
| 5 | `concept-kien-truc-page-object-model` | `concept` | `💡 Practical` | Triển khai Page Object Model (POM) chuẩn phân tách locator và test script | *Chờ ingest* |

---

## 🎒 Bảng 2: Danh mục Chủ đề Chuyên sâu Vượt trần (`backlog-*`)

| STT | Chủ đề Chuyên sâu | Track Đích | Tầng Độ Sâu | Lý do Hoãn & Ghi chú |
|:---:|---|:---:|:---:|---|
| 1 | `backlog-playwright-complete-framework-architecture` | **Track 1** | `👑 Expert` | Xây dựng hoàn chỉnh Modern Framework Playwright + TypeScript từ số 0 |
| 2 | `backlog-selenium-testng-enterprise-framework` | **Track 2** | `👑 Expert` | Xây dựng Enterprise Automation Framework hoàn chỉnh với Java, Selenium & TestNG |

---

## 📂 Bảng 3: Hồ sơ Tài liệu Nguồn (`source-*`)

| STT | Mã Nguồn | Tên Tài liệu | Nguồn Gốc | Ngày Đưa Vào |
|:---:|---|---|---|:---:|
| 1 | `source-selenium-playwright-official-docs` | Selenium WebDriver 4 & Playwright Official Documentation | Official Docs | 2026-11-25 |
| 2 | `source-martin-fowler-test-pyramid` | The Practical Test Pyramid by Martin Fowler | Industry Canonical Guide | 2026-11-25 |
