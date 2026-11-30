---
title: Các Cấp độ Kiểm thử Phần mềm & Tháp Kiểm thử (Test Pyramid)
type: concept
track: core-trunk-hoc-phan-1
level: practical
aliases:
  - testing levels
  - test pyramid
  - tháp kiểm thử
  - các cấp độ kiểm thử
tags:
  - test-levels
  - test-pyramid
  - unit-test
  - integration-test
  - system-test
  - uat
sources:
  - "[[source-wikipedia-software-testing]]"
  - "[[source-geeksforgeeks-software-testing]]"
  - "[[source-istqb-ctfl-v4]]"
created: 2026-11-27
updated: 2026-11-27
status: stable
confidence: high
---

# 🔺 Các Cấp độ Kiểm thử Phần mềm & Tháp Kiểm thử (Test Pyramid)

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ [[00-index-nen-tang-kiem-thu|📋 Module 01]] ➔ **Các Cấp độ Kiểm thử & Tháp Kiểm thử**

---

## 1. Bốn Cấp Độ Kiểm Thử Tiêu Chuẩn (Testing Levels)

Kiểm thử phần mềm không diễn ra như một khối nguyên khối duy nhất mà được chia thành **4 cấp độ kiểm thử** theo phạm vi từ nhỏ đến lớn:

```mermaid
flowchart TD
    L4["4. Acceptance Testing (Kiểm thử Nghiệm thu — UAT/Beta)<br/>Khách hàng / Người dùng cuối nghiệm thu"]
    L3["3. System Testing (Kiểm thử Toàn hệ thống — E2E)<br/>QA kiểm thử toàn bộ luồng chức năng & phi chức năng"]
    L2["2. Integration Testing (Kiểm thử Tích hợp — API/Service)<br/>Dev & QA kiểm tra giao tiếp giữa các module"]
    L1["1. Unit Testing (Kiểm thử Đơn vị — Hàm/Lớp)<br/>Developer kiểm tra từng đoạn code cô lập"]

    L1 --> L2 --> L3 --> L4
```

### 1.1 Cấp độ 1: Kiểm thử Đơn vị (Unit Testing)
- **Mục tiêu:** Kiểm tra các thành phần hoặc đơn vị mã nguồn nhỏ nhất (hàm, phương thức, class) trong trạng thái cô lập hoàn toàn với bên ngoài (sử dụng *Mock*, *Stub*).
- **Chủ thể thực hiện:** Chủ yếu do **Developer** viết bằng mã nguồn (JUnit, PyTest, Jest).
- **Ví dụ:** Viết hàm test kiểm tra xem hàm `tinhLaiSuatVay(soTien, kyHan)` có trả về đúng số tiền lãi theo công thức hay không.

### 1.2 Cấp độ 2: Kiểm thử Tích hợp (Integration Testing)
- **Mục tiêu:** Kiểm tra sự giao tiếp, truyền tải dữ liệu và tương tác giữa hai hoặc nhiều module, service hoặc hệ thống con (ví dụ: giao tiếp qua REST API, gRPC, Message Queue, kết nối Database).
- **Chủ thể thực hiện:** Developer phối hợp cùng QA Engineer.
- **Ví dụ:** Kiểm tra xem khi service Đặt hàng gọi API sang service Thanh toán thì mã giao dịch có được lưu đúng vào cơ sở dữ liệu và trừ tồn kho hay không.

### 1.3 Cấp độ 3: Kiểm thử Hệ thống (System Testing)
- **Mục tiêu:** Kiểm tra toàn bộ ứng dụng tích hợp hoàn chỉnh từ đầu đến cuối (*End-to-End*) trên môi trường giả lập giống Production, bảo đảm hệ thống thỏa mãn đầy đủ tài liệu đặc tả yêu cầu (SRS). Bao gồm kiểm thử chức năng và phi chức năng (tải, bảo mật, tương thích).
- **Chủ thể thực hiện:** **QA Team** sở hữu chính và chịu trách nhiệm toàn diện.
- **Ví dụ:** Tester thực hiện trọn vẹn luồng của người dùng: Mở trình duyệt ➔ Đăng ký tài khoản ➔ Tìm sản phẩm ➔ Thêm vào giỏ ➔ Thanh toán qua cổng VNPay ➔ Nhận email xác nhận.

### 1.4 Cấp độ 4: Kiểm thử Nghiệm thu (Acceptance Testing)
- **Mục tiêu:** Xác nhận phần mềm đã sẵn sàng bàn giao cho người dùng cuối và đạt các tiêu chí nghiệm thu của hợp đồng.
- **Phân loại:**
  - **UAT (User Acceptance Testing):** Khách hàng hoặc người dùng đại diện trực tiếp dùng thử các kịch bản công việc hàng ngày.
  - **Alpha Testing:** Kiểm thử nghiệm thu nội bộ trong tổ chức phát triển nhưng do nhóm độc lập ngoài dự án thực hiện.
  - **Beta Testing:** Phát hành bản thử nghiệm ra một nhóm người dùng thật bên ngoài cộng đồng để thu thập phản hồi thực tế trước khi phát hành chính thức (*General Availability*).

---

## 2. Tháp Kiểm Thử (The Practical Test Pyramid)

Trong chiến lược Tự động hóa Kiểm thử (*Test Automation*), mô hình **Tháp Kiểm thử (Test Pyramid)** do Mike Cohn đề xuất và Martin Fowler hoàn thiện là chuẩn mực giúp dự án đạt hiệu quả đầu tư (*ROI*) cao nhất:

```mermaid
flowchart TD
    subgraph Pyramid["Kim Tự Tháp Kiểm Thử Chuẩn (Test Pyramid)"]
        UI["🔺 Đỉnh tháp: UI / E2E Tests (10–20%)<br/>Chậm, Tốn kém, Dễ gãy (Flaky)"]
        API["🔶 Tầng giữa: Service / API Tests (20–30%)<br/>Nhanh, Ổn định, Kiểm tra sâu logic nghiệp vụ"]
        UNIT["🔷 Đáy tháp: Unit Tests (50–70%)<br/>Cực nhanh, Chi phí rẻ, Tìm lỗi chính xác dòng code"]
    end

    UNIT --> API --> UI
```

### Nguyên tắc Vàng của Tháp Kiểm thử:
1. **Đáy tháp rộng lớn (Unit Tests - 50–70%):** Viết số lượng test tự động nhiều nhất ở tầng Unit vì chúng chạy trong vài mili-giây, chi phí duy trì rẻ và chỉ đích danh dòng code bị lỗi.
2. **Tầng giữa vững chắc (API / Integration Tests - 20–30%):** Kiểm thử logic nghiệp vụ thông qua giao diện lập trình ứng dụng (REST API với Postman / RestAssured). Ổn định hơn rất nhiều so với UI.
3. **Đỉnh tháp tinh gọn (UI / E2E Tests - 10–20%):** Chỉ tự động hóa các luồng nghiệp vụ xương sống (*Critical User Journeys*). Tầng UI chạy chậm, tốn tài nguyên và rất dễ bị gãy (*flaky*) khi giao diện thay đổi màu sắc hoặc vị trí nút bấm.

---

## 3. Bộ Hiện Vật & Công Cụ Thực Chiến Của QA

| Hiện vật / Công cụ | Vai trò & Mục đích sử dụng |
| :--- | :--- |
| **Test Plan** | Kế hoạch tổng thể: xác định phạm vi kiểm thử, mục tiêu chất lượng, nguồn lực nhân sự, lịch trình và phân tích rủi ro |
| **Test Case** | Kịch bản kiểm thử chi tiết cho một trường hợp cụ thể: điều kiện tiên quyết, dữ liệu đầu vào, các bước thực hiện và kết quả kỳ vọng |
| **Test Suite** | Tập hợp nhiều Test Case liên quan được gom nhóm theo tính năng hoặc mục đích (ví dụ: Smoke Suite, Regression Suite) |
| **Jira** | Nền tảng quản lý quy trình Agile, quản lý Test Execution và theo dõi vòng đời lỗi (Bug Tracking) |
| **Postman** | Công cụ hàng đầu để kiểm thử thủ công và tự động hóa các kịch bản API |
| **Playwright / Selenium** | Framework tự động hóa thao tác trình duyệt cho tầng kiểm thử End-to-End |
| **BrowserStack** | Nền tảng đám mây kiểm tra tương thích ứng dụng trên hàng ngàn thiết bị thật và trình duyệt khác nhau |

---

## 🔗 Liên kết Liên quan
- [[concept-ban-chat-kiem-thu-va-7-nguyen-ly|Bản chất Kiểm thử Phần mềm & 7 Nguyên lý Vàng]]
- [[compare-verification-vs-validation|Verification vs. Validation]]
- [[compare-static-vs-dynamic-testing|Kiểm thử Tĩnh vs. Kiểm thử Động]]
- [[00-index-nen-tang-kiem-thu|Bảng Danh mục Module 01]]
