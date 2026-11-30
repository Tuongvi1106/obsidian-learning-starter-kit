---
title: Phân biệt Chuỗi Nhân quả Error – Defect/Bug – Failure (Chuẩn ISTQB)
type: concept
track: core-trunk-hoc-phan-1
level: practical
aliases:
  - error defect failure
  - phân biệt lỗi phần mềm
  - bug vs defect vs error
tags:
  - istqb
  - terminology
  - defect-lifecycle
sources:
  - "[[source-istqb-ctfl-v4]]"
  - "[[source-geeksforgeeks-software-testing]]"
  - "[[source-wikipedia-software-testing]]"
created: 2026-11-27
updated: 2026-11-27
status: stable
confidence: high
---

# 🔍 Phân biệt Chuỗi Nhân quả Error – Defect/Bug – Failure (Chuẩn ISTQB)

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ [[00-index-nen-tang-kiem-thu|📋 Module 01]] ➔ **Phân biệt Error – Defect/Bug – Failure**

---

## 1. Bản chất & Định nghĩa Theo Chuẩn ISTQB CTFL v4.0

Trong ngành Đảm bảo Chất lượng Phần mềm (QA), việc dùng sai thuật ngữ chỉ lỗi thường dẫn đến nhầm lẫn trong điều tra nguyên nhân gốc rễ (*Root Cause Analysis*). Chuẩn **ISTQB CTFL v4.0** định nghĩa rạch ròi 3 khái niệm này theo một chuỗi nhân quả 3 bước:

```mermaid
flowchart TD
    A["1. Error (Mistake)<br/>Sai sót của con người<br/>(Dev, BA, Tester, User)"] -->|Sinh ra| B["2. Defect / Bug (Fault)<br/>Khuyết tật ẩn trong sản phẩm<br/>(Tài liệu SRS, Thiết kế, Mã nguồn)"]
    B -->|Bộc lộ khi thực thi| C["3. Failure<br/>Sự cố hệ thống quan sát được<br/>(Hành vi thực tế ≠ Hành vi kỳ vọng)"]
```

### 1.1 Error (Mistake — Sai sót của con người)
- **Định nghĩa:** Hành động sai sót xuất phát từ con người (Developer, Business Analyst, Tester hoặc User) trong quá trình tư duy, giao tiếp, viết tài liệu hoặc lập trình.
- **Nguyên nhân sinh ra:** Áp lực tiến độ, sự mệt mỏi, hiểu sai nghiệp vụ khách hàng, thiếu kinh nghiệm công nghệ hoặc tài liệu yêu cầu mập mờ.
- **Ẩn dụ đời thường:** Đầu bếp đọc nhầm công thức nấu ăn, lấy nhầm hũ muối thay vì hũ đường đổ vào nồi chè.

### 1.2 Defect (Fault / Bug — Khuyết tật phần mềm)
- **Định nghĩa:** Khuyết tật hoặc khiếm khuyết nằm ẩn bên trong tài liệu đặc tả yêu cầu, bản thiết kế kiến trúc hoặc các dòng mã nguồn của phần mềm do *Error* tạo ra.
- **Đặc điểm:** Defect có thể tồn tại âm thầm trong mã nguồn mà chưa ai nhận ra nếu đoạn mã đó chưa được gọi tới.
- **Ẩn dụ đời thường:** Các hạt muối đã hòa tan nằm sẵn bên trong nồi chè, dù chưa có ai múc ăn.

### 1.3 Failure (Sự cố vận hành)
- **Định nghĩa:** Sự sai lệch giữa **hành vi thực tế quan sát được (*actual behavior*)** của phần mềm khi đang chạy tại thời điểm runtime so với **hành vi kỳ vọng (*expected behavior*)**.
- **Đặc điểm:** Failure là thứ mà người dùng cuối hoặc Tester nhìn thấy, nghe thấy hoặc đo đạc được trên màn hình, API response hoặc hệ thống log.
- **Ẩn dụ đời thường:** Thực khách múc một thìa chè đưa vào miệng nếm và giật mình vì thấy vị mặn chát thay vì ngọt thanh.

---

## 2. Bảng So Sánh Chi Tiết

| Tiêu chí | Error (Mistake) | Defect (Fault / Bug) | Failure |
| :--- | :--- | :--- | :--- |
| **Bản chất cốt lõi** | Hành vi sai sót của con người | Khuyết tật nằm ẩn trong tài liệu hoặc code | Sự cố sai lệch hành vi khi phần mềm đang chạy |
| **Chủ thể gây ra** | Con người (Dev, BA, Tester, User) | Kết quả của Error trong hiện vật phần mềm | Kết quả của Defect khi được kích hoạt tại runtime |
| **Phương thức phát hiện** | Rà soát quy trình, phỏng vấn, kiểm tra tâm lý | [[compare-static-vs-dynamic-testing\|Kiểm thử tĩnh]] (Code review, Spec review) | [[compare-static-vs-dynamic-testing\|Kiểm thử động]] (Chạy test case thực tế) |
| **Vị trí tồn tại** | Trong tâm trí, hành động của con người | Trong file tài liệu, bản vẽ thiết kế, mã nguồn | Trên màn hình ứng dụng, hệ thống mạng, DB |
| **Trách nhiệm xử lý** | Đào tạo, cải tiến quy trình, làm rõ yêu cầu | Developer sửa code, BA cập nhật lại tài liệu | Tester phát hiện, log bug lên Jira để Dev fix |

---

## 3. Các Tình Huống Quan Hệ Phi Tuyến Tính Giữa Defect & Failure

Chuỗi `Error ➔ Defect ➔ Failure` không phải lúc nào cũng là quan hệ 1-1 đơn giản:

1. **Dead Code (Defect không bao giờ gây ra Failure):** Một đoạn mã tính sai logic nhưng nằm trong một nhánh điều kiện không bao giờ thỏa mãn hoặc một tính năng đã bị tắt (deprecated). Khuyết tật vẫn tồn tại trong repo nhưng không bao giờ bộc lộ thành sự cố trước mắt người dùng.
2. **Defect tiềm ẩn phát tác do thay đổi môi trường:** Một đoạn code xử lý thời gian không kiểm tra năm nhuận có thể chạy bình thường trong 3 năm liên tiếp, nhưng đến ngày 29/02 của năm thứ 4 thì hệ thống bị sập (*Failure*).
3. **Một Defect sinh ra nhiều Failure khác nhau:** Một lỗi sai sót trong hàm tính thuế VAT của module thanh toán có thể vừa làm sai tổng tiền đơn hàng, vừa làm sai báo cáo doanh thu cuối tháng và gây lỗi nghẽn cổng thanh toán ngân hàng.

---

## 4. Ví Dụ Thực Chiến: Ứng Dụng Ngân Hàng Số

- **Error:** Developer đang buồn ngủ vào lúc 2 giờ sáng nên gõ nhầm biểu thức kiểm tra số dư khi chuyển khoản: thay vì viết `if (soDuKhaDung >= soTienChuyen)`, Dev lại gõ nhầm thành `if (soDuKhaDung > 0)`.
- **Defect (Bug):** Mã nguồn của dịch vụ chuyển tiền chứa lỗ hổng logic cho phép tài khoản chỉ còn 10.000đ vẫn có thể đặt lệnh chuyển 10.000.000đ đi.
- **Failure:** Khi Tester thực hiện Test Case chuyển tiền vượt số dư trên môi trường Staging, ứng dụng báo *"Giao dịch thành công"* và tài khoản bị trừ thành số âm `-9.990.000đ`. Tester lập tức tạo Bug Report trên Jira với mức độ nghiêm trọng cao nhất (*Critical/Blocker*) đính kèm hình ảnh và log request.

---

## 🔗 Liên kết Liên quan
- [[concept-ban-chat-kiem-thu-va-7-nguyen-ly|Bản chất Kiểm thử Phần mềm & 7 Nguyên lý Vàng]]
- [[compare-static-vs-dynamic-testing|Kiểm thử Tĩnh vs. Kiểm thử Động]]
- [[00-index-nen-tang-kiem-thu|Bảng Danh mục Module 01]]
