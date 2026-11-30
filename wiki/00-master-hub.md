---
title: Bản đồ Tổng thể Kho Tri thức (Master Hub) — QA & Quality Engineering
type: master-hub
status: in-progress
confidence: high
domain: QA & Quality Engineering
---

# 🏛️ Bản đồ Tổng thể Kho Tri thức (Master Hub — Tầng 0)

> **Lĩnh vực:** Kiểm thử Phần mềm & Đảm bảo Chất lượng (QA/QC & Quality Engineering)  
> **Lộ trình Tổng thể:** [`docs/roadmap.md`](../docs/roadmap.md)  
> **Hồ sơ Chuẩn đầu ra:** [`docs/scope-benchmark.md`](../docs/scope-benchmark.md)  
> **Quy ước điều hướng:** Wiki tổ chức 4 tầng (`Tầng 0: Master Hub` ➔ `Tầng 1: Hub Giai đoạn` ➔ `Tầng 2: Index Học phần` ➔ `Tầng 3: Khái niệm & Bài học`). Kiến thức trong wiki chỉ phản ánh **Cấu trúc Học thuật (Curriculum Scope)**, độc lập với lịch học theo thời gian.

---

## 🧭 Bản đồ Điều hướng Kho Tri thức

```mermaid
flowchart TD
    T0["🏛️ Tầng 0: 00-master-hub.md<br/>(Bản đồ Tổng thể QA & Quality Engineering)"]
    
    T1A["🌱 Tầng 1: 00-hub-core-trunk.md<br/>(Nền tảng Cốt lõi — 5 Học phần)"]
    T1B1["🚀 Tầng 1: 00-hub-track-1.md<br/>(Playwright & TypeScript)"]
    T1B2["🚀 Tầng 1: 00-hub-track-2.md<br/>(Java + Selenium + TestNG)"]
    T1B3["🚀 Tầng 1: 00-hub-track-3.md<br/>(API Automation Framework)"]
    T1B4["🚀 Tầng 1: 00-hub-track-4.md<br/>(CI/CD Pipeline & TestOps)"]
    T1B5["🚀 Tầng 1: 00-hub-track-5.md<br/>(Mobile & Performance)"]

    T0 --> T1A
    T0 --> T1B1
    T0 --> T1B2
    T0 --> T1B3
    T0 --> T1B4
    T0 --> T1B5

    T1A --> M1["📋 Module 01: Nền tảng Kiểm thử & STLC (ISTQB)"]
    T1A --> M2["📋 Module 02: Viết Document & Quản lý Bug"]
    T1A --> M3["📋 Module 03: SQL & Database Testing"]
    T1A --> M4["📋 Module 04: API Testing Thực chiến với Postman"]
    T1A --> M5["📋 Module 05: Tư duy Lập trình & Nền tảng Automation"]
```

---

## 📚 Danh mục Giai đoạn & Chuyên đề (Tầng 1)

### 🌱 Giai đoạn 1: Nền tảng Cốt lõi (`🌱 CORE-TRUNK`)
* **Hub chính:** [[00-hub-core-trunk|00-hub-core-trunk.md]]
* **Mục tiêu:** Xây dựng trọn vẹn tư duy kiểm thử, kỹ năng viết test case/bug report, SQL backend, Postman API và nền tảng automation để sẵn sàng đi làm.
* **Các học phần con (Tầng 2):**
  1. [[00-index-nen-tang-kiem-thu|Module 01: Nền tảng Kiểm thử Phần mềm & STLC/SDLC (Chuẩn ISTQB CTFL)]]
  2. [[00-index-viet-document-quan-ly-bug|Module 02: Kỹ năng Viết Document & Quy trình Quản lý Lỗi Chuẩn Doanh nghiệp]]
  3. [[00-index-sql-database-testing|Module 03: SQL & Kiểm thử Dữ liệu Backend (Database Testing)]]
  4. [[00-index-api-testing-postman|Module 04: Kiểm thử API Thực chiến với Postman (Manual & Tự động hóa nhẹ)]]
  5. [[00-index-tu-duy-lap-trinh-automation|Module 05: Tư duy Lập trình & Nền tảng Automation Testing (Bao quát 2 Hệ sinh thái)]]

---

### 🚀 Giai đoạn 2: Các Chuyên đề Chuyên sâu (`🚀 TRACK-DEEP-DIVE`)
* **Track 1:** [[00-hub-track-1|Track 1: Modern Web Automation với Playwright (TypeScript/JavaScript)]]
* **Track 2:** [[00-hub-track-2|Track 2: Enterprise Automation với Java + Selenium WebDriver 4 & TestNG/Cucumber]]
* **Track 3:** [[00-hub-track-3|Track 3: API Automation Framework Chuyên sâu (RestAssured & Playwright API)]]
* **Track 4:** [[00-hub-track-4|Track 4: CI/CD Pipeline & Test Operations (GitHub Actions & Jenkins)]]
* **Track 5:** [[00-hub-track-5|Track 5: Mobile Testing (Appium) & Performance Testing Căn bản (Apache JMeter)]]
