---
title: Hub Track 4 — CI/CD Pipeline & Test Operations (GitHub Actions & Jenkins)
type: hub
track: track-4-cicd-pipeline-testops
level: expert
status: in-progress
confidence: high
domain: QA & Quality Engineering
created: 2026-11-27
updated: 2026-11-27
---

# 🚀 Track 4: CI/CD Pipeline & Test Operations (Tầng 1)

> **Điều hướng:** [[00-master-hub|🏛️ Master Hub]] ➔ **🚀 00-hub-track-4**  
> **Lộ trình:** [`docs/roadmap.md`](../../docs/roadmap.md) | **Giai đoạn:** `🚀 TRACK-DEEP-DIVE`  
> **Trần độ sâu:** `🌱 Foundation` ➔ `💡 Practical` ➔ `👑 Expert (Kiến trúc Framework, Tối ưu & CI/CD)`

---

## 🎯 Mục tiêu Chuyên đề

Tích hợp toàn diện các bài test tự động vào chu trình phát triển liên tục (**CI/CD Pipeline với GitHub Actions & Jenkins**):
- Git flow chuẩn cho QA team, chiến lược branching và review pull request mã kiểm thử.
- Xây dựng GitHub Actions workflows tự động trigger test suite khi có code mới.
- Cấu hình Jenkins Pipeline: Trigger kiểm thử định kỳ (*Nightly builds*), chạy headless trong Docker container.
- Quản lý quy trình kiểm thử đồng bộ với Jira Xray / Zephyr và tự động gửi thông báo kết quả qua Slack / Teams.

---

## 📋 Danh mục Học phần & Trả nợ Backlog

- **Trạng thái:** *Sẽ được kích hoạt sau khi hoàn thành Giai đoạn 1 (Core Trunk).*
- **Backlog tiếp nhận từ Core Trunk:**
  - Risk-based Testing Strategy & Test Optimization (từ Module 01).
  - Automated Test Management với Jira Xray & Zephyr (từ Module 02).
  - CI/CD Automated Test Gateways (từ Module 02).
