# Lịch học Tuần 2: Kỹ năng Viết Document & Quản lý Lỗi Chuẩn Doanh nghiệp (Module 02)

> **Lộ trình:** [`docs/roadmap.md`](./roadmap.md) | **Học phần:** `Core Trunk #2 — Kỹ năng Viết Document & Quy trình Quản lý Lỗi Chuẩn Doanh nghiệp`  
> **Chế độ:** `🌱 CORE-TRUNK` | **Trần độ sâu:** `🌱 Tư duy Kiểm thử` + `💡 Thực hành Vận dụng & Tránh lỗi`  
> **Thời gian:** 5 ngày học (W2D1 ➔ W2D5)  

---

## Ngày 1 — Phân tích Tài liệu Yêu cầu (SRS, User Story, AC) & Ma trận Truy xuất Nguồn gốc (RTM)

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 2 — Ngày 1 — Phân tích Yêu cầu & Ma trận RTM
Học phần: Core Trunk #2 — Viết Document & Quản lý Lỗi
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Tập trung kỹ năng đọc hiểu & truy xuất 2 chiều, hoãn công cụ tự động)
Nền tảng học viên: Fresher, cần bài tập thực hành trên User Story thực tế

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Đọc hiểu User Story & Acceptance Criteria [🌱 Foundation]: Cấu trúc "As a... I want... So that...", tiêu chuẩn INVEST, cách đặt câu hỏi làm rõ (Clarification) với BA/PO khi yêu cầu mập mờ.
2. Ma trận RTM (Requirement Traceability Matrix) [🌱 Foundation]: Khái niệm, vai trò thiết lập quan hệ 2 chiều giữa User Story, Test Case và Bug; bảo đảm 100% test coverage.
3. Thực hành thiết lập RTM [💡 Practical]: Xây dựng bảng RTM mẫu cho tính năng "Đặt hàng online" (từ 1 User Story ➔ 4 Test Cases ➔ 1 Defect ID).
4. Sai lầm phổ biến [💡 Pitfalls]: Tự suy diễn logic khi yêu cầu chưa rõ; không cập nhật RTM khi có thay đổi yêu cầu giữa chừng (Scope Creep).

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- Automated Traceability Matrix với Jira Xray / Zephyr: Hoãn lại vì cần tích hợp CI/CD → Track đích: Track 4 — CI/CD Pipeline & Test Operations
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [User Stories — Atlassian](https://www.atlassian.com/agile/project-management/user-stories)
- [Traceability Matrix — Wikipedia](https://en.wikipedia.org/wiki/Traceability_matrix)
#### 📝 Nguồn Text: Phương Pháp Luận Phân Tích Yêu Cầu & Mẫu Bảng RTM Chuẩn Doanh Nghiệp
```text
Quy chuẩn User Story & Acceptance Criteria:
- Cấu trúc: As a <role>, I want <goal>, so that <benefit>.
- Acceptance Criteria (AC): Tiêu chí chấp nhận được định nghĩa rõ ràng (Given - When - Then hoặc Checklist gạch đầu dòng).
- Tiêu chí INVEST: Independent, Negotiable, Valuable, Estimable, Small, Testable.
- Kỹ thuật Clarification: Đặt câu hỏi cụ thể về ngoại lệ, giới hạn ký tự, thông báo lỗi khi BA viết chung chung.

Ma trận Truy xuất Nguồn gốc Yêu cầu (RTM):
- Mục đích: Đảm bảo không có yêu cầu nào bị bỏ sót (Forward Traceability) và mọi test case đều có nguồn gốc rõ ràng (Backward Traceability).
- Cấu trúc bảng RTM tiêu chuẩn:
  | Req ID | User Story / Description | Test Case ID | Test Case Title | Test Status | Defect ID |
  | US-01 | Đăng nhập bằng Email/Pass | TC-LOGIN-01 | Login thành công với email hợp lệ | Pass | - |
  | US-01 | Đăng nhập bằng Email/Pass | TC-LOGIN-02 | Login thất bại khi sai password | Pass | - |
  | US-01 | Đăng nhập bằng Email/Pass | TC-LOGIN-03 | Kiểm tra giới hạn 5 lần sai khóa acc | Fail | BUG-102 |
```

### Quy trình học & Tiến độ
- [ ] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W2D1"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [ ] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [ ] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.

---

## Ngày 2 — Thiết kế Kịch bản Tổng thể (Test Scenario) & Viết Test Case Chi Tiết Chuẩn Doanh Nghiệp

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 2 — Ngày 2 — Thiết kế Test Scenario & Test Case Chi Tiết
Học phần: Core Trunk #2 — Viết Document & Quản lý Lỗi
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Nắm chắc cấu trúc bảng và nghệ thuật bao phủ kịch bản)
Nền tảng học viên: Fresher, cần mẫu bảng Excel/Google Sheet chuẩn công ty

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Phân biệt Test Scenario vs Test Case [🌱 Foundation]: Scenario là "What to test" (nhánh nghiệp vụ bao quát), Test Case là "How to test" (từng bước chi tiết); khái niệm Test Suite.
2. Cấu trúc chuẩn của một Test Case [🌱 Foundation]: Test ID, Title, Module, Pre-conditions, Steps, Test Data, Expected Result, Post-conditions.
3. Kỹ thuật bao phủ kịch bản [💡 Practical]: Thiết kế đồng thời Positive (Happy Path), Negative (dữ liệu sai/bất thường) và Edge cases (biên dữ liệu, ngắt kết nối mạng).
4. Sai lầm phổ biến [💡 Pitfalls]: Các bước thực hiện mơ hồ khiến Tester khác không tái hiện được; thiếu điều kiện tiền đề; Expected Result chung chung ("Hệ thống chạy đúng").

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- BDD Gherkin Feature Files (Given-When-Then) với Cucumber: Hoãn lại cho framework automation → Track đích: Track 2 — Enterprise Automation
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [Test Case — Wikipedia](https://en.wikipedia.org/wiki/Test_case)
- [Test Suite — Wikipedia](https://en.wikipedia.org/wiki/Test_suite)
#### 📝 Nguồn Text: Quy Chuẩn Viết Test Scenario & Test Case Chi Tiết Doanh Nghiệp
```text
Phân cấp tài liệu:
- Test Scenario: Khái quát một luồng chức năng lớn (Ví dụ: "Kiểm tra chức năng thanh toán qua ví MoMo").
- Test Case: Các trường hợp cụ thể chi tiết hóa Scenario (Ví dụ: "Thanh toán thành công khi số dư ví đủ", "Báo lỗi khi số dư ví không đủ", "Timeout khi cổng MoMo không phản hồi").

Các trường bắt buộc trong Test Case Template chuẩn:
1. Test Case ID: Mã định danh duy nhất (VD: TC_CHECKOUT_001).
2. Test Scenario / Module: Nhóm tính năng (VD: Giỏ hàng & Thanh toán).
3. Test Title / Summary: Tóm tắt hành vi kiểm tra trong 1 câu ngắn gọn.
4. Pre-conditions: Điều kiện tiên quyết trước khi test (VD: User đã đăng nhập, giỏ hàng có 1 sản phẩm).
5. Test Data: Dữ liệu mẫu dùng để test (VD: SĐT: 0912345678, OTP: 123456).
6. Test Steps: Các bước thao tác đánh số 1, 2, 3 rõ ràng, tường minh.
7. Expected Result: Kết quả kỳ vọng chi tiết (UI hiển thị gì, DB lưu giá trị nào, API trả mã gì).
8. Actual Result: Kết quả thực tế khi thực thi.
9. Status: Pass / Fail / Blocked / Untested.
```

### Quy trình học & Tiến độ
- [ ] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W2D2"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [ ] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [ ] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.

---

## Ngày 3 — Xây dựng Kế hoạch Kiểm thử (Test Plan): Entry/Exit Criteria & Quản trị Rủi ro

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 2 — Ngày 3 — Xây dựng Kế hoạch Kiểm thử (Test Plan)
Học phần: Core Trunk #2 — Viết Document & Quản lý Lỗi
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Hiểu chiến lược & các tiêu chí then chốt, hoãn quản trị CI/CD)
Nền tảng học viên: Fresher, cần hiểu cách đọc và tuân thủ Test Plan trong dự án

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Bản chất & Cấu trúc Test Plan [🌱 Foundation]: Mục đích tài liệu chiến lược; phạm vi (In-scope vs Out-of-scope), phân bổ nguồn lực, môi trường test và lịch trình.
2. Entry Criteria & Exit Criteria [🌱 Foundation]: Tiêu chí bắt đầu kiểm thử (Bản build vượt qua Smoke Test, môi trường sẵn sàng) và tiêu chí dừng/nghiệm thu (100% test cases đã chạy, 0 Critical bug).
3. Quản trị rủi ro & Ước lượng [💡 Practical]: Nhận diện rủi ro dự án & rủi ro sản phẩm; kỹ thuật ước lượng nỗ lực (Estimation: Planning Poker, chia nhỏ công việc WBS).
4. Sai lầm phổ biến [💡 Pitfalls]: Viết Test Plan hình thức rồi bỏ xó; không xác định rõ Out-of-scope dẫn đến làm việc quá tải; tiêu chí Exit mập mờ dẫn đến dây dưa ngày release.

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- Quality Gate Automated Pipelines trong CI/CD: Hoãn lại cho chuyên đề TestOps → Track đích: Track 4 — CI/CD Pipeline & Test Operations
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [Test Plan — Wikipedia](https://en.wikipedia.org/wiki/Test_plan)
- [Acceptance Testing — Wikipedia](https://en.wikipedia.org/wiki/Acceptance_testing)
#### 📝 Nguồn Text: Cấu Trúc Kế Hoạch Kiểm Thử (Chuẩn IEEE 829 & Thực Hành Agile)
```text
Cấu trúc cốt lõi của một Test Plan thực tế:
1. Introduction: Mục tiêu và bối cảnh dự án.
2. Test Items: Các module/tính năng cần kiểm thử.
3. Scope:
   - In-Scope: Các tính năng chức năng, bảo mật, tương thích trình duyệt bắt buộc test.
   - Out-of-Scope: Những phần không kiểm thử (VD: kiểm thử tải cực hạn > 1 triệu CCU, ứng dụng trên IE11).
4. Approach / Test Strategy: Các loại test sẽ áp dụng (Manual, Automation, API, Functional).
5. Entry & Exit Criteria:
   - Entry Criteria: Bản build dev deploy lên QA thành công; Smoke test Pass 100%; Tài liệu AC đã chốt.
   - Exit Criteria: 100% Critical/High test cases executed; Pass rate >= 95%; Không còn bug Blocker/Critical mở; Mọi bug còn lại đã có workaround được PO chấp thuận.
6. Environmental Needs: Phần cứng, server, tài khoản phân quyền test, dữ liệu giả lập.
7. Staffing & Training: Phân công nhân sự theo module.
8. Risks & Contingencies: Rủi ro trễ tiến độ, rủi ro môi trường sập và phương án dự phòng.
```

### Quy trình học & Tiến độ
- [ ] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W2D3"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [ ] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [ ] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.

---

## Ngày 4 — Vòng đời Lỗi (Bug Life Cycle) & Nghệ thuật Viết Bug Report Chuẩn Trên Jira

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 2 — Ngày 4 — Bug Life Cycle & Nghệ thuật Viết Bug Jira
Học phần: Core Trunk #2 — Viết Document & Quản lý Lỗi
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Thành thạo tracking lỗi chuyên nghiệp và phân biệt Severity/Priority)
Nền tảng học viên: Fresher, cần mẫu Bug Report chuẩn để đi làm thực chiến

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Vòng đời lỗi (Bug Life Cycle) [🌱 Foundation]: Các trạng thái chuẩn New, Assigned, Open, Fixed, Retest, Closed, Reopened, Deferred, Rejected; trách nhiệm ở từng trạng thái.
2. Cấu trúc Bug Report chuyên nghiệp [💡 Practical]: Title súc tích (Nơi bị lỗi + Hành vi sai + Điều kiện), Steps to Reproduce rõ ràng, Expected vs Actual, đính kèm Screenshots/Logs.
3. Phân biệt Severity vs Priority [💡 Practical]: Mức độ nghiêm trọng kỹ thuật (Critical, Major, Minor, Trivial) vs Độ ưu tiên kinh doanh (High, Medium, Low); các trường hợp chéo nhau.
4. Sai lầm phổ biến [💡 Pitfalls]: Log trùng lặp (Duplicate); title mơ hồ ("Lỗi nút bấm"); thiếu log/ảnh bằng chứng; Reopen bug vội vã khi chưa kiểm tra kỹ môi trường.

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- Automated Defect Logging qua Webhooks/APIs từ Automation Test: Hoãn lại cho CI/CD → Track đích: Track 4 — CI/CD Pipeline & Test Operations
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [Software Bug — Wikipedia](https://en.wikipedia.org/wiki/Software_bug)
- [Bug Tracking System — Wikipedia](https://en.wikipedia.org/wiki/Bug_tracking_system)
- [Jira Basics — Atlassian](https://www.atlassian.com/software/jira/guides/getting-started/basics)
#### 📝 Nguồn Text: Quy Chuẩn Vòng Đời Lỗi & Nghệ Thuật Viết Bug Report Jira
```text
Vòng đời lỗi (Bug Life Cycle / Defect Life Cycle):
1. New: Tester phát hiện lỗi và tạo ticket mới trên Jira.
2. Assigned: Test Lead hoặc PM giao ticket cho Developer phụ trách.
3. Open: Developer bắt đầu điều tra và phân tích code.
4. Fixed: Developer sửa xong code và deploy bản vá lên môi trường QA.
5. Retest: Tester chạy lại đúng kịch bản lỗi để xác nhận bug đã hết chưa.
6. Closed: Tester xác nhận bug đã được sửa triệt để, đóng ticket.
7. Reopened: Tester chạy lại thấy lỗi vẫn còn, mở lại ticket kèm bằng chứng mới.
8. Rejected / Deferred: Lỗi bị từ chối (không phải lỗi) hoặc hoãn lại sang sprint sau.

Phân biệt Severity vs Priority:
- Severity (Mức độ nghiêm trọng kỹ thuật): Do Tester đánh giá dựa trên mức độ ảnh hưởng đến hệ thống (Crash, mất dữ liệu, tính năng chính tắc nghẽn).
- Priority (Độ ưu tiên sửa chữa kinh doanh): Do PM/PO đánh giá dựa trên mức độ cấp bách cần fix (liên quan đến khách hàng, thương hiệu, deadline).
- Ví dụ chéo nhau:
  * High Severity, Low Priority: Một tính năng ít người dùng ở màn hình cài đặt hiếm khi bấm bị crash app khi chạy trên Android 8 cũ.
  * Low Severity, High Priority: Logo công ty bị sai màu hoặc tên ngân hàng trên trang chủ viết sai chính tả (không crash app nhưng ảnh hưởng nghiêm trọng hình ảnh thương hiệu).
```

### Quy trình học & Tiến độ
- [ ] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W2D4"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [ ] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [ ] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.

---

## Ngày 5 — Báo cáo Tổng kết Kiểm thử (Test Summary Report) & Đóng gói Phát hành

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 2 — Ngày 5 — Báo cáo Tổng kết Kiểm thử & Đóng gói
Học phần: Core Trunk #2 — Viết Document & Quản lý Lỗi
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Nắm chắc kỹ năng tổng kết số liệu & phân tích rủi ro bàn giao)
Nền tảng học viên: Fresher, chuẩn bị chuyển sang Module 03 (SQL & Database Testing)

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Bản chất Test Summary Report [🌱 Foundation]: Mục đích tài liệu đóng gói; đối tượng tiếp nhận (PO, PM, Khách hàng); cơ sở ra quyết định Go/No-Go Release.
2. Các số liệu đo lường chất lượng cốt lõi [💡 Practical]: Tỷ lệ thực thi (Execution Rate), Tỷ lệ Pass/Fail, Mật độ lỗi (Defect Density), Biểu đồ phân bổ lỗi theo Severity.
3. Đánh giá rủi ro bàn giao [💡 Practical]: Cách tổng kết các lỗi chưa sửa (Open / Deferred Defects), đánh giá tác động và đề xuất giải pháp tạm thời (Workaround).
4. Tổng kết Module 02 & Sai lầm cần tránh [💡 Pitfalls]: Báo cáo số liệu sai lệch; giấu lỗi tồn đọng trước ngày Release; không lưu trữ tài liệu test phục vụ hồi quy sprint sau.

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- Automated Real-time Quality Metrics Dashboard: Hoãn lại cho chuyên đề TestOps → Track đích: Track 4 — CI/CD Pipeline & Test Operations
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [Issue Tracking System — Wikipedia](https://en.wikipedia.org/wiki/Issue_tracking_system)
- [Test Automation — Wikipedia](https://en.wikipedia.org/wiki/Test_automation)
#### 📝 Nguồn Text: Cấu Trúc Báo Cáo Tổng Kết Kiểm Thử (Test Summary Report) Chuẩn
```text
Cấu trúc Báo cáo Tổng kết Kiểm thử (Test Summary / Test Closure Report):
1. Project Information: Tên dự án, sprint, phiên bản phát hành (Version 1.2.0), ngày bắt đầu và kết thúc test.
2. Test Execution Summary:
   - Tổng số Test Cases được lên kế hoạch: 120
   - Số Test Cases đã chạy: 120 (100%)
   - Pass: 114 (95%)
   - Fail: 4 (3.3%)
   - Blocked: 2 (1.7%)
3. Defect Analysis:
   - Tổng số Bug phát hiện: 28
   - Số Bug đã Fix & Verify Closed: 24
   - Số Bug hoãn (Deferred - có thỏa thuận): 4 (thuộc loại Minor/Trivial)
   - Số Bug Blocker/Critical còn mở: 0
4. Scope Coverage & Exit Criteria Evaluation:
   - Đối chiếu với Exit Criteria trong Test Plan: Đạt mọi tiêu chuẩn phát hành.
5. Known Issues & Workarounds:
   - Danh sách 4 lỗi nhỏ chưa fix kèm hướng dẫn người dùng né lỗi tạm thời nếu gặp.
6. Recommendations (Khuyến nghị Go/No-Go):
   - QA Team khuyến nghị: ĐỒNG Ý PHÁT HÀNH (GO) theo đúng kế hoạch.
```

### Quy trình học & Tiến độ
- [ ] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W2D5"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [ ] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [ ] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.
