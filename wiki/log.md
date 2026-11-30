# 📜 Nhật ký Hoạt động Wiki (Activity Log)

> File này ghi lại toàn bộ lịch sử khởi tạo (`/init`), nhập bài học (`/ingest`) và kiểm tra định kỳ (`/lint`) của AI Agent.
> *(Chỉ ghi nối tiếp — mới nhất ở dưới cùng).*

---

## [2026-11-25] Khởi tạo Hệ thống Học tập (Init Vault)
- **Lĩnh vực:** Kiểm thử Phần mềm & Đảm bảo Chất lượng (QA/QC & Quality Engineering).
- **Mục tiêu:** Fresher ➔ Junior QA sẵn sàng đi làm & tiến tới Automation.
- **Chuẩn đầu ra:** Chế độ 3 — Kết hợp / Hybrid (Deep Search 15+ JD tuyển dụng thực tế năm 2025–2026 tại VN & APAC).
- **Hồ sơ chuẩn đầu ra:** `docs/scope-benchmark.md`.
- **Lộ trình:** `docs/roadmap.md` gồm Giai đoạn 1 (`🌱 CORE-TRUNK` 5 học phần) và Giai đoạn 2 (`🚀 TRACK-DEEP-DIVE` 5 chuyên đề).
- **Cấu trúc Wiki:** Khởi tạo Tầng 0 (`wiki/00-master-hub.md`), Tầng 1 (`wiki/00-core-trunk/00-hub-core-trunk.md`), và 5 thư mục học phần Tầng 2 (`00-index-*.md`).
- **Trạng thái:** Hoàn tất khởi tạo, chuyển sang thiết kế Lịch học Tuần 1.

## [2026-11-27] ingest | core-trunk/01-nen-tang-kiem-thu | W1D1: Bản chất Kiểm thử Phần mềm, Phân biệt Error - Bug - Failure & 7 Nguyên lý Vàng
- **File gốc:** `raw/w1d1-ban-chat-kiem-thu-phan-mem-phan-biet-error-bug-f.md`
- **Hồ sơ nguồn:**
  - Tạo: [[source-istqb-ctfl-v4]]
  - Tạo: [[source-geeksforgeeks-software-testing]]
  - Tạo: [[source-wikipedia-software-testing]]
- **Bài học cốt lõi:**
  - Tạo: [[concept-ban-chat-kiem-thu-va-7-nguyen-ly]] (7 Nguyên lý kiểm thử vàng ISTQB & Chiến lược QA)
  - Tạo: [[concept-error-defect-failure]] (Chuỗi nhân quả Error ➔ Defect ➔ Failure)
  - Tạo: [[compare-static-vs-dynamic-testing]] (Kiểm thử tĩnh rà soát spec/code vs Kiểm thử động chạy runtime)
  - Tạo: [[compare-verification-vs-validation]] (Làm đúng cách/spec vs Làm đúng nhu cầu khách hàng)
  - Tạo: [[concept-testing-levels-va-test-pyramid]] (4 Cấp độ kiểm thử & Kim tự tháp kiểm thử Mike Cohn / Martin Fowler)
- **Chuyên đề Backlog:**
  - Tạo: [[backlog-white-box-testing-statement-branch-coverage]] (Hoãn sang Track 2: Enterprise Automation)
- **Đồng bộ điều hướng & Lịch học:**
  - Cập nhật Bảng 1, Bảng 2, Bảng 3 & đánh dấu `[x]` mục 1.1, 1.2, 1.4, 1.5 trong [[00-index-nen-tang-kiem-thu]].
  - Cập nhật tiến độ Module 01 trong [[00-hub-core-trunk]].
  - Đánh dấu hoàn thành Ngày 1 trong `docs/lich-hoc-tuan-1.md`.

## [2026-11-27] weekly-plan | core-trunk/02-viet-document-quan-ly-bug | Tạo Lịch học Tuần 2 (W2D1 ➔ W2D5)
- **Tập tin:** `docs/lich-hoc-tuan-2.md` (5 ngày học cho Module 02: Kỹ năng Viết Document & Quy trình Quản lý Lỗi Chuẩn Doanh nghiệp).
- **Trạng thái:** Đã kiểm duyệt tự động (`check-week`), 100% nguồn URL trả về HTTP 200 OK, `Lesson Scope <= 1.400` ký tự.
