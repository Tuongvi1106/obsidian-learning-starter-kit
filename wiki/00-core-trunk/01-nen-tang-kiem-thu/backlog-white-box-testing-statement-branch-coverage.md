---
title: Chuyên đề Hoãn lại — White-box Testing & Độ đo Statement/Branch Coverage
type: backlog
track: core-trunk-hoc-phan-1
level: expert
target_track: track-2-enterprise-automation
aliases:
  - white-box testing backlog
  - statement coverage
  - branch coverage
tags:
  - backlog
  - white-box-testing
  - code-coverage
sources:
  - "[[source-wikipedia-software-testing]]"
  - "[[source-istqb-ctfl-v4]]"
created: 2026-11-27
updated: 2026-11-27
status: draft
confidence: high
---

# 🎒 Chuyên đề Hoãn lại: White-box Testing & Độ đo Phủ Mã (Statement & Branch Coverage)

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ [[00-index-nen-tang-kiem-thu|📋 Module 01]] ➔ **Backlog White-box Testing**

---

> [!info] 🎒 Deep-Dive Backlog — Chuyển sang Track 2: Enterprise Automation
> Chủ đề này thuộc tầng độ sâu **`👑 Expert (Kiến trúc & Kiểm thử Mã nguồn Chuyên sâu)`**. Để giữ vững trần độ sâu của giai đoạn Nền tảng Core Trunk (`🌱 Foundation` & `💡 Practical`), nội dung này được cất vào Backlog và sẽ được mở khóa học chuyên sâu khi thực hành xây dựng Automation Framework với Java, TestNG và công cụ đo lường code coverage JaCoCo tại **Track 2**.

---

## 1. Tóm Tắt Khái Niệm Chuyên Sâu

- **Kiểm thử Hộp trắng (White-box Testing / Structural Testing):** Phương pháp kiểm thử dựa trên việc đọc hiểu cấu trúc logic nội bộ của mã nguồn phần mềm. Người kiểm thử sử dụng kiến thức lập trình để chọn tập dữ liệu đầu vào sao cho kích hoạt các luồng chạy (*control flow paths*) cụ thể trong mã nguồn.
- **Statement Coverage (Độ phủ Câu lệnh):** Tỷ lệ phần trăm các câu lệnh thực thi trong mã nguồn được chạy ít nhất một lần qua bộ test cases:
  $$\text{Statement Coverage} = \frac{\text{Số câu lệnh được thực thi}}{\text{Tổng số câu lệnh có thể thực thi}} \times 100\%$$
- **Branch / Decision Coverage (Độ phủ Nhánh):** Tỷ lệ phần trăm các nhánh quyết định logic (nhánh `True` và nhánh `False` của các câu lệnh `if-else`, `switch-case`) được kiểm thử:
  $$\text{Branch Coverage} = \frac{\text{Số nhánh điều kiện được thực thi}}{\text{Tổng số nhánh điều kiện}} \times 100\%$$
- **Lưu ý nguyên lý:** Độ phủ 100% Statement Coverage không đồng nghĩa với 100% Branch Coverage; và đạt 100% Branch Coverage vẫn không đảm bảo phần mềm không có lỗi nếu đầu vào xử lý sai nghiệp vụ.

---

## 2. Kế Hoạch Trả Nợ Backlog (Next Steps)

Nội dung này sẽ được giải quyết trọn vẹn trong:
- **Lộ trình:** [`docs/roadmap.md`](../../../docs/roadmap.md) — Giai đoạn 2 (`🚀 TRACK-DEEP-DIVE`).
- **Chuyên đề:** **Track 2: Enterprise Automation với Java + Selenium WebDriver 4 & TestNG/Cucumber**.
- **Nội dung thực chiến:** Cấu hình plugin JaCoCo trong Maven/Gradle, đọc báo cáo HTML Code Coverage và viết TestNG test cases để phủ tối đa các nhánh logic phức tạp.

---

## 🔗 Liên kết Liên quan
- [[concept-ban-chat-kiem-thu-va-7-nguyen-ly|Bản chất Kiểm thử Phần mềm & 7 Nguyên lý Vàng]]
- [[compare-static-vs-dynamic-testing|Kiểm thử Tĩnh vs. Kiểm thử Động]]
- [[00-index-nen-tang-kiem-thu|Bảng Danh mục Module 01]]
