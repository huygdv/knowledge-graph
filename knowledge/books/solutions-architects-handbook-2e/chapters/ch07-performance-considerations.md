---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 7
title: "Performance Considerations"
title_vi: "Hiệu năng"
part: P4 - Architecture Pillars
pages: 199-229
tags: [solution-architecture, latency, throughput, concurrency, caching, serverless, block-file-object-storage]
related: [ch03, ch06]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch7. Performance Considerations
*Hiệu năng* · trang 199–229 · 5 trụ cột kiến trúc

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Ba thước đo cốt lõi: latency, throughput, concurrency (+ caching). Lựa chọn công nghệ tối ưu theo từng tầng: compute, storage, database, network; và giám sát hiệu năng.

## Khái niệm chính
`latency`, `throughput`, `concurrency`, `caching`, `serverless`, `block/file/object storage`, `OLTP/OLAP`, `DNS routing`, `load balancer`, `auto-scaling`

## Cấu trúc chương
- Design principles for architecture performance — *Tổng hợp, chưa đối chiếu với sách*
- Technology selection for performance optimization — *Tổng hợp, chưa đối chiếu với sách*
- Managing performance monitoring — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Đo trước, tối ưu sau, theo percentile
- Mỗi lớp (compute, storage, DB, network) có lựa chọn tối ưu riêng
- Cache là đòn bẩy lớn nhất nhưng kèm bài toán invalidation

## Nội dung theo mục

### Design principles for architecture performance
*Tổng hợp, chưa đối chiếu với sách*

Hiệu năng đo bằng latency (thời gian một request), throughput (số request/đơn vị thời gian) và concurrency (số request đồng thời). Caching cắt ngắn đường đi của dữ liệu.

- Đo theo percentile (p95, p99), không chỉ trung bình
- Giảm latency: đặt gần người dùng, giảm số lần gọi mạng, xử lý bất đồng bộ
- Tăng throughput: song song hóa, batch, scale-out
- Concurrency: connection pool, non-blocking I/O, khóa tối thiểu
- Cache: TTL, invalidation, cache-aside / write-through

### Technology selection for performance optimization
*Tổng hợp, chưa đối chiếu với sách*

Chọn công nghệ theo từng lớp. Compute: VM (kiểm soát cao), container (mật độ, portable), serverless (theo sự kiện). Storage: block (đĩa gắn máy, độ trễ thấp), file (chia sẻ qua NFS/SMB), object (dung lượng lớn, rẻ, qua HTTP). Database: OLTP, NoSQL, OLAP, search. Network: DNS routing, load balancer, auto-scaling.

- Chọn loại instance theo đặc tính: compute/memory/storage-optimized, GPU
- Block cho database, file cho chia sẻ, object cho media/backup/data lake
- OLTP: giao dịch nhỏ, nhất quán; OLAP: truy vấn phân tích lớn, columnar
- NoSQL: key-value, document, wide-column, graph
- DNS routing: theo latency, địa lý, trọng số, failover

### Managing performance monitoring
*Tổng hợp, chưa đối chiếu với sách*

Giám sát hiệu năng liên tục: metric hạ tầng, APM cho ứng dụng, giám sát trải nghiệm người dùng thật (RUM) và synthetic test.

- Đặt SLO và alert theo SLO
- Distributed tracing để tìm nút cổ chai
- Load test định kỳ, nhất là trước sự kiện lớn

## Checklist áp dụng
- [ ] Xác định p95/p99 latency hiện tại cho 5 API quan trọng nhất
- [ ] Bật tracing đầu-cuối
- [ ] Rà lựa chọn storage/DB so với mẫu truy cập thực tế

## Dịch vụ cloud liên quan
- EC2 instance families, ECS/Fargate, Lambda
- EBS, EFS/FSx, S3
- RDS/Aurora, DynamoDB, Redshift, OpenSearch
- Route 53, ELB, CloudWatch, X-Ray

## Câu hỏi tự kiểm tra
1. Vì sao trung bình latency có thể đánh lừa?
2. Block, file và object storage khác nhau ra sao?

## Liên kết
- [[ch03-attributes-of-the-solution-architecture|Ch3. Các thuộc tính của kiến trúc giải pháp]] — Scalability → đào sâu ở Hiệu năng
- [[ch06-solution-architecture-design-patterns|Ch6. Các mẫu thiết kế kiến trúc]] — Cache pattern ↔ caching hiệu năng

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch06-solution-architecture-design-patterns|Ch6]] · [[../README|Mục lục sách]] · [[ch08-security-considerations|Ch8]] →
