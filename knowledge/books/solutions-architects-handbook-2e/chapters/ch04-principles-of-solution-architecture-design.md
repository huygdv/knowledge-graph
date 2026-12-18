---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 4
title: "Principles of Solution Architecture Design"
title_vi: "Nguyên tắc thiết kế kiến trúc"
part: P2 - Attributes & Principles
pages: 77-103
tags: [solution-architecture, predictive-reactive-scaling, immutable-infrastructure, canary, loose-coupling, mvp, automation]
related: [ch06, ch12]
status: partial   # ghi chú từ sách tr. 77, phần còn lại là tổng hợp
pages_read: 77
---

# Ch4. Principles of Solution Architecture Design
*Nguyên tắc thiết kế kiến trúc* · trang 77–103 · Thuộc tính & nguyên tắc thiết kế

> **Ghi chú từ sách một phần** (tr. 77).

## Tóm tắt
Chương 3 nêu các thuộc tính mà thiết kế phải có; chương này trình bày các nguyên tắc thiết kế giúp đưa những thuộc tính đó vào giải pháp. Đây là những nguyên tắc quan trọng và phổ biến nhất; tùy độ phức tạp sản phẩm và lĩnh vực còn có thêm. Các nguyên tắc này sẽ được dùng để dựng các design pattern ở Ch6. (Mới có ảnh trang mở đầu; nội dung từng mục bên dưới vẫn là tổng hợp.)

## Khái niệm chính
`predictive/reactive scaling`, `immutable infrastructure`, `canary`, `loose coupling`, `MVP`, `automation`

## Cấu trúc chương
- Scaling workloads — *Tổng hợp, chưa đối chiếu sách*
- Building a resilient architecture — *Tổng hợp, chưa đối chiếu sách*
- Design for performance — *Tổng hợp, chưa đối chiếu sách*
- Using replaceable resources — *Tổng hợp, chưa đối chiếu sách*
- Think loose coupling — *Tổng hợp, chưa đối chiếu sách*
- Think service not server — *Tổng hợp, chưa đối chiếu sách*
- Right storage for the right requirements — *Tổng hợp, chưa đối chiếu sách*
- Think data-driven design — *Tổng hợp, chưa đối chiếu sách*
- Overcoming architectural constraints — *Tổng hợp, chưa đối chiếu sách*
- Minimum viable product approach — *Tổng hợp, chưa đối chiếu sách*
- Adding security everywhere — *Tổng hợp, chưa đối chiếu sách*
- Applying automation everywhere — *Tổng hợp, chưa đối chiếu sách*

## Ý chính cần nhớ
- Thiết kế giả định lỗi sẽ xảy ra
- Thay thế thay vì sửa (immutable)
- Ưu tiên dịch vụ managed và tự động hóa để đội tập trung vào giá trị

## Nội dung theo mục

### Scaling workloads
*Tổng hợp, chưa đối chiếu sách*

Có hai cách scale: predictive (dự đoán theo lịch/xu hướng, chuẩn bị trước) và reactive (phản ứng theo metric thực tế). Hệ thống tốt thường kết hợp cả hai.

- Predictive: sự kiện đã biết (Black Friday, đầu tháng), dựa trên dữ liệu lịch sử
- Reactive: dựa trên CPU, độ dài hàng đợi, request/s
- Reactive có độ trễ khởi động → cần headroom hoặc warm pool

### Building a resilient architecture
*Tổng hợp, chưa đối chiếu sách*

Kiến trúc bền bỉ giả định mọi thứ đều có thể hỏng: thiết kế để phát hiện, cô lập và tự hồi phục.

- Retry có backoff và jitter, timeout rõ ràng
- Multi-AZ, health check, tự thay thế
- Graceful degradation: tắt tính năng phụ, giữ tính năng chính
- Chaos engineering để kiểm chứng

### Design for performance
*Tổng hợp, chưa đối chiếu sách*

Thiết kế cho hiệu năng ngay từ đầu: chọn đúng loại compute/storage/database, cache, đặt dữ liệu gần người dùng, và đo liên tục.

- Xác định mục tiêu latency/throughput trước khi tối ưu
- Cache ở nhiều lớp: CDN, ứng dụng, database
- Load test trước khi go-live

### Using replaceable resources
*Tổng hợp, chưa đối chiếu sách*

Tài nguyên thay thế được: không sửa máy đang chạy mà thay bằng bản mới. Immutable infrastructure: mỗi thay đổi tạo image mới. Canary: đưa bản mới cho một phần nhỏ traffic trước.

- Tránh configuration drift giữa các máy
- Rollback = quay lại image cũ
- Canary + metric tự động để quyết định mở rộng hay hủy

### Think loose coupling
*Tổng hợp, chưa đối chiếu sách*

Loose coupling: các thành phần tương tác qua interface ổn định và giao tiếp bất đồng bộ khi có thể, để một phần hỏng hoặc chậm không kéo cả hệ thống.

- Hàng đợi/message bus giữa các dịch vụ
- Service discovery thay vì địa chỉ cứng
- Mỗi dịch vụ sở hữu dữ liệu riêng

### Think service not server
*Tổng hợp, chưa đối chiếu sách*

'Service not server': ưu tiên dịch vụ managed (database, queue, serverless) thay vì tự dựng trên máy ảo, để giảm gánh vận hành và tập trung vào giá trị kinh doanh.

- Managed database thay vì tự cài trên VM
- Serverless cho tải không đều
- Đánh đổi: ít kiểm soát hơn, có nguy cơ lock-in

### Right storage for the right requirements
*Tổng hợp, chưa đối chiếu sách*

Chọn storage theo đặc tính dữ liệu: cấu trúc, tần suất truy cập, độ trễ, độ bền, chi phí. Không có một kho phù hợp mọi nhu cầu (polyglot persistence).

- Giao dịch → relational; truy cập theo key → NoSQL; tìm kiếm → search engine
- Dữ liệu ít truy cập → lớp lưu trữ rẻ (archive)
- Xét cả vòng đời dữ liệu: tạo → nóng → lạnh → xóa

### Think data-driven design
*Tổng hợp, chưa đối chiếu sách*

Data-driven design: quyết định kiến trúc và vận hành dựa trên số liệu (metric, log, hành vi người dùng), không dựa trên cảm tính.

- Thu thập telemetry từ đầu
- Đo trước – tối ưu sau
- A/B test cho quyết định sản phẩm

### Overcoming architectural constraints
*Tổng hợp, chưa đối chiếu sách*

Ràng buộc (ngân sách, thời gian, công nghệ cũ, kỹ năng đội, pháp lý) là thực tế. SA tìm cách thiết kế trong ràng buộc, ưu tiên theo giá trị, và đàm phán phạm vi.

- Phân loại ràng buộc: cứng (pháp lý) vs mềm (sở thích)
- Ưu tiên bằng MoSCoW
- Ghi rõ rủi ro chấp nhận

### Minimum viable product approach
*Tổng hợp, chưa đối chiếu sách*

MVP: bản nhỏ nhất đủ để kiểm chứng giả định với người dùng thật, rồi cải tiến theo phản hồi. Kiến trúc MVP phải đủ đơn giản nhưng không chặn đường mở rộng.

- Ưu tiên tính năng kiểm chứng giả định rủi ro nhất
- Tránh over-engineering
- Giữ 'cửa thoát' cho scale về sau

### Adding security everywhere
*Tổng hợp, chưa đối chiếu sách*

Bảo mật ở mọi nơi: mỗi lớp, mỗi thành phần đều có kiểm soát riêng (defense in depth), không dựa vào một vòng ngoài duy nhất.

- Least privilege cho người và dịch vụ
- Mã hóa mặc định
- Quét bảo mật trong pipeline

### Applying automation everywhere
*Tổng hợp, chưa đối chiếu sách*

Tự động hóa mọi nơi: build, test, deploy, hạ tầng, giám sát, phản ứng sự cố. Giảm lỗi người và tăng tốc độ thay đổi.

- Infrastructure as Code
- CI/CD
- Tự động scale và tự phục hồi
- Alert dẫn tới runbook hoặc hành động tự động

## Checklist áp dụng
- [ ] Rà kiến trúc hiện tại theo 12 nguyên tắc, chấm điểm từng nguyên tắc
- [ ] Xác định 1 chỗ coupling chặt có thể tách bằng queue
- [ ] Thiết lập canary release cho dịch vụ quan trọng nhất

## Dịch vụ cloud liên quan
- Auto Scaling (predictive + dynamic)
- SQS/SNS, EventBridge
- CloudFormation/Terraform
- CodeDeploy canary

## Câu hỏi tự kiểm tra
1. Vì sao immutable infrastructure giúp rollback an toàn hơn?
2. Khi nào nên chọn predictive scaling?

## Liên kết
- [[ch06-solution-architecture-design-patterns|Ch6. Các mẫu thiết kế kiến trúc]] — Nguyên tắc → hiện thực bằng pattern
- [[ch12-devops-and-solution-architecture-framework|Ch12. DevOps & khung kiến trúc]] — Immutable infra, canary → chiến lược deploy

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch03-attributes-of-the-solution-architecture|Ch3]] · [[../README|Mục lục sách]] · [[ch05-cloud-migration-and-hybrid-cloud-architecture-design|Ch5]] →
