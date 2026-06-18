# Prompt tối ưu cho Antigravity

Act as a Senior System Analyst và Solution Architect.

Dự án Guai-api đã được index đầy đủ trong Antigravity. Hãy phân tích kiến trúc hiện tại của hệ thống và xây dựng phần Non-Functional Requirements (NFR) theo chuẩn SRS dành cho nền tảng thương mại điện tử có khả năng phục vụ lưu lượng truy cập lớn trong các chương trình Flash Sale và khuyến mãi cao điểm.

## Mục tiêu

Xây dựng bộ yêu cầu phi chức năng có thể đo lường, kiểm thử và sử dụng làm cơ sở đánh giá hiệu năng hệ thống trước khi triển khai thực tế.

## Phạm vi phân tích

### 1. Response Time Requirements

Phân tích các API tra cứu sản phẩm như:

- GET /api/v1/products
- GET /api/v1/products/{id}
- GET /api/v1/products/search

Đặc tả:

- Average Response Time
- Maximum Response Time
- P95 và P99 Response Time
- SLA mục tiêu
- Số lượng request đồng thời hệ thống phải hỗ trợ
- Hiệu năng dưới tải cao

Yêu cầu đưa ra các giá trị cụ thể và giải thích lý do lựa chọn.

---

### 2. MySQL Performance & Indexing Strategy

Phân tích:

- Các bảng có tần suất truy vấn cao
- Các cột nên đánh Index
- Composite Index phù hợp
- Unique Index cần thiết
- Chiến lược tối ưu JOIN
- Chiến lược Pagination
- Khả năng mở rộng dữ liệu khi số lượng sản phẩm và đơn hàng tăng trưởng lớn

Đặc biệt đánh giá việc đánh Index cho:

- username
- email
- product_name
- category_id
- created_at
- order_status

Ngoài ra cần phân tích ảnh hưởng của Index tới INSERT, UPDATE và chi phí lưu trữ.

---

### 3. JWT Security & Latency Requirements

Phân tích toàn bộ luồng:

Login → Generate JWT → API Request → JWT Validation → Authorization

Đặc tả:

- Thời gian tối đa để cấp JWT
- Thời gian tối đa để xác thực JWT trên mỗi request
- Chính sách Access Token và Refresh Token
- Thời gian sống của token
- Cơ chế xử lý token hết hạn
- Cơ chế chống token giả mạo
- Cơ chế thu hồi token
- Chiến lược bảo vệ Secret Key
- Thuật toán ký JWT được khuyến nghị

Đánh giá cả hiệu năng và mức độ bảo mật của từng giải pháp.

---

## Ràng buộc

- Không sinh mã nguồn Java.

- Chỉ tập trung vào Non-Functional Requirements.

- Mỗi NFR phải có:
  - Mã định danh (NFR-ID)
  - Mô tả yêu cầu
  - Chỉ số đo lường (Metric)
  - Giá trị mục tiêu (Target Value)
  - Phương pháp kiểm thử (Validation Method)
  - Lý do nghiệp vụ (Business Justification)

- Mọi chỉ tiêu phải có khả năng đo lường thực tế.

---

## Định dạng đầu ra

1. NFR Overview

2. Performance Requirements
   - NFR-PERF-xx

3. Database Requirements
   - NFR-DB-xx

4. Security Requirements
   - NFR-SEC-xx

5. Acceptance Criteria

6. Performance Risks & Recommendations

Sử dụng văn phong chuyên nghiệp theo chuẩn tài liệu SRS của doanh nghiệp.
