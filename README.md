# TÀI LIỆU DỰ ÁN: HỆ THỐNG QUẢN LÝ SẢN XUẤT NỘI THẤT (Odoo 19 Enterprise)

Tài liệu này tổng hợp toàn bộ **đánh giá dự án, phạm vi triển khai, quy trình nghiệp vụ, kiến trúc hệ thống, kế hoạch triển khai** và **mockup giao diện** cho doanh nghiệp sản xuất nội thất theo đơn đặt hàng (**Make-to-Order**), theo mô hình dự án (**Project-based**).

> Lưu ý: các nội dung mang tính mô tả dùng chung theo tiêu chuẩn triển khai (thay thế `[Tên Công Ty]` khi triển khai thực tế).

## 1. Bối cảnh & mục tiêu

Doanh nghiệp có các đặc thù:

- **Sản phẩm custom, không lặp lại** hoàn toàn theo từng đơn hàng
- **Đa vật liệu** (gỗ, kim loại, kính, đá…)
- **Quy trình sản xuất phức tạp** với **10 khâu** liên hoàn từ thiết kế đến giao hàng lắp đặt
- **Định giá riêng từng sản phẩm** (cần tính giá từ BOM + routing + chi phí theo khâu)

Mục tiêu hệ thống (Odoo 19 Enterprise):

- Quản lý **tiến độ** real-time theo **các khâu gối đầu**
- Quản lý **chất lượng** theo **Quality Control Points (QCP)** và phân loại lỗi (Pass/Fail/Rework/Scrap)
- Quản lý **chi phí** (analytic 3 lớp) và **ngân sách** (committed vs achieved)
- Triển khai **QR Code workflow** cho theo dõi sản phẩm, NVL, WO, QC và giao hàng

## 2. Phạm vi triển khai (In Scope)

- **CRM Pipeline & Tiền sản xuất**: 8 stage + revision loop theo QT-00
- **Báo giá & Đơn hàng**: quotation stage chi tiết + chốt giá/đặt cọc + confirm SO
- **Thiết kế & BOM**: upload CAD, BOM versioning, BOM approve trước khi confirm MO
- **Lập kế hoạch sản xuất**: scheduling theo capacity Work Center, ưu tiên MO, kiểm tra NVL availability
- **Mua hàng & NVL**: PO/RFQ, xuất NVL cho sản xuất, lot/serial tracking
- **Shop Floor**: tablet interface theo từng Work Center, chấm công/QR scan, time tracking
- **Quality**: QCP + quality checks + quality alerts + rework/scrap workflow
- **Đóng gói & Giao hàng**: checklist nghiệm thu + QR xác nhận
- **Chi phí & Ngân sách**: analytic 3 cấp (Dự án / Sản phẩm / Khâu), tracking committed vs achieved
- **Báo cáo & Dashboard**: KPI tiến độ, chi phí, chất lượng, pipeline

## 3. Kiến trúc tổng quan

- Ứng dụng chạy trên **Odoo 19 Enterprise**
- Reverse proxy: **Nginx**
- Database: **PostgreSQL 16**
- Lưu trữ file: `filestore` (bản vẽ CAD, QR images, hình QC…)

## 4. Timeline triển khai (tham chiếu)

Hệ thống dự kiến triển khai trong **5-6 tháng**, theo các giai đoạn:

- Foundation (setup + cấu hình nền tảng)
- Dev/Config cho CRM/Pipeline & Tiền sản xuất
- Manufacturing core: BOM/Routing/MO/WO + Shop Floor tablet
- Cost & Budget: analytic + budget tracking + dashboard + báo cáo
- UAT/Go-live (test end-to-end và bàn giao)

## 5. Mockups giao diện (để trình chiếu khách hàng)

Ảnh mockup được đặt tại `docs/mockups/`:

- `01_CRM_Pipeline_Kanban_Odoo19.png` (CRM Pipeline Kanban - 8 stages)
- `02_Shop_Floor_Tablet_Odoo19.png` (Shop Floor tablet interface - 10 khâu)
- `03_QR_Scan_Product_Tracking.png` (Theo dõi sản phẩm theo QR - xử lý gối đầu)
- `04_Cost_Budget_Dashboard_Odoo19.png` (Chi phí & Ngân sách - analytic 3 lớp)

## 6. Danh sách tài liệu chi tiết

- `docs/01_danh_gia_du_an.md` : Đánh giá dự án, bối cảnh, phạm vi, rủi ro, kế hoạch tổng quan
- `docs/02_poc_kha_thi.md` : Proof of Concept (kịch bản CRM Pipeline & Tiền sản xuất)
- `docs/03_kien_truc_he_thong.md` : Kiến trúc hệ thống + bản đồ module
- `docs/04_quy_trinh_nghiep_vu.md` : Quy trình nghiệp vụ (QT-00 → QT-09)
- `docs/05_ke_hoach_trien_khai.md` : Kế hoạch triển khai 6 tháng theo sprint/tuần
- `docs/06_quan_ly_du_an_trien_khai.md` : Quản lý dự án triển khai (milestones, EVM, CR, escalation)

## 7. Cách dùng tài liệu

- Dùng `docs/01_danh_gia_du_an.md` để chốt phạm vi + mục tiêu dự án
- Dùng `docs/04_quy_trinh_nghiep_vu.md` để cấu hình nghiệp vụ theo QT (bao gồm QR workflow)
- Dùng `docs/03_kien_truc_he_thong.md` để triển khai theo kiến trúc Odoo 19 Enterprise
- Dùng `docs/mockups/` để trình chiếu giao diện với khách hàng

