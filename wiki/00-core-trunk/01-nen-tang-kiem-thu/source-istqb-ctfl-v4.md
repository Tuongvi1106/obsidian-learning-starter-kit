---
title: Hồ sơ Nguồn — ISTQB Certified Tester Foundation Level (CTFL v4.0)
type: source
track: core-trunk-hoc-phan-1
level: foundation
source_type: ai-export
tool: notebooklm
raw_path: raw/w1d1-ban-chat-kiem-thu-phan-mem-phan-biet-error-bug-f.md
original_sources:
  - Đúc kết 7 Nguyên lý Kiểm thử Vàng & Phân loại Lỗi ISTQB
created: 2026-11-27
updated: 2026-11-27
status: stable
confidence: high
tags:
  - source
  - istqb
  - ctfl
---

# 📚 Hồ sơ Nguồn: ISTQB CTFL v4.0 (7 Nguyên lý & Phân loại Lỗi)

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ [[00-index-nen-tang-kiem-thu|📋 Module 01]] ➔ **Hồ sơ Nguồn ISTQB CTFL**

---

## 1. Thông tin Nguồn
- **Tên chuẩn hóa:** ISTQB Certified Tester Foundation Level (CTFL v4.0) — Core Principles & Defect Taxonomy.
- **Tổ chức ban hành:** International Software Testing Qualifications Board (ISTQB).
- **Vị trí bài học gốc:** [[w1d1-ban-chat-kiem-thu-phan-mem-phan-biet-error-bug-f|raw/w1d1-ban-chat-kiem-thu-phan-mem-phan-biet-error-bug-f.md]].

---

## 2. Các Luận Điểm Cốt Lõi Đã Trích Xuất & Kiểm Chứng
1. **Chuỗi nhân quả lỗi:** `Error (Mistake)` từ con người ➔ sinh ra `Defect (Fault / Bug)` ẩn trong tài liệu hoặc mã nguồn ➔ bộc lộ thành `Failure` khi phần mềm chạy tại runtime.
2. **7 Nguyên lý Kiểm thử Vàng:**
   - Kiểm thử chứng minh sự hiện diện của lỗi, không chứng minh vắng bóng lỗi.
   - Kiểm thử cạn kiệt là bất khả thi (cần phân tích rủi ro & độ ưu tiên).
   - Kiểm thử càng sớm càng tốt (*Early testing / Shift-left*).
   - Khiếm khuyết tập trung theo cụm (*Defect clustering 80/20*).
   - Nghịch lý thuốc trừ sâu (*Pesticide paradox*).
   - Kiểm thử phụ thuộc ngữ cảnh (*Context dependent*).
   - Ảo tưởng vắng bóng lỗi (*Absence-of-errors fallacy*).

---

## 3. Các Trang Wiki Phái Sinh
- [[concept-ban-chat-kiem-thu-va-7-nguyen-ly|Bản chất Kiểm thử Phần mềm & 7 Nguyên lý Vàng]]
- [[concept-error-defect-failure|Phân biệt Error – Defect/Bug – Failure]]
