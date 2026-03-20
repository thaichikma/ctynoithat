# TÀI LIỆU ĐÁNH GIÁ DỰ ÁN

## HỆ THỐNG QUẢN LÝ SẢN XUẤT NỘI THẤT [TÊN CÔNG TY]

**Phiên bản:** 1.0  
**Ngày lập:** 18/03/2026  
**Người lập:** Ban dự án CNTT  
**Trạng thái:** Đang đánh giá

---

## MỤC LỤC

1. [Giới thiệu tổng quan](#1-giới-thiệu-tổng-quan)
2. [Phạm vi dự án](#2-phạm-vi-dự-án)
3. [Phân tích hiện trạng](#3-phân-tích-hiện-trạng)
4. [Yêu cầu nghiệp vụ](#4-yêu-cầu-nghiệp-vụ)
5. [Đánh giá giải pháp](#5-đánh-giá-giải-pháp)
6. [Phân tích chi phí - lợi ích](#6-phân-tích-chi-phí---lợi-ích)
7. [Đánh giá rủi ro](#7-đánh-giá-rủi-ro)
8. [Kế hoạch triển khai tổng quan](#8-kế-hoạch-triển-khai-tổng-quan)
9. [Tiêu chí thành công](#9-tiêu-chí-thành-công)
10. [Kết luận và khuyến nghị](#10-kết-luận-và-khuyến-nghị)

---

## 1. GIỚI THIỆU TỔNG QUAN

### 1.1 Bối cảnh

Công ty Nội thất [Tên Công Ty] là doanh nghiệp sản xuất nội thất theo đơn đặt hàng (Make-to-Order), hoạt động theo mô hình dự án (Project-based). Đặc thù của doanh nghiệp:

- **Sản phẩm đa dạng, không lặp lại:** Mỗi sản phẩm được thiết kế và sản xuất riêng theo yêu cầu khách hàng, không có hai sản phẩm giống nhau hoàn toàn
- **Đa vật liệu:** Kết hợp gỗ, kim loại, kính, đá và các vật liệu khác trong cùng một sản phẩm
- **Quy trình sản xuất phức tạp:** 10 khâu sản xuất liên hoàn từ thiết kế đến giao hàng lắp đặt
- **Định giá riêng từng sản phẩm:** Do tính chất custom, mỗi sản phẩm cần được tính giá thành riêng

### 1.2 Mục tiêu dự án

Xây dựng hệ thống phần mềm quản lý sản xuất toàn diện trên nền tảng **Odoo 19 Enterprise** nhằm:

| # | Mục tiêu | Mô tả |
|---|----------|-------|
| 1 | **Quản lý tiến độ** | Theo dõi real-time trạng thái từng sản phẩm qua 10 khâu sản xuất, tổng hợp tiến độ đơn hàng/dự án |
| 2 | **Quản lý chất lượng** | Kiểm soát chất lượng tại mỗi khâu, ghi nhận lỗi, truy xuất nguồn gốc |
| 3 | **Quản lý chi phí** | Theo dõi chi phí 3 cấp: dự án, sản phẩm, khâu sản xuất |
| 4 | **Quản lý ngân sách** | Lập dự toán, so sánh thực tế vs kế hoạch, cảnh báo vượt ngân sách |
| 5 | **Triển khai mã QR** | Ứng dụng QR Code cho theo dõi sản phẩm, xuất nhập NVL, QC, chấm công, giao hàng |

### 1.3 Quy mô doanh nghiệp

| Chỉ tiêu | Giá trị |
|-----------|---------|
| Số nhân viên | >100 người |
| Số đơn hàng trung bình | >50 đơn/tháng |
| Số khâu sản xuất | 10 khâu |
| Loại vật liệu | Đa vật liệu (gỗ, kim loại, kính, đá...) |
| Hệ thống hiện tại | Thủ công / Sổ sách |

---

## 2. PHẠM VI DỰ ÁN

### 2.1 Trong phạm vi (In Scope)

| STT | Hạng mục | Chi tiết |
|-----|----------|----------|
| 1 | **CRM Pipeline & Tiền sản xuất** | **Pipeline 8 stages, khảo sát, thiết kế, bóc tách BOM, đàm phán, revision tracking** |
| 2 | Quản lý bán hàng | Báo giá (quotation stages chi tiết), đơn hàng, đặt cọc, quản lý dự án |
| 3 | Quản lý sản xuất | BOM, Routing, Lệnh sản xuất, Work Orders, Shop Floor |
| 4 | Quản lý kho | Nhập/Xuất NVL, WIP tracking, thành phẩm, lot/serial |
| 5 | Quản lý mua hàng | Yêu cầu mua, đơn mua, nhà cung cấp |
| 6 | Quản lý chất lượng | Quality Control Points, Quality Checks, Quality Alerts |
| 7 | Quản lý chi phí & ngân sách | Analytic Accounting 3 cấp, Budget Management |
| 8 | Mã QR | QR Generation, QR Scanning tại mỗi khâu |
| 9 | Kế toán cơ bản | Sổ cái, công nợ, tích hợp analytic |
| 10 | Báo cáo & Dashboard | Tiến độ, chi phí, chất lượng, hiệu suất, KPI pipeline |
| 11 | Quản lý tài liệu | Bản vẽ kỹ thuật, tài liệu dự án |

### 2.2 Ngoài phạm vi (Out of Scope) - Giai đoạn 1

| STT | Hạng mục | Lý do |
|-----|----------|-------|
| 1 | Quản lý nhân sự (HR) | Triển khai giai đoạn 2 |
| 2 | Bảng lương (Payroll) | Triển khai giai đoạn 2 |
| 3 | Bảo trì thiết bị (Maintenance) | Triển khai giai đoạn 2 |
| 4 | Website / eCommerce | Không cần thiết cho giai đoạn 1 |
| 5 | Tích hợp CAD/CAM | Phức tạp, đánh giá sau khi ổn định |
| 6 | PLM (Product Lifecycle Management) | Triển khai giai đoạn 2 |

### 2.3 Giả định và ràng buộc

**Giả định:**
- Ban lãnh đạo cam kết hỗ trợ và tham gia suốt quá trình triển khai
- Dữ liệu NVL, nhà cung cấp sẽ được cung cấp đầy đủ để nhập hệ thống
- Hạ tầng mạng WiFi phủ toàn bộ khu vực sản xuất
- Nhân viên sẵn sàng tham gia đào tạo và chuyển đổi

**Ràng buộc:**
- Thời gian triển khai: 5-6 tháng
- Nền tảng: Odoo 19 Enterprise
- Ngôn ngữ giao diện: Tiếng Việt
- Phải hoạt động ổn định trên tablet Android tại xưởng

---

## 3. PHÂN TÍCH HIỆN TRẠNG

### 3.1 Quy trình hiện tại (As-Is)

```
[Khách hàng]
    │
    ▼
[Tiếp nhận yêu cầu - Điện thoại/Email/Gặp trực tiếp]
    │
    ▼
[Báo giá thủ công - Excel/Giấy]  ← Dễ sai sót, không nhất quán
    │
    ▼
[Xác nhận đơn hàng - Giấy]  ← Không tracking được
    │
    ▼
[Thiết kế - CAD riêng]  ← Không liên kết với sản xuất
    │
    ▼
[Sản xuất - Quản lý bằng miệng/Bảng trắng]  ← Không có data
    │
    ▼
[Giao hàng - Ghi sổ]  ← Khó truy xuất
```

### 3.2 Các vấn đề hiện tại (Pain Points)

| # | Vấn đề | Tác động | Mức độ |
|---|--------|----------|--------|
| 1 | **Không biết tiến độ sản xuất real-time** | Chậm phản hồi khách hàng, không dự đoán được ngày giao | Nghiêm trọng |
| 2 | **Tính giá thành không chính xác** | Báo giá sai → lỗ hoặc mất khách | Nghiêm trọng |
| 3 | **Không kiểm soát được chất lượng hệ thống** | Lỗi phát hiện muộn → chi phí sửa lại cao | Nghiêm trọng |
| 4 | **Không có dữ liệu chi phí thực tế** | Không biết dự án nào lãi/lỗ | Cao |
| 5 | **Quản lý NVL bằng thủ công** | Thiếu/thừa NVL, lãng phí | Cao |
| 6 | **Thông tin rời rạc, không liên kết** | Mất thời gian tổng hợp, sai sót | Trung bình |
| 7 | **Không truy xuất được lịch sử** | Không học hỏi từ dự án cũ | Trung bình |

### 3.3 Kỳ vọng (To-Be)

| Hạng mục | Hiện tại | Mong muốn |
|----------|----------|-----------|
| Theo dõi tiến độ | Hỏi miệng / Xuống xưởng kiểm tra | Xem dashboard real-time trên máy tính/điện thoại |
| Tính giá thành | Excel, ước lượng | Tự động tính từ BOM + nhân công + overhead |
| Kiểm tra chất lượng | Kiểm cuối cùng | Kiểm tại mỗi khâu, ghi nhận bằng hình ảnh |
| Quản lý chi phí | Tổng hợp cuối tháng | Real-time, cảnh báo vượt ngân sách |
| Quản lý NVL | Sổ sách | Xuất/Nhập scan QR, tồn kho real-time |
| Báo cáo | Thủ công, cuối kỳ | Tự động, bất kỳ lúc nào |

---

## 4. YÊU CẦU NGHIỆP VỤ

### 4.1 Yêu cầu chức năng (Functional Requirements)

#### FR-01: Quản lý Báo giá & Đơn hàng

| ID | Yêu cầu | Ưu tiên |
|----|----------|---------|
| FR-01.1 | Tạo báo giá với danh sách sản phẩm custom, mỗi sản phẩm có BOM riêng | Bắt buộc |
| FR-01.2 | Tính giá thành tự động từ BOM (NVL + nhân công + chi phí chung) | Bắt buộc |
| FR-01.3 | Khi xác nhận đơn hàng → Tự động tạo Project + Manufacturing Orders | Bắt buộc |
| FR-01.4 | Theo dõi trạng thái đơn hàng: Báo giá → Xác nhận → Sản xuất → Hoàn thành → Giao hàng | Bắt buộc |
| FR-01.5 | Lưu lịch sử báo giá, cho phép duplicate để tham khảo | Nên có |

#### FR-00: CRM Pipeline & Tiền sản xuất (BỔ SUNG)

| ID | Yêu cầu | Ưu tiên |
|----|----------|---------|
| FR-00.1 | CRM Pipeline Kanban 8 stages đặc thù nội thất custom (Tiếp nhận → Khảo sát → Thiết kế CAD → Bóc tách BOM → Báo giá → Đàm phán → Chốt giá → Chuyển SX) | Bắt buộc |
| FR-00.2 | Nhìn tổng quan tất cả cơ hội đang ở giai đoạn nào, giá trị pipeline | Bắt buộc |
| FR-00.3 | Hỗ trợ quay ngược stage (Revision Loop) khi KH thay đổi TK, ghi nhận lý do | Bắt buộc |
| FR-00.4 | Liên kết CRM Opportunity → Quotation (Sales) → Pre-production Project | Bắt buộc |
| FR-00.5 | Quotation có trạng thái chi tiết (10 stages): Nháp → Tính giá → Gửi KH → Đàm phán → Chốt → Cọc → Xác nhận SX | Bắt buộc |
| FR-00.6 | Theo dõi số lần revision, ghi chú lý do sửa mỗi lần | Bắt buộc |
| FR-00.7 | Kiểm soát đặt cọc ≥ 30% trước khi confirm SO → chuyển sản xuất | Bắt buộc |
| FR-00.8 | Pre-production Project (cho đơn > 200 triệu): task Khảo sát, TK CAD, Bóc BOM, Tính giá, Đàm phán | Nên có |
| FR-00.9 | KPI Pipeline: Win Rate, Avg Time to Close, Conversion Rate, Lost Reason | Nên có |
| FR-00.10 | Auto-reminder: deal không hoạt động > 14 ngày → nhắc KD follow-up | Nên có |

#### FR-02: Quản lý Sản xuất

| ID | Yêu cầu | Ưu tiên |
|----|----------|---------|
| FR-02.1 | Tạo BOM (Bill of Materials) cho từng sản phẩm, hỗ trợ BOM đa cấp | Bắt buộc |
| FR-02.2 | Template BOM cho các loại sản phẩm phổ biến, cho phép duplicate + tùy chỉnh | Bắt buộc |
| FR-02.3 | Định nghĩa Routing với 10 khâu sản xuất (Work Centers) | Bắt buộc |
| FR-02.4 | Tự động tạo Work Orders cho từng khâu khi xác nhận MO | Bắt buộc |
| FR-02.5 | Shop Floor interface trên tablet cho thợ xưởng | Bắt buộc |
| FR-02.6 | Ghi nhận thời gian thực tế tại mỗi khâu (bắt đầu/kết thúc) | Bắt buộc |
| FR-02.7 | Cho phép ghi nhận phế phẩm (scrap) và tái chế (rework) | Bắt buộc |
| FR-02.8 | Lập kế hoạch sản xuất theo capacity Work Center | Nên có |

#### FR-03: Quản lý Chất lượng

| ID | Yêu cầu | Ưu tiên |
|----|----------|---------|
| FR-03.1 | Cấu hình Quality Control Points tại các khâu quan trọng | Bắt buộc |
| FR-03.2 | Hỗ trợ nhiều loại kiểm tra: Pass/Fail, Đo lường, Chụp ảnh, Hướng dẫn | Bắt buộc |
| FR-03.3 | Tạo Quality Alert khi phát hiện lỗi, phân loại mức độ | Bắt buộc |
| FR-03.4 | Quy trình xử lý lỗi: Phân tích → Khắc phục → Phòng ngừa | Bắt buộc |
| FR-03.5 | Báo cáo tỷ lệ lỗi theo khâu, theo loại sản phẩm, theo thời gian | Nên có |
| FR-03.6 | Truy xuất nguồn gốc: từ sản phẩm lỗi → tìm được khâu nào, ai làm, NVL nào | Nên có |

#### FR-04: Quản lý Chi phí & Ngân sách

| ID | Yêu cầu | Ưu tiên |
|----|----------|---------|
| FR-04.1 | Analytic Accounting 3 cấp: Dự án → Sản phẩm → Khâu sản xuất | Bắt buộc |
| FR-04.2 | Tự động ghi nhận chi phí NVL vào analytic tương ứng | Bắt buộc |
| FR-04.3 | Ghi nhận chi phí nhân công dựa trên thời gian thực tế tại Work Center | Bắt buộc |
| FR-04.4 | Lập ngân sách (Budget) cho từng dự án | Bắt buộc |
| FR-04.5 | So sánh Dự toán (Committed) vs Thực tế (Achieved) | Bắt buộc |
| FR-04.6 | Cảnh báo tự động khi chi phí thực tế vượt ngân sách (70%, 90%, 100%) | Bắt buộc |
| FR-04.7 | Báo cáo lãi/lỗ theo dự án, theo sản phẩm | Bắt buộc |
| FR-04.8 | Phân bổ chi phí chung (overhead) theo tỷ lệ hợp lý | Nên có |

#### FR-05: Hệ thống Mã QR

| ID | Yêu cầu | Ưu tiên |
|----|----------|---------|
| FR-05.1 | Tự động sinh mã QR cho mỗi sản phẩm/Work Order khi tạo MO | Bắt buộc |
| FR-05.2 | Scan QR để bắt đầu/kết thúc công việc tại mỗi khâu | Bắt buộc |
| FR-05.3 | Scan QR để xuất/nhập NVL từ kho | Bắt buộc |
| FR-05.4 | Scan QR để ghi nhận kết quả kiểm tra chất lượng | Bắt buộc |
| FR-05.5 | Scan QR để xem trạng thái sản phẩm (dùng cho quản lý) | Bắt buộc |
| FR-05.6 | Scan QR để chấm công / ghi nhận công việc thợ | Nên có |
| FR-05.7 | Scan QR để xác nhận giao hàng / lắp đặt tại công trình | Nên có |
| FR-05.8 | QR code in được trên sticker chịu nhiệt, chịu sơn | Bắt buộc |

### 4.2 Yêu cầu phi chức năng (Non-Functional Requirements)

| ID | Yêu cầu | Chi tiết |
|----|----------|----------|
| NFR-01 | **Hiệu suất** | Thời gian phản hồi < 3 giây cho các thao tác thông thường |
| NFR-02 | **Khả dụng** | Uptime ≥ 99.5%, hệ thống hoạt động 24/7 |
| NFR-03 | **Đồng thời** | Hỗ trợ ≥ 100 user đồng thời |
| NFR-04 | **Bảo mật** | Phân quyền theo vai trò, mã hóa dữ liệu nhạy cảm |
| NFR-05 | **Sao lưu** | Backup tự động hàng ngày, khôi phục trong < 4 giờ |
| NFR-06 | **Giao diện** | Tiếng Việt, responsive trên tablet Android 10" |
| NFR-07 | **Tích hợp** | API mở cho tích hợp tương lai (CAD, IoT...) |

---

## 5. ĐÁNH GIÁ GIẢI PHÁP

### 5.1 So sánh 3 phương án

#### Phương án A: Odoo 19 Enterprise Full Stack (KHUYẾN NGHỊ)

**Mô tả:** Sử dụng tối đa module Enterprise gốc + phát triển custom module bổ sung cho nghiệp vụ đặc thù

| Tiêu chí | Đánh giá |
|----------|----------|
| Thời gian triển khai | 5-6 tháng |
| Mức độ custom | Thấp-Trung bình (chỉ custom QR workflow, BOM builder, Dashboard) |
| Rủi ro kỹ thuật | Thấp (module đã kiểm chứng) |
| Chi phí năm đầu | ~460-600 triệu VNĐ |
| Khả năng mở rộng | Cao |
| Hỗ trợ nhà cung cấp | Có (Odoo official) |

**Ưu điểm:**
- Shop Floor module sẵn có cho thợ xưởng dùng tablet
- Quality module tích hợp chặt với MRP
- Budget Management tích hợp Analytic Accounting
- Planning module lập kế hoạch nhân sự
- Documents module lưu bản vẽ kỹ thuật
- Cập nhật bảo mật và tính năng từ Odoo

**Nhược điểm:**
- Chi phí license hàng tháng (~$25.50/user/tháng)
- Phụ thuộc vào Odoo SA cho các bản vá
- MRP Project cần cài thêm từ Apps Store

#### Phương án B: Odoo 19 Community + Custom Modules

**Mô tả:** Dùng Odoo Community miễn phí, tự phát triển các module mà Enterprise cung cấp

| Tiêu chí | Đánh giá |
|----------|----------|
| Thời gian triển khai | 12-18 tháng |
| Mức độ custom | Rất cao (phải tự build Shop Floor, Quality, Budget...) |
| Rủi ro kỹ thuật | Cao |
| Chi phí năm đầu | ~600-950 triệu VNĐ |
| Khả năng mở rộng | Trung bình |
| Hỗ trợ nhà cung cấp | Không có |

**Ưu điểm:**
- Không tốn license
- Toàn quyền kiểm soát mã nguồn

**Nhược điểm:**
- Tốn thời gian gấp 3x, chi phí dev cao hơn
- Module tự build không ổn định bằng Enterprise
- Rủi ro cao khi nâng cấp phiên bản
- Thiếu hỗ trợ kỹ thuật chính thức

#### Phương án C: Enterprise Lean (Hybrid)

**Mô tả:** License Enterprise cho quản lý (15-20 user), thợ xưởng dùng portal custom không cần license

| Tiêu chí | Đánh giá |
|----------|----------|
| Thời gian triển khai | 6-8 tháng |
| Mức độ custom | Trung bình (custom portal cho thợ xưởng) |
| Rủi ro kỹ thuật | Trung bình |
| Chi phí năm đầu | ~430-570 triệu VNĐ |
| Khả năng mở rộng | Trung bình-Cao |
| Hỗ trợ nhà cung cấp | Có (cho user Enterprise) |

### 5.2 Ma trận đánh giá

| Tiêu chí (Trọng số) | PA-A Enterprise | PA-B Community | PA-C Hybrid |
|----------------------|:---:|:---:|:---:|
| Thời gian triển khai (20%) | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| Rủi ro kỹ thuật (20%) | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| Tổng chi phí 3 năm (15%) | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| Khả năng mở rộng (15%) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| Trải nghiệm người dùng (15%) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Bảo trì dài hạn (15%) | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| **Tổng điểm** | **4.5/5** | **2.3/5** | **3.5/5** |

### 5.3 Kết luận

**Khuyến nghị: Phương án A - Odoo 19 Enterprise Full Stack** với lý do:
1. Thời gian triển khai ngắn nhất, đúng mục tiêu 5-6 tháng
2. Rủi ro thấp nhất nhờ module đã kiểm chứng
3. TCO (Total Cost of Ownership) 3 năm hợp lý nhất khi tính cả chi phí bảo trì
4. Trải nghiệm người dùng tốt nhất, đặc biệt Shop Floor cho thợ xưởng

---

## 6. PHÂN TÍCH CHI PHÍ - LỢI ÍCH

### 6.1 Chi phí triển khai (Năm đầu)

| Hạng mục | Chi phí (VNĐ) | Ghi chú |
|----------|---------------|---------|
| **License Odoo 19 Enterprise** | ~228,000,000 | 30 users × $25.50/user/tháng × 12 tháng (giá Việt Nam) |
| **Phát triển custom modules** | 150,000,000 - 250,000,000 | QR workflow, BOM builder, Dashboard, MRP Project integration |
| **Triển khai & cấu hình** | 50,000,000 - 80,000,000 | Cài đặt, cấu hình, nhập dữ liệu ban đầu |
| **Đào tạo** | 30,000,000 - 40,000,000 | Đào tạo quản lý + thợ xưởng |
| **Hạ tầng (năm đầu)** | 40,000,000 - 60,000,000 | Server, tablet, thiết bị mạng |
| **Dự phòng (10%)** | 50,000,000 - 65,000,000 | |
| **TỔNG NĂM ĐẦU** | **548,000,000 - 723,000,000** | |

### 6.2 Chi phí vận hành hàng năm (Từ năm 2)

| Hạng mục | Chi phí/năm (VNĐ) |
|----------|--------------------|
| License Odoo Enterprise | ~228,000,000 |
| Bảo trì & hỗ trợ kỹ thuật | 60,000,000 - 80,000,000 |
| Hạ tầng (hosting, backup) | 24,000,000 - 36,000,000 |
| **TỔNG/NĂM** | **312,000,000 - 344,000,000** |

### 6.3 Lợi ích kỳ vọng

| Lợi ích | Ước tính tiết kiệm/năm | Cách đo lường |
|---------|------------------------|---------------|
| Giảm thời gian báo giá | 50-80 triệu VNĐ | Từ 2-3 ngày → 2-4 giờ/báo giá |
| Giảm lãng phí NVL | 100-200 triệu VNĐ | Giảm 10-15% tồn kho dư thừa |
| Giảm chi phí sửa lỗi chất lượng | 80-150 triệu VNĐ | Phát hiện lỗi sớm hơn 3-5 khâu |
| Tăng năng suất sản xuất | 100-150 triệu VNĐ | Giảm 15-20% thời gian chờ giữa các khâu |
| Giảm nhân sự quản lý thủ công | 60-100 triệu VNĐ | Tự động hóa báo cáo, tracking |
| **TỔNG LỢI ÍCH KỲ VỌNG** | **390-680 triệu VNĐ/năm** | |

### 6.4 Thời gian hoàn vốn (ROI)

- **Chi phí năm đầu trung bình:** ~635 triệu VNĐ
- **Lợi ích hàng năm trung bình:** ~535 triệu VNĐ
- **Chi phí vận hành từ năm 2:** ~328 triệu VNĐ
- **Lợi ích ròng từ năm 2:** ~207 triệu VNĐ/năm
- **Thời gian hoàn vốn ước tính:** **2.5 - 3 năm**

---

## 7. ĐÁNH GIÁ RỦI RO

### 7.1 Ma trận rủi ro

| # | Rủi ro | Xác suất | Tác động | Mức độ | Giải pháp giảm thiểu |
|---|--------|----------|----------|--------|----------------------|
| R1 | **Odoo 19 mới, module chưa hoàn toàn ổn định** | Trung bình | Cao | **CAO** | Cài đặt trên Docker, backup thường xuyên, test kỹ trước go-live, theo dõi bug tracker Odoo |
| R2 | **Analytic account không propagate tự động SO→MO** | Cao | Cao | **CAO** | Cài MRP Project module + custom fix, test kỹ luồng propagation |
| R3 | **Nhân viên phản đối chuyển đổi** | Trung bình | Cao | **CAO** | Change management, đào tạo từng giai đoạn, chọn champion users, chạy song song |
| R4 | **BOM phức tạp, mất nhiều thời gian nhập liệu** | Cao | Trung bình | **TRUNG BÌNH** | Template BOM, import từ Excel, custom BOM builder |
| R5 | **Mất kết nối mạng tại xưởng** | Trung bình | Trung bình | **TRUNG BÌNH** | WiFi redundancy, backup 4G, offline mode cho QR scan |
| R6 | **Hiệu suất hệ thống chậm** | Thấp | Cao | **TRUNG BÌNH** | Server sizing phù hợp, PostgreSQL tuning, CDN cho static files |
| R7 | **Scope creep (phạm vi mở rộng)** | Cao | Trung bình | **TRUNG BÌNH** | Quản lý change request chặt chẽ, ưu tiên MVP trước |
| R8 | **Thiếu nhân sự triển khai có kinh nghiệm Odoo** | Trung bình | Cao | **CAO** | Hợp tác với partner Odoo chính thức, đào tạo nội bộ |

### 7.2 Kế hoạch dự phòng

| Rủi ro | Kế hoạch B |
|--------|------------|
| R1 - Module lỗi | Rollback về version trước, báo Odoo fix, dùng workaround tạm thời |
| R3 - Nhân viên phản đối | Bắt đầu với nhóm nhỏ (pilot), mở rộng dần khi có kết quả |
| R5 - Mất mạng | Cache dữ liệu scan QR offline, đồng bộ khi có mạng |
| R8 - Thiếu nhân sự | Thuê consultant Odoo ngắn hạn cho giai đoạn đầu |

---

## 8. KẾ HOẠCH TRIỂN KHAI TỔNG QUAN

| Tháng | Giai đoạn | Nội dung chính | Deliverable |
|-------|-----------|----------------|-------------|
| **T1** | Foundation | Cài đặt, cấu hình cơ bản, Sales + Inventory + Accounting | Hệ thống base hoạt động |
| **T2** | Manufacturing Core | MRP, Work Centers, Routing, BOM, Shop Floor | Chạy thử 1 đơn hàng mẫu |
| **T3** | QR + Quality | Module QR custom, Quality control points | QR scan hoạt động tại xưởng |
| **T4** | Cost & Budget | Analytic 3 cấp, Budget, MRP Project, Báo cáo | Dashboard chi phí hoạt động |
| **T5** | Testing & UAT | Test end-to-end, fix bugs, performance tuning | UAT sign-off |
| **T6** | Go-live | Đào tạo, chạy song song, go-live, hỗ trợ | Hệ thống production |

---

## 9. TIÊU CHÍ THÀNH CÔNG

| # | Tiêu chí | Cách đo | Mục tiêu |
|---|----------|---------|----------|
| 1 | Tiến độ đơn hàng hiển thị real-time | Kiểm tra trên dashboard | 100% đơn hàng visible |
| 2 | Thời gian báo giá giảm | So sánh trước/sau | Giảm ≥ 60% |
| 3 | Tỷ lệ lỗi chất lượng giảm | Báo cáo Quality Alert | Giảm ≥ 20% sau 6 tháng |
| 4 | Chi phí thực tế tracking được | Số dự án có đầy đủ data chi phí | ≥ 90% dự án |
| 5 | User adoption | Số user active / Tổng user | ≥ 80% sau go-live 1 tháng |
| 6 | QR scan hoạt động | Tỷ lệ scan thành công | ≥ 95% |
| 7 | Hệ thống ổn định | Uptime | ≥ 99.5% |

---

## 10. KẾT LUẬN VÀ KHUYẾN NGHỊ

### 10.1 Kết luận

Dự án triển khai hệ thống quản lý sản xuất trên Odoo 19 Enterprise là **khả thi** và **cần thiết** cho Công ty Nội thất [Tên Công Ty], dựa trên các đánh giá:

1. **Tính phù hợp:** Odoo 19 Enterprise cung cấp đầy đủ module cốt lõi cho quản lý sản xuất MTO/Project-based
2. **Tính khả thi kỹ thuật:** Các yêu cầu đặc thù (QR, BOM custom, chi phí 3 cấp) có thể giải quyết bằng custom module
3. **Tính khả thi tài chính:** ROI dương từ năm thứ 2, hoàn vốn trong ~3 năm
4. **Tính khả thi thời gian:** 5-6 tháng với phương án Enterprise Full Stack

### 10.2 Khuyến nghị

1. **Chọn Phương án A - Enterprise Full Stack** để đảm bảo thời gian và chất lượng
2. **Thực hiện POC** trong 2-3 tuần để xác nhận tính khả thi trước khi cam kết triển khai
3. **Triển khai theo giai đoạn** (phased approach) thay vì "big bang" để giảm rủi ro
4. **Chỉ định Project Champion** từ phía doanh nghiệp để đảm bảo cam kết và phối hợp
5. **Lập đội dự án** gồm: 1 PM, 2 Odoo developer, 1 BA, 1 QA + đội nội bộ doanh nghiệp

### 10.3 Bước tiếp theo

| # | Hành động | Thời hạn | Người chịu trách nhiệm |
|---|-----------|----------|------------------------|
| 1 | Phê duyệt phương án triển khai | 1 tuần | Ban lãnh đạo |
| 2 | Thực hiện POC | 2-3 tuần | Đội dự án CNTT |
| 3 | Đánh giá kết quả POC | 1 tuần | Ban lãnh đạo + Đội dự án |
| 4 | Ký hợp đồng triển khai | 1 tuần | Ban lãnh đạo |
| 5 | Khởi động dự án | Sau ký HĐ | PM + Đội dự án |

---

**Phê duyệt:**

| Vai trò | Họ tên | Chữ ký | Ngày |
|---------|--------|--------|------|
| Giám đốc | | | |
| Trưởng phòng CNTT | | | |
| Trưởng phòng Sản xuất | | | |
| Trưởng phòng Kế toán | | | |
