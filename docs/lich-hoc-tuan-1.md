# Lịch học Tuần 1: Khởi động Nền tảng Kiểm thử Phần mềm & STLC (Module 01)

> **Lộ trình:** [`docs/roadmap.md`](./roadmap.md) | **Học phần:** `Core Trunk #1 — Nền tảng Kiểm thử Phần mềm & STLC (ISTQB CTFL)`  
> **Chế độ:** `🌱 CORE-TRUNK` | **Trần độ sâu:** `🌱 Tư duy Kiểm thử` + `💡 Thực hành Vận dụng & Tránh lỗi`  
> **Thời gian:** 5 ngày học (W1D1 ➔ W1D5)  

---

## ✅ Ngày 1 — Bản chất Kiểm thử Phần mềm, Phân biệt Error - Bug - Failure & 7 Nguyên lý Vàng *(Đã hoàn thành & Ingest)*

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 1 — Ngày 1 — Bản chất Kiểm thử & 7 Nguyên lý Vàng
Học phần: Core Trunk #1 — Nền tảng Kiểm thử Phần mềm & STLC
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Tập trung bản chất & tư duy bắt lỗi, hoãn phần White-box chuyên sâu)
Nền tảng học viên: Fresher / Mới bắt đầu, mong muốn ví dụ thực tế và tình huống cụ thể

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Bản chất kiểm thử [🌱 Foundation]: Vì sao phần mềm có lỗi? Phân biệt rạch ròi Error (con người), Defect/Bug (trong code/tài liệu) và Failure (sự cố runtime).
2. 7 Nguyên lý kiểm thử vàng [🌱 Foundation]: Kiểm thử chứng minh có lỗi, kiểm thử cạn kiệt là bất khả thi, kiểm thử sớm, cụm lỗi (Defect clustering), nghịch lý thuốc trừ sâu...
3. Áp dụng thực tiễn [💡 Practical]: Tránh tư duy "chứng minh phần mềm không có lỗi"; cách giải thích cho Dev/PM khi phát hiện lỗi theo nguyên tắc khách quan.
4. Sai lầm phổ biến [💡 Pitfalls]: Ảo tưởng kiểm thử 100% trường hợp; không cập nhật bộ test dẫn đến lỗi lọt lưới.

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- White-box Testing & Độ đo Statement/Branch Coverage: Hoãn lại vì thuộc tầng kiểm thử mã nguồn sâu → Track đích: Track 2 — Enterprise Automation
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [Software Testing — Wikipedia](https://en.wikipedia.org/wiki/Software_testing)
- [Software Testing Basics — GeeksforGeeks](https://www.geeksforgeeks.org/software-testing-basics/)
#### 📝 Nguồn Text: Đúc kết 7 Nguyên lý Kiểm thử Vàng & Phân loại Lỗi ISTQB
```text
Tóm lược chuẩn ISTQB CTFL v4.0:
1. Error (Mistake): Hành động sai sót của con người (developer, analyst, user) dẫn đến lỗi trong sản phẩm.
2. Defect (Fault / Bug): Khuyết tật tồn tại trong tài liệu yêu cầu, thiết kế hoặc mã nguồn phần mềm.
3. Failure: Sự sai lệch giữa hành vi quan sát được của phần mềm khi chạy với hành vi mong đợi.
4. Bảy nguyên lý kiểm thử:
   - Nguyên lý 1: Kiểm thử chứng minh sự hiện diện của lỗi, không chứng minh phần mềm không có lỗi.
   - Nguyên lý 2: Kiểm thử cạn kiệt (Exhaustive testing) là bất khả thi, phải dựa vào phân tích rủi ro và độ ưu tiên.
   - Nguyên lý 3: Kiểm thử càng sớm càng tốt (Early testing) giúp tiết kiệm chi phí sửa lỗi gấp nhiều lần.
   - Nguyên lý 4: Khiếm khuyết thường tập trung theo cụm (Defect clustering) theo quy tắc Pareto 80/20.
   - Nguyên lý 5: Nghịch lý thuốc trừ sâu (Pesticide paradox): chạy đi chạy lại một bộ test sẽ không bắt thêm lỗi mới.
   - Nguyên lý 6: Kiểm thử phụ thuộc vào ngữ cảnh (Testing is context dependent).
   - Nguyên lý 7: Ảo tưởng về sự vắng bóng của lỗi (Absence-of-errors fallacy): phần mềm chạy không lỗi nhưng không đáp ứng đúng nhu cầu người dùng thì vẫn thất bại.
```

### Quy trình học & Tiến độ
- [x] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W1D1"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [x] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [x] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.

---

## Ngày 2 — Vòng đời Phát triển (SDLC) vs Vòng đời Kiểm thử (STLC) & Các Cấp độ Test

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 1 — Ngày 2 — SDLC vs STLC & Các Cấp độ Kiểm thử
Học phần: Core Trunk #1 — Nền tảng Kiểm thử Phần mềm & STLC
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Hiểu luồng quy trình & ranh giới trách nhiệm, hoãn CI/CD tự động)
Nền tảng học viên: Fresher, cần phân biệt rõ trách nhiệm của Dev và QA trong từng cấp độ

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Vòng đời SDLC & STLC [🌱 Foundation]: Các pha trong STLC (Requirement Analysis, Test Planning, Test Design, Environment Setup, Test Execution, Test Closure) tương ứng với Waterfall, V-Model và Agile/Scrum.
2. Bốn cấp độ kiểm thử [🌱 Foundation]: Unit Testing (Dev), Integration Testing (Dev & QA), System Testing (QA), Acceptance Testing / UAT (Khách hàng & User).
3. Ứng dụng thực tiễn [💡 Practical]: Khi nào QA bắt đầu tham gia dự án (Shift-Left Testing); cách phân định lỗi thuộc Unit, Integration hay System Test.
4. Sai lầm phổ biến [💡 Pitfalls]: QA chỉ ngồi chờ Dev code xong mới bắt đầu làm việc; nhầm lẫn giữa System Test và UAT.

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- CI/CD Pipeline Integration & Automated Gateways: Hoãn lại vì cần framework automation ổn định → Track đích: Track 4 — CI/CD Pipeline & Test Ops
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [Types of Software Testing — Atlassian](https://www.atlassian.com/continuous-delivery/software-testing/types-of-software-testing)
- [Types of Software Testing — GeeksforGeeks](https://www.geeksforgeeks.org/types-software-testing/)
#### 📝 Nguồn Text: Chuẩn Hóa Quy Trình STLC và 4 Cấp Độ Kiểm Thử
```text
Cấu trúc 6 pha chuẩn STLC:
1. Requirement Analysis: Đọc SRS/User Story, xác định phạm vi test, đặt câu hỏi làm rõ (Clarification).
2. Test Planning: Xác định chiến lược, Entry/Exit criteria, phân bổ tài nguyên, lập Test Plan.
3. Test Design: Thiết kế Test Scenarios, viết Test Cases chi tiết, chuẩn bị Test Data, lập ma trận RTM.
4. Test Environment Setup: Cấu hình môi trường kiểm thử (Staging/QA server, database, test tools).
5. Test Execution: Chạy test cases, ghi nhận kết quả Pass/Fail, log Bug lên Jira, re-test khi bug được fix.
6. Test Closure: Đánh giá Exit Criteria, phân tích số liệu Pass/Fail, viết Test Summary Report.

Phân định 4 cấp độ:
- Unit Test: Kiểm tra hàm, module đơn lẻ (chủ yếu do Developer thực hiện với JUnit/pytest).
- Integration Test: Kiểm tra sự giao tiếp giữa các module/service (API, DB, Message Queue).
- System Test: Kiểm tra toàn bộ hệ thống tích hợp hoàn chỉnh theo góc nhìn người dùng cuối (QA sở hữu chính).
- UAT (User Acceptance Test): Người dùng hoặc Product Owner nghiệm thu trước khi Release.
```

### Quy trình học & Tiến độ
- [ ] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W1D2"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [ ] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [ ] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.

---

## Ngày 3 — Kỹ thuật Phân vùng Tương đương (EP) & Phân tích Giá trị Biên (BVA)

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 1 — Ngày 3 — Phân vùng Tương đương & Phân tích Giá trị Biên
Học phần: Core Trunk #1 — Nền tảng Kiểm thử Phần mềm & STLC
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Làm chủ kỹ thuật thiết kế test case, hoãn kiểm thử tự động)
Nền tảng học viên: Fresher, cần bài tập thực hành cụ thể trên form Đăng ký và Giỏ hàng

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Nguyên lý Equivalence Partitioning (EP) [🌱 Foundation]: Phân chia tập dữ liệu đầu vào thành các vùng hợp lệ (Valid) và bất hợp lệ (Invalid); tại sao chỉ cần chọn 1 giá trị đại diện cho mỗi vùng.
2. Nguyên lý Boundary Value Analysis (BVA) [🌱 Foundation]: Tại sao lỗi thường xuất hiện ở biên? Kỹ thuật chọn 2 giá trị (Boundary, Just Outside) và 3 giá trị (Just Below, Boundary, Just Above).
3. Thực hành bài toán mẫu [💡 Practical]: Áp dụng EP và BVA thiết kế test case cho trường "Số tuổi" (18 - 60) và trường "Mật khẩu" (8 - 20 ký tự).
4. Sai lầm phổ biến [💡 Pitfalls]: Bỏ sót vùng biên bất hợp lệ; viết thừa thãi quá nhiều test case trong cùng một vùng tương đương gây lãng phí.

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- Combinatorial & Pairwise Testing: Hoãn lại cho các ma trận cấu hình phức tạp → Track đích: Track 2 — Enterprise Automation
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [Equivalence Partitioning — Wikipedia](https://en.wikipedia.org/wiki/Equivalence_partitioning)
- [Boundary-Value Analysis — Wikipedia](https://en.wikipedia.org/wiki/Boundary-value_analysis)
- [Equivalence Partitioning Method — GeeksforGeeks](https://www.geeksforgeeks.org/equivalence-partitioning-method/)
#### 📝 Nguồn Text: Phương Pháp Luận Thiết Kế Test Case EP & BVA Chuẩn ISTQB
```text
Kỹ thuật Equivalence Partitioning (EP):
- Giả định: Tất cả các giá trị trong cùng một phân vùng được hệ thống xử lý như nhau.
- Mục tiêu: Giảm thiểu số lượng test case mà vẫn đảm bảo độ bao phủ (coverage).
- Quy tắc: Mọi phân vùng hợp lệ (Valid) phải được kiểm tra; MỖI phân vùng bất hợp lệ (Invalid) phải được kiểm tra bằng một test case riêng biệt (không gộp nhiều lỗi invalid vào 1 test case).

Kỹ thuật Boundary Value Analysis (BVA):
- Nghiên cứu thực nghiệm chứng minh: Lập trình viên hay sai sót ở các toán tử so sánh (>, < thay vì >=, <=).
- Kỹ thuật 2 giá trị (2-value BVA): Biên (On the boundary) và Điểm lân cận ngoài (Just outside boundary).
- Kỹ thuật 3 giá trị (3-value BVA - chuẩn ISTQB v4): Điểm ngay trước biên (Just below), Điểm trên biên (Boundary), và Điểm ngay sau biên (Just above).
- Ví dụ trường tuổi từ 18 đến 60:
  * Vùng hợp lệ: [18, 60]. Vùng bất hợp lệ: < 18 và > 60.
  * Các giá trị biên cần test: 17 (invalid), 18 (valid), 19 (valid), 59 (valid), 60 (valid), 61 (invalid).
```

### Quy trình học & Tiến độ
- [ ] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W1D3"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [ ] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [ ] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.

---

## Ngày 4 — Bảng Quyết định (Decision Table) & Chuyển đổi Trạng thái (State Transition)

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 1 — Ngày 4 — Decision Table & State Transition Testing
Học phần: Core Trunk #1 — Nền tảng Kiểm thử Phần mềm & STLC
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Nắm vững kỹ thuật xử lý logic kết hợp & luồng trạng thái)
Nền tảng học viên: Fresher, cần bài tập thực hành thực tế về tính năng Khuyến mãi và Vòng đời Đơn hàng

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Bảng quyết định (Decision Table) [🌱 Foundation]: Cấu trúc gồm Conditions (Điều kiện) và Actions (Hành động); cách xác định số lượng quy tắc (Rules = 2^N) và kỹ thuật rút gọn bảng.
2. Chuyển đổi trạng thái (State Transition) [🌱 Foundation]: Khái niệm State (Trạng thái), Transition (Chuyển đổi), Event (Sự kiện), Action (Hành động); phân biệt chuyển đổi hợp lệ và bất hợp lệ.
3. Thực hành bài toán mẫu [💡 Practical]: Lập Decision Table cho bài toán Giảm giá (Khách VIP + Đơn > 500k); vẽ sơ đồ State Transition cho Vòng đời Đơn hàng (Chờ xác nhận ➔ Đang giao ➔ Hoàn thành / Hủy).
4. Sai lầm phổ biến [💡 Pitfalls]: Rút gọn bảng quyết định sai làm mất test case; bỏ quên kiểm tra các chuyển đổi trạng thái bất hợp lệ (Invalid Transitions).

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- State Machine Automated Model-Based Testing: Hoãn lại cho framework automation nâng cao → Track đích: Track 1 — Modern Web Automation
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [Decision Table — Wikipedia](https://en.wikipedia.org/wiki/Decision_table)
- [State Transition Testing — GeeksforGeeks](https://www.geeksforgeeks.org/state-transition-testing/)
#### 📝 Nguồn Text: Phương Pháp Luận Decision Table & State Transition Testing
```text
Bảng Quyết định (Decision Table Testing):
- Phù hợp nhất cho: Các yêu cầu chứa logic nghiệp vụ phức tạp với nhiều điều kiện kết hợp (If-Else lồng nhau).
- Cấu trúc 4 phần:
  1. Condition Stubs: Danh sách các điều kiện đầu vào.
  2. Action Stubs: Danh sách các kết quả/hành động tương ứng.
  3. Condition Entries: Giá trị True (T) / False (F) cho từng điều kiện.
  4. Action Entries: Hành động được thực thi (X) hay không (-).
- Mỗi cột (Column) đại diện cho một Quy tắc nghiệp vụ (Business Rule) = 1 Test Case độc lập.

Chuyển đổi Trạng thái (State Transition Testing):
- Phù hợp nhất cho: Các đối tượng có trạng thái thay đổi theo thời gian hoặc sự kiện (Đơn hàng, Tài khoản, Game, Thiết bị IoT).
- Bốn yếu tố cốt lõi:
  * Current State: Trạng thái hiện tại của hệ thống.
  * Event / Input: Tác nhân kích thích từ bên ngoài.
  * Action / Output: Phản hồi hoặc kết quả sinh ra.
  * Next State: Trạng thái mới sau khi chuyển đổi.
- Độ bao phủ kiểm thử (Coverage):
  * 0-switch coverage: Kiểm tra từng chuyển đổi trạng thái đơn lẻ.
  * 1-switch coverage: Kiểm tra chuỗi 2 chuyển đổi liên tiếp.
  * Kiểm tra chuyển đổi bất hợp lệ (Invalid Transitions): Thử thực hiện hành động không được phép ở trạng thái hiện tại (Ví dụ: Đơn hàng đã "Hủy" thì không được bấm "Giao hàng").
```

### Quy trình học & Tiến độ
- [ ] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W1D4"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [ ] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [ ] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.

---

## Ngày 5 — Kỹ thuật Đoán Lỗi (Error Guessing), Phân biệt Các Loại Test & Tổng kết Module 01

### Lesson Scope (Tự động ghép vào Configure Chat qua Antigravity — `≤ 1.400 ký tự`)
```text
Buổi học: Tuần 1 — Ngày 5 — Kỹ thuật Đoán Lỗi, Phân biệt Loại Test & Tổng kết
Học phần: Core Trunk #1 — Nền tảng Kiểm thử Phần mềm & STLC
Mode: 🌱 CORE-TRUNK
Depth ceiling: 🌱 Foundation & 💡 Practical (Nắm chắc kỹ thuật kinh nghiệm, phân biệt loại test & tổng kết)
Nền tảng học viên: Fresher, chuẩn bị chuyển sang Module 02 (Viết Document & Quản lý Bug)

✅ CHECKLIST HÔM NAY (CẦN GIẢNG TRONG /OUTLINE & /TEACH):
1. Kiểm thử dựa trên kinh nghiệm [🌱 Foundation]: Error Guessing (Đoán lỗi dựa trên kinh nghiệm lỗi thường gặp), Checklist-based testing, Exploratory Testing (Kiểm thử thăm dò có định hướng).
2. Phân biệt các loại test dễ nhầm lẫn [💡 Practical]: Smoke Testing (Bản build có sống không?) vs Sanity Testing (Tính năng sửa có hoạt động không?); Regression Testing vs Retesting.
3. Functional vs Non-functional Testing [💡 Practical]: Kiểm thử chức năng làm gì vs Kiểm thử phi chức năng (Hiệu năng, Bảo mật, Tương thích).
4. Tổng kết Module 01 & Sai lầm cần tránh [💡 Pitfalls]: Tổng kết 4 kỹ thuật Test Design; cạm bẫy phụ thuộc cảm tính khi dùng Error Guessing mà bỏ qua phương pháp hình thức.

🎒 DEEP-DIVE BACKLOG (KHÔNG GIẢNG HÔM NAY — BẮT BUỘC XUẤT RA Ở CUỐI /OUTLINE & /EXPORT):
- Performance Testing & Security Testing Chuyên sâu: Hoãn lại cho chuyên đề phi chức năng nâng cao → Track đích: Track 5 — Mobile & Performance Testing
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ đủ 4 loại nguồn)
- [Exploratory Testing — Wikipedia](https://en.wikipedia.org/wiki/Exploratory_testing)
- [Smoke Testing (Software) — Wikipedia](https://en.wikipedia.org/wiki/Smoke_testing_%28software%29)
#### 📝 Nguồn Text: Phân Biệt Các Loại Hình Kiểm Thử & Kỹ Thuật Kinh Nghiệm
```text
Kiểm thử dựa trên kinh nghiệm (Experience-based Testing):
1. Error Guessing: Liệt kê các lỗi lập trình viên thường mắc phải (nhập chuỗi rỗng, khoảng trắng đầu/cuối, ký tự đặc biệt SQL/HTML, số âm, tràn số, mất kết nối mạng giữa chừng).
2. Exploratory Testing: Thiết kế test và thực thi test diễn ra đồng thời. Sử dụng "Test Charter" để định hướng thời gian và mục tiêu (Session-based test management).
3. Checklist-based: Dùng danh sách kiểm tra các tiêu chuẩn bắt buộc cho từng màn hình/tính năng.

Phân biệt 4 khái niệm dễ nhầm lẫn:
- Retesting: Chạy lại chính xác test case đã từng bị Fail để xác nhận Bug đã được Developer fix thành công hay chưa.
- Regression Testing (Kiểm thử hồi quy): Chạy lại bộ test cases của các tính năng cũ để đảm bảo việc sửa bug hoặc thêm code mới không làm hỏng tính năng đang chạy ổn định.
- Smoke Testing (Build Verification Test): Kiểm tra các luồng nghiệp vụ cơ bản và cốt lõi nhất của bản build mới xem có đủ ổn định để đội test tiến hành test chi tiết hay không.
- Sanity Testing: Kiểm tra tập trung và chuyên sâu vào tính năng vừa được chỉnh sửa sau bản fix để xác nhận logic hoạt động đúng trước khi cho phép test mở rộng.
```

### Quy trình học & Tiến độ
- [ ] **Bước 1:** Khởi tạo buổi học bằng lệnh *"Tạo bài W1D5"* để Antigravity nạp nguồn, cấu hình Configure Chat và chạy sẵn `/outline`.
- [ ] **Bước 2:** Học `/teach` từng mục và trả lời câu hỏi kiểm tra trên Antigravity hoặc link NotebookLM Web.
- [ ] **Bước 3:** Nhắn *"kết bài"* để tự động xuất `/export`, lưu `raw/` và chạy quy trình đồng bộ wiki.
