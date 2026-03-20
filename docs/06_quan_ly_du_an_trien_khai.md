# QUẢN LÝ TASK & CHI PHÍ DỰ ÁN TRIỂN KHAI

## HỆ THỐNG QUẢN LÝ SẢN XUẤT NỘI THẤT [TÊN CÔNG TY]

**Phiên bản:** 1.0  
**Ngày lập:** 18/03/2026  
**Mục đích:** Kiểm soát task, chi phí, tiến độ của chính dự án triển khai phần mềm  

---

## MỤC LỤC

1. [Phạm vi tài liệu](#1-phạm-vi-tài-liệu)
2. [Cấu trúc thanh toán theo Milestone](#2-cấu-trúc-thanh-toán-theo-milestone)
3. [Quản lý Task theo Sprint](#3-quản-lý-task-theo-sprint)
4. [Kiểm soát chi phí - EVM](#4-kiểm-soát-chi-phí---evm)
5. [Quản lý Scope Change](#5-quản-lý-scope-change)
6. [Báo cáo & Review](#6-báo-cáo--review)

---

## 1. PHẠM VI TÀI LIỆU

### 1.1 Phân biệt 2 lớp quản lý

Dự án này có **2 lớp chi phí** cần kiểm soát riêng:

| | Lớp 1: Chi phí triển khai | Lớp 2: Chi phí sản xuất |
|---|---|---|
| **Là gì** | Chi phí để xây dựng hệ thống Odoo | Chi phí sản xuất nội thất (NVL, nhân công...) |
| **Ai chịu** | Ngân sách dự án CNTT | Ngân sách từng đơn hàng |
| **Khi nào** | 6 tháng triển khai | Liên tục khi hệ thống vận hành |
| **Kiểm soát bằng** | **Tài liệu này (06)** | Odoo Budget + Analytic (QT-08) |
| **Ngân sách** | ~548-723 triệu VNĐ | Theo từng dự án nội thất |

**Tài liệu này tập trung vào Lớp 1** - kiểm soát chi phí và task của dự án triển khai phần mềm.

---

## 2. CẤU TRÚC THANH TOÁN THEO MILESTONE

### 2.1 Bảng Milestone & Thanh toán

| # | Milestone | Thời điểm | % Thanh toán | Số tiền (ước tính*) | Điều kiện thanh toán |
|---|-----------|-----------|:---:|---|---|
| M0 | Ký hợp đồng | Ngày ký | **20%** | ~127 triệu | Hợp đồng ký, SOW đã thống nhất |
| M1 | Foundation + CRM Pipeline | Cuối tháng 1 | **15%** | ~95 triệu | Odoo chạy, CRM 8 stages, Sales + Accounting cấu hình xong |
| M2 | Manufacturing Core | Cuối tháng 2 | **20%** | ~127 triệu | MO → 10 WO → Shop Floor hoạt động trên tablet |
| M3 | QR + Quality | Cuối tháng 3 | **15%** | ~95 triệu | QR scan hoạt động, Quality Check tại 5 khâu |
| M4 | Cost & Budget | Cuối tháng 4 | **15%** | ~95 triệu | Analytic 3 cấp, Budget tracking, Dashboard |
| M5 | UAT Sign-off + Go-live | Cuối tháng 6 | **15%** | ~95 triệu | UAT pass ≥ 90%, Go-live thành công |
| | **TỔNG** | | **100%** | **~635 triệu** | |

> *Số tiền ước tính dựa trên ngân sách trung bình 635 triệu VNĐ, điều chỉnh theo hợp đồng thực tế.

### 2.2 Quy trình nghiệm thu Milestone

```
Dev team hoàn thành
        │
        ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ Demo cho         │     │ Stakeholders     │     │ Thanh toán       │
│ Stakeholders     │────▶│ ký nghiệm thu   │────▶│ theo %           │
│ (Sprint Review)  │     │ Milestone        │     │                  │
└──────────────────┘     └────────┬─────────┘     └──────────────────┘
                                  │
                           ┌──────┴──────┐
                           ▼             ▼
                     ┌──────────┐  ┌──────────┐
                     │ PASS     │  │ FAIL     │
                     │ Đạt tiêu │  │ Sửa lỗi │
                     │ chí      │  │ Demo lại │
                     └──────────┘  └──────────┘
```

### 2.3 Điều kiện thanh toán chi tiết

| Milestone | Checklist nghiệm thu |
|---|---|
| **M0** | ☐ SOW (Statement of Work) ký ☐ Kế hoạch triển khai duyệt ☐ Đội dự án thành lập |
| **M1** | ☐ Server chạy ổn ☐ CRM Pipeline 8 stages ☐ Sales quotation tạo được ☐ Data master import ☐ 10 users tạo |
| **M2** | ☐ 10 Work Centers ☐ 3 BOM templates ☐ SO → MO → WO tự động ☐ Shop Floor tablet OK ☐ BOM Builder v1 |
| **M3** | ☐ QR sinh/scan OK ☐ Sticker in được ☐ 5 QCP cấu hình ☐ Quality Alert hoạt động ☐ Barcode kho OK |
| **M4** | ☐ Analytic 3 cấp propagate ☐ Budget tracking ☐ Cảnh báo vượt NS ☐ Dashboard chi phí ☐ 5 báo cáo |
| **M5** | ☐ UAT ≥ 90% pass ☐ 0 blocker ☐ Đào tạo 100% user ☐ Go-live 2 tuần ổn ☐ Tài liệu bàn giao |

---

## 3. QUẢN LÝ TASK THEO SPRINT

### 3.1 Cấu trúc Sprint

Dự án 6 tháng = **12 Sprint**, mỗi Sprint **2 tuần**:

| Sprint | Tuần | Giai đoạn | Mục tiêu Sprint |
|:---:|:---:|---|---|
| S01 | W1-W2 | Foundation | Server + Odoo install + cấu hình cơ bản |
| S02 | W3-W4 | Foundation | CRM + Sales + Accounting + Data import |
| S03 | W5-W6 | Manufacturing | Work Centers + Routing + BOM templates |
| S04 | W7-W8 | Manufacturing | Shop Floor + BOM Builder v1 + Test |
| S05 | W9-W10 | QR + Quality | QR module dev + Quality config |
| S06 | W11-W12 | QR + Quality | Barcode + Tablet + Tích hợp test |
| S07 | W13-W14 | Cost & Budget | Analytic 3 cấp + MRP Project |
| S08 | W15-W16 | Cost & Budget | Budget + Dashboard + Báo cáo |
| S09 | W17-W18 | Testing | SIT end-to-end + Bug fix |
| S10 | W19-W20 | Testing | UAT + Performance tuning |
| S11 | W21-W22 | Go-live | Đào tạo + Chạy song song |
| S12 | W23-W24 | Go-live | Go-live + Hypercare |

### 3.2 Sprint Board (Kanban)

Mỗi sprint quản lý trên Odoo Project (hoặc công cụ tương đương):

```
SPRINT S05 (W9-W10): QR Module Development
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ BACKLOG  │ │ TODO     │ │ DOING    │ │ REVIEW   │ │ DONE     │
│          │ │          │ │          │ │          │ │          │
│          │ │ QR Portal│ │ QR Gen   │ │          │ │ Module   │
│          │ │ template │ │ trên MO  │ │          │ │ structure│
│          │ │ (3 SP)   │ │ form     │ │          │ │ (2 SP)   │
│          │ │          │ │ (5 SP)   │ │          │ │          │
│          │ │ Scan     │ │          │ │          │ │ Models   │
│          │ │ Actions  │ │ Sticker  │ │          │ │ design   │
│          │ │ (5 SP)   │ │ report   │ │          │ │ (3 SP)   │
│          │ │          │ │ (3 SP)   │ │          │ │          │
└──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘
               11 SP        8 SP         0 SP         5 SP
                                                   Velocity: 5/24 SP
```

### 3.3 Ước tính Story Points per Sprint

| Sprint | Tổng SP | SP quan trọng | Ghi chú |
|:---:|:---:|---|---|
| S01 | 21 | Server, Docker, Odoo install | Infra-heavy |
| S02 | 24 | CRM 8 stages, `custom_sales` v0.1, Data import | CRM Pipeline là trọng tâm mới |
| S03 | 26 | 10 Work Centers, 3 Routings, 6 BOM templates | Cấu hình nhiều |
| S04 | 34 | Shop Floor, BOM Builder, Test | Custom dev nhiều nhất |
| S05 | 30 | QR module dev (model, controller, views) | Custom dev |
| S06 | 24 | QR tích hợp, Quality 5 QCP, Tablet test | Tích hợp + test |
| S07 | 26 | Analytic 3 plan, MRP Project, Propagation fix | Trọng tâm kế toán |
| S08 | 22 | Budget, Dashboard, 5 báo cáo | Dashboard dev |
| S09 | 20 | 10 E2E test cases, Bug fix | Testing heavy |
| S10 | 18 | UAT 22 test cases, Performance | User testing |
| S11 | 16 | Đào tạo 10 buổi, Tài liệu | People-focused |
| S12 | 14 | Go-live, Parallel run, Hypercare | Support-focused |
| **TỔNG** | **275 SP** | | |

### 3.4 Velocity Tracking

Sau mỗi sprint, đo **velocity** (số Story Points hoàn thành) để dự đoán tiến độ:

```
Velocity Chart (ví dụ):

SP
35│
30│         ██
25│    ██   ██   ██        ← Planned
20│    ██   ██   ██   ██
15│ ██ ██   ██   ██   ██
10│ ██ ██   ██   ██   ██
 5│ ██ ██   ██   ██   ██
  └──────────────────────
   S01 S02 S03 S04 S05 ...

Nếu velocity thực tế < 80% planned → Cần điều chỉnh:
  • Thêm resource
  • Giảm scope sprint tiếp
  • Escalate nếu > 2 sprint liên tiếp
```

---

## 4. KIỂM SOÁT CHI PHÍ - EVM

### 4.1 Earned Value Management (EVM)

Đo sức khỏe tài chính dự án mỗi **2 tuần** (cuối mỗi sprint):

| Chỉ số | Công thức | Ý nghĩa | Ngưỡng cảnh báo |
|--------|-----------|----------|-----------------|
| **PV** (Planned Value) | % kế hoạch × Tổng ngân sách | Đáng lẽ phải chi | - |
| **EV** (Earned Value) | % hoàn thành × Tổng ngân sách | Giá trị công việc đã làm | - |
| **AC** (Actual Cost) | Chi phí thực tế | Đã chi bao nhiêu | - |
| **SPI** (Schedule PI) | EV / PV | >1: nhanh, <1: chậm | < 0.85 → Cảnh báo |
| **CPI** (Cost PI) | EV / AC | >1: tiết kiệm, <1: tốn hơn | < 0.85 → Cảnh báo |
| **EAC** (Estimate at Completion) | Tổng NS / CPI | Dự kiến chi phí cuối cùng | > 110% NS → Cảnh báo |

### 4.2 Bảng EVM Tracking (Mẫu)

| Sprint | Ngày | PV (triệu) | EV (triệu) | AC (triệu) | SPI | CPI | Tình trạng |
|:---:|---|:---:|:---:|:---:|:---:|:---:|:---:|
| S01 | 14/04/2026 | 53 | 53 | 50 | 1.00 | 1.06 | ✅ Tốt |
| S02 | 28/04/2026 | 106 | 100 | 105 | 0.94 | 0.95 | ⚠️ Hơi chậm |
| S03 | 12/05/2026 | 159 | 155 | 158 | 0.97 | 0.98 | ✅ OK |
| S04 | 26/05/2026 | 212 | 195 | 220 | 0.92 | 0.89 | ⚠️ Cần theo dõi |
| S05 | 09/06/2026 | ... | ... | ... | ... | ... | ... |
| ... | ... | ... | ... | ... | ... | ... | ... |

### 4.3 Dashboard EVM

```
┌─────────────────────────────────────────────────────────────┐
│  DASHBOARD KIỂM SOÁT DỰ ÁN TRIỂN KHAI                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Sprint hiện tại: S04        Ngân sách: 635 triệu VNĐ      │
│  Ngày: 26/05/2026           Đã chi: 220 triệu (35%)       │
│                                                             │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐│
│  │ SPI = 0.92     │  │ CPI = 0.89     │  │ EAC = 713 tr   ││
│  │ ⚠️ Hơi chậm    │  │ ⚠️ Tốn hơn KH  │  │ ⚠️ Vượt 12%   ││
│  └────────────────┘  └────────────────┘  └────────────────┘│
│                                                             │
│  Tiến độ tổng: ████████████░░░░░░░░░░░░░  33%              │
│  Chi phí:      █████████████░░░░░░░░░░░░  35%              │
│                                                             │
│  ┌─ Hành động cần thiết ────────────────────────────────┐   │
│  │ 1. Review scope S05 - giảm 5 SP                      │   │
│  │ 2. Tăng dev resource 1 người cho QR module            │   │
│  │ 3. Họp Steering Committee 28/05 để thông báo tình hình│   │
│  └───────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 4.4 Hành động theo ngưỡng EVM

| SPI / CPI | Tình trạng | Hành động |
|-----------|-----------|-----------|
| ≥ 1.0 | ✅ Tốt | Tiếp tục theo kế hoạch |
| 0.90 - 0.99 | ⚠️ Theo dõi | PM theo dõi chặt, review scope sprint tiếp |
| 0.85 - 0.89 | 🟠 Cảnh báo | Họp PM + Dev Lead, điều chỉnh kế hoạch, báo Sponsor |
| < 0.85 | 🔴 Nguy hiểm | Họp Steering Committee, quyết định: thêm resource / cắt scope / kéo dài timeline |

---

## 5. QUẢN LÝ SCOPE CHANGE

### 5.1 Quy trình Change Request (CR)

```
Yêu cầu thay đổi phát sinh
(từ KH, từ dev, từ stakeholder)
              │
              ▼
┌──────────────────────────┐
│  TẠO CHANGE REQUEST (CR) │
│                          │
│  • Mô tả yêu cầu        │
│  • Lý do                 │
│  • Người yêu cầu        │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  ĐÁNH GIÁ TÁC ĐỘNG      │
│                          │
│  • Effort (ngày công)    │     ┌──────────────┐
│  • Chi phí bổ sung       │     │ Trong scope  │
│  • Ảnh hưởng timeline    │────▶│ ban đầu?     │
│  • Ảnh hưởng module khác │     └──────┬───────┘
│                          │            │
│  Người đánh giá:         │     ┌──────┴──────┐
│  Dev Lead + BA            │     ▼             ▼
└──────────────────────────┘   CÓ            KHÔNG
                                │              │
                                ▼              ▼
                          ┌──────────┐  ┌──────────────┐
                          │ Làm trong│  │ Phân loại:   │
                          │ sprint   │  │              │
                          │ hiện tại │  │ Nhỏ (< 3 SP)│
                          └──────────┘  │ → PM duyệt  │
                                        │              │
                                        │ TB (3-13 SP) │
                                        │ → PM+Sponsor │
                                        │              │
                                        │ Lớn (> 13 SP)│
                                        │ → Steering   │
                                        │   Committee  │
                                        └──────┬───────┘
                                               │
                                        ┌──────┴──────┐
                                        ▼             ▼
                                  ┌──────────┐  ┌──────────┐
                                  │ APPROVE  │  │ DEFER    │
                                  │ Phê duyệt│  │ Hoãn lại │
                                  │ + Tăng NS│  │ Phase 2  │
                                  │ hoặc cắt │  │          │
                                  │ scope    │  │          │
                                  │ khác     │  │          │
                                  └──────────┘  └──────────┘
```

### 5.2 Change Request Log (Mẫu)

| CR# | Ngày | Mô tả | Người YC | Effort | Chi phí | Ảnh hưởng TL | Quyết định | Trạng thái |
|-----|------|-------|----------|--------|---------|-------------|-----------|-----------|
| CR-001 | 15/05 | Thêm field "Loại gỗ" trên BOM | TP SX | 0.5 ngày | 0 | Không | Approve - trong scope | Done |
| CR-002 | 20/05 | Dashboard tiến độ cho KH (portal) | Giám đốc | 10 ngày | 30 tr | +1 tuần | Defer Phase 2 | Deferred |
| CR-003 | 01/06 | Tích hợp SMS thông báo KH | KD | 5 ngày | 15 tr | +3 ngày | Approve + tăng NS | In Progress |

### 5.3 Nguyên tắc quản lý Scope

| # | Nguyên tắc |
|---|-----------|
| 1 | Mọi thay đổi ngoài SOW phải có CR chính thức |
| 2 | CR phải được đánh giá effort + cost trước khi quyết định |
| 3 | Nếu approve CR → phải rõ: tăng ngân sách HAY cắt scope khác |
| 4 | CR > 5 ngày công → bắt buộc Sponsor duyệt |
| 5 | Tổng CR approved không được vượt quá 15% ngân sách dự phòng |
| 6 | CR deferred → ghi vào backlog Phase 2 |

---

## 6. BÁO CÁO & REVIEW

### 6.1 Báo cáo Sprint (Mỗi 2 tuần)

| Hạng mục | Nội dung |
|----------|---------|
| Sprint completed | Số SP Done / Total SP planned |
| Velocity | So sánh với sprint trước |
| Blocker | Issues đang block tiến độ |
| Risk update | Rủi ro mới / thay đổi mức độ |
| EVM snapshot | SPI, CPI, EAC |
| CR update | CR mới, CR pending |
| Plan next sprint | SP planned, focus areas |

### 6.2 Báo cáo Steering Committee (Mỗi tháng)

| Hạng mục | Nội dung |
|----------|---------|
| Tiến độ tổng | % hoàn thành vs kế hoạch |
| Ngân sách | Đã chi vs ngân sách, EAC |
| Milestone status | Đạt / Chưa đạt / Rủi ro |
| Top 3 risks | Rủi ro lớn nhất + giải pháp |
| Scope changes | CR lớn cần quyết định |
| Quyết định cần | Những gì cần Sponsor quyết |
| Demo | Demo tính năng mới (nếu có) |

### 6.3 Lịch họp cố định

| Cuộc họp | Tần suất | Thời lượng | Người tham gia | Output |
|----------|----------|------------|----------------|--------|
| Daily Standup | Mỗi ngày (9:00) | 15 phút | Dev team + BA | Blocker identified |
| Sprint Review | 2 tuần/lần (Thứ 6) | 1 giờ | Full team + Stakeholders | Demo + Sprint report |
| Sprint Planning | 2 tuần/lần (Thứ 2) | 1 giờ | PM + Dev Lead + BA | Sprint backlog |
| Retrospective | 2 tuần/lần (Thứ 6) | 30 phút | Dev team | Improvement actions |
| Steering Committee | Hàng tháng | 1 giờ | Sponsor + PM + TP các phòng | Decisions + Status |

### 6.4 Escalation Matrix

| Mức | Điều kiện | Escalate đến | Phản hồi trong |
|-----|-----------|-------------|----------------|
| **L1** | Bug nhỏ, workaround có | Dev Team | 2 ngày |
| **L2** | Block 1 module, ảnh hưởng sprint | PM | 1 ngày |
| **L3** | Block nhiều module, ảnh hưởng milestone | PM + Sponsor | 4 giờ |
| **L4** | Dự án có nguy cơ fail, data loss | Steering Committee | 2 giờ |

---

**Tài liệu này được review và cập nhật mỗi sprint (2 tuần). PM chịu trách nhiệm cập nhật các bảng tracking.**
