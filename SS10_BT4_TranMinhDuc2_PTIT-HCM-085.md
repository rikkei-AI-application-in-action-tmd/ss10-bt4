# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR (Dạng Tối ưu)

## 1. Nội dung Prompt

```text
[Vai trò] 
Act as a Technical Architect and System Analyst.

[Mục tiêu] 
Sinh ra phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) cho hệ thống Guai-api thuộc dự án Shop AI. Hệ thống cần chuẩn bị hạ tầng chịu tải cho các sự kiện traffic lớn (Flash Sale).

[Ràng buộc] 
Bạn phải phân tích và đưa ra chỉ tiêu kỹ thuật (Metrics/SLAs) rõ ràng bằng số liệu cụ thể, đồng thời đề xuất giải pháp cho 3 khía cạnh sau:
1. Thời gian phản hồi (Response Time) tối đa cho các endpoint tra cứu sản phẩm.
2. Hiệu suất cơ sở dữ liệu MySQL (bắt buộc đề xuất chiến lược Indexing).
3. Độ trễ (Latency) và an toàn bảo mật của luồng cấp phát/xác thực token JWT.

[Định dạng] 
Xuất kết quả dưới dạng Bảng Markdown (Markdown Table) với các cột: 
| NFR ID | Category | Yêu cầu (Requirement Description) | Chỉ tiêu đo lường (Metrics/SLAs) | Giải pháp Kỹ thuật đề xuất |
```

## 2. Bảng tài liệu NFR do AI sinh ra

```markdown
### Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements)

| NFR ID | Category | Yêu cầu (Requirement Description) | Chỉ tiêu đo lường (Metrics/SLAs) | Giải pháp Kỹ thuật đề xuất |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-01** | **Performance (Response Time)** | Hệ thống phải đảm bảo thời gian phản hồi cực nhanh cho các API tra cứu, tìm kiếm và lọc sản phẩm (Search/Filter) ngay cả trong thời gian cao điểm (Flash Sale). | - 95th Percentile (p95) Response Time **< 200ms**.<br>- Maximum Response Time **< 500ms** dưới tải 5000 requests/s. | - Áp dụng Cache Layer (Redis) để lưu trữ kết quả tìm kiếm phổ biến và thông tin sản phẩm.<br>- Tránh Query trực tiếp vào DB cho các truy vấn Read-heavy.<br>- Sử dụng Elasticsearch nếu bộ lọc phức tạp. |
| **NFR-02** | **Database Efficiency (MySQL)** | Hệ thống CSDL MySQL phải xử lý truy vấn đọc (Read) hiệu quả, không xảy ra hiện tượng full-table scan gây nghẽn cổ chai (bottleneck) khi có hàng triệu bản ghi sản phẩm. | - Query Execution Time trên bảng Product **< 50ms**.<br>- CPU Utilization của Database Server **< 70%** trong đỉnh tải. | - **Chiến lược Indexing:** Tạo *B-Tree Index* trên các cột thường xuyên được query như `category_id`, `status`. Tạo *Composite Index* trên `(category_id, price)` để tối ưu các bộ lọc khoảng giá.<br>- Thiết lập Read Replicas để phân tải (Read/Write Splitting). |
| **NFR-03** | **Security & Latency (JWT)** | Luồng xác thực JWT tại API Gateway hoặc Security Filter phải diễn ra gần như tức thời để không làm chậm toàn bộ request, đồng thời đảm bảo an toàn tuyệt đối chống đánh cắp Token. | - Latency cho quá trình parse và validate JWT **< 10ms** trên mỗi request.<br>- Token được ký bằng thuật toán bảo mật cao. | - Sử dụng thuật toán bất đối xứng `RS256` (RSA) thay vì HS256 để tăng tính bảo mật phân tán.<br>- Cache Public Key trên RAM của các service để giảm độ trễ decode.<br>- Thiết lập thời gian sống của Access Token ngắn (vd: 15 phút) kết hợp Refresh Token. |
```
