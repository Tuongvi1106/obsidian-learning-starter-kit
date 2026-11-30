---
title: Bảng Danh mục Module 03 — SQL & Kiểm thử Dữ liệu Backend (Database Testing)
type: index
track: core-trunk-hoc-phan-3
level: practical
status: in-progress
confidence: high
domain: QA & Quality Engineering
created: 2026-11-25
updated: 2026-11-25
---

# 📋 Bảng Danh mục Module 03 — SQL & Database Testing

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ **📋 00-index-sql-database-testing**  
> **Lộ trình:** [`docs/roadmap.md`](../../../docs/roadmap.md)  
> **Trần độ sâu:** `🌱 Tư duy Kiểm thử` + `💡 Thực hành Vận dụng & Tránh lỗi`

---

## 🧭 Lộ trình Kiến thức của Học phần (Curriculum Scope)

- [ ] **3.1 Vai trò của Database Testing:** Vì sao kiểm thử UI/API cần đối chiếu cơ sở dữ liệu? Mô hình dữ liệu quan hệ (Tables, Primary Key, Foreign Key).
- [ ] **3.2 Cú pháp Truy vấn Cơ bản:** `SELECT`, `FROM`, `DISTINCT`, lọc dữ liệu bằng `WHERE` với các toán tử logic (`AND`, `OR`, `NOT`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`).
- [ ] **3.3 Sắp xếp và Giới hạn Bản ghi:** `ORDER BY` (ASC/DESC), `LIMIT`, `OFFSET` (kiểm tra phân trang pagination trên UI).
- [ ] **3.4 Hàm Tổng hợp & Gom nhóm (Aggregate Functions):** `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, mệnh đề `GROUP BY` và điều kiện lọc nhóm `HAVING`.
- [ ] **3.5 Kỹ thuật Liên kết Đa Bảng (Joins):** `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL JOIN`; giải quyết bài toán kiểm tra dữ liệu quan hệ phức tạp.
- [ ] **3.6 Thao tác Dữ liệu & Quản lý Giao dịch:** `INSERT`, `UPDATE`, `DELETE`; cơ chế giao dịch (`BEGIN`, `COMMIT`, `ROLLBACK`) để hoàn nguyên dữ liệu test.
- [ ] **3.7 Kiểm tra Tính Toàn vẹn Dữ liệu (Data Integrity):** Ràng buộc khóa ngoại, trường bắt buộc (Not Null), kiểu dữ liệu (Data types) và đối chiếu đồng bộ dữ liệu Backend với giao diện.

---

## 📚 Bảng 1: Danh mục Bài học Cốt lõi (`concept-*` & `compare-*`)

| STT | Bài viết | Phân loại | Tầng độ sâu | Tóm tắt nội dung | Trạng thái |
|:---:|---|:---:|:---:|---|:---:|
| 1 | `concept-database-testing-va-mo-hinh-quan-he` | `concept` | `🌱 Foundation` | Vai trò của test DB, cấu trúc bảng, Primary Key & Foreign Key | *Chờ ingest* |
| 2 | `concept-truy-van-sql-loc-va-phan-trang` | `concept` | `💡 Practical` | `SELECT`, `WHERE`, `ORDER BY`, `LIMIT/OFFSET` kiểm tra dữ liệu | *Chờ ingest* |
| 3 | `concept-sql-joins-cho-tester` | `concept` | `💡 Practical` | Làm chủ `INNER JOIN`, `LEFT JOIN` đối chiếu dữ liệu nghiệp vụ | *Chờ ingest* |
| 4 | `concept-data-integrity-va-data-setup` | `concept` | `💡 Practical` | Kiểm tra tính toàn vẹn dữ liệu và kỹ thuật chuẩn bị dữ liệu test an toàn | *Chờ ingest* |
| 5 | `compare-inner-join-vs-left-join-thuc-chien` | `comparison` | `💡 Practical` | Phân biệt hành vi của các loại JOIN khi kiểm tra dữ liệu thiếu sót | *Chờ ingest* |

---

## 🎒 Bảng 2: Danh mục Chủ đề Chuyên sâu Vượt trần (`backlog-*`)

| STT | Chủ đề Chuyên sâu | Track Đích | Tầng Độ Sâu | Lý do Hoãn & Ghi chú |
|:---:|---|:---:|:---:|---|
| 1 | `backlog-nosql-testing-mongodb-redis` | **Track 3** | `👑 Expert` | Kiểm thử cơ sở dữ liệu phi quan hệ (Document, Key-Value cache) |
| 2 | `backlog-database-performance-index-profiling` | **Track 5** | `👑 Expert` | Phân tích Execution Plan, Indexing và tối ưu hiệu năng truy vấn cho QA |

---

## 📂 Bảng 3: Hồ sơ Tài liệu Nguồn (`source-*`)

| STT | Mã Nguồn | Tên Tài liệu | Nguồn Gốc | Ngày Đưa Vào |
|:---:|---|---|---|:---:|
| 1 | `source-sql-for-testers-guide` | SQL for Software Quality Assurance & Testing | Industry Practical Standard | 2026-11-25 |
| 2 | `source-postgresql-mysql-doc` | Relational Database Management Systems Documentation | PostgreSQL / MySQL Official | 2026-11-25 |
