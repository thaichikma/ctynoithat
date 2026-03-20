# TÀI LIỆU CHỨNG MINH KHẢ THI (POC)

## HỆ THỐNG QUẢN LÝ SẢN XUẤT NỘI THẤT [TÊN CÔNG TY]

**Phiên bản:** 1.0  
**Ngày lập:** 18/03/2026  
**Nền tảng:** Odoo 19 Enterprise  
**Trạng thái:** Đang thực hiện

---

## MỤC LỤC

1. [Mục tiêu POC](#1-mục-tiêu-poc)
2. [Phạm vi POC](#2-phạm-vi-poc)
3. [Môi trường POC](#3-môi-trường-poc)
4. [Kịch bản kiểm chứng](#4-kịch-bản-kiểm-chứng)
5. [Tiêu chí đánh giá](#5-tiêu-chí-đánh-giá)
6. [Kế hoạch thực hiện POC](#6-kế-hoạch-thực-hiện-poc)
7. [Kết quả mong đợi](#7-kết-quả-mong-đợi)
8. [Rủi ro POC và giải pháp](#8-rủi-ro-poc-và-giải-pháp)
9. [Quyết định Go/No-Go](#9-quyết-định-gono-go)

---

## 1. MỤC TIÊU POC

### 1.1 Mục tiêu chính

Chứng minh nền tảng Odoo 19 Enterprise có khả năng đáp ứng **6 yêu cầu cốt lõi** của hệ thống quản lý sản xuất nội thất [Tên Công Ty]:

| # | Yêu cầu cốt lõi | Câu hỏi cần trả lời |
|---|------------------|----------------------|
| **0** | **CRM Pipeline & Tiền sản xuất** | **CRM Kanban có quản lý được 8 stages tiền SX, revision loop, link Quotation không?** |
| 1 | Quản lý tiến độ sản xuất | Odoo MRP + Shop Floor có theo dõi được 10 khâu SX real-time không? |
| 2 | Quản lý chất lượng | Quality module có tích hợp được vào từng Work Order không? |
| 3 | Quản lý chi phí 3 cấp | Analytic Accounting có phân bổ được chi phí đến 3 cấp không? |
| 4 | Quản lý ngân sách | Budget module có so sánh được committed vs achieved không? |
| 5 | Hệ thống mã QR | Có thể xây dựng QR workflow custom trên Odoo không? |

### 1.2 Mục tiêu phụ

- Đánh giá trải nghiệm người dùng (UX) trên tablet cho thợ xưởng
- Đánh giá hiệu suất hệ thống với dữ liệu mẫu
- Xác định mức độ customization cần thiết
- Ước tính chính xác hơn effort phát triển custom modules

---

## 2. PHẠM VI POC

### 2.1 Trong phạm vi POC

| Hạng mục | Nội dung | Module Odoo |
|----------|----------|-------------|
| Báo giá & Đơn hàng | 1 đơn hàng mẫu với 3 sản phẩm custom | Sales |
| Sản xuất | 3 MO, mỗi MO có 10 Work Orders (10 khâu) | Manufacturing, Shop Floor |
| BOM | 3 BOM khác nhau (bàn gỗ, tủ kim loại+kính, ghế bọc nệm) | Manufacturing |
| Mua NVL | Tự động tạo PO từ shortage, nhập kho | Purchase, Inventory |
| Chất lượng | Quality Check tại 3 khâu (Cắt, Lắp ráp, QC cuối) | Quality |
| Chi phí | Analytic 3 cấp cho 1 dự án mẫu | Accounting |
| Ngân sách | 1 Budget cho dự án mẫu | Budget |
| QR Code | Prototype QR sinh + scan cho 1 sản phẩm | Custom module |

### 2.2 Ngoài phạm vi POC

- Tích hợp kế toán Việt Nam đầy đủ
- Import dữ liệu master thật
- Phân quyền chi tiết
- Báo cáo tùy chỉnh
- Mobile app
- Performance testing với dữ liệu lớn

### 2.3 Dữ liệu mẫu POC

#### Dự án mẫu: "Nội thất Văn phòng ABC - Tầng 5"

| Sản phẩm | Vật liệu chính | BOM phức tạp | Giá ước tính |
|----------|----------------|-------------|--------------|
| SP01 - Bàn làm việc 1.4m | Gỗ sồi + Sắt sơn tĩnh điện | 15 NVL, 2 cấp | 4,500,000 VNĐ |
| SP02 - Tủ hồ sơ 3 ngăn | Sắt + Kính cường lực | 12 NVL, 2 cấp | 6,200,000 VNĐ |
| SP03 - Ghế giám đốc | Gỗ walnut + Da + Xốp + Kim loại | 20 NVL, 3 cấp | 8,800,000 VNĐ |

---

## 3. MÔI TRƯỜNG POC

### 3.1 Hạ tầng kỹ thuật

```
┌─────────────────────────────────────────┐
│         MÔI TRƯỜNG POC                  │
│                                         │
│  ┌─────────────┐   ┌────────────────┐   │
│  │  Docker      │   │  PostgreSQL 16 │   │
│  │  Odoo 19 EE  │──▶│  Database      │   │
│  │  Port: 8069  │   │  Port: 5432    │   │
│  └─────────────┘   └────────────────┘   │
│         │                               │
│         ▼                               │
│  ┌─────────────┐                        │
│  │  Custom      │                        │
│  │  Addons Dir  │                        │
│  │  /addons/    │                        │
│  └─────────────┘                        │
│                                         │
│  Server: MacOS / Linux                  │
│  RAM: 8GB+                              │
│  Storage: 50GB SSD                      │
└─────────────────────────────────────────┘
```

### 3.2 Modules cần cài đặt

| Module | Technical Name | Loại |
|--------|---------------|------|
| Sales | `sale_management` | Core |
| Manufacturing | `mrp` | Core |
| Shop Floor | `mrp_workorder` | Enterprise |
| Quality | `quality_control`, `quality_mrp` | Enterprise |
| Purchase | `purchase` | Core |
| Inventory | `stock` | Core |
| Barcode | `stock_barcode` | Enterprise |
| Accounting | `account_accountant` | Enterprise |
| Budget | `account_budget` | Enterprise |
| Project | `project` | Core |
| Documents | `documents` | Enterprise |
| MRP Project | `fal_mrp_project` | Third-party |

### 3.3 Cấu hình ban đầu

```
Công ty:       Nội thất [Tên Công Ty] (Demo)
Tiền tệ:      VND
Ngôn ngữ:     Tiếng Việt
Múi giờ:      Asia/Ho_Chi_Minh
Kế toán:      Vietnam Chart of Accounts
```

---

## 4. KỊCH BẢN KIỂM CHỨNG

### 4.0 KỊCH BẢN 0: CRM Pipeline & Tiền sản xuất (BỔ SUNG)

**Mục tiêu:** Chứng minh CRM Pipeline quản lý được toàn bộ vòng đời từ tiếp nhận yêu cầu → chốt đơn, hỗ trợ revision loop, liên kết Quotation

#### Cấu hình CRM Pipeline 8 Stages:

| Stage | Tên | Sequence | Probability |
|:---:|---|:---:|:---:|
| 1 | Tiếp nhận | 1 | 10% |
| 2 | Khảo sát | 2 | 20% |
| 3 | Thiết kế CAD | 3 | 30% |
| 4 | Bóc tách BOM | 4 | 40% |
| 5 | Báo giá | 5 | 50% |
| 6 | Đàm phán | 6 | 70% |
| 7 | Chốt giá / Đặt cọc | 7 | 90% |
| 8 | Chuyển sản xuất | 8 | 100% |

#### Bước thực hiện:

| Bước | Hành động | Kết quả mong đợi |
|------|-----------|-------------------|
| 0.1 | Cấu hình 8 CRM stages trong Odoo | Kanban hiển thị 8 cột |
| 0.2 | Tạo CRM Opportunity "Nội thất VP ABC - Tầng 5", gán KD, giá trị 250tr | Thẻ hiển thị ở stage "Tiếp nhận" |
| 0.3 | Drag thẻ sang "Khảo sát", thêm activity "Lịch khảo sát 20/03" | Activity hiện trên thẻ, thông báo KD |
| 0.4 | Drag sang "Thiết kế CAD", upload file layout.dwg vào attachment | File lưu trong chatter CRM |
| 0.5 | Drag sang "Bóc tách BOM", đánh dấu BOM đã hoàn thành | Stage chuyển đúng, BOM flag = True |
| 0.6 | Tại stage "Báo giá": nhấn "New Quotation" → Tạo SO linked | Quotation tạo với crm_lead_id linked |
| 0.7 | Gửi Quotation cho KH → KH yêu cầu sửa thiết kế | Quotation stage = "sent" |
| 0.8 | **REVISION:** Drag CRM ngược về stage "Thiết kế CAD", ghi lý do | Chatter ghi log "Moved back: KH muốn thay bàn gỗ sồi → gỗ óc chó" |
| 0.9 | Sửa BOM → Tính giá lại → Gửi Quotation v2 | Revision count = 1, Quotation mới linked |
| 0.10 | KH đồng ý → Drag sang "Chốt giá / Đặt cọc" | Stage 7, probability 90% |
| 0.11 | Ghi nhận cọc 30% → Drag sang "Chuyển SX" | CRM Won, SO confirm → MO tạo |
| 0.12 | Xem Pipeline Dashboard: tổng giá trị, số deal per stage | Dashboard hiển thị KPI |

#### Tiêu chí PASS/FAIL:

| Tiêu chí | PASS | FAIL |
|----------|------|------|
| 8 stages Kanban hiển thị đúng | Drag & drop mượt, thứ tự đúng | Không tạo được custom stages |
| CRM → Quotation linked | Tạo SO từ CRM, link 2 chiều | Phải tạo SO rời, không link |
| Revision loop (quay ngược stage) | Drag ngược được, ghi log tự động | Không cho drag ngược |
| File đính kèm trên CRM | Upload CAD, hiển thị trong chatter | Không hỗ trợ attachment |
| Pipeline Dashboard | Hiển thị tổng giá trị, % per stage | Không có dashboard |

---

### 4.1 KỊCH BẢN 1: Quản lý Tiến độ Sản xuất

**Mục tiêu:** Chứng minh hệ thống theo dõi được tiến độ sản phẩm qua 10 khâu sản xuất real-time

#### Bước thực hiện:

| Bước | Hành động | Kết quả mong đợi | Người thực hiện |
|------|-----------|-------------------|-----------------|
| 1.1 | Tạo Sales Quotation cho "Nội thất VP ABC" với 3 sản phẩm | SO được tạo, tổng giá tự tính | Sale Admin |
| 1.2 | Xác nhận SO → Tự động tạo Project + 3 MO | Project tạo với 3 tasks, 3 MO ở trạng thái Draft | Sale Admin |
| 1.3 | Mở MO-SP01, kiểm tra Work Orders | 10 Work Orders tương ứng 10 khâu, đúng thứ tự routing | Production Manager |
| 1.4 | Confirm MO → Check availability NVL | WO sẵn sàng nếu đủ NVL, cảnh báo nếu thiếu | Production Manager |
| 1.5 | Mở Shop Floor trên tablet, đăng nhập thợ | Hiển thị danh sách WO tại Work Center của thợ | Thợ (demo) |
| 1.6 | Bắt đầu WO "Cắt" → Thực hiện → Hoàn thành | Timer chạy, ghi nhận thời gian, WO chuyển trạng thái "Done" | Thợ (demo) |
| 1.7 | WO "Gia công CNC" tự động sẵn sàng | WO tiếp theo trong routing chuyển sang "Ready" | Hệ thống tự động |
| 1.8 | Xem Dashboard tiến độ tổng hợp | Hiển thị % hoàn thành mỗi MO, mỗi khâu | Production Manager |

#### Cấu hình 10 Work Centers:

| STT | Work Center | Mã | Capacity (giờ/ngày) | Chi phí/giờ (VNĐ) |
|-----|-------------|-----|---------------------|-------------------|
| 1 | Thiết kế / Kỹ thuật | WC-TK | 8 | 150,000 |
| 2 | Chuẩn bị NVL / Mua hàng | WC-NVL | 8 | 80,000 |
| 3 | Cắt / Pha phôi | WC-CAT | 16 | 120,000 |
| 4 | Gia công CNC / Máy | WC-CNC | 16 | 200,000 |
| 5 | Lắp ráp / Đóng | WC-LR | 16 | 100,000 |
| 6 | Sơn / Phủ bề mặt | WC-SON | 8 | 130,000 |
| 7 | Bọc nệm / Vải | WC-BN | 8 | 110,000 |
| 8 | Kiểm tra chất lượng (QC) | WC-QC | 8 | 100,000 |
| 9 | Đóng gói | WC-DG | 8 | 70,000 |
| 10 | Giao hàng / Lắp đặt | WC-GH | 8 | 90,000 |

#### Tiêu chí PASS/FAIL:

| Tiêu chí | PASS | FAIL |
|----------|------|------|
| Tạo SO → MO tự động | Hoàn thành < 5 phút, đúng 3 MO + 10 WO mỗi MO | Không tạo tự động, sai số lượng, hoặc > 15 phút |
| Shop Floor hiển thị | Real-time, đúng khâu, thao tác < 3 tap trên tablet | Delay > 30s, sai khâu, hoặc quá phức tạp |
| Timer ghi nhận thời gian | Chính xác đến phút, tự ghi vào MO | Không ghi hoặc sai thời gian |
| WO chuyển trạng thái tự động | WO tiếp theo sẵn sàng ngay khi WO trước hoàn thành | Phải thao tác thủ công để chuyển |

---

### 4.2 KỊCH BẢN 2: Quản lý Chất lượng

**Mục tiêu:** Chứng minh Quality module tích hợp được vào quy trình sản xuất, kiểm tra chất lượng tại mỗi khâu

#### Cấu hình Quality Control Points:

| QCP | Khâu | Loại kiểm tra | Tiêu chí |
|-----|-------|---------------|----------|
| QCP-01 | Cắt / Pha phôi | Đo lường (Measure) | Kích thước ±2mm so với bản vẽ |
| QCP-02 | Gia công CNC | Pass/Fail | Bề mặt không xước, đúng hình dạng |
| QCP-03 | Lắp ráp | Chụp ảnh (Picture) | Chụp ảnh sản phẩm sau lắp ráp |
| QCP-04 | Sơn / Phủ | Đo lường (Measure) | Độ dày sơn 50-80 micron |
| QCP-05 | QC cuối cùng | Pass/Fail + Chụp ảnh | Kiểm tra tổng thể, chụp 4 góc |

#### Bước thực hiện:

| Bước | Hành động | Kết quả mong đợi |
|------|-----------|-------------------|
| 2.1 | Cấu hình 5 Quality Control Points | QCP gắn vào Work Center tương ứng |
| 2.2 | Bắt đầu WO "Cắt" → Quality Check tự động hiện | Yêu cầu đo kích thước trước khi hoàn thành WO |
| 2.3 | Nhập kết quả đo: 1402mm (tiêu chuẩn: 1400±2mm) | PASS - cho phép hoàn thành WO |
| 2.4 | Nhập kết quả đo: 1410mm (vượt tolerance) | FAIL - tạo Quality Alert tự động |
| 2.5 | Xử lý Quality Alert: phân loại, gán người xử lý | Alert hiển thị trên Kanban, thông báo người phụ trách |
| 2.6 | Quyết định: Rework hoặc Scrap | Ghi nhận quyết định, tạo WO rework hoặc ghi scrap |
| 2.7 | QC cuối: chụp ảnh 4 góc sản phẩm | Ảnh lưu vào chatter của MO, đánh dấu QC passed |
| 2.8 | Xem báo cáo chất lượng | Tỷ lệ pass/fail theo khâu, loại lỗi phổ biến |

#### Tiêu chí PASS/FAIL:

| Tiêu chí | PASS | FAIL |
|----------|------|------|
| QC tự động trigger tại WO | Hiện Quality Check khi bắt đầu/kết thúc WO | Phải mở riêng, không tích hợp |
| Ghi nhận đo lường | Nhập số, so sánh tolerance tự động | Phải tính tay, không có tolerance |
| Quality Alert | Tạo tự động khi FAIL, có priority, assignee | Phải tạo tay, thiếu thông tin |
| Chụp ảnh | Upload từ tablet camera, lưu vào MO | Không hỗ trợ camera, phải upload file |

---

### 4.3 KỊCH BẢN 3: Quản lý Chi phí 3 Cấp

**Mục tiêu:** Chứng minh Analytic Accounting phân bổ chi phí được đến 3 cấp: Dự án → Sản phẩm → Khâu SX

#### Cấu trúc Analytic Accounts:

```
Analytic Plans:
├── Plan 1: Dự án
│   └── DA-ABC-T5 (Nội thất VP ABC - Tầng 5)
│
├── Plan 2: Sản phẩm
│   ├── SP01-BAN (Bàn làm việc 1.4m)
│   ├── SP02-TU  (Tủ hồ sơ 3 ngăn)
│   └── SP03-GHE (Ghế giám đốc)
│
└── Plan 3: Khâu sản xuất
    ├── KH-CAT (Cắt / Pha phôi)
    ├── KH-CNC (Gia công CNC)
    ├── KH-LR  (Lắp ráp)
    ├── KH-SON (Sơn)
    ├── KH-BN  (Bọc nệm)
    └── KH-QC  (Kiểm tra CL)
```

#### Bước thực hiện:

| Bước | Hành động | Kết quả mong đợi |
|------|-----------|-------------------|
| 3.1 | Tạo 3 Analytic Plans + Analytic Accounts | Cấu trúc 3 cấp sẵn sàng |
| 3.2 | Tạo PO mua gỗ sồi cho SP01 → Gán analytic: DA-ABC-T5 / SP01-BAN / KH-CAT | Chi phí NVL phân bổ đúng 3 cấp |
| 3.3 | Xác nhận PO → Vendor Bill → Thanh toán | Journal Entry ghi nhận đúng analytic distribution |
| 3.4 | Thợ hoàn thành WO Cắt cho SP01, thời gian: 4 giờ | Chi phí nhân công: 4h × 120,000 = 480,000 VNĐ ghi vào KH-CAT + SP01-BAN + DA-ABC-T5 |
| 3.5 | Lặp lại bước 3.2-3.4 cho SP02, SP03 | Chi phí phân bổ riêng từng SP |
| 3.6 | Xem Analytic Report theo Plan "Dự án" | Tổng chi phí DA-ABC-T5 = Tổng SP01 + SP02 + SP03 |
| 3.7 | Xem Analytic Report theo Plan "Sản phẩm" | Chi phí chi tiết từng SP, drill-down được |
| 3.8 | Xem Analytic Report theo Plan "Khâu SX" | Chi phí từng khâu, xác định khâu nào tốn nhất |

#### Tiêu chí PASS/FAIL:

| Tiêu chí | PASS | FAIL |
|----------|------|------|
| Analytic 3 cấp hoạt động | Phân bổ đúng 3 plan đồng thời | Chỉ hỗ trợ 1-2 plan |
| NVL tự động ghi analytic | Từ PO → Bill → Analytic tự động | Phải gán tay analytic ở mỗi bước |
| Nhân công ghi analytic | Từ WO time tracking → Analytic tự động | Không tích hợp WO → Analytic |
| Báo cáo đa chiều | Pivot theo Dự án / SP / Khâu | Chỉ xem được 1 chiều |

---

### 4.4 KỊCH BẢN 4: Quản lý Ngân sách

**Mục tiêu:** Chứng minh Budget module quản lý được ngân sách dự án, cảnh báo khi vượt

#### Ngân sách mẫu: Dự án "Nội thất VP ABC - Tầng 5"

| Hạng mục | Ngân sách (VNĐ) | Analytic Account |
|----------|-----------------|-----------------|
| Nguyên vật liệu | 12,000,000 | DA-ABC-T5 |
| Nhân công sản xuất | 5,000,000 | DA-ABC-T5 |
| Chi phí chung (overhead) | 2,500,000 | DA-ABC-T5 |
| **TỔNG** | **19,500,000** | |

#### Bước thực hiện:

| Bước | Hành động | Kết quả mong đợi |
|------|-----------|-------------------|
| 4.1 | Tạo Budget "NS-ABC-T5" cho Q2/2026, gắn DA-ABC-T5 | Budget tạo thành công, trạng thái Draft |
| 4.2 | Thêm budget lines theo 3 hạng mục trên | Tổng budget = 19,500,000 VNĐ |
| 4.3 | Mở Budget (Confirm) | Trạng thái chuyển "Opened", bắt đầu tracking |
| 4.4 | Mua NVL 8,000,000 VNĐ (ghi analytic DA-ABC-T5) | Committed: 8,000,000 / 12,000,000 (67%) |
| 4.5 | Thanh toán NVL | Achieved: 8,000,000 / 12,000,000 (67%) |
| 4.6 | Mua thêm NVL 5,000,000 VNĐ | Committed: 13,000,000 / 12,000,000 (108%) → VƯỢT |
| 4.7 | Kiểm tra cảnh báo vượt ngân sách | Hệ thống hiển thị warning hoặc block tùy cấu hình |
| 4.8 | Xem báo cáo Budget vs Actual | Bảng so sánh Committed / Achieved / Remaining |

#### Tiêu chí PASS/FAIL:

| Tiêu chí | PASS | FAIL |
|----------|------|------|
| Tạo Budget gắn Analytic | Hoạt động, tracking tự động | Phải tracking thủ công |
| Committed vs Achieved | Cập nhật tự động khi tạo PO + thanh toán | Không phân biệt committed/achieved |
| Cảnh báo vượt ngân sách | Warning hiển thị khi > 100% | Không có cảnh báo |
| Báo cáo Budget | Bảng so sánh rõ ràng, % completion | Không có hoặc thiếu data |

---

### 4.5 KỊCH BẢN 5: Hệ thống Mã QR

**Mục tiêu:** Chứng minh khả năng xây dựng QR workflow custom trên Odoo 19

#### Thiết kế QR Code:

```
Cấu trúc mã QR:
┌─────────────────────────────────┐
│  URL: https://erp.[ten-cong-ty].vn    │
│  /qr/{manufacturing_order_id}   │
│  /{product_sequence}            │
│                                 │
│  Ví dụ:                        │
│  /qr/MO00125/SP01              │
│                                 │
│  Khi scan → Hiển thị:          │
│  ├─ Tên sản phẩm               │
│  ├─ Mã dự án                   │
│  ├─ Trạng thái hiện tại        │
│  ├─ Lịch sử các khâu           │
│  ├─ Kết quả QC                 │
│  └─ Actions (Bắt đầu/KT khâu) │
└─────────────────────────────────┘
```

#### Bước thực hiện:

| Bước | Hành động | Kết quả mong đợi |
|------|-----------|-------------------|
| 5.1 | Tạo custom module `custom_qr` với QR generator | Module cài đặt thành công |
| 5.2 | Tạo MO → Tự động sinh QR Code | QR Code hiển thị trên form MO, in được |
| 5.3 | In QR Code trên sticker | PDF sticker với QR + thông tin cơ bản |
| 5.4 | Scan QR bằng camera tablet | Mở trang trạng thái sản phẩm trong browser |
| 5.5 | Trang trạng thái hiển thị đúng thông tin | Tên SP, dự án, khâu hiện tại, lịch sử |
| 5.6 | Thợ nhấn "Bắt đầu khâu" trên trang QR | WO bắt đầu, timer chạy |
| 5.7 | Thợ nhấn "Hoàn thành khâu" | WO hoàn thành, chuyển khâu tiếp |

#### Prototype Module Structure:

```
custom_qr/
├── __manifest__.py
├── __init__.py
├── models/
│   ├── __init__.py
│   ├── mrp_production.py      # Thêm field QR vào MO
│   └── qr_scan_log.py         # Log lịch sử scan
├── controllers/
│   ├── __init__.py
│   └── qr_controller.py       # HTTP endpoint /qr/<mo_id>/<seq>
├── views/
│   ├── mrp_production_views.xml  # Hiển thị QR trên form MO
│   └── qr_scan_templates.xml    # Template trang scan
├── static/
│   └── src/
│       └── css/
│           └── qr_mobile.css    # CSS responsive cho mobile
├── report/
│   └── qr_sticker_report.xml   # Template in sticker QR
└── security/
    └── ir.model.access.csv
```

#### Tiêu chí PASS/FAIL:

| Tiêu chí | PASS | FAIL |
|----------|------|------|
| QR tự động sinh khi tạo MO | Sinh ngay, hiển thị trên form | Phải thao tác thêm để sinh |
| Scan QR hiển thị thông tin | < 3 giây, đầy đủ thông tin, mobile-friendly | Chậm > 5s, thiếu thông tin, không responsive |
| Action từ trang QR | Bắt đầu/Kết thúc WO hoạt động đúng | Lỗi hoặc không thay đổi trạng thái |
| In sticker QR | PDF rõ nét, đúng kích thước sticker | Mờ, sai kích thước, không scan được |

---

## 5. TIÊU CHÍ ĐÁNH GIÁ TỔNG HỢP

### 5.1 Bảng điểm POC

| # | Kịch bản | Trọng số | Điểm tối đa | PASS khi ≥ |
|---|----------|----------|-------------|------------|
| **0** | **CRM Pipeline & Tiền SX** | **15%** | **15** | **12** |
| 1 | Quản lý Tiến độ | 20% | 20 | 16 |
| 2 | Quản lý Chất lượng | 15% | 15 | 12 |
| 3 | Quản lý Chi phí 3 cấp | 20% | 20 | 16 |
| 4 | Quản lý Ngân sách | 15% | 15 | 12 |
| 5 | Hệ thống Mã QR | 15% | 15 | 10 |
| | **TỔNG** | **100%** | **100** | **78** |

### 5.2 Thang điểm chi tiết

Mỗi tiêu chí trong từng kịch bản được chấm theo thang:

| Điểm | Mô tả |
|------|-------|
| **5** | Hoạt động hoàn hảo, không cần custom |
| **4** | Hoạt động tốt, cần cấu hình nhỏ |
| **3** | Hoạt động được, cần custom module nhỏ |
| **2** | Hoạt động một phần, cần custom đáng kể |
| **1** | Không hoạt động, cần xây dựng từ đầu |
| **0** | Không khả thi trên nền tảng này |

### 5.3 Quy tắc đánh giá

- **PASS tổng thể:** Tổng điểm ≥ 78/100 VÀ không có kịch bản nào dưới ngưỡng PASS riêng
- **CONDITIONAL PASS:** Tổng điểm ≥ 65/100, có 1-2 kịch bản dưới ngưỡng nhưng có giải pháp thay thế
- **FAIL:** Tổng điểm < 65/100 hoặc có ≥ 2 kịch bản điểm 0

---

## 6. KẾ HOẠCH THỰC HIỆN POC

### 6.1 Timeline: 15 ngày làm việc (3 tuần)

```
Tuần 1: Chuẩn bị + Kịch bản 1-2
├── Ngày 1-2: Cài đặt môi trường, cấu hình cơ bản
├── Ngày 3-4: Nhập dữ liệu mẫu (NVL, Work Centers, BOM)
└── Ngày 5:   Thực hiện Kịch bản 1 (Tiến độ) + Kịch bản 2 (Chất lượng)

Tuần 2: Kịch bản 3-4 + Phát triển QR
├── Ngày 6-7: Thực hiện Kịch bản 3 (Chi phí 3 cấp)
├── Ngày 8:   Thực hiện Kịch bản 4 (Ngân sách)
└── Ngày 9-10: Phát triển prototype module QR

Tuần 3: Kịch bản 5 + Tổng hợp
├── Ngày 11-12: Thực hiện Kịch bản 5 (QR Code)
├── Ngày 13:    Fix issues, test lại các kịch bản
├── Ngày 14:    Tổng hợp kết quả, chấm điểm
└── Ngày 15:    Demo cho stakeholders, báo cáo
```

### 6.2 Nhân sự POC

| Vai trò | Số lượng | Thời gian | Nhiệm vụ |
|---------|----------|-----------|----------|
| Odoo Developer | 1 | 15 ngày | Cài đặt, cấu hình, phát triển QR module |
| Business Analyst | 1 | 10 ngày | Chuẩn bị dữ liệu mẫu, thực hiện kịch bản, đánh giá |
| Trưởng phòng SX (nội bộ) | 1 | 3 ngày | Tham gia đánh giá kịch bản 1, 2, 5 |
| Kế toán trưởng (nội bộ) | 1 | 2 ngày | Tham gia đánh giá kịch bản 3, 4 |

### 6.3 Chi phí POC

| Hạng mục | Chi phí (VNĐ) |
|----------|---------------|
| Nhân sự (Developer + BA) | 25,000,000 - 35,000,000 |
| License Odoo EE trial (15 ngày) | 0 (Odoo cung cấp trial miễn phí) |
| Hạ tầng (Docker trên máy local) | 0 |
| Tablet test (mượn hoặc thuê) | 1,000,000 - 2,000,000 |
| **TỔNG** | **26,000,000 - 37,000,000** |

---

## 7. KẾT QUẢ MONG ĐỢI

### 7.1 Deliverables sau POC

| # | Deliverable | Mô tả |
|---|-------------|-------|
| 1 | **Báo cáo kết quả POC** | Bảng chấm điểm 5 kịch bản, kết luận PASS/FAIL |
| 2 | **Video demo** | Quay video demo từng kịch bản (5-10 phút/KB) |
| 3 | **Danh sách Gap** | Liệt kê tính năng thiếu cần custom development |
| 4 | **Ước tính effort chính xác** | Effort phát triển custom modules (ngày công) |
| 5 | **Prototype QR module** | Source code module custom_qr đã test |
| 6 | **Đề xuất Go/No-Go** | Khuyến nghị có triển khai dự án chính thức hay không |

### 7.2 Kết quả dự kiến (Dự đoán trước khi thực hiện)

| Kịch bản | Dự đoán | Lý do |
|----------|---------|-------|
| **0. CRM Pipeline** | **PASS (14/15)** | **CRM module có sẵn, Kanban linh hoạt, chỉ cần config stages + custom fields nhỏ** |
| 1. Tiến độ | **PASS (18/20)** | MRP + Shop Floor v19 đã hoàn thiện |
| 2. Chất lượng | **PASS (13/15)** | Quality module tích hợp tốt, có thể thiếu một số loại check đặc thù |
| 3. Chi phí 3 cấp | **CONDITIONAL (15/20)** | Analytic 3 plan hoạt động tốt, nhưng propagation SO→MO cần MRP Project module |
| 4. Ngân sách | **PASS (13/15)** | Budget module chuẩn, cần test kỹ cảnh báo tự động |
| 5. Mã QR | **PASS (12/15)** | Cần custom dev nhưng khả thi, prototype 3-4 ngày |
| **TỔNG DỰ KIẾN** | **85/100 - PASS** | Đạt yêu cầu, CRM Pipeline rất phù hợp |

---

## 8. RỦI RO POC VÀ GIẢI PHÁP

| # | Rủi ro | Giải pháp |
|---|--------|-----------|
| 1 | Odoo 19 trial hết hạn trước khi hoàn thành | Dùng Docker self-host, đăng ký trial sớm |
| 2 | MRP Project module không tương thích v19 | Liên hệ nhà phát triển module, hoặc tự custom propagation |
| 3 | QR prototype không kịp trong 3 ngày | Ưu tiên core flow (sinh QR + scan xem), bỏ action từ QR |
| 4 | Stakeholders không có thời gian tham gia | Ghi video demo, đánh giá async |
| 5 | Dữ liệu mẫu không đại diện | Chuẩn bị cùng Trưởng phòng SX trước khi bắt đầu |

---

## 9. QUYẾT ĐỊNH GO/NO-GO

### 9.1 Điều kiện GO (Triển khai dự án)

- [ ] Tổng điểm POC ≥ 78/100
- [ ] Không có kịch bản nào điểm 0
- [ ] Chi phí custom phù hợp với ngân sách dự án
- [ ] Stakeholders đồng thuận
- [ ] Nhân sự triển khai sẵn sàng

### 9.2 Điều kiện NO-GO (Không triển khai)

- [ ] Tổng điểm POC < 65/100
- [ ] Có ≥ 2 kịch bản cốt lõi (1, 3, 5) FAIL
- [ ] Chi phí custom vượt quá 400 triệu VNĐ
- [ ] Phát hiện limitation không thể khắc phục

### 9.3 Điều kiện CONDITIONAL GO (Triển khai có điều kiện)

- [ ] Tổng điểm 65-77/100
- [ ] Có giải pháp thay thế cho các kịch bản dưới ngưỡng
- [ ] Ban lãnh đạo chấp nhận rủi ro sau khi được thông báo

---

**Phê duyệt POC:**

| Vai trò | Họ tên | Chữ ký | Ngày |
|---------|--------|--------|------|
| Sponsor dự án | | | |
| PM | | | |
| Trưởng phòng SX | | | |
