---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 9
title: "Architectural Reliability Considerations"
title_vi: "Độ tin cậy"
part: P4 - Architecture Pillars
pages: 269-291
tags: [solution-architecture, self-healing, rto, rpo, replication, backup-restore, pilot-light]
related: [ch03, ch06]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch9. Architectural Reliability Considerations
*Độ tin cậy* · trang 269–291 · 5 trụ cột kiến trúc

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Thiết kế hệ thống tự phục hồi, phân tán, có giám sát capacity và kiểm thử khôi phục; xác định RTO/RPO, sao chép dữ liệu và 4 mức chiến lược DR từ backup-restore đến multi-site.

## Khái niệm chính
`self-healing`, `RTO`, `RPO`, `replication`, `backup & restore`, `pilot light`, `warm standby`, `multi-site`

## Cấu trúc chương
- Design principles for architectural reliability — *Tổng hợp, chưa đối chiếu với sách*
- Technology selection for architectural reliability — *Tổng hợp, chưa đối chiếu với sách*
- Improving reliability with the cloud — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Chọn mức DR theo giá trị kinh doanh, không chọn mức cao nhất cho mọi hệ thống
- RTO/RPO quyết định kiến trúc DR
- Kế hoạch DR chưa diễn tập coi như chưa có

## Nội dung theo mục

### Design principles for architectural reliability
*Tổng hợp, chưa đối chiếu với sách*

Nguyên tắc độ tin cậy: hệ thống tự phục hồi, tự động hóa, phân tán để không có SPOF, giám sát và bổ sung năng lực theo nhu cầu, và kiểm chứng khả năng khôi phục định kỳ.

- Self-healing: health check + tự thay thế
- Tự động scale thay vì đoán capacity
- Test khôi phục bằng game day / chaos

### Technology selection for architectural reliability
*Tổng hợp, chưa đối chiếu với sách*

Lựa chọn kỹ thuật cho độ tin cậy xoay quanh RTO/RPO, sao chép dữ liệu và chiến lược DR. Bốn mức DR theo chi phí và tốc độ tăng dần: backup & restore → pilot light → warm standby → multi-site (active-active).

- Sync replication: không mất dữ liệu, tăng latency; async: nhanh, có thể mất dữ liệu gần nhất
- Backup & restore: rẻ nhất, RTO tính bằng giờ
- Pilot light: lõi dữ liệu chạy sẵn, compute bật khi cần
- Warm standby: bản thu nhỏ chạy sẵn, scale lên khi chuyển
- Multi-site: chạy song song, RTO gần 0, đắt nhất
- Best practice: tự động failover, diễn tập định kỳ, backup ở vùng/tài khoản khác

### Improving reliability with the cloud
*Tổng hợp, chưa đối chiếu với sách*

Cloud giúp độ tin cậy rẻ hơn: nhiều AZ/region sẵn có, dịch vụ managed có HA tích hợp, hạ tầng tạo lại bằng code trong vài phút.

- Tái tạo môi trường bằng IaC
- Dùng dịch vụ có SLA cao
- Phân tán toàn cầu khi cần

## Checklist áp dụng
- [ ] Gán RTO/RPO cho từng hệ thống, map vào 1 trong 4 mức DR
- [ ] Lên lịch diễn tập khôi phục mỗi quý
- [ ] Kiểm tra backup có restore được thật

## Dịch vụ cloud liên quan
- AWS Backup, Elastic Disaster Recovery
- S3 Cross-Region Replication, Aurora Global Database
- Route 53 health check failover
- Fault Injection Service

## Câu hỏi tự kiểm tra
1. Pilot light và warm standby khác nhau thế nào?
2. Khi nào chấp nhận replication bất đồng bộ?

## Liên kết
- [[ch03-attributes-of-the-solution-architecture|Ch3. Các thuộc tính của kiến trúc giải pháp]] — HA, fault tolerance, DR → Độ tin cậy
- [[ch06-solution-architecture-design-patterns|Ch6. Các mẫu thiết kế kiến trúc]] — Circuit breaker, bulkhead → reliability

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch08-security-considerations|Ch8]] · [[../README|Mục lục sách]] · [[ch10-operational-excellence-considerations|Ch10]] →
