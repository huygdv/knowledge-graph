---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 3
title: "Attributes of the Solution Architecture"
title_vi: "Các thuộc tính của kiến trúc giải pháp"
part: P2 - Attributes & Principles
pages: 53-77
tags: [solution-architecture, scalability, elasticity, ha, fault-tolerance, dr, portability]
related: [ch07, ch08, ch09, ch10, ch11]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu sách
---

# Ch3. Attributes of the Solution Architecture
*Các thuộc tính của kiến trúc giải pháp* · trang 53–77 · Thuộc tính & nguyên tắc thiết kế

> **Tổng hợp theo mục lục**.

## Tóm tắt
Các thuộc tính chất lượng (quality attributes) mà một kiến trúc tốt phải cân bằng: mở rộng, sẵn sàng, chịu lỗi, DR, mở rộng tính năng, khả dụng, khả chuyển, vận hành, bảo mật và chi phí.

## Khái niệm chính
`scalability`, `elasticity`, `HA`, `fault tolerance`, `DR`, `portability`, `maintainability`, `security`, `cost`

## Cấu trúc chương
- Scalability and elasticity — *Tổng hợp, chưa đối chiếu sách*
- High availability and resiliency — *Tổng hợp, chưa đối chiếu sách*
- Fault tolerance and redundancy — *Tổng hợp, chưa đối chiếu sách*
- Disaster recovery and business continuity — *Tổng hợp, chưa đối chiếu sách*
- Extensibility and reusability — *Tổng hợp, chưa đối chiếu sách*
- Usability and accessibility — *Tổng hợp, chưa đối chiếu sách*
- Portability and interoperability — *Tổng hợp, chưa đối chiếu sách*
- Operational excellence and maintainability — *Tổng hợp, chưa đối chiếu sách*
- Security and compliance — *Tổng hợp, chưa đối chiếu sách*
- Cost optimization and budget — *Tổng hợp, chưa đối chiếu sách*

## Ý chính cần nhớ
- Các thuộc tính chất lượng luôn đánh đổi lẫn nhau — không tối đa tất cả
- HA ≠ fault tolerance ≠ DR: ba mức bảo vệ khác nhau
- RTO/RPO là ngôn ngữ chung với business khi bàn về DR

## Nội dung theo mục

### Scalability and elasticity
*Tổng hợp, chưa đối chiếu sách*

Scalability là khả năng tăng năng lực xử lý khi tải tăng; elasticity là tự co giãn theo tải thực tế. Scale-up (máy mạnh hơn) có trần; scale-out (thêm máy) cần hệ thống stateless và phân phối tải.

- Capacity dilemma: dự phòng thừa thì lãng phí, thiếu thì sập lúc cao điểm
- Static content: đẩy ra CDN và object storage
- Server fleet: auto-scaling group sau load balancer
- Database: read replica, cache, sharding/partitioning

### High availability and resiliency
*Tổng hợp, chưa đối chiếu sách*

High availability là tỷ lệ thời gian hệ thống phục vụ được (ví dụ 99.9% ≈ 8,76 giờ ngừng/năm). Resiliency là khả năng hồi phục sau sự cố. Đạt được bằng cách loại bỏ điểm lỗi đơn và triển khai qua nhiều AZ.

- 99.9% ≈ 43 phút/tháng; 99.99% ≈ 4,3 phút/tháng
- Multi-AZ là mức cơ bản cho production
- Health check + tự thay thế instance lỗi

### Fault tolerance and redundancy
*Tổng hợp, chưa đối chiếu sách*

Fault tolerance là tiếp tục chạy đúng khi một thành phần hỏng, nhờ redundancy (dư thừa). Khác HA ở chỗ người dùng gần như không nhận ra sự cố.

- Redundancy ở mọi lớp: compute, storage, network, nguồn điện
- Active-active cho fault tolerance; active-passive rẻ hơn nhưng có thời gian chuyển
- Chi phí tăng mạnh theo mức chịu lỗi

### Disaster recovery and business continuity
*Tổng hợp, chưa đối chiếu sách*

Disaster recovery là khôi phục sau thảm họa lớn (mất cả vùng, hỏng dữ liệu). Business continuity rộng hơn: giữ hoạt động kinh doanh, kể cả quy trình và con người. Hai chỉ số: RTO và RPO.

- RTO: thời gian tối đa được phép ngừng
- RPO: lượng dữ liệu tối đa được phép mất (tính theo thời gian)
- DR phải được diễn tập định kỳ, không chỉ trên giấy

### Extensibility and reusability
*Tổng hợp, chưa đối chiếu sách*

Extensibility là dễ thêm tính năng mà không phá vỡ cái cũ; reusability là dùng lại thành phần ở nhiều nơi. Đạt được bằng module hóa, API rõ ràng, loose coupling.

- Thiết kế theo interface/contract
- Plugin, event, configuration thay vì sửa lõi
- Thư viện/dịch vụ dùng chung cần owner và versioning

### Usability and accessibility
*Tổng hợp, chưa đối chiếu sách*

Usability là dễ dùng, accessibility là dùng được cho mọi người kể cả người khuyết tật. Cả hai ảnh hưởng trực tiếp tới tỷ lệ chấp nhận sản phẩm.

- Tuân thủ WCAG cho ứng dụng web
- Hiệu năng cảm nhận (thời gian phản hồi) là một phần usability
- Hỗ trợ đa ngôn ngữ, đa thiết bị

### Portability and interoperability
*Tổng hợp, chưa đối chiếu sách*

Portability là chạy được trên nhiều môi trường; interoperability là trao đổi được với hệ thống khác. Container, chuẩn mở và API chuẩn giúp giảm vendor lock-in.

- Container + Kubernetes tăng portability
- Chuẩn dữ liệu/giao thức mở: REST, JSON, OpenAPI, SQL
- Đánh đổi: dùng dịch vụ managed độc quyền nhanh hơn nhưng khó chuyển

### Operational excellence and maintainability
*Tổng hợp, chưa đối chiếu sách*

Operational excellence là vận hành, giám sát và cải tiến hệ thống hiệu quả; maintainability là dễ sửa, dễ hiểu, dễ nâng cấp.

- Infrastructure as Code, CI/CD, runbook
- Logging, metrics, tracing đầy đủ
- Code sạch, tài liệu, giảm nợ kỹ thuật

### Security and compliance
*Tổng hợp, chưa đối chiếu sách*

Bảo mật phải có ở mọi lớp: định danh và phân quyền, web, mạng, hạ tầng, dữ liệu. Compliance là đáp ứng chuẩn pháp lý/ngành (PCI DSS, HIPAA, GDPR, ISO 27001).

- Authentication: bạn là ai; Authorization: bạn được làm gì
- Least privilege mặc định
- Mã hóa dữ liệu khi lưu và khi truyền
- Audit log cho mọi thao tác nhạy cảm

### Cost optimization and budget
*Tổng hợp, chưa đối chiếu sách*

Chi phí là một thuộc tính kiến trúc ngang hàng các thuộc tính khác. Mọi quyết định (HA, hiệu năng, DR) đều có giá; SA phải cân bằng với ngân sách.

- Ước lượng chi phí cho từng phương án
- Gắn tag tài nguyên để theo dõi
- Chọn mức HA/DR theo giá trị kinh doanh thật

## Checklist áp dụng
- [ ] Lập bảng quality attribute: mục tiêu có số đo + cách kiểm chứng
- [ ] Xác định RTO/RPO cho từng hệ thống theo mức độ quan trọng
- [ ] Rà điểm lỗi đơn (SPOF) trong kiến trúc hiện tại

## Dịch vụ cloud liên quan
- Auto Scaling, Elastic Load Balancing
- CloudFront (CDN), S3
- RDS Multi-AZ, Aurora replicas
- AWS Backup

## Câu hỏi tự kiểm tra
1. 99.95% availability tương ứng bao nhiêu phút ngừng mỗi tháng?
2. Vì sao scale-out đòi hỏi ứng dụng stateless?

## Liên kết
- [[ch07-performance-considerations|Ch7. Hiệu năng]] — Scalability → đào sâu ở Hiệu năng
- [[ch08-security-considerations|Ch8. Bảo mật]] — Security & compliance → Bảo mật
- [[ch09-architectural-reliability-considerations|Ch9. Độ tin cậy]] — HA, fault tolerance, DR → Độ tin cậy
- [[ch10-operational-excellence-considerations|Ch10. Vận hành xuất sắc]] — Maintainability → Vận hành
- [[ch11-cost-considerations|Ch11. Chi phí]] — Cost & budget → Chi phí

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch02-solution-architects-in-an-organization|Ch2]] · [[../README|Mục lục sách]] · [[ch04-principles-of-solution-architecture-design|Ch4]] →
