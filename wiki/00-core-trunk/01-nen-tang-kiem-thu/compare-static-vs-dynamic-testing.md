---
title: So sánh Kiểm thử Tĩnh vs. Kiểm thử Động (Static vs. Dynamic Testing)
type: comparison
track: core-trunk-hoc-phan-1
level: practical
aliases:
  - static vs dynamic testing
  - kiểm thử tĩnh và kiểm thử động
tags:
  - testing-types
  - static-testing
  - dynamic-testing
sources:
  - "[[source-wikipedia-software-testing]]"
  - "[[source-geeksforgeeks-software-testing]]"
  - "[[source-istqb-ctfl-v4]]"
created: 2026-11-27
updated: 2026-11-27
status: stable
confidence: high
---

# ⚖️ So sánh Kiểm thử Tĩnh vs. Kiểm thử Động (Static vs. Dynamic Testing)

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ [[00-index-nen-tang-kiem-thu|📋 Module 01]] ➔ **Kiểm thử Tĩnh vs. Kiểm thử Động**

---

## 1. Tổng quan & Bản chất Cốt lõi

Trong vòng đời kiểm thử phần mềm, hai phương thức tiếp cận cơ bản bổ trợ cho nhau nhằm đảm bảo chất lượng toàn diện là **Kiểm thử Tĩnh (*Static Testing*)** và **Kiểm thử Động (*Dynamic Testing*)**:

```mermaid
flowchart LR
    subgraph ST["Kiểm thử Tĩnh (Static Testing)"]
        A1["Rà soát tài liệu (SRS, Design)"]
        A2["Đọc code (Peer Code Review)"]
        A3["Công cụ phân tích tĩnh (SonarQube)"]
    end

    subgraph DT["Kiểm thử Động (Dynamic Testing)"]
        B1["Chạy Test Case chức năng"]
        B2["Kiểm thử API & Database"]
        B3["Kiểm thử tải & Tự động hóa UI"]
    end

    ST -->|Tìm trực tiếp Defect trên giấy/code| Bug["Khắc phục sớm — Chi phí cực thấp"]
    DT -->|Kích hoạt bộc lộ Failure tại runtime| Rel["Đảm bảo phần mềm vận hành thực tế"]
```

- **Kiểm thử Tĩnh (Static Testing):** Là hình thức kiểm tra các tài liệu yêu cầu, thiết kế hoặc mã nguồn phần mềm **mà không cần thực thi chương trình**. Bao gồm các hoạt động đánh giá thủ công (*reviews*, *walkthroughs*, *inspections*) và sử dụng công cụ phân tích mã tĩnh (*Static Code Analysis* như SonarQube, ESLint).
- **Kiểm thử Động (Dynamic Testing):** Là hình thức kiểm thử bắt buộc phải **chạy trực tiếp ứng dụng phần mềm** với các tập dữ liệu đầu vào (*test cases*) để quan sát hành vi thực tế và so sánh với hành vi mong đợi.

---

## 2. Bảng So Sánh Chi Tiết

| Tiêu chí | Kiểm thử Tĩnh (Static Testing) | Kiểm thử Động (Dynamic Testing) |
| :--- | :--- | :--- |
| **Thực thi code?** | ❌ **Không** chạy chương trình | ✅ **Bắt buộc** chạy chương trình |
| **Đối tượng kiểm tra** | Yêu cầu (SRS), thiết kế, mã nguồn, test plan | Ứng dụng đã build (Web, Mobile, API, DB) |
| **Mục tiêu phát hiện** | Tìm trực tiếp **[[concept-error-defect-failure\|Defect]]** (lỗi logic, cú pháp) | Phát hiện **[[concept-error-defect-failure\|Failure]]** (sự cố runtime) |
| **Giai đoạn áp dụng** | Bắt đầu rất sớm ngay từ đầu dự án (Shift-left) | Áp dụng khi đã có module hoặc bản build chạy được |
| **Chi phí sửa lỗi** | Cực kỳ thấp (giảm 75–85% chi phí loại bỏ lỗi) | Cao hơn nhiều do đã tích hợp nhiều thành phần |
| **Các kỹ thuật tiêu biểu** | Walkthrough, Technical Review, Inspection, Linters | Equivalence Partitioning, BVA, API test, E2E |
| **Gắn liền với** | **[[compare-verification-vs-validation\|Verification]]** (Đúng đặc tả kỹ thuật) | Bao hàm cả **Verification** và **Validation** |

---

## 3. Các Hình Thức Thực Hiện Của Từng Loại

### 3.1 Các hình thức Kiểm thử Tĩnh (Static)
1. **Informal Review:** Hai kỹ sư cùng ngồi xem lại code hoặc tài liệu để góp ý nhẹ nhàng.
2. **Walkthrough:** Tác giả của tài liệu/code đứng ra thuyết trình từng bước để người nghe đặt câu hỏi và tìm điểm mâu thuẫn.
3. **Technical Review:** Nhóm chuyên gia đánh giá tính khả thi kỹ thuật và sự phù hợp với tiêu chuẩn kiến trúc.
4. **Inspection:** Hình thức rà soát trang trọng nhất với các vai trò phân định rõ ràng (Moderator, Author, Reader, Scribe), bám theo checklist tiêu chuẩn để tìm lỗi định lượng.
5. **Static Analysis Tools:** Công cụ tự động quét mã nguồn để tìm biến chưa khởi tạo, lỗ hổng bảo mật, memory leak tiềm ẩn hoặc vi phạm chuẩn đặt tên.

### 3.2 Các hình thức Kiểm thử Động (Dynamic)
1. **Black-box Testing:** Kiểm thử dựa trên đặc tả chức năng mà không nhìn thấy mã nguồn bên trong.
2. **White-box Testing:** Kiểm thử dựa trên cấu trúc đường đi của code (statement, branch coverage) — xem thêm [[backlog-white-box-testing-statement-branch-coverage|White-box Testing Backlog]].
3. **Experience-based Testing:** Kiểm thử dựa trên kinh nghiệm (Error Guessing, Exploratory Testing).

---

## 4. Tại Sao Phải Kết Hợp Cả Hai?

Một sai lầm kinh điển của các đội dự án non trẻ là chỉ tập trung vào kiểm thử động (chờ có phần mềm mới bắt đầu test). Việc kết hợp cả hai mang lại lợi ích vượt trội:
- **Kiểm thử tĩnh** giúp bắt được 50–60% lỗi logic và mâu thuẫn yêu cầu ngay từ trên giấy với chi phí gần như bằng 0.
- **Kiểm thử động** xác nhận phần mềm hoạt động trơn tru trên môi trường thực tế, với mạng chập chờn, dữ liệu lớn và tương tác người dùng phức tạp mà kiểm thử tĩnh không thể mô phỏng được.

---

## 🔗 Liên kết Liên quan
- [[concept-ban-chat-kiem-thu-va-7-nguyen-ly|Bản chất Kiểm thử Phần mềm & 7 Nguyên lý Vàng]]
- [[compare-verification-vs-validation|Verification vs. Validation]]
- [[concept-error-defect-failure|Phân biệt Error – Defect/Bug – Failure]]
- [[00-index-nen-tang-kiem-thu|Bảng Danh mục Module 01]]
