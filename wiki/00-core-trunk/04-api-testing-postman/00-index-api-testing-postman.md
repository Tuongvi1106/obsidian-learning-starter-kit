---
title: Bảng Danh mục Module 04 — Kiểm thử API Thực chiến với Postman
type: index
track: core-trunk-hoc-phan-4
level: practical
status: in-progress
confidence: high
domain: QA & Quality Engineering
created: 2026-11-25
updated: 2026-11-25
---

# 📋 Bảng Danh mục Module 04 — Kiểm thử API Thực chiến với Postman

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ [[00-hub-core-trunk|🌱 Core Trunk]] ➔ **📋 00-index-api-testing-postman**  
> **Lộ trình:** [`docs/roadmap.md`](../../../docs/roadmap.md)  
> **Trần độ sâu:** `🌱 Tư duy Kiểm thử` + `💡 Thực hành Vận dụng & Tránh lỗi`

---

## 🧭 Lộ trình Kiến thức của Học phần (Curriculum Scope)

- [ ] **4.1 Tổng quan về API & Kiến trúc RESTful:** Khái niệm API, kiến trúc Client-Server, các nguyên lý REST (Stateless, Uniform Interface, Resource-based URI).
- [ ] **4.2 Cấu trúc HTTP Request:** Các phương thức HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`); Path parameters vs Query parameters; Request Headers; Request Body (JSON, form-data, raw).
- [ ] **4.3 Cấu trúc HTTP Response:** Mã trạng thái HTTP (2xx Thành công, 3xx Chuyển hướng, 4xx Lỗi phía Client, 5xx Lỗi phía Server); Response Body và Response Headers.
- [ ] **4.4 Cơ chế Xác thực & Phân quyền (Authentication & Authorization):** API Key, Basic Auth, Bearer Token (JWT - cấu trúc Header/Payload/Signature), quy trình OAuth 2.0 cơ bản.
- [ ] **4.5 Thiết kế Kịch bản Test API:** Kiểm thử chức năng (Positive/Negative input, Boundary payload), kiểm thử phân quyền, kiểm tra tính toàn vẹn dữ liệu và xử lý lỗi hệ thống.
- [ ] **4.6 Quản lý Collections & Biến trong Postman:** Tạo và tổ chức Postman Collections; quản lý Environments (Dev, Staging, Production); sử dụng các cấp độ biến (Global, Environment, Collection).
- [ ] **4.7 Viết Test Script Tự động trong Postman:** Sử dụng cú pháp Chai Assertion (`pm.response.to.have.status`, `pm.expect`); trích xuất dữ liệu tự động (Token Chaining) giữa các request; kiểm tra cấu trúc JSON Schema.
- [ ] **4.8 Tự động hóa với Collection Runner & Newman:** Chạy hàng loạt kịch bản kiểm thử tự động với dữ liệu từ file CSV/JSON (Data-driven testing); chạy kiểm thử bằng dòng lệnh Newman CLI.

---

## 📚 Bảng 1: Danh mục Bài học Cốt lõi (`concept-*` & `compare-*`)

| STT | Bài viết | Phân loại | Tầng độ sâu | Tóm tắt nội dung | Trạng thái |
|:---:|---|:---:|:---:|---|:---:|
| 1 | `concept-kien-truc-restful-api-va-http` | `concept` | `🌱 Foundation` | Bản chất API, nguyên lý RESTful, HTTP Request/Response và Status Codes | *Chờ ingest* |
| 2 | `concept-xac-thuc-api-bearer-token-jwt` | `concept` | `🌱 Foundation` | Cơ chế xác thực API Key, Bearer Token (JWT) và phân quyền | *Chờ ingest* |
| 3 | `concept-thiet-ke-test-case-api` | `concept` | `💡 Practical` | Chiến lược thiết kế test case API bao phủ boundary, header, payload và status | *Chờ ingest* |
| 4 | `concept-postman-collections-va-environment-variables` | `concept` | `💡 Practical` | Quản lý Collections, biến môi trường và chaining token tự động | *Chờ ingest* |
| 5 | `concept-viet-test-script-postman-va-newman` | `concept` | `💡 Practical` | Viết assertion script với thư viện Chai trong Postman và chạy bằng Newman CLI | *Chờ ingest* |

---

## 🎒 Bảng 2: Danh mục Chủ đề Chuyên sâu Vượt trần (`backlog-*`)

| STT | Chủ đề Chuyên sâu | Track Đích | Tầng Độ Sâu | Lý do Hoãn & Ghi chú |
|:---:|---|:---:|:---:|---|
| 1 | `backlog-restassured-code-based-api-framework` | **Track 3** | `👑 Expert` | Xây dựng framework test API tự động hóa bằng code Java RestAssured |
| 2 | `backlog-mock-server-va-contract-testing` | **Track 3** | `👑 Expert` | Kỹ thuật giả lập Mock Server và kiểm thử hợp đồng API (Pact) trong Microservices |

---

## 📂 Bảng 3: Hồ sơ Tài liệu Nguồn (`source-*`)

| STT | Mã Nguồn | Tên Tài liệu | Nguồn Gốc | Ngày Đưa Vào |
|:---:|---|---|---|:---:|
| 1 | `source-postman-learning-center` | Postman Official Learning Center Documentation | Postman Official | 2026-11-25 |
| 2 | `source-restful-api-standards` | RESTful API Design & HTTP/1.1 Specification (RFC 7231) | IETF Standards | 2026-11-25 |
