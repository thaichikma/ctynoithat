# KẾ HOẠCH TRIỂN KHAI CHI TIẾT

## HỆ THỐNG QUẢN LÝ SẢN XUẤT NỘI THẤT [TÊN CÔNG TY]

**Phiên bản:** 1.0  
**Ngày lập:** 18/03/2026  
**Thời gian triển khai:** 6 tháng (T4/2026 - T9/2026)  
**Nền tảng:** Odoo 19 Enterprise  

---

## MỤC LỤC

1. [Tổng quan kế hoạch](#1-tổng-quan-kế-hoạch)
2. [Giai đoạn 1: Foundation (Tháng 1)](#2-giai-đoạn-1-foundation-tháng-1)
3. [Giai đoạn 2: Manufacturing Core (Tháng 2)](#3-giai-đoạn-2-manufacturing-core-tháng-2)
4. [Giai đoạn 3: QR + Quality (Tháng 3)](#4-giai-đoạn-3-qr--quality-tháng-3)
5. [Giai đoạn 4: Cost & Budget (Tháng 4)](#5-giai-đoạn-4-cost--budget-tháng-4)
6. [Giai đoạn 5: Testing & UAT (Tháng 5)](#6-giai-đoạn-5-testing--uat-tháng-5)
7. [Giai đoạn 6: Go-live & Training (Tháng 6)](#7-giai-đoạn-6-go-live--training-tháng-6)
8. [Tổ chức dự án](#8-tổ-chức-dự-án)
9. [Quản lý rủi ro](#9-quản-lý-rủi-ro)
10. [Tiêu chí nghiệm thu](#10-tiêu-chí-nghiệm-thu)

---

## 1. TỔNG QUAN KẾ HOẠCH

### 1.1 Gantt Chart tổng quan

```
Tháng        T1 (04/2026)    T2 (05/2026)    T3 (06/2026)    T4 (07/2026)    T5 (08/2026)    T6 (09/2026)
Tuần    W1  W2  W3  W4  W5  W6  W7  W8  W9  W10 W11 W12 W13 W14 W15 W16 W17 W18 W19 W20 W21 W22 W23 W24

GĐ1: Foundation
        ████████████████
        Cài đặt │Cấu hình│Data│Test
                 Sales    Import

GĐ2: Manufacturing Core
                        ████████████████
                        MRP  │WC/Routing│Shop│Test
                        Setup BOM       Floor

GĐ3: QR + Quality
                                        ████████████████
                                        QR Dev │Quality│Barcode│Test
                                        Module  Config  Tablet

GĐ4: Cost & Budget
                                                        ████████████████
                                                        Analytic│Budget│Report│Test
                                                        3 cấp   Config Dashboard

GĐ5: Testing & UAT
                                                                        ████████████████
                                                                        E2E  │Fix│UAT │Perf
                                                                        Test  Bug Sign  Tune

GĐ6: Go-live
                                                                                        ████████████████
                                                                                        Train│Parallel│Go│Support
                                                                                              Run     Live
```

### 1.2 Milestone chính

| # | Milestone | Ngày mục tiêu | Tiêu chí hoàn thành |
|---|-----------|---------------|---------------------|
| M1 | Hệ thống base hoạt động | Cuối T1 (30/04/2026) | Odoo chạy, CRM Pipeline + Sales + Inventory + Accounting cấu hình xong |
| M2 | Sản xuất chạy thử | Cuối T2 (31/05/2026) | Tạo được MO → 10 WO → Shop Floor hoạt động trên tablet |
| M3 | QR + QC hoạt động | Cuối T3 (30/06/2026) | Scan QR tracking SP, Quality Check tại mỗi khâu |
| M4 | Chi phí & báo cáo | Cuối T4 (31/07/2026) | Analytic 3 cấp, Budget tracking, Dashboard |
| M5 | UAT Sign-off | Cuối T5 (31/08/2026) | Tất cả test cases PASS, stakeholders ký nghiệm thu UAT |
| M6 | Go-live | 15/09/2026 | Hệ thống production chạy ổn định |

---

## 2. GIAI ĐOẠN 1: FOUNDATION (THÁNG 1)

**Mục tiêu:** Thiết lập nền tảng hệ thống, cấu hình cơ bản, nhập dữ liệu ban đầu

### 2.1 Tuần 1-2: Cài đặt và cấu hình hạ tầng

| Ngày | Công việc | Người thực hiện | Output |
|------|-----------|-----------------|--------|
| D1-2 | Thuê và cấu hình server VPS | DevOps/Dev | Server chạy Ubuntu 22.04 |
| D3-4 | Cài đặt Docker, Odoo 19 EE, PostgreSQL 16 | Dev | Odoo chạy trên https |
| D5 | Cấu hình Nginx reverse proxy, SSL | Dev | HTTPS hoạt động |
| D6-7 | Cấu hình backup tự động | Dev | Daily backup running |
| D8-9 | Tạo công ty, cấu hình cơ bản (VND, tiếng Việt, múi giờ) | BA + Dev | Công ty setup xong |
| D10 | Cài đặt tất cả modules cần thiết | Dev | Modules installed |

### 2.2 Tuần 3: Cấu hình CRM + Sales + Accounting cơ bản

| Công việc | Chi tiết | Output |
|-----------|----------|--------|
| **Cấu hình CRM Pipeline** | **Tạo 8 stages đặc thù nội thất, custom fields (project_type, area_sqm...)** | **CRM Pipeline sẵn sàng** |
| Cấu hình Sales | Quotation template, email template, workflow approval | Sales module ready |
| **Bắt đầu dev `custom_sales`** | **Custom quotation_stage, revision tracking, deposit control** | **Module v0.1 draft** |
| Cấu hình Accounting | Chart of Accounts VN, journal entries, tax setup | Kế toán cơ bản ready |
| Tạo Analytic Plans | 3 plans: Dự án, Sản phẩm, Khâu SX | Plans structure ready |
| Tạo user accounts | Tạo 5-10 user test theo vai trò | Users có quyền đúng |

### 2.3 Tuần 4: Nhập dữ liệu ban đầu

| Dữ liệu | Nguồn | Số lượng ước tính | Phương pháp |
|----------|-------|-------------------|-------------|
| Khách hàng | Excel từ doanh nghiệp | 50-100 | Import CSV |
| Nhà cung cấp | Excel từ doanh nghiệp | 20-50 | Import CSV |
| Danh mục NVL | Excel từ doanh nghiệp | 200-500 | Import CSV |
| Giá NVL | Từ PO gần nhất | 200-500 | Import CSV |
| Tồn kho đầu kỳ | Kiểm kê thực tế | 200-500 | Manual / Import |
| Sản phẩm mẫu | Tạo mới | 10-20 | Manual |

### 2.4 Deliverables Giai đoạn 1

- [ ] Server production chạy ổn định
- [ ] Odoo 19 EE với tất cả module đã cài
- [ ] Backup tự động hoạt động
- [ ] **CRM Pipeline 8 stages cấu hình xong**
- [ ] Sales + Accounting cấu hình xong
- [ ] **Module `custom_sales` v0.1 (quotation stages, CRM extension)**
- [ ] Dữ liệu master đã import
- [ ] 5-10 user test đã tạo
- [ ] Tài liệu cấu hình server

---

## 3. GIAI ĐOẠN 2: MANUFACTURING CORE (THÁNG 2)

**Mục tiêu:** Cấu hình MRP hoàn chỉnh, tạo BOM & Routing, Shop Floor hoạt động trên tablet

### 3.1 Tuần 5-6: Cấu hình MRP

| Công việc | Chi tiết |
|-----------|----------|
| Tạo 10 Work Centers | WC-TK, WC-NVL, WC-CAT, WC-CNC, WC-LR, WC-SON, WC-BN, WC-QC, WC-DG, WC-GH |
| Cấu hình capacity | Giờ/ngày, chi phí/giờ cho mỗi WC |
| Tạo Routing mẫu | "Full Production" với 10 steps |
| Tạo Routing phụ | "No Upholstery" (bỏ WC-BN), "Metal Only" (bỏ WC-BN + WC-SON khác) |
| Cấu hình Procurement Rules | MTO, make routes |

### 3.2 Tuần 7: Tạo BOM Templates

| Template | Sản phẩm mẫu | Cấp BOM | Số NVL |
|----------|--------------|---------|--------|
| T-BAN | Bàn làm việc (gỗ + sắt) | 2 cấp | 15 |
| T-TU | Tủ hồ sơ (sắt + kính) | 2 cấp | 12 |
| T-GHE | Ghế (gỗ + da + xốp) | 3 cấp | 20 |
| T-KE | Kệ sách (gỗ) | 1 cấp | 8 |
| T-SOFA | Sofa (khung gỗ + nệm + vải) | 3 cấp | 25 |
| T-BEP | Tủ bếp (gỗ + đá + inox) | 2 cấp | 18 |

**Đồng thời:** Bắt đầu phát triển Custom BOM Builder module (`custom_bom_builder`)

### 3.3 Tuần 8: Shop Floor Setup + Test

| Công việc | Chi tiết |
|-----------|----------|
| Mua/Setup tablet | 2 tablet test (Samsung Tab A 10") |
| Cấu hình Shop Floor | Gán Work Centers, employee profiles |
| Tạo employee PIN | PIN cho 5-10 thợ test |
| Test end-to-end | Tạo SO → MO → WO → Shop Floor → Hoàn thành |
| Test trên tablet | Thao tác thực tế tại xưởng |
| Fix issues | Sửa lỗi phát hiện trong test |

### 3.4 Deliverables Giai đoạn 2

- [ ] 10 Work Centers cấu hình xong
- [ ] 3 Routing templates tạo xong
- [ ] 6 BOM templates tạo xong
- [ ] Custom BOM Builder (v0.1) hoạt động
- [ ] Shop Floor chạy trên tablet
- [ ] Test thành công: SO → MO → 10 WO → Shop Floor complete
- [ ] Tài liệu hướng dẫn BOM và Shop Floor

---

## 4. GIAI ĐOẠN 3: QR + QUALITY (THÁNG 3)

**Mục tiêu:** Module QR Code hoạt động, Quality Control tích hợp vào sản xuất

### 4.1 Tuần 9-10: Phát triển module QR (`custom_qr`)

| Tuần | Công việc | Effort |
|------|-----------|--------|
| W9-D1,2 | Thiết kế model & controller, tạo structure module | 2 ngày |
| W9-D3,4 | QR Code generator (qrcode Python library) + tích hợp vào MO form | 2 ngày |
| W9-D5 | Sticker report template (PDF) | 1 ngày |
| W10-D1,2 | QR Portal controller: route `/qr/{token}` + QWeb template | 2 ngày |
| W10-D3 | Mobile-responsive CSS cho trang scan | 1 ngày |
| W10-D4 | Actions từ trang QR (bắt đầu/kết thúc WO, báo lỗi) | 1 ngày |
| W10-D5 | Scan Log model + views + security | 1 ngày |

### 4.2 Tuần 11: Cấu hình Quality Control

| Công việc | Chi tiết |
|-----------|----------|
| Cấu hình QCP-01 | Khâu Cắt - Measure (kích thước ±2mm) |
| Cấu hình QCP-02 | Khâu CNC - Pass/Fail (bề mặt) |
| Cấu hình QCP-03 | Khâu Lắp ráp - Picture (chụp ảnh) |
| Cấu hình QCP-04 | Khâu Sơn - Measure (độ dày 50-80 micron) |
| Cấu hình QCP-05 | QC cuối - Pass/Fail + Picture (4 góc) |
| Cấu hình QCP-06 | Nhập kho NVL - Pass/Fail |
| Cấu hình Quality Alert | Kanban stages, priority, assignees |
| Test Quality flow | Trigger QC tại WO, tạo alert, xử lý |

### 4.3 Tuần 12: Barcode + Tablet + Tích hợp

| Công việc | Chi tiết |
|-----------|----------|
| Cấu hình Barcode module | Cho Inventory operations |
| Test QR scan trên tablet | Camera tablet scan QR code |
| Test sticker in | In sticker QR, dán lên sản phẩm mẫu |
| Test end-to-end QR flow | Sinh QR → In → Dán → Scan → Xem trạng thái → Action |
| Tích hợp QR + Quality | Scan QR → Hiển thị QC result |
| Mua tablet chính thức | 5-10 tablet cho xưởng |
| Setup giá đỡ, WiFi | Lắp đặt tại xưởng |

### 4.4 Deliverables Giai đoạn 3

- [ ] Module `custom_qr` v1.0 hoạt động
- [ ] QR Code sinh tự động khi tạo MO
- [ ] Scan QR hiển thị trạng thái SP (< 3 giây)
- [ ] Action bắt đầu/kết thúc WO từ QR page
- [ ] Sticker QR in được, scan được
- [ ] 6 Quality Control Points cấu hình xong
- [ ] Quality Check tích hợp vào WO
- [ ] Quality Alert workflow hoạt động
- [ ] Tablet + WiFi lắp đặt tại xưởng
- [ ] Tài liệu hướng dẫn QR và QC

---

## 5. GIAI ĐOẠN 4: COST & BUDGET (THÁNG 4)

**Mục tiêu:** Analytic Accounting 3 cấp, Budget Management, Dashboard chi phí

### 5.1 Tuần 13-14: Analytic Accounting & MRP Project

| Công việc | Chi tiết |
|-----------|----------|
| Cài đặt MRP Project module | `fal_mrp_project` từ Apps Store |
| Cấu hình propagation SO → MO | Analytic distribution tự động từ SO → MO → PO |
| Test Analytic 3 Plans | Tạo 1 dự án mẫu, verify chi phí NVL + nhân công ghi đúng 3 plan |
| Cấu hình cost center per WC | Chi phí/giờ cho mỗi Work Center |
| Cấu hình WO time → Analytic | Thời gian WO tự động tạo analytic entry |
| Test chi phí nhân công | Verify: WO duration × WC cost → đúng analytic account |
| Fix propagation issues | Xử lý trường hợp analytic không propagate (v19 known issue) |

### 5.2 Tuần 15: Budget Management

| Công việc | Chi tiết |
|-----------|----------|
| Cấu hình Budget module | Enable budget management trong Accounting settings |
| Tạo budget template | Template cho dự án: NVL, Nhân công, Overhead |
| Cấu hình auto-budget | Khi confirm SO → Tạo budget từ BOM cost |
| Test Committed vs Achieved | Tạo PO → Committed tăng, Thanh toán → Achieved tăng |
| Cấu hình cảnh báo | Alert khi 70%, 90%, 100% budget |
| Test cảnh báo vượt | Verify email + notification khi vượt ngân sách |

### 5.3 Tuần 16: Dashboard & Báo cáo

| Công việc | Chi tiết |
|-----------|----------|
| Phát triển `custom_cost` module | Dashboard chi phí tùy chỉnh |
| Báo cáo Lãi/Lỗ theo dự án | Revenue (SO) - Cost (Analytic) = Profit |
| Báo cáo chi phí theo sản phẩm | Drill-down từ dự án → sản phẩm |
| Báo cáo chi phí theo khâu SX | Phân tích khâu nào tốn nhất |
| Báo cáo tiến độ tổng hợp | % hoàn thành MO, WO theo dự án |
| Báo cáo chất lượng | Tỷ lệ pass/fail theo khâu, thời gian |

### 5.4 Deliverables Giai đoạn 4

- [ ] MRP Project module cài đặt và cấu hình
- [ ] Analytic 3 cấp hoạt động (propagation SO → MO → PO)
- [ ] Chi phí NVL tự ghi analytic đúng
- [ ] Chi phí nhân công từ WO time tự ghi analytic
- [ ] Budget tự tạo khi confirm SO
- [ ] Cảnh báo vượt ngân sách hoạt động
- [ ] Module `custom_cost` v1.0 với Dashboard
- [ ] 5+ báo cáo custom hoạt động
- [ ] Tài liệu hướng dẫn chi phí và ngân sách

---

## 6. GIAI ĐOẠN 5: TESTING & UAT (THÁNG 5)

**Mục tiêu:** Test toàn diện, sửa lỗi, User Acceptance Testing

### 6.1 Tuần 17-18: System Integration Testing (SIT)

#### Test Cases End-to-End:

| TC# | Kịch bản | Bước | Kết quả mong đợi |
|-----|----------|------|-------------------|
| TC-01 | Đơn hàng mới hoàn chỉnh | SO → Project → MO → WO → Shop Floor → QC → Delivery | Hoàn thành 100% không lỗi |
| TC-02 | Sản phẩm lỗi QC → Rework | WO → QC Fail → Alert → Rework → QC Pass | Rework WO tạo đúng |
| TC-03 | Sản phẩm lỗi QC → Scrap | WO → QC Fail → Scrap → Cost ghi nhận | Chi phí scrap vào analytic |
| TC-04 | Thiếu NVL → Mua hàng | MO confirm → Shortage → Auto PO → Nhập kho → MO ready | PO tự động, stock cập nhật |
| TC-05 | Vượt ngân sách | Budget 10M → Chi phí 11M | Cảnh báo hiển thị |
| TC-06 | QR full flow | Sinh QR → In → Scan → Xem → Action | < 3 giây, đầy đủ thông tin |
| TC-07 | Đa dự án đồng thời | 3 dự án chạy song song | Analytic phân tách đúng |
| TC-08 | Báo cáo lãi lỗ | Dự án hoàn thành → Xem P&L | Revenue - Cost = Profit đúng |
| TC-09 | BOM template workflow | Chọn template → Duplicate → Custom → SO | Giá tính đúng |
| TC-10 | 50+ user đồng thời | Load test | Response < 3 giây |

### 6.2 Tuần 19: Bug Fix & Performance Tuning

| Hạng mục | Công việc |
|----------|-----------|
| Bug Fix | Sửa tất cả bug phát hiện từ SIT |
| Performance | PostgreSQL tuning, Odoo workers optimization |
| Security | Kiểm tra phân quyền, test penetration cơ bản |
| Data migration | Verify dữ liệu import chính xác |
| UX improvements | Sửa giao diện theo feedback |

### 6.3 Tuần 20: User Acceptance Testing (UAT)

| Ngày | Hoạt động | Người tham gia |
|------|-----------|----------------|
| D1 | UAT Hướng dẫn + Demo hệ thống | Toàn bộ UAT team |
| D2 | UAT Sales + BOM (3-5 test cases) | Kinh doanh + Kỹ sư TK |
| D3 | UAT Manufacturing + Shop Floor (5 test cases) | QL SX + Tổ trưởng + 2 Thợ |
| D4 | UAT Quality + QR (3 test cases) | QC + Tổ trưởng |
| D5 | UAT Cost + Budget + Reports (3 test cases) | Kế toán + Giám đốc |
| D6 | UAT Inventory + Purchase (3 test cases) | Kho + Mua hàng |
| D7 | Tổng hợp kết quả, fix critical bugs | Dev team |
| D8 | Re-test fixed bugs | UAT team |
| D9 | UAT Sign-off meeting | Tất cả stakeholders |

#### UAT Sign-off Template:

| Module | Tổng TC | Pass | Fail | Block | Kết quả |
|--------|---------|------|------|-------|---------|
| Sales + BOM | 5 | | | | ☐ Pass / ☐ Fail |
| Manufacturing | 5 | | | | ☐ Pass / ☐ Fail |
| Quality | 3 | | | | ☐ Pass / ☐ Fail |
| QR Code | 3 | | | | ☐ Pass / ☐ Fail |
| Cost + Budget | 3 | | | | ☐ Pass / ☐ Fail |
| Inventory + Purchase | 3 | | | | ☐ Pass / ☐ Fail |
| **TỔNG** | **22** | | | | |

> **Tiêu chí UAT Pass:** ≥ 90% test cases Pass, 0 Blocker, ≤ 2 Critical (có workaround)

### 6.4 Deliverables Giai đoạn 5

- [ ] SIT Report (tất cả 10 TC pass)
- [ ] Performance test report (< 3s response)
- [ ] Bug fix log (tất cả critical/high đã fix)
- [ ] UAT Report + Sign-off
- [ ] Danh sách known issues (nếu có)

---

## 7. GIAI ĐOẠN 6: GO-LIVE & TRAINING (THÁNG 6)

**Mục tiêu:** Đào tạo người dùng, chạy song song, go-live, hỗ trợ sau triển khai

### 7.1 Tuần 21-22: Đào tạo người dùng

#### Lịch đào tạo:

| Buổi | Đối tượng | Nội dung | Thời lượng | Hình thức |
|------|-----------|----------|------------|-----------|
| 1 | Giám đốc + QL | Tổng quan hệ thống, Dashboard, Báo cáo | 2 giờ | Phòng họp |
| 2 | Kinh doanh | Sales: Báo giá, Đơn hàng, BOM Builder | 4 giờ | Máy tính |
| 3 | Kỹ sư thiết kế | BOM chi tiết, Documents, Routing | 4 giờ | Máy tính |
| 4 | QL Sản xuất | MRP: MO, WO, Planning, Shop Floor admin | 4 giờ | Máy tính |
| 5 | Tổ trưởng | Shop Floor, Quality Check, QR Scan | 4 giờ | Tablet tại xưởng |
| 6 | Thợ xưởng (nhóm 1) | Shop Floor cơ bản: đăng nhập, bắt đầu/kết thúc WO, QR | 2 giờ | Tablet tại xưởng |
| 7 | Thợ xưởng (nhóm 2) | Shop Floor cơ bản (lặp lại cho ca khác) | 2 giờ | Tablet tại xưởng |
| 8 | Kế toán | Accounting, Budget, Analytic, Reports | 4 giờ | Máy tính |
| 9 | Mua hàng + Kho | Purchase, Inventory, Barcode, QR Scan | 4 giờ | Máy tính + Kho |
| 10 | Giao hàng | Delivery, Installation checklist, QR Confirm | 2 giờ | Máy tính |

**Tổng thời lượng đào tạo:** ~32 giờ (8 ngày × 4 giờ/ngày)

#### Tài liệu đào tạo:

| Tài liệu | Đối tượng | Hình thức |
|-----------|-----------|-----------|
| Hướng dẫn sử dụng tổng quan | Tất cả | PDF + Video |
| Hướng dẫn Shop Floor cho thợ | Thợ xưởng | Poster A3 dán tại WC + Video ngắn |
| Hướng dẫn QR Scan | Tất cả | Poster A4 + Video 2 phút |
| Hướng dẫn tạo BOM | Kỹ sư + KD | PDF step-by-step |
| Hướng dẫn báo cáo | Quản lý + KT | PDF + Video |
| FAQ - Câu hỏi thường gặp | Tất cả | PDF + Online |

### 7.2 Tuần 23: Chạy song song (Parallel Run)

| Tuần | Hoạt động | Chi tiết |
|------|-----------|----------|
| W23-D1 | Nhập dữ liệu live cuối cùng | Tồn kho, SO đang mở, WIP |
| W23-D2 | Bắt đầu chạy song song | Vừa ghi sổ cũ, vừa nhập Odoo |
| W23-D3,4,5 | Chạy 3-5 đơn hàng thật trên Odoo | Song song với quy trình cũ |
| W23 | Support onsite | Dev team có mặt tại xưởng 100% |
| W23 cuối | Đánh giá kết quả chạy song song | So sánh kết quả Odoo vs Thủ công |

#### Tiêu chí chạy song song thành công:

| Tiêu chí | Mục tiêu |
|----------|----------|
| Dữ liệu Odoo khớp với thủ công | ≥ 95% |
| User thao tác không cần hỗ trợ | ≥ 70% thao tác |
| Không có lỗi critical | 0 lỗi block |
| Thời gian thao tác chấp nhận được | Không chậm hơn 2x so với cũ |

### 7.3 Tuần 24: Go-live & Hỗ trợ

| Ngày | Hoạt động |
|------|-----------|
| **D-Day (15/09/2026)** | **GO-LIVE: Chuyển hoàn toàn sang Odoo** |
| D+1 → D+5 | Hỗ trợ onsite tại xưởng (Dev team) |
| D+6 → D+10 | Hỗ trợ remote, xử lý issues |
| D+11 → D+20 | Monitoring, performance check |
| D+30 | Đánh giá sau go-live 1 tháng |

#### Go-live Checklist:

- [ ] Backup toàn bộ database trước go-live
- [ ] Verify tất cả dữ liệu live đã nhập
- [ ] Tất cả user đã được đào tạo
- [ ] Tablet tại xưởng hoạt động ổn định
- [ ] WiFi phủ toàn xưởng
- [ ] Hotline hỗ trợ 24/7 trong tuần đầu
- [ ] Rollback plan sẵn sàng (quay về thủ công nếu cần)

### 7.4 Deliverables Giai đoạn 6

- [ ] Tài liệu đào tạo đầy đủ (PDF + Video)
- [ ] Tất cả user đã đào tạo (attendance sheet)
- [ ] Chạy song song thành công (report)
- [ ] Go-live thành công
- [ ] Báo cáo sau go-live 1 tháng
- [ ] Bàn giao hệ thống cho đội vận hành

---

## 8. TỔ CHỨC DỰ ÁN

### 8.1 Đội dự án

```
                    ┌──────────────┐
                    │  SPONSOR     │
                    │  Giám đốc   │
                    └──────┬───────┘
                           │
                    ┌──────┴───────┐
                    │  STEERING    │
                    │  COMMITTEE   │
                    │  GĐ + TP các│
                    │  phòng ban   │
                    └──────┬───────┘
                           │
                    ┌──────┴───────┐
                    │  PROJECT     │
                    │  MANAGER     │
                    │  (PM)        │
                    └──────┬───────┘
                           │
            ┌──────────────┼──────────────┐
            ▼              ▼              ▼
     ┌──────────┐   ┌──────────┐   ┌──────────┐
     │ TECHNICAL│   │ BUSINESS │   │ CHANGE   │
     │ TEAM     │   │ TEAM     │   │ MGMT     │
     │          │   │          │   │          │
     │ 2 Devs   │   │ 1 BA     │   │ Champion │
     │ 1 DevOps │   │ Experts  │   │ Users    │
     │          │   │ nội bộ   │   │          │
     └──────────┘   └──────────┘   └──────────┘
```

### 8.2 Vai trò và trách nhiệm

| Vai trò | Người | Thời gian | Trách nhiệm |
|---------|-------|-----------|-------------|
| **Sponsor** | Giám đốc | 2-4 giờ/tuần | Phê duyệt, ra quyết định, remove blockers |
| **PM** | TBD | 100% | Quản lý tiến độ, scope, risks, communication |
| **Dev Lead** | TBD | 100% | Kiến trúc, code review, custom module development |
| **Dev 2** | TBD | 100% | Custom module, cấu hình, testing |
| **BA** | TBD | 80% | Thu thập yêu cầu, test, đào tạo, documentation |
| **TP Sản xuất** (nội bộ) | TBD | 20% | Expert domain SX, UAT, champion user |
| **Kế toán trưởng** (nội bộ) | TBD | 10% | Expert domain KT, UAT |
| **Champion User** (nội bộ) | 2-3 người | 15% | Hỗ trợ đồng nghiệp, feedback |

### 8.3 Họp định kỳ

| Cuộc họp | Tần suất | Người tham gia | Thời lượng |
|----------|----------|----------------|------------|
| Daily Standup | Hàng ngày | Technical team + BA | 15 phút |
| Weekly Status | Hàng tuần | PM + Full team | 30 phút |
| Steering Committee | 2 tuần/lần | Sponsor + PM + TP các phòng | 1 giờ |
| Sprint Review | 2 tuần/lần (cuối sprint) | Full team + Stakeholders | 1 giờ |

### 8.4 Công cụ quản lý dự án

| Mục đích | Công cụ |
|----------|---------|
| Quản lý task | Odoo Project (dùng chính hệ thống đang triển khai) |
| Communication | Zalo Group / Telegram |
| Tài liệu | Google Drive / Odoo Documents |
| Version Control | Git (cho custom modules) |
| Issue Tracking | Odoo Project |

---

## 9. QUẢN LÝ RỦI RO

### 9.1 Risk Register

| ID | Rủi ro | XS | TĐ | Mức | Giải pháp | Owner | Trạng thái |
|----|--------|:---:|:---:|:---:|-----------|-------|-----------|
| R1 | Odoo 19 module lỗi/chưa ổn định | TB | C | **CAO** | Docker, backup daily, test kỹ, theo dõi Odoo bug tracker | Dev Lead | Open |
| R2 | Analytic propagation SO→MO không hoạt động | C | C | **CAO** | MRP Project module + custom fix | Dev Lead | Open |
| R3 | Nhân viên phản đối thay đổi | TB | C | **CAO** | Change management, champion users, đào tạo kỹ | PM + TP SX | Open |
| R4 | Scope creep | C | TB | **TB** | Change request process, ưu tiên MVP | PM | Open |
| R5 | Nhập BOM mất nhiều thời gian | C | TB | **TB** | BOM Builder, template, Excel import | Dev 2 | Open |
| R6 | WiFi xưởng không ổn định | TB | TB | **TB** | WiFi mesh, 4G backup, offline scan | DevOps | Open |
| R7 | Thiếu dev Odoo kinh nghiệm | TB | C | **CAO** | Thuê consultant, đào tạo nội bộ | PM | Open |
| R8 | Timeline bị trễ | TB | C | **CAO** | Buffer 2 tuần mỗi giai đoạn, ưu tiên critical path | PM | Open |

### 9.2 Escalation Matrix

| Mức độ | Điều kiện | Escalation đến | Thời gian phản hồi |
|--------|-----------|----------------|---------------------|
| **Low** | Issue nhỏ, workaround có sẵn | Dev Team | 2 ngày |
| **Medium** | Ảnh hưởng 1 module, không block | PM | 1 ngày |
| **High** | Block 1+ module, ảnh hưởng timeline | PM + Sponsor | 4 giờ |
| **Critical** | Block toàn bộ, data loss risk | Sponsor + Steering | 1 giờ |

---

## 10. TIÊU CHÍ NGHIỆM THU

### 10.1 Nghiệm thu từng giai đoạn

| GĐ | Tiêu chí | Cách đo | Ngưỡng Pass |
|----|----------|---------|-------------|
| 1 | Hệ thống base hoạt động | Odoo accessible, modules installed | 100% module installed |
| 2 | MO → WO → Shop Floor | Test 3 đơn hàng mẫu | 100% thành công |
| 3 | QR + Quality hoạt động | Test full QR flow + 5 QC checks | ≥ 90% thành công |
| 4 | Analytic + Budget đúng | Test 3 dự án, verify chi phí | ≥ 95% accuracy |
| 5 | UAT pass | 22 test cases | ≥ 90% pass, 0 blocker |
| 6 | Go-live ổn định | 1 tháng vận hành | Uptime ≥ 99.5% |

### 10.2 Nghiệm thu tổng thể (Final Acceptance)

| # | Tiêu chí | Mục tiêu | Cách đo |
|---|----------|----------|---------|
| 1 | Tất cả chức năng theo scope hoạt động | 100% | Checklist FR |
| 2 | Performance đạt yêu cầu | Response < 3s | Load test |
| 3 | User adoption | ≥ 80% user active | Odoo user log |
| 4 | Dữ liệu chính xác | ≥ 95% | Kiểm tra mẫu |
| 5 | Tài liệu đầy đủ | 100% | Checklist docs |
| 6 | Đội vận hành được đào tạo | 100% nhân sự | Attendance |
| 7 | Không có lỗi critical chưa fix | 0 | Bug log |

### 10.3 Hỗ trợ sau Go-live

| Giai đoạn | Thời gian | Mức hỗ trợ | Chi phí |
|-----------|-----------|------------|---------|
| Hypercare | Tuần 1-2 sau go-live | Onsite, 8-18h, response < 1h | Bao gồm trong HĐ |
| Stabilization | Tuần 3-4 sau go-live | Remote, response < 4h | Bao gồm trong HĐ |
| Warranty | Tháng 2-3 sau go-live | Remote, response < 8h | Bao gồm trong HĐ |
| Maintenance | Từ tháng 4 trở đi | Remote, response < 24h | Hợp đồng bảo trì riêng |

---

**Kế hoạch này là tài liệu sống, sẽ được cập nhật hàng tuần trong quá trình triển khai dự án.**

---

**Phê duyệt kế hoạch triển khai:**

| Vai trò | Họ tên | Chữ ký | Ngày |
|---------|--------|--------|------|
| Sponsor (Giám đốc) | | | |
| Project Manager | | | |
| Dev Lead | | | |
| TP Sản xuất | | | |
| Kế toán trưởng | | | |
