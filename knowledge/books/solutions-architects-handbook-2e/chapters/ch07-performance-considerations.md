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
status: toc-only   # cập nhật thành reading / done khi đọc
---

# Ch7. Performance Considerations
*Hiệu năng* · trang 199–229 · 5 trụ cột kiến trúc

## Tóm tắt
Ba thước đo cốt lõi: latency, throughput, concurrency (+ caching). Lựa chọn công nghệ tối ưu theo từng tầng: compute, storage, database, network; và giám sát hiệu năng.

## Khái niệm chính
`latency`, `throughput`, `concurrency`, `caching`, `serverless`, `block/file/object storage`, `OLTP/OLAP`, `DNS routing`, `load balancer`, `auto-scaling`

## Cấu trúc chương
- **Design principles for architecture performance**
  - Reducing latency
  - Improving throughput
  - Handling concurrency
  - Applying caching
- **Technology selection for performance optimization**
  - Compute: server instance, containers, serverless
  - Storage: block/SAN, file/NAS, object
  - Database: OLTP, NoSQL, OLAP, search
  - Network: DNS routing, load balancer, auto-scaling
- **Managing performance monitoring**

## Liên kết
- [[ch03-attributes-of-the-solution-architecture|Ch3. Các thuộc tính của kiến trúc giải pháp]] — Scalability → đào sâu ở Hiệu năng
- [[ch06-solution-architecture-design-patterns|Ch6. Các mẫu thiết kế kiến trúc]] — Cache pattern ↔ caching hiệu năng

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch06-solution-architecture-design-patterns|Ch6]] · [[../README|Mục lục sách]] · [[ch08-security-considerations|Ch8]] →
