# TÀI LIỆU KIẾN TRÚC HỆ THỐNG

## HỆ THỐNG QUẢN LÝ SẢN XUẤT NỘI THẤT [TÊN CÔNG TY]

**Phiên bản:** 1.0  
**Ngày lập:** 18/03/2026  
**Nền tảng:** Odoo 19 Enterprise  

---

## MỤC LỤC

1. [Tổng quan kiến trúc](#1-tổng-quan-kiến-trúc)
2. [Bản đồ Module](#2-bản-đồ-module)
3. [Kiến trúc hạ tầng](#3-kiến-trúc-hạ-tầng)
4. [Thiết kế dữ liệu](#4-thiết-kế-dữ-liệu)
5. [Custom Modules](#5-custom-modules)
6. [Tích hợp và giao tiếp](#6-tích-hợp-và-giao-tiếp)
7. [Bảo mật và phân quyền](#7-bảo-mật-và-phân-quyền)
8. [Yêu cầu hạ tầng](#8-yêu-cầu-hạ-tầng)

---

## 1. TỔNG QUAN KIẾN TRÚC

### 1.1 Kiến trúc tổng thể

```
┌─────────────────────────────────────────────────────────────────┐
│                     NGƯỜI DÙNG (CLIENTS)                        │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │ Quản lý  │  │ Kế toán  │  │ Thợ xưởng│  │ Khách hàng   │   │
│  │ Desktop  │  │ Desktop  │  │ Tablet   │  │ QR Scan/Phone│   │
│  │ Browser  │  │ Browser  │  │ Browser  │  │ Browser      │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘   │
│       │              │              │               │           │
└───────┼──────────────┼──────────────┼───────────────┼───────────┘
        │              │              │               │
        ▼              ▼              ▼               ▼
┌─────────────────────────────────────────────────────────────────┐
│                     REVERSE PROXY (Nginx)                       │
│                     SSL/TLS Termination                         │
│                     Port: 443 (HTTPS)                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     ODOO 19 ENTERPRISE                          │
│                     Application Server                          │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   WEB FRAMEWORK (Werkzeug)               │   │
│  │              HTTP Controllers + JSON-RPC API             │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ CORE MODULES │  │  ENTERPRISE  │  │   CUSTOM MODULES     │  │
│  │              │  │  MODULES     │  │                      │  │
│  │ • Sales      │  │ • Shop Floor │  │ • custom_qr         │  │
│  │ • MRP        │  │ • Quality    │  │ • custom_bom_builder│  │
│  │ • Purchase   │  │ • Barcode    │  │ • custom_cost       │  │
│  │ • Inventory  │  │ • Budget     │  │ • custom_delivery   │  │
│  │ • Accounting │  │ • Planning   │  │                      │  │
│  │ • Project    │  │ • Documents  │  │                      │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                      │              │
│         └─────────────────┼──────────────────────┘              │
│                           │                                     │
│  ┌────────────────────────┼──────────────────────────────────┐  │
│  │                    ORM LAYER                              │  │
│  │           Models ←→ Fields ←→ Methods                     │  │
│  └────────────────────────┼──────────────────────────────────┘  │
│                           │                                     │
└───────────────────────────┼─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     DATABASE LAYER                              │
│                                                                 │
│  ┌──────────────────────┐  ┌─────────────────────────────────┐  │
│  │  PostgreSQL 16       │  │  File Storage                   │  │
│  │  Port: 5432          │  │  /var/lib/odoo/filestore        │  │
│  │                      │  │                                 │  │
│  │  • Business data     │  │  • Attachments                  │  │
│  │  • Transactions      │  │  • Documents (bản vẽ CAD)       │  │
│  │  • Analytic entries  │  │  • QR Code images               │  │
│  │  • Audit logs        │  │  • Quality check photos         │  │
│  └──────────────────────┘  └─────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Luồng dữ liệu chính

```
                    ┌─────────────┐
                    │  KHÁCH HÀNG │
                    │  Yêu cầu   │
                    └──────┬──────┘
                           │
                           ▼
              ┌────────────────────────┐
              │  SALES                 │
              │  Quotation → SO        │──────────┐
              └────────────┬───────────┘          │
                           │ confirm               │
                    ┌──────┴──────┐                │
                    ▼             ▼                 ▼
          ┌──────────────┐ ┌───────────┐  ┌──────────────┐
          │  PROJECT     │ │   MRP     │  │  ACCOUNTING  │
          │  Tạo DA +    │ │ Tạo MO + │  │  Tạo Analytic│
          │  Analytic    │ │ BOM check │  │  Account     │
          └──────────────┘ └─────┬─────┘  └──────────────┘
                                 │                 ▲
                          ┌──────┴──────┐          │
                          ▼             ▼          │
                ┌──────────────┐ ┌───────────┐     │
                │  PURCHASE    │ │ SHOP FLOOR│     │
                │  Tạo PO     │ │ Work Orders│    │
                │  Mua NVL    │ │ QR Scan   │     │
                └──────┬───────┘ └─────┬─────┘    │
                       │               │          │
                       ▼               ▼          │
                ┌──────────────┐ ┌───────────┐    │
                │  INVENTORY   │ │  QUALITY  │    │
                │  Nhập kho    │ │  QC Check │    │
                │  Xuất NVL    │ │  Alerts   │    │
                └──────┬───────┘ └─────┬─────┘    │
                       │               │          │
                       └───────┬───────┘          │
                               ▼                  │
                      ┌──────────────┐            │
                      │   BUDGET     │            │
                      │  Tracking    │────────────┘
                      │  Chi phí     │
                      └──────┬───────┘
                             │
                             ▼
                    ┌──────────────┐
                    │  DELIVERY    │
                    │  Giao hàng   │
                    │  Lắp đặt    │
                    └──────────────┘
```

---

## 2. BẢN ĐỒ MODULE

### 2.1 Module Odoo Core (Miễn phí)

| Module | Technical Name | Phiên bản | Vai trò trong hệ thống |
|--------|---------------|-----------|------------------------|
| **CRM** | **`crm`** | **19.0** | **Pipeline theo dõi cơ hội KD, 8 stages tiền sản xuất** |
| Sales | `sale_management` | 19.0 | Báo giá, đơn hàng, tạo MO tự động |
| Manufacturing | `mrp` | 19.0 | Lệnh sản xuất, BOM, Routing |
| Purchase | `purchase` | 19.0 | Đơn mua hàng, nhà cung cấp |
| Inventory | `stock` | 19.0 | Quản lý kho, xuất nhập, lot/serial |
| Accounting | `account` | 19.0 | Sổ cái, journal entries, analytic |
| Project | `project` | 19.0 | Quản lý dự án, tasks, timeline, pre-production tasks |
| Contacts | `contacts` | 19.0 | Khách hàng, nhà cung cấp |

### 2.2 Module Enterprise (Có phí license)

| Module | Technical Name | Vai trò | Tại sao cần Enterprise? |
|--------|---------------|---------|------------------------|
| Shop Floor | `mrp_workorder` | Giao diện tablet cho thợ xưởng | Không có trong Community |
| Quality Control | `quality_control` | Quản lý chất lượng | Không có trong Community |
| Quality MRP | `quality_mrp` | Tích hợp QC vào MRP | Không có trong Community |
| Barcode | `stock_barcode` | Quét mã vạch/QR cho kho | Không có trong Community |
| Budget | `account_budget` | Quản lý ngân sách | Không có trong Community |
| Planning | `planning` | Lập kế hoạch nhân sự | Không có trong Community |
| Documents | `documents` | Quản lý tài liệu kỹ thuật | Không có trong Community |
| Studio | `web_studio` | Tùy chỉnh giao diện không cần code | Không có trong Community |
| Accounting EE | `account_accountant` | Reconciliation, reports nâng cao | Không có trong Community |

### 2.3 Module Third-party (Apps Store)

| Module | Technical Name | Nhà phát triển | Vai trò | Giá (USD) |
|--------|---------------|----------------|---------|-----------|
| MRP Project | `fal_mrp_project` | Falinwa | Liên kết MO → Project → Analytic | ~650 |

### 2.4 Custom Modules (Phát triển riêng)

| Module | Technical Name | Effort (ngày) | Mô tả |
|--------|---------------|---------------|-------|
| **Sales Extension** | **`custom_sales`** | **15-20** | **CRM Pipeline 8 stages, Quotation stages, Revision tracking, Deposit control** |
| QR Workflow | `custom_qr` | 40-60 | Sinh QR, scan, tracking, mobile UI |
| BOM Builder | `custom_bom_builder` | 20-30 | Template BOM, duplicate nhanh, tính giá |
| Cost Dashboard | `custom_cost` | 15-20 | Dashboard chi phí dự án/SP/khâu |
| Delivery Tracking | `custom_delivery` | 10-15 | Theo dõi giao hàng, lắp đặt tại công trình |

### 2.5 Sơ đồ phụ thuộc Module

```
                    crm ──────────────▶ sale_management
                     │                       │
                     │             ┌─────────┼─────────┐
                     │             ▼         ▼         ▼
                     │        project       mrp     account
                     │           │           │         │
                     │           │     ┌─────┼─────┐   │
                     │           │     ▼     ▼     ▼   ▼
                     │           │  mrp_    stock  account_
                     │           │  workorder      budget
                     │           │     │     │       │
                     │           │     ▼     ▼       │
                     │           │  quality  stock_   │
                     │           │  _mrp    barcode   │
                     │           │     │              │
                     │           └──┬──┘              │
                     │              ▼                 │
                     │       fal_mrp_project ─────────┘
                     │              │
                     │     ┌────────┼────────┐
                     ▼     ▼        ▼        ▼
              custom_   custom_  custom_  custom_
              sales     qr       bom_     cost
              (CRM+SO            builder
              extension)                     │
                                             ▼
                                       custom_
                                       delivery
```

---

## 3. KIẾN TRÚC HẠ TẦNG

### 3.1 Phương án Self-Hosted (Khuyến nghị)

```
┌─────────────────────────────────────────────────────────────┐
│                    PRODUCTION SERVER                         │
│                    VPS / Dedicated Server                    │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                  Docker Compose                       │  │
│  │                                                       │  │
│  │  ┌─────────┐  ┌─────────────┐  ┌──────────────────┐  │  │
│  │  │ Nginx   │  │ Odoo 19 EE  │  │ PostgreSQL 16    │  │  │
│  │  │ Reverse │──│ App Server  │──│ Database Server  │  │  │
│  │  │ Proxy   │  │ Port: 8069  │  │ Port: 5432       │  │  │
│  │  │ :443    │  │ Workers: 4  │  │ shared_buffers:  │  │  │
│  │  │ SSL/TLS │  │ Cron: 2     │  │ 4GB              │  │  │
│  │  └─────────┘  └─────────────┘  └──────────────────┘  │  │
│  │                                                       │  │
│  │  ┌──────────────────┐  ┌────────────────────────┐     │  │
│  │  │ Volumes          │  │ Backup Container       │     │  │
│  │  │ • filestore/     │  │ • Daily DB dump        │     │  │
│  │  │ • addons/custom/ │  │ • Filestore backup     │     │  │
│  │  │ • backup/        │  │ • Upload to S3/GCS     │     │  │
│  │  └──────────────────┘  └────────────────────────┘     │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  Specs khuyến nghị:                                         │
│  • CPU: 8 vCPU (AMD EPYC / Intel Xeon)                     │
│  • RAM: 32 GB                                               │
│  • SSD: 500 GB NVMe                                         │
│  • Bandwidth: 1 Gbps                                        │
│  • OS: Ubuntu 22.04 LTS                                     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    TẠI NHÀ XƯỞNG                            │
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │Tablet 1  │  │Tablet 2  │  │Tablet 3  │  │Tablet N  │   │
│  │WC-Cắt    │  │WC-CNC    │  │WC-LắpRáp │  │WC-...    │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       │              │              │              │        │
│       └──────────────┴──────────────┴──────────────┘        │
│                          │                                  │
│                    ┌─────┴─────┐                            │
│                    │  WiFi AP  │                            │
│                    │  (Mesh)   │                            │
│                    └─────┬─────┘                            │
│                          │                                  │
│                    ┌─────┴─────┐                            │
│                    │ Internet  │                            │
│                    │ + 4G BK   │                            │
│                    └───────────┘                            │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Docker Compose Configuration

```yaml
# docker-compose.yml (cấu trúc tham khảo)
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./nginx/ssl:/etc/nginx/ssl
    depends_on:
      - odoo

  odoo:
    build:
      context: .
      dockerfile: Dockerfile.odoo19
    ports:
      - "8069:8069"
    environment:
      - DB_HOST=db
      - DB_PORT=5432
      - DB_USER=odoo
      - DB_PASSWORD=${DB_PASSWORD}
      - WORKERS=4
      - MAX_CRON_THREADS=2
      - LIMIT_MEMORY_HARD=2684354560
      - LIMIT_MEMORY_SOFT=2147483648
    volumes:
      - odoo-filestore:/var/lib/odoo/filestore
      - ./addons/custom:/mnt/extra-addons
    depends_on:
      - db

  db:
    image: postgres:16
    environment:
      - POSTGRES_USER=odoo
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=postgres
    volumes:
      - pgdata:/var/lib/postgresql/data
    command: >
      postgres
        -c shared_buffers=4GB
        -c effective_cache_size=12GB
        -c work_mem=256MB
        -c maintenance_work_mem=1GB
        -c max_connections=200

  backup:
    image: prodrigestivill/postgres-backup-local
    environment:
      - POSTGRES_HOST=db
      - POSTGRES_DB=custom_mfg_production
      - POSTGRES_USER=odoo
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - SCHEDULE=@daily
      - BACKUP_KEEP_DAYS=30
    volumes:
      - ./backup:/backups

volumes:
  odoo-filestore:
  pgdata:
```

### 3.3 Phương án thay thế: Odoo.sh

| Tiêu chí | Self-Hosted | Odoo.sh |
|----------|-------------|---------|
| Chi phí | ~3-5 triệu VNĐ/tháng (VPS) | ~$72/tháng (Standard) |
| Quản trị | Tự quản lý | Odoo quản lý |
| Backup | Tự cấu hình | Tự động |
| Scaling | Thủ công | Tự động |
| Custom module | Upload trực tiếp | Git-based deployment |
| Khuyến nghị | Khi cần toàn quyền kiểm soát | Khi muốn đơn giản hóa ops |

---

## 4. THIẾT KẾ DỮ LIỆU

### 4.1 Mô hình dữ liệu chính

```
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│  res.partner   │     │  sale.order    │     │  project.project│
│  (Khách hàng)  │────▶│  (Đơn hàng)   │────▶│  (Dự án)       │
│                │     │                │     │                │
│ • name         │     │ • partner_id   │     │ • name         │
│ • phone        │     │ • date_order   │     │ • analytic_id  │
│ • email        │     │ • amount_total │     │ • date_start   │
│ • address      │     │ • project_id   │     │ • date_end     │
└────────────────┘     └───────┬────────┘     └────────────────┘
                               │
                               ▼
                       ┌────────────────┐
                       │sale.order.line │
                       │(Dòng đơn hàng)│
                       │               │
                       │• product_id   │
                       │• bom_id       │
                       │• price_unit   │
                       │• qty          │
                       └───────┬────────┘
                               │
                               ▼
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│  mrp.bom       │────▶│mrp.production  │────▶│mrp.workorder   │
│  (BOM)         │     │(Lệnh SX)      │     │(Work Order)    │
│                │     │                │     │                │
│ • product_id   │     │ • product_id   │     │ • production_id│
│ • bom_line_ids │     │ • bom_id       │     │ • workcenter_id│
│ • routing_id   │     │ • qty_produced │     │ • duration     │
│ • type         │     │ • state        │     │ • state        │
└────────────────┘     │ • analytic_ids │     │ • qr_code      │
                       └───────┬────────┘     └───────┬────────┘
                               │                      │
                    ┌──────────┼──────────┐           │
                    ▼          ▼          ▼           ▼
          ┌──────────────┐ ┌────────┐ ┌──────────────────┐
          │stock.picking  │ │purchase│ │quality.check     │
          │(Phiếu kho)   │ │.order  │ │(Kiểm tra CL)    │
          │              │ │(Đơn mua│ │                  │
          │• origin      │ │ NVL)   │ │• quality_state   │
          │• state       │ │        │ │• measure         │
          └──────────────┘ └────────┘ │• picture_ids     │
                                      └──────────────────┘
```

### 4.2 Mô hình dữ liệu CRM Pipeline & Quotation (Bổ sung)

```
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│  crm.lead      │     │  sale.order    │     │  project.project│
│  (CRM Pipeline)│────▶│  (Quotation)  │────▶│  (Pre-prod      │
│                │     │                │     │   Project)      │
│ • name         │     │ • partner_id   │     │                │
│ • partner_id   │     │ • crm_lead_id ←──── Link CRM         │
│ • stage_id     │     │ • quotation_   │     │ • task_ids     │
│ • expected_    │     │   stage        │     │   ├─ Khảo sát  │
│   revenue      │     │ • revision_    │     │   ├─ TK CAD    │
│ • user_id      │     │   count        │     │   ├─ Bóc BOM   │
│ • project_type │     │ • deposit_%    │     │   ├─ Tính giá  │
│ • lost_reason  │     │ • bom_ready_%  │     │   └─ Đàm phán  │
│ • activity_ids │     │ • design_files │     │                │
└────────────────┘     └────────────────┘     └────────────────┘

CRM Stages (crm.stage):
  1. Tiếp nhận        (sequence=1)
  2. Khảo sát         (sequence=2)
  3. Thiết kế CAD     (sequence=3)
  4. Bóc tách BOM     (sequence=4)
  5. Báo giá          (sequence=5)
  6. Đàm phán         (sequence=6)
  7. Chốt giá/Đặt cọc (sequence=7)
  8. Chuyển SX        (sequence=8)
```

### 4.3 Cấu trúc Analytic Accounting

```
account.analytic.plan (3 Plans)
├── Plan: "Dự án"
│   ├── DA-ABC-T5      (Nội thất VP ABC - Tầng 5)
│   ├── DA-XYZ-VILLA   (Biệt thự XYZ)
│   └── DA-...
│
├── Plan: "Sản phẩm"
│   ├── SP-ABC-BAN01   (Bàn làm việc 1.4m)
│   ├── SP-ABC-TU01    (Tủ hồ sơ 3 ngăn)
│   ├── SP-ABC-GHE01   (Ghế giám đốc)
│   └── SP-...
│
└── Plan: "Khâu sản xuất"
    ├── KH-THIETKE     (Thiết kế)
    ├── KH-NVL         (Chuẩn bị NVL)
    ├── KH-CAT         (Cắt / Pha phôi)
    ├── KH-CNC         (Gia công CNC)
    ├── KH-LAPRAP      (Lắp ráp)
    ├── KH-SON         (Sơn)
    ├── KH-BOCNEM      (Bọc nệm)
    ├── KH-QC          (Kiểm tra CL)
    ├── KH-DONGGOI     (Đóng gói)
    └── KH-GIAOHANG    (Giao hàng)

Analytic Distribution trên mỗi giao dịch:
{
  "DA-ABC-T5": 100%,     ← Plan Dự án
  "SP-ABC-BAN01": 100%,  ← Plan Sản phẩm
  "KH-CAT": 100%         ← Plan Khâu SX
}
```

### 4.3 Cấu trúc Work Centers & Routing

```
mrp.workcenter (10 Work Centers)
│
├── WC-TK   Thiết kế / Kỹ thuật      │ 8h/ngày  │ 150,000đ/h
├── WC-NVL  Chuẩn bị NVL / Mua hàng  │ 8h/ngày  │  80,000đ/h
├── WC-CAT  Cắt / Pha phôi           │ 16h/ngày │ 120,000đ/h
├── WC-CNC  Gia công CNC / Máy       │ 16h/ngày │ 200,000đ/h
├── WC-LR   Lắp ráp / Đóng           │ 16h/ngày │ 100,000đ/h
├── WC-SON  Sơn / Phủ bề mặt         │ 8h/ngày  │ 130,000đ/h
├── WC-BN   Bọc nệm / Vải            │ 8h/ngày  │ 110,000đ/h
├── WC-QC   Kiểm tra chất lượng      │ 8h/ngày  │ 100,000đ/h
├── WC-DG   Đóng gói                 │ 8h/ngày  │  70,000đ/h
└── WC-GH   Giao hàng / Lắp đặt     │ 8h/ngày  │  90,000đ/h

mrp.routing.workcenter (Operations trong Routing)
│
└── Routing "Full Production" (Mặc định)
    ├── Step 1:  Thiết kế      → WC-TK
    ├── Step 2:  Chuẩn bị NVL  → WC-NVL
    ├── Step 3:  Cắt           → WC-CAT   + QCP-01 (Đo lường)
    ├── Step 4:  CNC           → WC-CNC   + QCP-02 (Pass/Fail)
    ├── Step 5:  Lắp ráp       → WC-LR    + QCP-03 (Chụp ảnh)
    ├── Step 6:  Sơn           → WC-SON   + QCP-04 (Đo lường)
    ├── Step 7:  Bọc nệm       → WC-BN
    ├── Step 8:  QC            → WC-QC    + QCP-05 (Pass/Fail + Ảnh)
    ├── Step 9:  Đóng gói      → WC-DG
    └── Step 10: Giao hàng     → WC-GH
```

---

## 5. CUSTOM MODULES

### 5.0 Module `custom_sales` - CRM Pipeline & Sales Extension

**Mục đích:** Mở rộng CRM và Sales cho quy trình bán hàng nội thất custom với pipeline 8 stages, quotation stages chi tiết, revision tracking, deposit control

#### Kiến trúc module:

```
custom_sales/
├── __manifest__.py
├── __init__.py
├── models/
│   ├── __init__.py
│   ├── crm_lead.py             # Extends crm.lead: thêm project_type, custom fields
│   ├── crm_stage.py            # Data 8 stages cho pipeline nội thất
│   ├── sale_order.py           # Extends sale.order: quotation_stage, revision, deposit
│   └── pre_production.py       # Logic tạo pre-production project từ CRM
├── views/
│   ├── crm_lead_views.xml      # Custom form/kanban cho CRM pipeline
│   ├── sale_order_views.xml    # Status bar quotation_stage, revision fields
│   └── crm_dashboard.xml       # Dashboard KPI pipeline
├── data/
│   ├── crm_stage_data.xml      # 8 stages mặc định
│   ├── mail_template_data.xml  # Email templates: reminder, follow-up
│   └── ir_cron_data.xml        # Cron: auto-reminder deal không hoạt động > 14 ngày
├── wizard/
│   └── revision_wizard.py      # Wizard ghi lý do khi quay ngược stage
├── report/
│   └── pipeline_report.xml     # Báo cáo pipeline: win rate, conversion, time per stage
└── security/
    ├── ir.model.access.csv
    └── security.xml            # Record rules: KD chỉ thấy deal của mình
```

#### Mô hình dữ liệu mở rộng:

```
crm.lead (extends)
├── project_type:    Selection [office, residential, hotel, fnb, other]
├── area_sqm:        Float      - Diện tích m²
├── survey_date:     Date       - Ngày khảo sát
├── design_approved: Boolean    - KH đã duyệt mẫu TK
├── bom_complete:    Boolean    - BOM đã bóc tách xong 100%
└── pre_project_id:  Many2one  → project.project  (Pre-production project)

sale.order (extends)
├── quotation_stage: Selection [draft, costing, internal_review, sent,
│                               customer_review, negotiating, revision,
│                               price_agreed, deposit_pending, confirmed]
├── crm_lead_id:     Many2one  → crm.lead
├── revision_count:  Integer    - Số lần revision (0, 1, 2...)
├── revision_notes:  Text       - Ghi chú lý do sửa
├── deposit_pct:     Float      - % cọc yêu cầu (mặc định 30%)
├── deposit_amount:  Monetary   - Số tiền cọc đã nhận
├── deposit_paid:    Boolean    - Computed: deposit_amount >= amount_total * deposit_pct
├── design_file_ids: Many2many → documents.document
├── bom_ready_rate:  Float      - Computed: % BOM đã hoàn thành
├── expected_margin: Float      - Computed: (price - cost) / price × 100
└── project_type:    Selection  - Related từ crm_lead_id.project_type
```

#### Tính năng chính:

| Tính năng | Mô tả |
|-----------|-------|
| CRM Pipeline 8 stages | Kanban view với 8 stages đặc thù nội thất custom |
| Quotation Stage tracking | 10 trạng thái chi tiết trên Quotation |
| Revision Loop | Wizard ghi lý do khi quay ngược, tăng revision count, lưu lịch sử |
| Deposit Control | Không cho confirm SO nếu cọc < 30%, tích hợp Accounting |
| Auto Reminder | Cron job nhắc KD khi deal > 14 ngày không hoạt động |
| Pipeline KPI Dashboard | Win rate, conversion rate, avg time per stage |
| Pre-production Project | Tự động tạo Project + Tasks khi deal > 200 triệu |
| Lost Reason Analysis | Bắt buộc chọn lý do khi đánh dấu Lost, báo cáo phân tích |

---

### 5.1 Module `custom_qr` - QR Code Workflow

**Mục đích:** Sinh mã QR tự động, scan để tracking và thao tác tại xưởng

#### Kiến trúc module:

```
custom_qr/
├── __manifest__.py
├── __init__.py
├── models/
│   ├── __init__.py
│   ├── mrp_production.py          # Extends mrp.production: thêm QR fields
│   ├── mrp_workorder.py           # Extends mrp.workorder: QR scan actions
│   └── qr_scan_log.py            # Model mới: lịch sử scan
├── controllers/
│   ├── __init__.py
│   └── qr_portal.py              # HTTP routes: /qr/<token>
├── views/
│   ├── mrp_production_views.xml   # Thêm QR widget vào form MO
│   ├── mrp_workorder_views.xml    # Thêm QR button vào WO
│   ├── qr_scan_log_views.xml     # Kanban/List view cho log
│   └── qr_portal_templates.xml   # QWeb templates cho trang scan
├── report/
│   ├── qr_sticker_report.xml     # Template in sticker
│   └── qr_sticker_template.xml   # Layout sticker QR
├── static/
│   └── src/
│       ├── css/
│       │   └── qr_mobile.css     # CSS responsive
│       └── js/
│           └── qr_scanner.js     # JS cho camera scanner
├── data/
│   └── ir_sequence_data.xml      # Sequence cho QR code
└── security/
    └── ir.model.access.csv       # ACL
```

#### Mô hình dữ liệu mở rộng:

```
mrp.production (extends)
├── qr_code:      Char     - Mã QR duy nhất (auto-generate)
├── qr_image:     Binary   - Ảnh QR Code (auto-generate)
├── qr_token:     Char     - Token bảo mật cho URL
└── qr_scan_ids:  One2many - Lịch sử scan

custom_qr.scan.log (new model)
├── production_id:  Many2one → mrp.production
├── workorder_id:   Many2one → mrp.workorder
├── user_id:        Many2one → res.users
├── scan_type:      Selection [start, end, check, view]
├── scan_datetime:  Datetime
├── location:       Char (GPS nếu có)
└── note:           Text
```

### 5.2 Module `custom_bom_builder` - BOM Builder

**Mục đích:** Tạo BOM nhanh từ template, hỗ trợ tính giá sản phẩm custom

#### Tính năng chính:

| Tính năng | Mô tả |
|-----------|-------|
| Template BOM | BOM mẫu cho các loại SP phổ biến (bàn, ghế, tủ...) |
| Duplicate & Customize | Clone template, sửa NVL/số lượng cho SP mới |
| Auto Cost Calculation | Tính giá thành từ BOM: NVL + nhân công + overhead |
| Version Control | Lưu phiên bản BOM, so sánh thay đổi |
| Excel Import | Nhập BOM từ file Excel |

### 5.3 Module `custom_cost` - Cost Dashboard

**Mục đích:** Dashboard trực quan cho chi phí dự án/sản phẩm/khâu

#### Dashboard components:

```
┌─────────────────────────────────────────────────────────────┐
│  DASHBOARD CHI PHÍ SẢN XUẤT - [TÊN CÔNG TY]                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Tổng chi phí │  │ Ngân sách    │  │ % Hoàn thành │      │
│  │ 156,000,000  │  │ 195,000,000  │  │    80%       │      │
│  │    VNĐ       │  │    VNĐ       │  │  ████████░░  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                             │
│  ┌─────────────────────────────────────┐  ┌──────────────┐  │
│  │  Chi phí theo Dự án (Bar Chart)    │  │ Top 5 Dự án  │  │
│  │  ████████████  DA-ABC  130M        │  │ vượt ngân    │  │
│  │  ████████      DA-XYZ   85M       │  │ sách         │  │
│  │  ██████        DA-DEF   60M       │  │              │  │
│  └─────────────────────────────────────┘  └──────────────┘  │
│                                                             │
│  ┌─────────────────────────────────────┐  ┌──────────────┐  │
│  │  Chi phí theo Khâu SX (Pie Chart)  │  │ Dự án đang   │  │
│  │    NVL: 45%                        │  │ triển khai    │  │
│  │    Nhân công: 30%                  │  │              │  │
│  │    CNC: 15%                        │  │ DA-ABC: 80%  │  │
│  │    Khác: 10%                       │  │ DA-XYZ: 45%  │  │
│  └─────────────────────────────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 Module `custom_delivery` - Delivery & Installation

**Mục đích:** Theo dõi giao hàng và lắp đặt tại công trình

#### Tính năng:

| Tính năng | Mô tả |
|-----------|-------|
| Delivery Schedule | Lên lịch giao hàng theo dự án |
| Installation Tracking | Checklist lắp đặt tại công trình |
| Photo Evidence | Chụp ảnh trước/sau lắp đặt |
| Customer Sign-off | Khách hàng ký xác nhận nghiệm thu |
| QR Confirm | Scan QR xác nhận giao hàng thành công |

---

## 6. TÍCH HỢP VÀ GIAO TIẾP

### 6.1 Tích hợp nội bộ (Module-to-Module)

| Từ | Đến | Cơ chế | Dữ liệu |
|----|-----|--------|----------|
| Sales → MRP | Auto-create MO khi confirm SO | ORM signal | product_id, qty, BOM |
| Sales → Project | Auto-create Project | ORM signal | project_name, analytic |
| MRP → Purchase | Auto-create PO khi thiếu NVL | Procurement rules | product_id, qty, vendor |
| MRP → Quality | Auto-trigger QC tại WO | Quality Control Points | check_type, criteria |
| MRP → Accounting | Ghi nhận chi phí nhân công | Analytic entries | duration × cost_rate |
| Purchase → Accounting | Ghi nhận chi phí NVL | Journal entries | amount, analytic |
| All → Budget | Tracking committed/achieved | Analytic distribution | amount, analytic |

### 6.2 Tích hợp bên ngoài (Tương lai)

| Hệ thống | Mục đích | API | Giai đoạn |
|-----------|----------|-----|-----------|
| Email (SMTP) | Gửi báo giá, thông báo | Built-in | GĐ 1 |
| SMS Gateway | Thông báo tiến độ cho khách | REST API | GĐ 2 |
| CAD Software | Import BOM từ bản vẽ | File-based / API | GĐ 2 |
| IoT Sensors | Theo dõi máy CNC, nhiệt độ sơn | Odoo IoT Box | GĐ 3 |
| Mobile App | App cho thợ xưởng | REST API / JSON-RPC | GĐ 2 |

---

## 7. BẢO MẬT VÀ PHÂN QUYỀN

### 7.1 Nhóm người dùng (Security Groups)

| Nhóm | Technical Name | Quyền hạn |
|------|---------------|-----------|
| **Giám đốc** | `custom_mfg.group_director` | Toàn quyền, xem tất cả dự án, phê duyệt |
| **Quản lý SX** | `custom_mfg.group_production_manager` | CRUD MO/WO, xem báo cáo SX, phê duyệt BOM |
| **Tổ trưởng** | `custom_mfg.group_team_leader` | Xem/sửa WO của tổ, gán thợ, QC |
| **Thợ xưởng** | `custom_mfg.group_worker` | Scan QR, bắt đầu/kết thúc WO, báo lỗi |
| **Kế toán** | `custom_mfg.group_accountant` | CRUD Budget/Analytic, xem báo cáo tài chính |
| **Mua hàng** | `custom_mfg.group_purchaser` | CRUD PO, quản lý NCC, nhập kho |
| **Kinh doanh** | `custom_mfg.group_sales` | CRUD SO/Quotation, xem tiến độ đơn hàng |
| **Kho** | `custom_mfg.group_warehouse` | Xuất/nhập kho, scan barcode |

### 7.2 Record Rules

| Rule | Mô tả |
|------|-------|
| Thợ chỉ thấy WO được gán | `mrp.workorder` WHERE `user_id = current_user` |
| Tổ trưởng thấy WO của tổ | `mrp.workorder` WHERE `workcenter_id IN user.workcenter_ids` |
| Kinh doanh thấy SO của mình | `sale.order` WHERE `user_id = current_user` |
| Kế toán thấy tất cả tài chính | Không giới hạn trên `account.move` |
| Giám đốc thấy tất cả | Không giới hạn trên tất cả model |

### 7.3 Chính sách bảo mật

| Hạng mục | Chính sách |
|----------|-----------|
| Mật khẩu | Tối thiểu 8 ký tự, chữ + số + đặc biệt |
| Phiên | Timeout sau 30 phút không hoạt động |
| 2FA | Bắt buộc cho Giám đốc, Kế toán |
| IP whitelist | Giới hạn truy cập admin từ IP văn phòng |
| SSL/TLS | HTTPS bắt buộc, TLS 1.2+ |
| Backup | Mã hóa backup, lưu offsite |
| Audit log | Ghi log tất cả thay đổi quan trọng |

---

## 8. YÊU CẦU HẠ TẦNG

### 8.1 Server

| Thành phần | Tối thiểu | Khuyến nghị | Ghi chú |
|-----------|-----------|-------------|---------|
| CPU | 4 vCPU | 8 vCPU | AMD EPYC / Intel Xeon |
| RAM | 16 GB | 32 GB | Cho PostgreSQL + Odoo workers |
| Storage | 200 GB SSD | 500 GB NVMe | Tăng dần theo filestore |
| Network | 100 Mbps | 1 Gbps | Symmetric |
| OS | Ubuntu 22.04 | Ubuntu 22.04 | LTS support đến 2027 |

### 8.2 Thiết bị xưởng

| Thiết bị | Số lượng | Specs | Giá ước tính/cái |
|----------|----------|-------|-------------------|
| Tablet Android 10" | 5-10 | 4GB RAM, 64GB, Android 13+ | 4-6 triệu VNĐ |
| Máy in sticker QR | 2 | Thermal label printer, 203 DPI | 3-5 triệu VNĐ |
| Giá đỡ tablet | 5-10 | Gắn tường/bàn, chống nước | 500K-1M VNĐ |
| Access Point WiFi | 3-5 | WiFi 6, Mesh, Industrial-grade | 2-4 triệu VNĐ |

### 8.3 Mạng

| Yêu cầu | Chi tiết |
|----------|----------|
| Internet | Cáp quang ≥ 50 Mbps, IP tĩnh |
| WiFi xưởng | Phủ 100% khu vực SX, signal ≥ -65 dBm |
| Backup 4G | SIM data 4G backup khi mất mạng cáp |
| VPN | VPN site-to-site nếu có nhiều xưởng |
| Firewall | UFW hoặc hardware firewall |

### 8.4 Backup & Disaster Recovery

```
Backup Strategy:
├── Database: pg_dump daily → 30 ngày retention
├── Filestore: rsync daily → 30 ngày retention
├── Offsite: Upload S3/GCS weekly → 90 ngày retention
├── Config: Git version control
└── Test restore: Monthly

RTO (Recovery Time Objective): < 4 giờ
RPO (Recovery Point Objective): < 24 giờ (1 ngày dữ liệu)
```

---

**Tài liệu này là cơ sở kỹ thuật cho việc triển khai dự án. Các chi tiết sẽ được cập nhật trong quá trình phát triển.**
