---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 6
title: "Solution Architecture Design Patterns"
title_vi: "Các mẫu thiết kế kiến trúc"
part: P3 - Cloud & Patterns
pages: 145-199
tags: [solution-architecture, n-tier, saas-multi-tenant, soa, microservices, event-driven, pub-sub]
related: [ch04, ch07, ch09]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch6. Solution Architecture Design Patterns
*Các mẫu thiết kế kiến trúc* · trang 145–199 · Cloud & mẫu kiến trúc

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Danh mục pattern có ví dụ: n-tier, multi-tenant SaaS, stateless/stateful, SOA (SOAP/REST), serverless, microservice, queue, event-driven, cache, circuit breaker, bulkhead, floating IP, container, HA database — và các anti-pattern cần tránh.

## Khái niệm chính
`n-tier`, `SaaS multi-tenant`, `SOA`, `microservices`, `event-driven`, `pub/sub`, `cache`, `circuit breaker`, `bulkhead`, `container`, `anti-patterns`

## Cấu trúc chương
- Building an n-tier layered architecture — *Tổng hợp, chưa đối chiếu với sách*
- Creating a multi-tenant SaaS-based architecture — *Tổng hợp, chưa đối chiếu với sách*
- Building stateless and stateful architecture designs — *Tổng hợp, chưa đối chiếu với sách*
- Understanding service-oriented architecture — *Tổng hợp, chưa đối chiếu với sách*
- Building a serverless architecture — *Tổng hợp, chưa đối chiếu với sách*
- Creating a microservice architecture — *Tổng hợp, chưa đối chiếu với sách*
- Building a queue-based architecture — *Tổng hợp, chưa đối chiếu với sách*
- Creating an event-driven architecture — *Tổng hợp, chưa đối chiếu với sách*
- Building a cache-based architecture — *Tổng hợp, chưa đối chiếu với sách*
- Circuit breaker pattern — *Tổng hợp, chưa đối chiếu với sách*
- Bulkheads pattern — *Tổng hợp, chưa đối chiếu với sách*
- Floating IP pattern — *Tổng hợp, chưa đối chiếu với sách*
- Deploying an application with a container — *Tổng hợp, chưa đối chiếu với sách*
- Database handling in application architecture — *Tổng hợp, chưa đối chiếu với sách*
- Avoiding anti-patterns in solution architecture — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Không có pattern tốt nhất, chỉ có pattern phù hợp ngữ cảnh
- Hàng đợi và sự kiện là công cụ chính để loose coupling
- Circuit breaker + bulkhead + timeout là bộ ba chống lỗi dây chuyền

## Nội dung theo mục

### Building an n-tier layered architecture
*Tổng hợp, chưa đối chiếu với sách*

N-tier tách ứng dụng thành các tầng: web (trình bày), application (nghiệp vụ), database (dữ liệu). Mỗi tầng scale và bảo mật độc lập.

- Web tier ở public subnet sau load balancer
- App và DB tier ở private subnet
- Đơn giản, phổ biến, nhưng dễ thành monolith lớn

### Creating a multi-tenant SaaS-based architecture
*Tổng hợp, chưa đối chiếu với sách*

Multi-tenant SaaS phục vụ nhiều khách hàng trên cùng hạ tầng. Ba mô hình cách ly: silo (mỗi tenant riêng tài nguyên), pool (dùng chung), bridge (lai).

- Silo: cách ly cao, chi phí cao
- Pool: hiệu quả chi phí, cần kiểm soát truy cập theo tenant ID chặt
- Chống 'noisy neighbor' bằng throttling/quota
- Đo chi phí theo tenant

### Building stateless and stateful architecture designs
*Tổng hợp, chưa đối chiếu với sách*

Stateless: server không giữ trạng thái phiên, mọi request tự chứa thông tin → dễ scale-out. Stateful: giữ trạng thái trên server → khó scale và chịu lỗi.

- Đưa session ra cache (Redis) hoặc database
- Dùng token (JWT) thay session phía server
- Sticky session chỉ là giải pháp tạm

### Understanding service-oriented architecture
*Tổng hợp, chưa đối chiếu với sách*

SOA chia hệ thống thành các dịch vụ giao tiếp qua mạng bằng contract. SOAP dùng XML và WSDL, chặt chẽ; REST dùng HTTP và JSON, nhẹ và phổ biến.

- SOAP: hợp đồng chặt, WS-Security, phù hợp hệ thống doanh nghiệp cũ
- REST: tài nguyên + động từ HTTP, stateless
- Ví dụ e-commerce: dịch vụ catalog, giỏ hàng, thanh toán, đơn hàng tách riêng

### Building a serverless architecture
*Tổng hợp, chưa đối chiếu với sách*

Serverless: chạy code theo sự kiện, không quản lý máy chủ, trả theo lần chạy. Phù hợp tải không đều, xử lý sự kiện, API nhẹ.

- Function + API Gateway + managed DB
- Lưu ý cold start, giới hạn thời gian chạy
- Chi phí rẻ ở tải thấp, có thể đắt ở tải cao liên tục

### Creating a microservice architecture
*Tổng hợp, chưa đối chiếu với sách*

Microservices: dịch vụ nhỏ, độc lập triển khai, mỗi dịch vụ sở hữu dữ liệu và một năng lực nghiệp vụ. Tăng tốc đội lớn nhưng tăng độ phức tạp phân tán.

- Ranh giới theo bounded context (DDD)
- Database per service
- Cần observability, service discovery, API gateway
- Ví dụ: ứng dụng bình chọn thời gian thực tách thu phiếu, đếm, hiển thị

### Building a queue-based architecture
*Tổng hợp, chưa đối chiếu với sách*

Kiến trúc dựa trên hàng đợi tách bên gửi và bên xử lý, làm phẳng đỉnh tải. Queuing chain: các bước xử lý nối nhau qua hàng đợi. Job observer: theo dõi độ dài hàng đợi để scale worker.

- Bảo đảm xử lý idempotent (message có thể đến hơn một lần)
- Dead-letter queue cho message lỗi
- Scale worker theo độ dài hàng đợi

### Creating an event-driven architecture
*Tổng hợp, chưa đối chiếu với sách*

Event-driven: thành phần phát sự kiện, thành phần khác phản ứng. Pub/sub: một sự kiện tới nhiều subscriber. Event stream: luồng sự kiện có thứ tự, lưu lại, đọc lại được.

- Pub/sub: SNS, EventBridge
- Event stream: Kafka, Kinesis
- Eventual consistency là đánh đổi
- Event sourcing: trạng thái = chuỗi sự kiện

### Building a cache-based architecture
*Tổng hợp, chưa đối chiếu với sách*

Cache giảm độ trễ và tải cho backend. Có các mẫu: phân phối cache theo tầng (CDN cho tĩnh, cache ứng dụng cho động), rename distribution (đổi tên file khi cập nhật để vượt cache), cache proxy, rewrite proxy, app caching.

- Rename distribution: đổi tên/phiên bản file tĩnh thay vì chờ cache hết hạn
- Cache proxy: tầng cache đứng trước web server
- Rewrite proxy: viết lại URL để trỏ tới nội dung cache
- Memcached: đơn giản, đa luồng, chỉ key–value; Redis: nhiều cấu trúc dữ liệu, persistence, replication

### Circuit breaker pattern
*Tổng hợp, chưa đối chiếu với sách*

Circuit breaker ngăn gọi liên tục vào dịch vụ đang lỗi: sau ngưỡng lỗi thì 'ngắt', trả lỗi nhanh, thử lại sau một khoảng.

- Ba trạng thái: closed → open → half-open
- Kết hợp timeout, fallback
- Tránh lỗi dây chuyền

### Bulkheads pattern
*Tổng hợp, chưa đối chiếu với sách*

Bulkhead chia tài nguyên thành các khoang riêng (pool kết nối, thread, instance) để sự cố một phần không làm cạn tài nguyên toàn hệ thống.

- Pool riêng cho từng dependency
- Cell-based architecture là bulkhead ở mức hạ tầng
- Giới hạn blast radius

### Floating IP pattern
*Tổng hợp, chưa đối chiếu với sách*

Floating IP: địa chỉ IP có thể chuyển nhanh sang máy dự phòng khi máy chính lỗi, giữ nguyên địa chỉ phía client.

- Ví dụ: Elastic IP chuyển sang instance khác
- Phù hợp active-passive
- Load balancer + DNS thường thay thế mẫu này trên cloud

### Deploying an application with a container
*Tổng hợp, chưa đối chiếu với sách*

Container đóng gói ứng dụng cùng phụ thuộc, chạy nhất quán ở mọi môi trường. Orchestrator (Kubernetes, ECS) lo lập lịch, scale, tự phục hồi.

- Lợi ích: nhẹ, khởi động nhanh, mật độ cao, portable
- Image bất biến, quản lý trong registry
- Cần quản lý mạng, secret, logging cho container

### Database handling in application architecture
*Tổng hợp, chưa đối chiếu với sách*

Database là điểm khó scale và dễ thành SPOF. Mẫu HA database: primary + standby đồng bộ ở AZ khác, read replica cho đọc, failover tự động.

- Tách đọc/ghi
- Connection pooling
- Backup tự động + point-in-time recovery

### Avoiding anti-patterns in solution architecture
*Tổng hợp, chưa đối chiếu với sách*

Anti-pattern phổ biến: một điểm lỗi đơn, scale thủ công, coupling chặt, phụ thuộc cấu hình thủ công, bảo mật chỉ ở vòng ngoài, thiếu giám sát.

- 'Big ball of mud' / distributed monolith
- Chia sẻ database giữa các microservice
- Retry không giới hạn gây retry storm

## Checklist áp dụng
- [ ] Rà hệ thống tìm anti-pattern: shared DB, SPOF, retry vô hạn
- [ ] Chọn 1 luồng đồng bộ có thể chuyển sang queue
- [ ] Chuẩn hóa chiến lược cache và invalidation

## Dịch vụ cloud liên quan
- ALB/NLB, ECS/EKS, Lambda, API Gateway
- SQS, SNS, EventBridge, Kinesis/MSK
- ElastiCache (Redis/Memcached), CloudFront
- RDS Multi-AZ, Aurora

## Câu hỏi tự kiểm tra
1. Vì sao các microservice không nên dùng chung database?
2. Ba trạng thái của circuit breaker là gì?
3. Khi nào chọn Redis thay vì Memcached?

## Liên kết
- [[ch04-principles-of-solution-architecture-design|Ch4. Nguyên tắc thiết kế kiến trúc]] — Nguyên tắc → hiện thực bằng pattern
- [[ch07-performance-considerations|Ch7. Hiệu năng]] — Cache pattern ↔ caching hiệu năng
- [[ch09-architectural-reliability-considerations|Ch9. Độ tin cậy]] — Circuit breaker, bulkhead → reliability

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch05-cloud-migration-and-hybrid-cloud-architecture-design|Ch5]] · [[../README|Mục lục sách]] · [[ch07-performance-considerations|Ch7]] →
