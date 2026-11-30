# 🗺️ Lộ trình Học tập Tổng thể (Master Roadmap) — QA & Quality Engineering

> **Hồ sơ định chuẩn đầu ra:** Xem chi tiết tại [`docs/scope-benchmark.md`](./scope-benchmark.md) (Đối chiếu 15+ JD tuyển dụng thực tế năm 2025–2026 tại VN & APAC).  
> **Mục tiêu tối thượng:** Đào tạo từ con số 0 / Fresher trở thành **Junior QA vững vàng thực chiến** (nắm chắc Manual, Test Design, Bug Life Cycle, SQL, Postman API) và mở rộng thành **Automation / Fullstack QA** (Playwright & Selenium, CI/CD).  
> **Nguyên tắc phân tầng:** Giai đoạn 1 (`🌱 CORE-TRUNK`) tập trung vào bản chất và ứng dụng thực tế (trần độ sâu `🌱` + `💡`). Mọi chủ đề chuyên sâu phức tạp được chuyển vào `🎒 Deep-Dive Backlog` và giải quyết dứt điểm tại Giai đoạn 2 (`🚀 TRACK-DEEP-DIVE`).

---

## 🧭 Tổng quan Hai Giai đoạn Học tập

```mermaid
flowchart TD
    subgraph S1["🌱 Giai đoạn 1: CORE-TRUNK (Nền tảng Cốt lõi — 80% Nhu cầu Đi làm)"]
        M1["Module 01: Nền tảng Kiểm thử & STLC/SDLC<br/>(Chuẩn ISTQB CTFL)"]
        M2["Module 02: Viết Document & Quản lý Lỗi<br/>(Test Plan, Test Case, Jira)"]
        M3["Module 03: SQL & Database Testing<br/>(Data Verification & Integrity)"]
        M4["Module 04: API Testing Thực chiến<br/>(Postman & Assertion Scripting)"]
        M5["Module 05: Tư duy Lập trình & Nền tảng Automation<br/>(OOP, Locators, POM)"]
        M1 --> M2 --> M3 --> M4 --> M5
    end

    subgraph S2["🚀 Giai đoạn 2: TRACK-DEEP-DIVE (Chuyên sâu & Nâng tầm Chuyên gia)"]
        T1["Track 1: Modern Web Automation<br/>(Playwright & TypeScript)"]
        T2["Track 2: Enterprise Automation<br/>(Java + Selenium + TestNG + Cucumber)"]
        T3["Track 3: API Automation Framework<br/>(RestAssured & Playwright API)"]
        T4["Track 4: CI/CD Pipeline & Test Ops<br/>(GitHub Actions, Jenkins, Docker)"]
        T5["Track 5: Mobile & Performance Testing<br/>(Appium & Apache JMeter)"]
    end

    M5 -.-> T1
    M5 -.-> T2
    M4 -.-> T3
    M5 -.-> T4
    M2 -.-> T5
```

---

## Giai đoạn 1: `🌱 CORE-TRUNK` (Nền tảng Cốt lõi — 5 Học phần)

> **Trần độ sâu:** `🌱 Tư duy Kiểm thử & Bản chất Hệ thống` + `💡 Thiết kế Test Case & Thực hành Thực tế`.  
> **Thời lượng ước tính:** ~4–6 tuần (5 buổi/tuần, 1.5–2h/buổi).

### Module 01: Nền tảng Kiểm thử Phần mềm & STLC/SDLC (Chuẩn ISTQB CTFL)
- **Mục tiêu:** Xây dựng tư duy chất lượng chuẩn quốc tế, phân biệt rõ bản chất các loại lỗi và làm chủ các kỹ thuật thiết kế test case cốt lõi.
- **Nội dung chính:**
  - 1.1 Khái niệm kiểm thử phần mềm, tại sao phần mềm có lỗi? Phân biệt: *Error (Mistake)*, *Defect (Fault/Bug)*, và *Failure*.
  - 1.2 Bảy nguyên lý kiểm thử phần mềm (7 Testing Principles) và ý nghĩa thực tiễn.
  - 1.3 Quy trình STLC (Software Testing Life Cycle) trong các mô hình SDLC (Waterfall, V-Model, Agile/Scrum).
  - 1.4 Các cấp độ kiểm thử (Levels of Testing): Unit Test, Integration Test, System Test, Acceptance Test (UAT).
  - 1.5 Các loại kiểm thử (Types of Testing): Functional vs Non-functional, Smoke vs Sanity, Regression vs Retest.
  - 1.6 Kỹ thuật Black-box Test Design cốt lõi: Phân vùng tương đương (Equivalence Partitioning) & Phân tích giá trị biên (Boundary Value Analysis).
  - 1.7 Kỹ thuật Black-box nâng cao: Bảng quyết định (Decision Table Testing) & Chuyển đổi trạng thái (State Transition Testing).
  - 1.8 Kỹ thuật kiểm thử dựa trên kinh nghiệm: Error Guessing, Checklist-based, Exploratory Testing.
- **🎒 Backlog hoãn sang Track:** White-box Test Techniques (Statement/Branch Coverage) ➔ Chuyển sang *Track 2*; Risk-based Testing nâng cao ➔ Chuyển sang *Track 4*.

### Module 02: Kỹ năng Viết Document & Quy trình Quản lý Lỗi Chuẩn Doanh nghiệp
- **Mục tiêu:** Thành thạo trọn bộ kỹ năng viết tài liệu kiểm thử chuẩn doanh nghiệp, đọc hiểu yêu cầu và tracking lỗi trên Jira.
- **Nội dung chính:**
  - 2.1 Đọc hiểu tài liệu yêu cầu (SRS, User Story, Acceptance Criteria - AC) và kỹ thuật đặt câu hỏi làm rõ (Clarification).
  - 2.2 Ma trận truy xuất nguồn gốc yêu cầu (RTM — Requirement Traceability Matrix).
  - 2.3 Cấu trúc & Kỹ thuật viết Test Scenario bao quát các luồng nghiệp vụ.
  - 2.4 Quy chuẩn viết Test Case chi tiết (Test Case ID, Description, Pre-conditions, Test Steps, Test Data, Expected vs Actual Results) cho cả Positive, Negative và Edge cases.
  - 2.5 Kế hoạch kiểm thử (Test Plan): Entry Criteria, Exit Criteria, phạm vi (Scope in/out), phân bổ tài nguyên & rủi ro.
  - 2.6 Vòng đời lỗi phần mềm (Bug Life Cycle): New ➔ Assigned ➔ Open ➔ Fixed ➔ Retest ➔ Closed / Reopened.
  - 2.7 Nghệ thuật viết Bug Report "chuẩn không cần chỉnh" trên Jira: Summary súc tích, Steps to reproduce, Logs/Screenshots, Severity vs Priority.
  - 2.8 Báo cáo tổng kết kiểm thử (Test Summary / Closure Report) và đánh giá chất lượng bản phát hành.
- **🎒 Backlog hoãn sang Track:** Quản lý quy trình kiểm thử trong môi trường CI/CD tự động ➔ Chuyển sang *Track 4*.

### Module 03: SQL & Kiểm thử Dữ liệu Backend (Database Testing)
- **Mục tiêu:** Làm chủ các câu lệnh truy vấn dữ liệu quan hệ, kiểm tra tính toàn vẹn của dữ liệu và phục vụ chuẩn bị dữ liệu kiểm thử (Data Setup).
- **Nội dung chính:**
  - 3.1 Vai trò của Database Testing trong quy trình QA; cấu trúc cơ sở dữ liệu quan hệ (RDBMS).
  - 3.2 Truy vấn cơ bản: `SELECT`, `DISTINCT`, lọc dữ liệu với `WHERE`, toán tử `AND`, `OR`, `IN`, `BETWEEN`, `LIKE`.
  - 3.3 Sắp xếp và phân trang: `ORDER BY`, `LIMIT`, `OFFSET`.
  - 3.4 Hàm tổng hợp & gom nhóm: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`.
  - 3.5 Liên kết đa bảng (Joins): `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` để kiểm tra dữ liệu quan hệ nghiệp vụ.
  - 3.6 Các thao tác dữ liệu: `INSERT`, `UPDATE`, `DELETE` và lưu ý an toàn giao dịch (`TRANSACTION`, `COMMIT`, `ROLLBACK`).
  - 3.7 Chiến lược kiểm tra tính toàn vẹn dữ liệu (Data Integrity, Constraints, Foreign Keys) và đối chiếu UI/API với DB.
- **🎒 Backlog hoãn sang Track:** Tối ưu hóa truy vấn nâng cao (Index, Execution Plan) & NoSQL Testing ➔ Chuyển sang *Track 3*.

### Module 04: Kiểm thử API Thực chiến với Postman (Manual & Tự động hóa nhẹ)
- **Mục tiêu:** Hiểu sâu kiến trúc client-server, nắm vững giao thức HTTP/REST, làm chủ Postman để test API cả thủ công lẫn viết script assertion tự động.
- **Nội dung chính:**
  - 4.1 Tổng quan về API và kiến trúc RESTful (Client-Server, Stateless, Cacheable).
  - 4.2 Cấu trúc HTTP Request: Methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), URL/Path Params, Query Params, Headers, Body (JSON/Form-data).
  - 4.3 Cấu trúc HTTP Response: Status Codes (2xx Success, 3xx Redirect, 4xx Client Error, 5xx Server Error), Response Body, Response Headers.
  - 4.4 Xác thực trong API: API Key, Basic Auth, Bearer Token (JWT), OAuth 2.0 flow cơ bản.
  - 4.5 Thiết kế Test Case cho API: Kiểm tra dữ liệu đúng/sai, boundary payload, validate schema, header/auth, status codes.
  - 4.6 Thực hành Postman: Quản lý Collections, Environments (Dev/Staging/Prod), Variables (Global, Environment, Collection).
  - 4.7 Viết Test Script tự động trong Postman bằng JavaScript (pm.response, pm.expect, chuỗi gọi API truyền token tự động).
  - 4.8 Chạy tự động Collection Runner và tích hợp CLI với Newman.
- **🎒 Backlog hoãn sang Track:** Xây dựng Framework API Automation độc lập với RestAssured / Playwright API ➔ Chuyển sang *Track 3*; Mock server & Contract testing ➔ Chuyển sang *Track 3*.

### Module 05: Tư duy Lập trình & Nền tảng Automation Testing (Bao quát 2 Hệ sinh thái)
- **Mục tiêu:** Xây dựng tư duy lập trình hướng đối tượng (OOP), hiểu cơ chế hoạt động của trình duyệt và DOM, nắm vững chiến lược bắt locator và kiến trúc Page Object Model.
- **Nội dung chính:**
  - 5.1 Bản chất của Automation Testing: Khi nào nên automate? Kim tự tháp kiểm thử (Test Pyramid) và ROI của Automation.
  - 5.2 Nền tảng lập trình cho QA: Biến, kiểu dữ liệu, cấu trúc rẽ nhánh, vòng lặp, mảng/danh sách (so sánh Java và TypeScript/Python).
  - 5.3 Tư duy Hướng đối tượng (OOP) ứng dụng trong Test: Class, Object, Encapsulation, Inheritance, Polymorphism, Abstraction.
  - 5.4 Cấu trúc Web & DOM: HTML tree, CSS attributes, cơ chế render của trình duyệt.
  - 5.5 Chiến lược Locators thực chiến: CSS Selector cơ bản đến nâng cao; XPath (Absolute vs Relative, XPath axes) — cách bắt locator bền vững, chống gãy khi UI thay đổi.
  - 5.6 Cơ chế chờ trong Automation: Thread.sleep (tại sao là anti-pattern?), Implicit Wait vs Explicit Wait vs Fluent Wait vs Auto-waiting.
  - 5.7 Kiến trúc Page Object Model (POM): Tách biệt giữa cấu trúc trang (Locators & Actions) và kịch bản kiểm thử (Test Cases).
- **🎒 Backlog hoãn sang Track:** Thiết kế Complete Framework từ số 0 với Playwright ➔ Chuyển sang *Track 1*; Thiết kế Framework với Selenium & TestNG ➔ Chuyển sang *Track 2*.

---

## Giai đoạn 2: `🚀 TRACK-DEEP-DIVE` (Chuyên đề Nâng cao & Trả nợ Backlog)

> **Mở khóa đủ 3 tầng:** `🌱 Foundation` ➔ `💡 Practical` ➔ `👑 Expert (Kiến trúc, Tối ưu & Đánh đổi Chiến lược)`.
> **Nguyên tắc Thực thi 4 Trụ cột:** Hoàn tất **Cụm `Core Trunk` Phụ Thuộc Trực Tiếp** trước khi đi dọc dứt điểm 100% từng Track; mỗi học phần chuẩn hóa theo bội số **5 buổi** (tự động tách `2 tuần = 10 buổi` nếu gánh Backlog dày).

### Track 1: Modern Web Automation với Playwright (TypeScript/JavaScript)
- **🔗 Cụm Core Trunk Phụ Thuộc Trực Tiếp:** `Module 01` (Test Design), `Module 02` (Test Case & Bug Flow), `Module 04` (HTTP/REST nền tảng cho Network Mocking & Intercept API), `Module 05` (OOP, DOM, Locators & POM).
- Cài đặt dự án Playwright, cấu hình `playwright.config.ts`, cơ chế Auto-waiting và isolation context.
- Thực hành xây dựng POM framework hoàn chỉnh: BasePage, Component Objects, Fixtures, Test hooks.
- Xử lý các tình huống phức tạp: Iframe, Shadow DOM, Drag & Drop, File Upload/Download, Multiple Tabs/Windows.
- Mocking Network & Intercept API trong Playwright để test UI độc lập.
- Parallel execution, Trace Viewer, Video/Screenshot on failure và xuất báo cáo Allure Report.

### Track 2: Enterprise Automation với Java + Selenium WebDriver 4 & TestNG/Cucumber
- **🔗 Cụm Core Trunk Phụ Thuộc Trực Tiếp:** `Module 01` (Test Design & nền tảng kiểm thử hộp trắng), `Module 02` (Test Case & Acceptance Criteria cho BDD Gherkin), `Module 05` (OOP Java, Locators, Explicit/Fluent Wait & POM).
- Cấu hình dự án với Maven / Gradle, cài đặt Selenium 4 và các Browser Drivers.
- TestNG framework: Annotations (`@Test`, `@BeforeMethod`, `@DataProvider`), Assertions, Groups, Parallel test execution.
- Triển khai kiến trúc Clean POM, tách biệt Data Provider (Excel/JSON) và ExtentReports/Allure.
- Hành vi BDD với Cucumber: Viết Feature files bằng Gherkin (`Given - When - Then`), Step Definitions, Scenario Outlines.
- Xử lý White-box test techniques và tương tác nâng cao với Actions Class, JavaScriptExecutor.

### Track 3: API Automation Framework Chuyên sâu (RestAssured & Playwright API)
- **🔗 Cụm Core Trunk Phụ Thuộc Trực Tiếp:** `Module 01` (EP/BVA cho Payload), `Module 03` (SQL & Data Integrity nền tảng cho Database Verification), `Module 04` (RESTful API, Auth & Postman), `Module 05` (OOP & Tư duy lập trình Framework).
- Thiết kế Framework kiểm thử API độc lập bằng RestAssured (Java) hoặc Playwright Request Context (TypeScript).
- Serialization & Deserialization: Ánh xạ POJO / TypeScript Interfaces với JSON payload qua Jackson / Gson.
- Tự động hóa kiểm tra Schema (JSON Schema Validation) và xác thực OAuth2 / SSO phức tạp.
- Xây dựng Mock Server (WireMock / Prism) và Contract Testing (Pact).
- NoSQL Database verification (MongoDB / Redis) trong quy trình test API.

### Track 4: CI/CD Pipeline & Test Operations (GitHub Actions & Jenkins)
- **🔗 Cụm Core Trunk Phụ Thuộc Trực Tiếp:** `Module 01` (STLC & Risk-based Testing nền tảng), `Module 02` (Test Plan, Entry/Exit Criteria & Reporting), `Module 04` (Newman CLI), `Module 05` (Nền tảng Automation để tích hợp chạy tự động trên Pipeline).
- Git Flow cho QA team: Branching strategy, Pull Request review cho test code, merge conflicts.
- Xây dựng GitHub Actions Workflow tự động chạy test khi có commit/pull request mới.
- Cấu hình Jenkins Pipeline: Trigger test định kỳ (Cron / Nightly build), tích hợp Docker container chạy test headless.
- Gửi thông báo kết quả tự động qua Slack, Microsoft Teams, Email kèm Dashboard kết quả.
- Quản lý chiến lược Risk-based testing và tối ưu hóa thời gian chạy Regression Test.

### Track 5: Mobile Testing (Appium) & Performance Testing Căn bản (Apache JMeter)
- **🔗 Cụm Core Trunk Phụ Thuộc Trực Tiếp:** `Module 01` (Functional vs Non-functional Testing), `Module 02` (Test Scenario & Device Matrix), `Module 04` (HTTP Request/Response cho JMeter Sampler), `Module 05` (Locators & Automation căn bản cho Appium).
- Tổng quan kiểm thử Mobile: Native app, Hybrid app, Mobile Web, ma trận phân mảnh thiết bị.
- Căn bản về Appium: Appium Server, Desired Capabilities, kết nối thiết bị thật (Android/iOS) và Emulator/Simulator.
- Căn bản về Performance Testing: Throughput, Response Time, Concurrent Users, Latency.
- Sử dụng Apache JMeter: Thread Group, HTTP Request Sampler, Listeners, Assertions, phân tích kết quả Load Test cơ bản.

---

## 🎒 Bảng Ánh xạ Deep-Dive Backlog (Core Trunk ➔ Track đích)

| Chủ đề trong Core Trunk | Lý do hoãn (Trần Core Trunk) | Track Đích | Tầng Độ Sâu |
|---|---|:---:|:---:|
| **White-box Testing (Branch/Statement Coverage)** | Thuộc phạm vi chuyên sâu kiểm thử mã nguồn | **Track 2** | `👑 Expert` |
| **Complete Playwright Test Framework** | Cần kỹ năng code framework hoàn chỉnh | **Track 1** | `💡` ➔ `👑` |
| **Selenium WebDriver 4 + BDD Cucumber** | Cần kiến trúc enterprise framework bài bản | **Track 2** | `💡` ➔ `👑` |
| **RestAssured Standalone Framework** | Nâng cao từ Postman lên code-based API testing | **Track 3** | `💡` ➔ `👑` |
| **CI/CD Pipeline với GitHub Actions / Jenkins** | Đòi hỏi test framework đã ổn định trước | **Track 4** | `💡` ➔ `👑` |
| **Mock Servers & Contract Testing (Pact)** | Tầng cao trong kiến trúc Microservices testing | **Track 3** | `👑 Expert` |
| **Mobile App Testing với Appium** | Chuyên biệt cho ứng dụng di động | **Track 5** | `💡` ➔ `👑` |
| **Performance Testing với JMeter** | Kiểm thử phi chức năng nâng cao | **Track 5** | `💡 Practical` |
