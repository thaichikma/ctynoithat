# TÀI LIỆU QUY TRÌNH NGHIỆP VỤ

## HỆ THỐNG QUẢN LÝ SẢN XUẤT NỘI THẤT [TÊN CÔNG TY]

**Phiên bản:** 1.1  
**Ngày lập:** 18/03/2026  
**Cập nhật:** 18/03/2026 - Bổ sung CRM Pipeline, Pre-production workflow, Revision loop  
**Nền tảng:** Odoo 19 Enterprise  

---

## MỤC LỤC

1. [Quy trình tổng quan](#1-quy-trình-tổng-quan)
2. [QT-00: CRM Pipeline & Tiền sản xuất](#2-qt-00-crm-pipeline--tiền-sản-xuất)
3. [QT-01: Báo giá và Đơn hàng](#3-qt-01-báo-giá-và-đơn-hàng)
4. [QT-02: Thiết kế kỹ thuật và BOM](#4-qt-02-thiết-kế-kỹ-thuật-và-bom)
5. [QT-03: Lập kế hoạch sản xuất](#5-qt-03-lập-kế-hoạch-sản-xuất)
6. [QT-04: Mua hàng và Quản lý NVL](#6-qt-04-mua-hàng-và-quản-lý-nvl)
7. [QT-05: Sản xuất và Shop Floor](#7-qt-05-sản-xuất-và-shop-floor)
8. [QT-06: Kiểm tra chất lượng](#8-qt-06-kiểm-tra-chất-lượng)
9. [QT-07: Đóng gói và Giao hàng](#9-qt-07-đóng-gói-và-giao-hàng)
10. [QT-08: Quản lý chi phí và Ngân sách](#10-qt-08-quản-lý-chi-phí-và-ngân-sách)
11. [QT-09: QR Code Workflow](#11-qt-09-qr-code-workflow)
12. [Bảng tổng hợp vai trò](#12-bảng-tổng-hợp-vai-trò)

---

## 1. QUY TRÌNH TỔNG QUAN

### 1.1 Chuỗi giá trị sản xuất (Value Chain)

```
GĐ 0: TIỀN SX       GĐ 1: KINH DOANH     GĐ 2: KỸ THUẬT       GĐ 3: SẢN XUẤT       GĐ 4: GIAO HÀNG
(CRM Pipeline)       (Sales)               (MRP)                 (Shop Floor)          (Delivery)
┌──────────────┐   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│              │   │              │    │              │    │              │    │              │
│ Tiếp nhận    │   │ Báo giá     │    │ Hoàn thiện   │    │ 10 khâu SX   │    │ Đóng gói     │
│ Khảo sát     │──▶│ Đàm phán   │───▶│ BOM chính    │───▶│              │───▶│              │
│ Thiết kế CAD │   │ Chốt giá   │    │ thức         │    │ Cắt→CNC→     │    │ Giao hàng    │
│ Bóc tách BOM │   │ Đặt cọc    │    │ Duyệt BOM   │    │ Lắp ráp→Sơn→ │    │              │
│ Tính giá sơ bộ│   │ Ký HĐ      │    │              │    │ Bọc→QC       │    │ Lắp đặt     │
│              │   │              │    │              │    │              │    │              │
│ (Có thể loop │   │              │    │              │    │              │    │ Nghiệm thu   │
│  nhiều vòng) │   │              │    │              │    │              │    │              │
└──────────────┘   └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
       │                  │                   │                   │                    │
       ▼                  ▼                   ▼                   ▼                    ▼
  ┌──────────┐     ┌──────────┐       ┌──────────┐       ┌──────────────┐    ┌──────────┐
  │ CRM      │     │ Tạo      │       │ Tạo MO + │       │ QR Tracking  │    │ Đóng dự  │
  │ Pipeline │     │ Project  │       │ Budget   │       │ Quality Check│    │ án       │
  │ Kanban   │     │ Analytic │       │ PO NVL   │       │ Cost Record  │    │ Báo cáo  │
  └──────────┘     └──────────┘       └──────────┘       └──────────────┘    └──────────┘
```

### 1.2 Tổng hợp quy trình và Module

| Quy trình | Module Odoo chính | Vai trò chính |
|-----------|-------------------|---------------|
| **QT-00: CRM Pipeline & Tiền SX** | **CRM, Documents, Custom** | **Kinh doanh, Kỹ sư TK** |
| QT-01: Báo giá & Đơn hàng | Sales, Project, Custom | Kinh doanh |
| QT-02: Thiết kế & BOM | MRP, Documents | Kỹ sư thiết kế |
| QT-03: Lập kế hoạch SX | MRP, Planning | Quản lý SX |
| QT-04: Mua hàng & NVL | Purchase, Inventory | Mua hàng, Kho |
| QT-05: Sản xuất & Shop Floor | MRP, Shop Floor | Thợ xưởng, Tổ trưởng |
| QT-06: Kiểm tra chất lượng | Quality | QC, Tổ trưởng |
| QT-07: Đóng gói & Giao hàng | Inventory, Custom | Kho, Giao hàng |
| QT-08: Chi phí & Ngân sách | Accounting, Budget | Kế toán |
| QT-09: QR Code | Custom (custom_qr) | Tất cả |

---

## 2. QT-00: CRM PIPELINE & TIỀN SẢN XUẤT

### 2.1 Mô tả quy trình

Đây là quy trình **quan trọng nhất** đặc thù cho sản xuất nội thất theo đơn đặt hàng. Trước khi có đơn hàng chính thức (SO), mỗi cơ hội kinh doanh phải trải qua nhiều giai đoạn: khảo sát, thiết kế, bóc tách BOM, tính giá, đàm phán - và **có thể lặp lại nhiều vòng** khi KH thay đổi yêu cầu.

Module CRM của Odoo cung cấp **Kanban Pipeline** để theo dõi trực quan tất cả cơ hội đang ở giai đoạn nào.

### 2.2 CRM Pipeline - 8 Giai đoạn

```
CRM PIPELINE KANBAN VIEW
(Mỗi thẻ = 1 cơ hội/yêu cầu khách hàng)

┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│1.TIẾP    │ │2.KHẢO SÁT│ │3.THIẾT KẾ│ │4.BÓC TÁCH│ │5.BÁO GIÁ│ │6.ĐÀM PHÁN│ │7.CHỐT GIÁ│ │8.CHUYỂN  │
│  NHẬN    │ │          │ │  CAD     │ │  BOM     │ │          │ │          │ │  ĐẶT CỌC │ │  SẢN XUẤT│
│          │ │          │ │          │ │          │ │          │ │          │ │          │ │          │
│ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │
│ │VP ABC│ │ │ │Nhà   │ │ │ │VP ABC│ │ │ │Biệt  │ │ │ │Nhà   │ │ │ │Quán  │ │ │ │Villa │ │ │ │Shop  │ │
│ │T5    │ │ │ │anh   │ │ │ │T5    │ │ │ │thự   │ │ │ │anh   │ │ │ │cafe  │ │ │ │DEF   │ │ │ │GHI   │ │
│ │250tr │ │ │ │Tuấn  │ │ │ │250tr │ │ │ │XYZ   │ │ │ │Tuấn  │ │ │ │JKL   │ │ │ │1.2tỷ │ │ │ │800tr │ │
│ └──────┘ │ │ └──────┘ │ │ └──────┘ │ │ └──────┘ │ │ └──────┘ │ │ └──────┘ │ │ └──────┘ │ │ └──────┘ │
│          │ │          │ │          │ │          │ │          │ │          │ │          │ │          │
│  3 deals │ │  1 deal  │ │  2 deals │ │  1 deal  │ │  1 deal  │ │  1 deal  │ │  1 deal  │ │  1 deal  │
│  450tr   │ │  120tr   │ │  750tr   │ │  500tr   │ │  120tr   │ │  300tr   │ │  1.2tỷ   │ │  800tr   │
└──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘
```

### 2.3 Chi tiết 8 giai đoạn

| Stage | Tên giai đoạn | Người phụ trách | Công việc cần làm | Điều kiện chuyển stage tiếp | Thời gian TB |
|:---:|---|---|---|---|:---:|
| **1** | Tiếp nhận | Kinh doanh | Ghi nhận yêu cầu KH, tạo CRM Opportunity, đánh giá sơ bộ khả thi | Có đủ thông tin: vị trí, diện tích, phong cách, ngân sách KH | 1-2 ngày |
| **2** | Khảo sát | KD + Kỹ sư TK | Đo đạc tại công trình, chụp ảnh hiện trạng, trao đổi chi tiết với KH | Upload ảnh + file đo đạc + biên bản khảo sát vào CRM | 2-3 ngày |
| **3** | Thiết kế CAD | Kỹ sư TK | Vẽ CAD layout, thiết kế từng SP, render 3D, xuất bản vẽ | KH duyệt mẫu thiết kế (ghi nhận trong chatter CRM) | 5-10 ngày |
| **4** | Bóc tách BOM | Kỹ sư TK + KD | Tạo BOM sơ bộ từ bản vẽ, liệt kê NVL + số lượng chi tiết | BOM hoàn thành cho tất cả SP trong đơn | 3-5 ngày |
| **5** | Báo giá | Kinh doanh | Tính giá thành từ BOM, thêm margin, tạo Quotation (Sale) | Quotation PDF gửi KH (linked từ CRM → SO) | 1-2 ngày |
| **6** | Đàm phán | Kinh doanh | KH phản hồi, đàm phán giá, thương lượng NVL thay thế | KH đồng ý giá HOẶC quay lại stage 3/4 nếu thay đổi TK | 3-7 ngày |
| **7** | Chốt giá / Đặt cọc | KD + Kế toán | Ký hợp đồng, nhận đặt cọc (30-50%) | Đã nhận cọc (ghi nhận payment trong Odoo) | 2-5 ngày |
| **8** | Chuyển sản xuất | Hệ thống | Confirm SO → Tạo Project + MO + Budget tự động | MO đã tạo, NVL đã check availability | 1 ngày |

### 2.4 Vòng lặp đàm phán (Revision Loop)

**Đặc thù quan trọng:** Khách hàng nội thất custom thường thay đổi yêu cầu 2-3 lần trước khi chốt. Hệ thống phải hỗ trợ quay ngược stage:

```
                    ┌──────────────────────────────────────┐
                    │          REVISION LOOP                │
                    │   KH thay đổi thiết kế / NVL / SL    │
                    │                                      │
                    ▼                                      │
Stage 3 ──────▶ Stage 4 ──────▶ Stage 5 ──────▶ Stage 6 ──┘
(Thiết kế      (Bóc tách       (Báo giá)       (Đàm phán)
 CAD)           BOM)                                │
                                                    │
                                              ┌─────┴─────┐
                                              ▼           ▼
                                        KH đồng ý    KH từ chối
                                              │       (Lost deal)
                                              ▼
                                         Stage 7
                                        (Chốt giá)
```

**Cách xử lý trong Odoo:**
- Kinh doanh **kéo thẻ CRM ngược** về stage "Thiết kế CAD" hoặc "Bóc tách BOM"
- Ghi **lý do thay đổi** trong chatter (log note)
- Hệ thống tự tăng **Revision Count** trên Quotation
- BOM được **duplicate thành phiên bản mới** (v1, v2, v3...)
- Tất cả lịch sử thay đổi được lưu giữ → Sau này đánh giá KPI

### 2.5 Thông tin trên mỗi thẻ CRM Opportunity

| Trường | Mô tả | Bắt buộc? |
|--------|-------|:---------:|
| Tên cơ hội | "Nội thất VP ABC - Tầng 5" | ✅ |
| Khách hàng | Công ty / Cá nhân | ✅ |
| Người phụ trách | Nhân viên KD chính | ✅ |
| Giá trị ước tính | Ước tính tổng giá trị đơn hàng | ✅ |
| Ngày dự kiến chốt | Expected closing date | ✅ |
| Loại dự án | Văn phòng / Nhà ở / Khách sạn / F&B / Khác | ✅ |
| Diện tích | m² khu vực thi công | Nên có |
| Tags | Phân loại: Gỗ, Kim loại, Đa vật liệu... | Nên có |
| Linked Quotation | Liên kết sang Sale Quotation khi đến stage 5 | Tự động |
| File đính kèm | Ảnh khảo sát, file CAD, BOM draft | Theo stage |

### 2.6 Pre-production Project (Cho đơn hàng lớn)

Với đơn hàng > 200 triệu VNĐ hoặc > 10 sản phẩm, tạo **Project tiền sản xuất** với task chi tiết:

```
Project: [PRE] Nội thất VP ABC - Tầng 5
│
├── Task 1: Khảo sát công trình           ✅ Done     (2 ngày)   👤 KD: Mai
│   ├── Subtask: Đo đạc khu vực
│   ├── Subtask: Chụp ảnh hiện trạng
│   └── Subtask: Ghi nhận yêu cầu KH
│
├── Task 2: Thiết kế CAD                  ✅ Done     (7 ngày)   👤 TK: Hoàng
│   ├── Subtask: Layout tổng thể tầng 5
│   ├── Subtask: TK bàn làm việc (5 loại)
│   ├── Subtask: TK tủ hồ sơ (3 loại)
│   ├── Subtask: TK ghế (2 loại)
│   └── Subtask: Render 3D phối cảnh
│
├── Task 3: KH duyệt mẫu thiết kế        ✅ Done     (3 ngày)   👤 KD: Mai
│   └── Subtask: Họp trình bày, ghi nhận feedback
│
├── Task 4: Bóc tách BOM                  🔄 Doing    (4 ngày)   👤 TK: Hoàng
│   ├── Subtask: BOM bàn làm việc (5 SP)  ✅ Done
│   ├── Subtask: BOM tủ hồ sơ (3 SP)      🔄 Doing
│   └── Subtask: BOM ghế (2 SP)           ⬜ Todo
│
├── Task 5: Tính giá thành                ⬜ Todo     (1 ngày)   👤 KD: Mai
│
├── Task 6: Lập & gửi báo giá KH         ⬜ Todo     (1 ngày)   👤 KD: Mai
│
├── Task 7: Đàm phán & chốt giá          ⬜ Todo     (5 ngày)   👤 KD: Mai
│
└── Task 8: Nhận cọc & chuyển SX          ⬜ Todo     (2 ngày)   👤 KT + KD

Tiến độ tổng: ████████████░░░░░░░░  60%
```

### 2.7 KPI theo dõi Pipeline

| KPI | Công thức | Mục tiêu | Đo khi nào |
|-----|-----------|----------|------------|
| **Win Rate** | Số deal Won / Tổng deal | ≥ 30% | Hàng tháng |
| **Avg. Time to Close** | TB số ngày từ stage 1 → stage 8 | ≤ 30 ngày | Hàng tháng |
| **Pipeline Value** | Tổng giá trị tất cả deal đang mở | Trending up | Hàng tuần |
| **Stage Conversion** | % chuyển đổi giữa mỗi stage | Track xu hướng | Hàng tháng |
| **Revision Rate** | TB số lần revision trước khi chốt | ≤ 2 lần | Hàng tháng |
| **Quote-to-Order** | Số SO / Số Quotation gửi | ≥ 40% | Hàng tháng |
| **Time per Stage** | TB số ngày ở mỗi stage | Giảm dần | Hàng tháng |
| **Lost Reason** | Phân loại lý do mất deal | Phân tích | Hàng quý |

### 2.8 Quy tắc nghiệp vụ

| # | Quy tắc | Mô tả |
|---|---------|-------|
| QT00-R1 | Mọi yêu cầu KH phải tạo CRM Opportunity | Không được báo giá "ngoài hệ thống" |
| QT00-R2 | Stage 3 (Thiết kế) phải có file CAD đính kèm | Không cho chuyển stage 4 nếu thiếu |
| QT00-R3 | Stage 4 (BOM) phải hoàn thành 100% SP | Không cho chuyển stage 5 nếu BOM thiếu |
| QT00-R4 | Stage 5 (Báo giá) phải link Quotation từ Sales | Tạo Quotation từ nút "New Quotation" trên CRM |
| QT00-R5 | Stage 6 → quay lại 3/4 phải ghi lý do | Ghi note bắt buộc khi kéo ngược |
| QT00-R6 | Stage 7 (Đặt cọc) yêu cầu ≥ 30% giá trị HĐ | Không chuyển stage 8 nếu cọc < 30% |
| QT00-R7 | Deal > 500 triệu cần Giám đốc duyệt tại stage 7 | Workflow approval |
| QT00-R8 | Deal không hoạt động > 14 ngày → Auto reminder | Activity scheduled cho KD phụ trách |
| QT00-R9 | Lost deal phải chọn Lost Reason | Bắt buộc để phân tích sau này |

---

## 3. QT-01: BÁO GIÁ VÀ ĐƠN HÀNG

### 3.1 Mô tả quy trình

Quy trình báo giá bắt đầu **từ CRM Pipeline stage 5** (sau khi BOM đã bóc tách xong). Quotation trong Odoo Sales được tạo và liên kết trực tiếp với CRM Opportunity. Mỗi Quotation có **trạng thái chi tiết** (quotation_stage) để biết chính xác báo giá đang ở đâu.

### 3.2 Trạng thái chi tiết trên Quotation (Custom)

Ngoài trạng thái mặc định của Odoo (Draft/Sent/Sale Order/Cancelled), hệ thống bổ sung trường **Quotation Stage** trên mỗi báo giá:

```
QUOTATION STATUS BAR (hiển thị trên form Quotation):

[Nháp] → [Đang tính giá] → [Chờ duyệt nội bộ] → [Đã gửi KH] →
→ [KH đang xem xét] → [Đang đàm phán] → [KH yêu cầu sửa] →
→ [Đã chốt giá] → [Chờ đặt cọc] → [Đã xác nhận SX]
```

| Stage trên Quotation | Mô tả | Người chuyển |
|---|---|---|
| `draft` - Nháp | Quotation vừa tạo từ CRM | Hệ thống |
| `costing` - Đang tính giá | BOM đã có, đang tính giá thành + margin | Kinh doanh |
| `internal_review` - Chờ duyệt nội bộ | Giá đã tính, chờ QL duyệt (nếu > ngưỡng) | Kinh doanh |
| `sent` - Đã gửi KH | PDF đã gửi email/in cho KH | Kinh doanh |
| `customer_review` - KH đang xem xét | Chờ KH phản hồi | KH |
| `negotiating` - Đang đàm phán | KH đang thương lượng giá/NVL/SL | Kinh doanh |
| `revision` - KH yêu cầu sửa | KH muốn thay đổi TK/NVL → quay lại CRM stage 3/4 | Kinh doanh |
| `price_agreed` - Đã chốt giá | KH đồng ý giá, chuẩn bị HĐ | Kinh doanh |
| `deposit_pending` - Chờ đặt cọc | HĐ đã ký, chờ KH chuyển cọc ≥ 30% | Kế toán |
| `confirmed` - Đã xác nhận SX | Đã nhận cọc → Confirm SO → Tạo MO/Project | Hệ thống |

### 3.3 Sơ đồ quy trình (Cập nhật)

```
     Từ CRM Pipeline Stage 5
              │
              ▼
┌───────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ Tạo Quotation     │     │ Tính giá thành   │     │ Duyệt nội bộ    │
│ (link từ CRM)     │────▶│ từ BOM + margin  │────▶│ (nếu > ngưỡng)  │
│ Stage: draft      │     │ Stage: costing   │     │ Stage: review    │
└───────────────────┘     └──────────────────┘     └────────┬─────────┘
                                                             │
                                                             ▼
┌───────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ KH đang xem xét   │     │ Gửi PDF cho KH   │     │                  │
│ (chờ phản hồi)    │◀────│ Email / In       │◀────│ Đã duyệt         │
│ Stage: customer_   │     │ Stage: sent      │     │                  │
│        review      │     └──────────────────┘     └──────────────────┘
└────────┬──────────┘
         │
    ┌────┴──────────┐
    ▼               ▼
┌────────┐    ┌──────────────┐
│ Đồng ý │    │ Đàm phán /   │──────┐
│ giá    │    │ Yêu cầu sửa │      │
└───┬────┘    └──────────────┘      │
    │                               │
    │         ┌─────────────────────┘
    │         ▼
    │    ┌──────────────────┐
    │    │ Revision:        │
    │    │ Quay lại CRM     │
    │    │ Stage 3 hoặc 4   │──▶ Sửa TK/BOM ──▶ Tính giá lại ──▶ Gửi lại KH
    │    │ (Tăng revision#) │
    │    └──────────────────┘
    │
    ▼
┌───────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ Chốt giá          │     │ Ký HĐ + Đặt cọc │     │ Confirm SO       │
│ Stage: price_     │────▶│ Stage: deposit_  │────▶│ Stage: confirmed │
│        agreed     │     │        pending   │     │ → Tạo Project    │
└───────────────────┘     └──────────────────┘     │ → Tạo MO        │
                                                   │ → Tạo Budget     │
                                                   └──────────────────┘
```

### 3.4 Chi tiết từng bước

| Bước | Hành động | Module | Người thực hiện | Input | Output |
|------|-----------|--------|-----------------|-------|--------|
| 1 | Từ CRM stage 5, nhấn "New Quotation" | CRM → Sales | Kinh doanh | CRM Opportunity | Quotation draft (linked) |
| 2 | Thêm sản phẩm, link BOM đã tạo ở stage 4 | Sales + MRP | Kinh doanh | BOM sơ bộ | Quotation lines |
| 3 | Hệ thống tự tính giá thành từ BOM (NVL + nhân công) | Custom module | Hệ thống | BOM + Cost rates | Giá thành ước tính |
| 4 | Kinh doanh thêm margin → Đặt giá bán | Sales | Kinh doanh | Giá thành | Giá bán |
| 5 | Nếu SO > 100 triệu: chờ QL duyệt giá | Sales workflow | QL Kinh doanh | Quotation | Approved/Rejected |
| 6 | Gửi Quotation PDF cho KH (Email) | Sales | Kinh doanh | Quotation approved | PDF báo giá |
| 7a | KH đồng ý → Chuyển stage "Chốt giá" | Sales + CRM | Kinh doanh | KH xác nhận | price_agreed |
| 7b | KH muốn sửa → Ghi revision, quay CRM về stage 3/4 | CRM | Kinh doanh | KH feedback | Revision +1, quay loop |
| 8 | Ký HĐ, nhận cọc ≥ 30% | Sales + Accounting | KD + Kế toán | HĐ ký + Cọc | Payment registered |
| 9 | Confirm SO → Tự động tạo Project + MO + Analytic + Budget | Sales→Project→MRP | Hệ thống | SO confirmed | Project + MOs + Budget |

### 3.5 Thông tin bổ sung trên Quotation (Custom fields)

| Trường | Kiểu | Mô tả |
|--------|------|-------|
| `quotation_stage` | Selection | Trạng thái chi tiết (10 stages như trên) |
| `revision_count` | Integer | Số lần KH yêu cầu sửa (0, 1, 2...) |
| `revision_notes` | Text | Ghi chú lý do sửa mỗi lần |
| `deposit_percentage` | Float | % đặt cọc thực tế |
| `deposit_amount` | Monetary | Số tiền cọc đã nhận |
| `crm_lead_id` | Many2one | Liên kết CRM Opportunity |
| `design_file_ids` | Many2many | File CAD đính kèm |
| `bom_ready_rate` | Float (computed) | % BOM đã hoàn thành (3/10 SP = 30%) |
| `expected_margin` | Float (computed) | % lợi nhuận dự kiến |
| `project_type` | Selection | Văn phòng / Nhà ở / Khách sạn / F&B / Khác |

### 3.6 Quy tắc nghiệp vụ (Cập nhật)

| # | Quy tắc | Mô tả |
|---|---------|-------|
| QT01-R1 | Quotation phải link CRM Opportunity | Không tạo Quotation "rời" ngoài CRM |
| QT01-R2 | Mỗi SO line phải có BOM | Không cho confirm SO nếu thiếu BOM |
| QT01-R3 | Giá bán ≥ Giá thành × 1.15 | Cảnh báo nếu margin < 15% |
| QT01-R4 | Quotation hết hạn sau 30 ngày | Tự động chuyển "Expired" + thông báo KD |
| QT01-R5 | SO > 100 triệu VNĐ cần phê duyệt QL | Workflow approval trước khi gửi KH |
| QT01-R6 | Đặt cọc ≥ 30% trước khi confirm SO | Block confirm nếu cọc chưa đủ |
| QT01-R7 | Revision > 3 lần cần báo cáo TP Kinh doanh | Escalation để hỗ trợ đàm phán |
| QT01-R8 | Stage "KH đang xem xét" > 7 ngày → Auto reminder | Activity nhắc KD follow-up |

---

## 3. QT-02: THIẾT KẾ KỸ THUẬT VÀ BOM

### 3.1 Sơ đồ quy trình

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Nhận yêu cầu │     │ Thiết kế     │     │ Upload bản   │
│ từ SO/Project│────▶│ chi tiết     │────▶│ vẽ vào       │
│              │     │ (CAD)        │     │ Documents    │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                                                  ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Duyệt BOM   │     │ Hoàn thiện   │     │ Tạo/Cập nhật │
│ (QL SX)      │◀────│ BOM chính    │◀────│ BOM từ thiết │
│              │     │ thức         │     │ kế           │
└──────┬───────┘     └──────────────┘     └──────────────┘
       │
       ▼
┌──────────────┐
│ BOM approved │
│ → MO Ready   │
│ → Trigger PO │
└──────────────┘
```

### 3.2 Cấu trúc BOM mẫu

#### Ví dụ: BOM Bàn làm việc 1.4m (Gỗ sồi + Sắt)

```
BOM: SP01 - Bàn làm việc 1.4m
├── [Cấp 1] Mặt bàn gỗ sồi 1400x700x25mm     × 1    │ 850,000đ
├── [Cấp 1] Khung chân sắt (Sub-assembly)       × 1    │ 620,000đ
│   ├── [Cấp 2] Ống sắt hộp 40x40x1.4mm        × 6m   │ 180,000đ
│   ├── [Cấp 2] Bát liên kết inox               × 4    │  60,000đ
│   ├── [Cấp 2] Nút chân nhựa 40mm              × 4    │  20,000đ
│   └── [Cấp 2] Sơn tĩnh điện (dịch vụ)        × 1    │ 150,000đ
├── [Cấp 1] Sơn PU mặt bàn                      × 0.5L │ 120,000đ
├── [Cấp 1] Giấy nhám P120, P240, P400          × 3    │  30,000đ
├── [Cấp 1] Vít liên kết M6x30                  × 8    │  16,000đ
├── [Cấp 1] Keo dán gỗ                          × 0.2L │  25,000đ
└── [Cấp 1] Bao bì đóng gói                     × 1 bộ │  80,000đ
                                                         ─────────
                                            Tổng NVL:    1,801,000đ
                                            Nhân công:     900,000đ (ước tính 6h × 150,000đ/h avg)
                                            Overhead 15%:  405,000đ
                                            ─────────────────────────
                                            Giá thành:   3,106,000đ
                                            Giá bán (+45%): 4,500,000đ
```

### 3.3 Quy tắc nghiệp vụ

| # | Quy tắc | Mô tả |
|---|---------|-------|
| QT02-R1 | BOM phải được duyệt trước khi confirm MO | QL SX phê duyệt |
| QT02-R2 | Bản vẽ kỹ thuật phải upload trước khi duyệt BOM | Bắt buộc có document đính kèm |
| QT02-R3 | BOM thay đổi sau khi duyệt → tạo phiên bản mới | Version control, ghi lý do thay đổi |
| QT02-R4 | Template BOM không được xóa | Chỉ archive, không delete |

---

## 4. QT-03: LẬP KẾ HOẠCH SẢN XUẤT

### 4.1 Sơ đồ quy trình

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ MO được tạo  │     │ Kiểm tra     │     │ Lập lịch SX  │
│ từ SO        │────▶│ NVL available│────▶│ theo capacity │
│              │     │              │     │ Work Center  │
└──────────────┘     └──────┬───────┘     └──────┬───────┘
                            │                     │
                     ┌──────┴──────┐              │
                     ▼             ▼              │
              ┌──────────┐  ┌──────────┐         │
              │ Đủ NVL   │  │ Thiếu NVL│         │
              │ → Confirm│  │ → Tạo PO │         │
              │ MO       │  │ chờ nhập │         │
              └──────────┘  └──────────┘         │
                                                  ▼
                                          ┌──────────────┐
                                          │ Gán MO vào   │
                                          │ Planning     │
                                          │ (Gantt chart)│
                                          └──────────────┘
```

### 4.2 Chi tiết lập lịch

| Yếu tố | Mô tả | Module |
|---------|-------|--------|
| Capacity Work Center | Mỗi WC có số giờ/ngày, tính available time | MRP |
| Ưu tiên MO | Dựa trên deadline SO, priority level | MRP |
| NVL availability | Check stock trước khi lên lịch | Inventory |
| Nhân sự | Gán thợ vào từng WO theo kỹ năng | Planning |
| Lead time | Thời gian dự kiến mỗi khâu, tính ngày hoàn thành | MRP Routing |

### 4.3 Quy tắc nghiệp vụ

| # | Quy tắc |
|---|---------|
| QT03-R1 | MO phải được lên lịch trong vòng 2 ngày sau khi tạo |
| QT03-R2 | Không được confirm MO nếu NVL thiếu > 30% BOM |
| QT03-R3 | Work Center không được overload > 120% capacity |
| QT03-R4 | MO có priority "Urgent" được lên lịch trước |

---

## 5. QT-04: MUA HÀNG VÀ QUẢN LÝ NVL

### 5.1 Sơ đồ quy trình

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ MRP tính toán│     │ Tạo Purchase │     │ Gửi PO cho   │
│ NVL cần mua  │────▶│ Order (PO)   │────▶│ Nhà cung cấp │
│ (Procurement)│     │              │     │              │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                                                  ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Cập nhật     │     │ QR scan nhập │     │ NCC giao NVL │
│ stock        │◀────│ kho          │◀────│ Kiểm tra SL  │
│ Available    │     │              │     │ + chất lượng │
└──────────────┘     └──────────────┘     └──────────────┘
       │
       ▼
┌──────────────┐     ┌──────────────┐
│ MO check     │     │ Xuất NVL cho │
│ availability │────▶│ sản xuất     │
│ → Ready      │     │ (QR scan)    │
└──────────────┘     └──────────────┘
```

### 5.2 Chi tiết quy trình xuất NVL cho sản xuất

| Bước | Hành động | Chi tiết |
|------|-----------|----------|
| 1 | MO confirmed → Hệ thống tạo Stock Picking (xuất NVL) | Tự động từ BOM |
| 2 | Kho nhận yêu cầu xuất NVL | Hiển thị trên Inventory dashboard |
| 3 | Nhân viên kho scan QR/Barcode từng NVL | Xác nhận đúng loại, đúng lot |
| 4 | Xác nhận phiếu xuất kho | Trừ tồn kho, ghi analytic |
| 5 | NVL chuyển đến Work Center tương ứng | Location: WC-CAT (ví dụ) |

### 5.3 Quản lý tồn kho

| Loại kho (Location) | Mục đích |
|---------------------|----------|
| WH/Stock | Kho NVL chính |
| WH/Input | Khu nhập hàng từ NCC |
| WH/Production | Khu sản xuất (WIP) |
| WH/Production/WC-CAT | NVL tại khâu Cắt |
| WH/Production/WC-CNC | NVL tại khâu CNC |
| WH/Production/WC-... | ... |
| WH/Finished | Kho thành phẩm |
| WH/Scrap | Kho phế phẩm |
| Partner/Customers | Đã giao cho KH |

### 5.4 Quy tắc nghiệp vụ

| # | Quy tắc |
|---|---------|
| QT04-R1 | PO > 50 triệu VNĐ cần QL Mua hàng phê duyệt |
| QT04-R2 | NVL nhập kho phải được kiểm tra chất lượng (Quality Check on Receipt) |
| QT04-R3 | Reorder Rule: tự động tạo PO khi tồn kho < minimum |
| QT04-R4 | Mỗi lô NVL phải có Lot Number để truy xuất nguồn gốc |

---

## 6. QT-05: SẢN XUẤT VÀ SHOP FLOOR

### 6.1 Sơ đồ quy trình sản xuất 10 khâu

```
    MO Confirmed
         │
         ▼
┌─────────────────┐
│ WO-01: THIẾT KẾ │  ← Kỹ sư xem bản vẽ, xác nhận kỹ thuật
│ WC-TK           │  ← Output: Bản vẽ shop drawing approved
└────────┬────────┘
         ▼
┌─────────────────┐
│ WO-02: CHUẨN BỊ │  ← Kiểm tra NVL đã đủ chưa
│ NVL  WC-NVL     │  ← Output: NVL sẵn sàng tại kho SX
└────────┬────────┘
         ▼
┌─────────────────┐
│ WO-03: CẮT      │  ← Scan QR bắt đầu → Cắt pha phôi
│ WC-CAT          │  ← QC: Đo kích thước (±2mm)
│ 🔍 QCP-01       │  ← Output: Phôi đúng kích thước
└────────┬────────┘
         ▼
┌─────────────────┐
│ WO-04: CNC      │  ← Gia công CNC theo chương trình
│ WC-CNC          │  ← QC: Kiểm tra bề mặt, hình dạng
│ 🔍 QCP-02       │  ← Output: Chi tiết gia công xong
└────────┬────────┘
         ▼
┌─────────────────┐
│ WO-05: LẮP RÁP  │  ← Lắp ráp các chi tiết thành SP
│ WC-LR           │  ← QC: Chụp ảnh sản phẩm
│ 🔍 QCP-03       │  ← Output: Sản phẩm thô hoàn chỉnh
└────────┬────────┘
         ▼
┌─────────────────┐
│ WO-06: SƠN      │  ← Sơn lót, sơn phủ, đánh bóng
│ WC-SON          │  ← QC: Đo độ dày sơn (50-80 micron)
│ 🔍 QCP-04       │  ← Output: Bề mặt hoàn thiện
└────────┬────────┘
         ▼
┌─────────────────┐
│ WO-07: BỌC NỆM  │  ← Bọc da/vải/nệm (nếu có)
│ WC-BN           │  ← Áp dụng cho ghế, sofa...
└────────┬────────┘
         ▼
┌─────────────────┐
│ WO-08: QC       │  ← Kiểm tra tổng thể sản phẩm
│ WC-QC           │  ← QC: Pass/Fail + Chụp ảnh 4 góc
│ 🔍 QCP-05       │  ← Output: SP đạt CL / Rework / Scrap
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
 ┌──────┐ ┌──────┐
 │ PASS │ │ FAIL │
 └──┬───┘ └──┬───┘
    │        │
    ▼        ▼
┌────────┐ ┌──────────┐
│WO-09:  │ │Quality   │
│ĐÓNG GÓI│ │Alert     │
│WC-DG   │ │→ Rework  │
└───┬────┘ │  hoặc    │
    │      │  Scrap   │
    ▼      └──────────┘
┌─────────────────┐
│ WO-10: GIAO HÀNG│  ← Vận chuyển + Lắp đặt tại công trình
│ WC-GH           │  ← QR scan xác nhận giao + KH ký nhận
└─────────────────┘
```

### 6.2 Thao tác trên Shop Floor (Tablet)

#### Giao diện thợ xưởng:

```
┌─────────────────────────────────────────────┐
│  SHOP FLOOR - Work Center: CẮT / PHA PHÔI  │
│  Thợ: Nguyễn Văn A                    [⚙]  │
├─────────────────────────────────────────────┤
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │ 📋 MO00125-SP01 - Bàn làm việc     │    │
│  │    Dự án: Nội thất VP ABC - T5      │    │
│  │    Ưu tiên: ⭐⭐⭐ Cao              │    │
│  │    NVL: ✅ Sẵn sàng                │    │
│  │                                     │    │
│  │    [▶ BẮT ĐẦU]  [📸 SCAN QR]      │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │ 📋 MO00126-SP03 - Ghế giám đốc     │    │
│  │    Dự án: Nội thất VP ABC - T5      │    │
│  │    Ưu tiên: ⭐⭐ Trung bình         │    │
│  │    NVL: ⚠️ Chờ gỗ walnut           │    │
│  │                                     │    │
│  │    [Chờ NVL]                        │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │ ⏱ ĐANG LÀM: MO00120-SP02          │    │
│  │    Thời gian: 02:35:12              │    │
│  │                                     │    │
│  │    [⏸ TẠM DỪNG]  [✅ HOÀN THÀNH]   │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  [📊 Tiến độ hôm nay: 3/5 WO]             │
└─────────────────────────────────────────────┘
```

### 6.3 Quy trình thao tác của thợ tại mỗi khâu

| Bước | Hành động | Thiết bị | Thời gian |
|------|-----------|----------|-----------|
| 1 | Đăng nhập Shop Floor (PIN hoặc QR badge) | Tablet | 5 giây |
| 2 | Xem danh sách WO tại Work Center | Tablet | - |
| 3 | Scan QR sản phẩm hoặc nhấn "Bắt đầu" | Tablet/Camera | 3 giây |
| 4 | Timer bắt đầu chạy | Hệ thống | Tự động |
| 5 | Thực hiện công việc sản xuất | Tay/Máy | Theo thực tế |
| 6 | (Nếu có) Thực hiện Quality Check | Tablet | 1-3 phút |
| 7 | Nhấn "Hoàn thành" hoặc scan QR kết thúc | Tablet | 3 giây |
| 8 | Timer dừng, ghi nhận thời gian | Hệ thống | Tự động |
| 9 | WO tiếp theo tự động sẵn sàng | Hệ thống | Tự động |

### 6.4 Quy tắc nghiệp vụ

| # | Quy tắc |
|---|---------|
| QT05-R1 | WO phải thực hiện đúng thứ tự routing (không bỏ khâu) |
| QT05-R2 | WO không thể hoàn thành nếu Quality Check FAIL |
| QT05-R3 | Tạm dừng WO > 30 phút → Thông báo Tổ trưởng |
| QT05-R4 | Mỗi thợ chỉ được làm tối đa 2 WO cùng lúc |
| QT05-R5 | Scrap phải ghi lý do và được Tổ trưởng xác nhận |

---

## 7. QT-06: KIỂM TRA CHẤT LƯỢNG

### 7.1 Sơ đồ quy trình QC

```
         Work Order đang thực hiện
                  │
                  ▼
        ┌────────────────────┐
        │ Quality Check      │
        │ tự động trigger    │
        │ (từ QCP config)    │
        └────────┬───────────┘
                 │
          ┌──────┴──────┐
          ▼             ▼
    ┌──────────┐  ┌──────────┐
    │ Đo lường │  │ Pass/Fail│
    │ Measure  │  │ Visual   │
    └────┬─────┘  └────┬─────┘
         │             │
         ▼             ▼
    ┌──────────┐  ┌──────────┐
    │ Trong    │  │ Đạt yêu  │
    │ tolerance│  │ cầu?     │
    │ ?        │  │          │
    └────┬─────┘  └────┬─────┘
         │             │
    ┌────┴────┐   ┌────┴────┐
    ▼         ▼   ▼         ▼
 ┌──────┐ ┌──────────┐ ┌──────┐ ┌──────────┐
 │ PASS │ │   FAIL   │ │ PASS │ │   FAIL   │
 │      │ │          │ │      │ │          │
 │ Tiếp │ │ Quality  │ │ Tiếp │ │ Quality  │
 │ tục  │ │ Alert    │ │ tục  │ │ Alert    │
 │ WO   │ │ tạo tự   │ │ WO   │ │ tạo tự   │
 └──────┘ │ động     │ └──────┘ │ động     │
          └────┬─────┘          └────┬─────┘
               │                     │
               └──────────┬──────────┘
                          ▼
                 ┌──────────────────┐
                 │  Phân tích lỗi   │
                 │  Root Cause      │
                 └────────┬─────────┘
                          │
                    ┌─────┴─────┐
                    ▼           ▼
              ┌──────────┐ ┌──────────┐
              │ REWORK   │ │  SCRAP   │
              │ Sửa lại  │ │ Phế phẩm │
              │ → Quay   │ │ → Ghi    │
              │ lại khâu │ │ nhận     │
              │ trước    │ │ chi phí  │
              └──────────┘ └──────────┘
```

### 7.2 Bảng Quality Control Points

| QCP ID | Khâu áp dụng | Loại kiểm tra | Tiêu chí cụ thể | Tần suất |
|--------|--------------|---------------|-----------------|----------|
| QCP-01 | Cắt / Pha phôi | Measure | Kích thước ±2mm so với bản vẽ | 100% SP |
| QCP-02 | Gia công CNC | Pass/Fail | Bề mặt không xước sâu >0.5mm, đúng hình dạng | 100% SP |
| QCP-03 | Lắp ráp | Picture | Chụp ảnh sản phẩm sau lắp ráp, kiểm tra khớp nối | 100% SP |
| QCP-04 | Sơn / Phủ | Measure | Độ dày sơn 50-80 micron, không bọt/chảy | 100% SP |
| QCP-05 | QC cuối cùng | Pass/Fail + Picture | Kiểm tra tổng thể, chụp 4 góc, kích thước tổng thể | 100% SP |
| QCP-06 | Nhập kho NVL | Pass/Fail | Kiểm tra NVL đúng spec, không hư hỏng | 100% lô |

### 7.3 Phân loại lỗi

| Mức độ | Mô tả | Hành động | Ví dụ |
|--------|-------|-----------|-------|
| **Critical** | Lỗi không thể sửa, ảnh hưởng an toàn | Scrap + Làm lại từ đầu | Nứt gỗ cấu trúc, sai kích thước lớn |
| **Major** | Lỗi có thể sửa nhưng tốn công | Rework tại khâu phát hiện | Xước bề mặt sơn, khớp nối không khít |
| **Minor** | Lỗi nhỏ, sửa nhanh | Sửa tại chỗ, không cần quay lại | Vết bẩn nhỏ, vít chưa siết chặt |

---

## 8. QT-07: ĐÓNG GÓI VÀ GIAO HÀNG

### 8.1 Sơ đồ quy trình

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ SP qua QC    │     │ Đóng gói theo│     │ QR scan xác  │
│ → Chuyển     │────▶│ quy cách     │────▶│ nhận đóng gói│
│ khu đóng gói│     │ (foam, carton)│     │ hoàn thành   │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                                                  ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ KH ký nghiệm│     │ Lắp đặt tại │     │ Vận chuyển   │
│ thu (QR scan)│◀────│ công trình   │◀────│ đến công     │
│              │     │              │     │ trình KH     │
└──────┬───────┘     └──────────────┘     └──────────────┘
       │
       ▼
┌──────────────┐
│ Hoàn thành   │
│ Delivery     │
│ Đóng MO      │
└──────────────┘
```

### 8.2 Checklist lắp đặt

| # | Hạng mục | Kiểm tra |
|---|----------|----------|
| 1 | Kiểm tra SP nguyên vẹn sau vận chuyển | Không trầy xước, không vỡ |
| 2 | Lắp đặt đúng vị trí theo bản vẽ | Đo khoảng cách, cân bằng |
| 3 | Kiểm tra độ vững chắc | Không lung lay, đúng cao độ |
| 4 | Vệ sinh sản phẩm | Lau sạch, không bụi |
| 5 | Chụp ảnh sản phẩm đã lắp đặt | 4 góc + tổng thể |
| 6 | Khách hàng kiểm tra và ký nghiệm thu | Chữ ký trên tablet hoặc giấy |

---

## 9. QT-08: QUẢN LÝ CHI PHÍ VÀ NGÂN SÁCH

### 9.1 Luồng ghi nhận chi phí

```
                    ┌─────────────────────────────────┐
                    │     NGUỒN GHI NHẬN CHI PHÍ       │
                    └─────────────────┬───────────────┘
                                      │
              ┌───────────┬───────────┼───────────┬───────────┐
              ▼           ▼           ▼           ▼           ▼
        ┌──────────┐┌──────────┐┌──────────┐┌──────────┐┌──────────┐
        │ Mua NVL  ││ Nhân công││ Gia công ││ Vận      ││ Chi phí  │
        │ (PO →    ││ (WO time ││ ngoài    ││ chuyển   ││ chung    │
        │ Bill)    ││ tracking)││ (PO)     ││ (Bill)   ││ (Phân bổ)│
        └────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘
             │           │           │           │           │
             └───────────┴───────────┼───────────┴───────────┘
                                     │
                                     ▼
                          ┌─────────────────────┐
                          │  ANALYTIC ENTRIES    │
                          │                     │
                          │  Distribution:      │
                          │  • Plan Dự án: 100% │
                          │  • Plan SP:    100% │
                          │  • Plan Khâu:  100% │
                          └──────────┬──────────┘
                                     │
                          ┌──────────┼──────────┐
                          ▼          ▼          ▼
                    ┌──────────┐┌────────┐┌──────────┐
                    │ Budget   ││ P&L    ││ Dashboard│
                    │ Tracking ││ Report ││ Chi phí  │
                    │ Committed││ Theo   ││ Real-time│
                    │ Achieved ││ DA/SP  ││          │
                    └──────────┘└────────┘└──────────┘
```

### 9.2 Cách tính chi phí sản phẩm

| Loại chi phí | Cách tính | Ví dụ |
|-------------|-----------|-------|
| **NVL trực tiếp** | Từ BOM: Σ (Qty × Unit Price) | 15 NVL × Giá đơn vị = 1,801,000đ |
| **Nhân công trực tiếp** | Từ WO: Σ (Duration × WC Cost/Hour) | 6h × 150,000đ/h = 900,000đ |
| **Chi phí máy** | Từ WO: Duration tại WC-CNC × Machine Cost | 2h × 200,000đ/h = 400,000đ |
| **Chi phí chung** | % phân bổ trên (NVL + Nhân công) | 15% × (1,801,000 + 900,000) = 405,150đ |
| **TỔNG GIÁ THÀNH** | Tổng 4 loại trên | 3,506,150đ |

### 9.3 Quy trình quản lý ngân sách

| Bước | Hành động | Thời điểm |
|------|-----------|-----------|
| 1 | Lập ngân sách dự án (từ BOM × số lượng + margin) | Khi xác nhận SO |
| 2 | Phê duyệt ngân sách (Giám đốc / Kế toán trưởng) | Trước khi bắt đầu SX |
| 3 | Tracking chi phí thực tế (tự động) | Liên tục trong quá trình SX |
| 4 | Cảnh báo vượt 70% ngân sách | Tự động (email + notification) |
| 5 | Cảnh báo vượt 90% ngân sách | Tự động + thông báo Giám đốc |
| 6 | Vượt 100% → Yêu cầu phê duyệt bổ sung | Block PO mới cho dự án |
| 7 | Đóng dự án → Báo cáo lãi/lỗ | Khi hoàn tất giao hàng |

---

## 10. QT-09: QR CODE WORKFLOW

### 10.1 Sơ đồ tổng quan QR

```
    ┌──────────────────────────────────────────────────────────────┐
    │                    VÒNG ĐỜI MÃ QR                           │
    │                                                              │
    │  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌──────────┐   │
    │  │ 1. SINH  │   │ 2. IN   │   │ 3. DÁN  │   │ 4. SCAN  │   │
    │  │ QR Code  │──▶│ Sticker │──▶│ lên SP  │──▶│ tại mỗi  │   │
    │  │ (auto)   │   │ (PDF)   │   │ /NVL    │   │ khâu SX  │   │
    │  └─────────┘   └─────────┘   └─────────┘   └────┬─────┘   │
    │                                                   │         │
    │       ┌──────────────────────────────────────────┘         │
    │       │                                                     │
    │       ▼                                                     │
    │  ┌─────────────────────────────────────────────────────┐   │
    │  │                SCAN ACTIONS                          │   │
    │  │                                                     │   │
    │  │  Thợ xưởng:     Quản lý:        Kho:               │   │
    │  │  • Bắt đầu WO   • Xem tiến độ   • Nhập NVL         │   │
    │  │  • Kết thúc WO   • Xem lịch sử   • Xuất NVL        │   │
    │  │  • Báo lỗi       • Xem chi phí   • Kiểm kê         │   │
    │  │                                                     │   │
    │  │  QC:             Giao hàng:      Khách hàng:        │   │
    │  │  • Check CL      • Xác nhận GH   • Xem trạng thái  │   │
    │  │  • Chụp ảnh      • KH ký nhận    • Theo dõi ĐH     │   │
    │  └─────────────────────────────────────────────────────┘   │
    │                                                              │
    └──────────────────────────────────────────────────────────────┘
```

### 10.2 Các loại mã QR trong hệ thống

| Loại QR | Đối tượng | Thời điểm sinh | Nội dung URL | Thao tác |
|---------|-----------|----------------|--------------|----------|
| QR Sản phẩm | Manufacturing Order | Khi tạo MO | `/qr/mo/{id}` | Xem trạng thái, bắt đầu/kết thúc WO |
| QR NVL | Lot/Serial Number | Khi nhập kho | `/qr/lot/{id}` | Xem thông tin NVL, xuất kho |
| QR Work Order | Work Order | Khi tạo WO | `/qr/wo/{id}` | Bắt đầu/kết thúc nhanh |
| QR Đơn hàng | Sales Order | Khi confirm SO | `/qr/so/{id}` | Xem tiến độ tổng đơn hàng |
| QR Badge | Employee | Khi tạo nhân viên | `/qr/emp/{id}` | Đăng nhập Shop Floor |

### 10.3 Thông tin hiển thị khi scan QR Sản phẩm

```
┌─────────────────────────────────────────┐
│  🏭 [TÊN CÔNG TY] - Theo dõi sản phẩm       │
├─────────────────────────────────────────┤
│                                         │
│  SO: SO00125 - Nội thất VP ABC T5      │
│  Tổng: 5 sản phẩm                        │
│  Dự án: Nội thất VP ABC - Tầng 5       │
│  Khách hàng: Công ty ABC               │
│                                         │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│  TIẾN ĐỘ: CÁC KHÂU ĐANG GỐI ĐẦU        │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│                                         │
│  Tiến độ tổng thể: 52% (TB các khâu)   │
│                                         │
│  ✅ 1. Thiết kế     5/5 SP 100%        │
│  ✅ 2. Chuẩn bị     5/5 SP 100%        │
│  ✅ 3. Cắt          5/5 SP 100%        │
│  🔄 4. CNC          4/5 SP 80%         │
│  🔄 5. Lắp ráp      3/5 SP 60%         │
│  🔄 6. Sơn          2/5 SP 40%         │
│  🔄 7. Bọc nệm      1/5 SP 20%         │
│  ⬜ 8. QC tổng       0/5 SP 0%          │
│  ⬜ 9. Đóng gói     0/5 SP 0%          │
│  ⬜ 10. Giao hàng   0/5 SP 0%          │
│                                         │
│  (Mỗi dòng có mini progress bar)        │
│                                         │
│  [▶ BẮT ĐẦU KHÂU]  [⏹ KẾT THÚC]      │
│  [⚠ BÁO LỖI]       [📸 CHỤP ẢNH]      │
│                                         │
└─────────────────────────────────────────┘
```

---

## 11. BẢNG TỔNG HỢP VAI TRÒ

### 11.1 Ma trận RACI

| Quy trình | Giám đốc | QL SX | Kinh doanh | Kỹ sư TK | Tổ trưởng | Thợ | Kế toán | Mua hàng | Kho |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **CRM Pipeline** | **A** | **C** | **R** | **R** | | | | | |
| Báo giá | A | C | R | C | | | C | | |
| Đơn hàng | A | I | R | | | | I | | |
| Thiết kế BOM | I | A | | R | C | | | | |
| Lập kế hoạch SX | I | R | | C | C | | | | |
| Mua NVL | A | C | | | | | I | R | C |
| Sản xuất | I | A | | | R | R | | | C |
| Kiểm tra CL | I | A | | C | R | C | | | |
| Đóng gói & GH | I | A | I | | R | R | | | R |
| Chi phí & NS | A | I | | | | | R | C | |
| QR Tracking | | I | I | | I | R | | | R |

> **R** = Responsible (Thực hiện), **A** = Accountable (Chịu trách nhiệm), **C** = Consulted (Tham vấn), **I** = Informed (Được thông báo)

### 11.2 Số lượng user theo vai trò (Ước tính)

| Vai trò | Số user | License cần | Module chính sử dụng |
|---------|---------|-------------|---------------------|
| Giám đốc | 1-2 | Enterprise | Tất cả (Dashboard) |
| Quản lý SX | 2-3 | Enterprise | MRP, Quality, Planning |
| Kinh doanh | 3-5 | Enterprise | Sales, Project |
| Kỹ sư thiết kế | 2-3 | Enterprise | MRP (BOM), Documents |
| Tổ trưởng | 4-6 | Enterprise | Shop Floor, Quality |
| Kế toán | 2-3 | Enterprise | Accounting, Budget |
| Mua hàng | 2-3 | Enterprise | Purchase, Inventory |
| Nhân viên kho | 2-3 | Enterprise | Inventory, Barcode |
| Giao hàng | 2-3 | Enterprise | Inventory, Custom |
| Thợ xưởng | 10-20+ | Enterprise / Portal | Shop Floor (tablet) |
| **TỔNG** | **30-50+** | | |

---

**Tài liệu này mô tả chi tiết các quy trình nghiệp vụ sẽ được số hóa trên Odoo 19 Enterprise. Mỗi quy trình sẽ được cấu hình và test trong giai đoạn triển khai.**
