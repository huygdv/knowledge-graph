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
status: toc-only   # cập nhật thành reading / done khi đọc
---

# Ch6. Solution Architecture Design Patterns
*Các mẫu thiết kế kiến trúc* · trang 145–199 · Cloud & mẫu kiến trúc

## Tóm tắt
Danh mục pattern có ví dụ: n-tier, multi-tenant SaaS, stateless/stateful, SOA (SOAP/REST), serverless, microservice, queue, event-driven, cache, circuit breaker, bulkhead, floating IP, container, HA database — và các anti-pattern cần tránh.

## Khái niệm chính
`n-tier`, `SaaS multi-tenant`, `SOA`, `microservices`, `event-driven`, `pub/sub`, `cache`, `circuit breaker`, `bulkhead`, `container`, `anti-patterns`

## Cấu trúc chương
- **Building an n-tier layered architecture**
  - Web layer
  - Application layer
  - Database layer
- **Creating a multi-tenant SaaS-based architecture**
- **Building stateless and stateful architecture designs**
- **Understanding service-oriented architecture**
  - SOAP
  - RESTful
  - SOA-based e-commerce example
- **Building a serverless architecture**
- **Creating a microservice architecture**
  - Real-time voting app reference
- **Building a queue-based architecture**
  - Queuing chain pattern
  - Job observer pattern
- **Creating an event-driven architecture**
  - Publisher/subscriber
  - Event stream
- **Building a cache-based architecture**
  - Cache distribution (3-tier)
  - Rename distribution
  - Cache proxy
  - Rewrite proxy
  - App caching
  - Memcached vs Redis
- **Circuit breaker pattern**
- **Bulkheads pattern**
- **Floating IP pattern**
- **Deploying an application with a container**
  - Benefits
  - Deployment
  - Container-based architecture
- **Database handling in application architecture**
  - High-availability database pattern
- **Avoiding anti-patterns in solution architecture**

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
