---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 10
title: "Operational Excellence Considerations"
title_vi: "Vận hành xuất sắc"
part: P4 - Architecture Pillars
pages: 291-319
tags: [solution-architecture, runbook, it-asset-management, configuration-management, monitoring, incident-response, rca]
related: [ch03, ch12]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch10. Operational Excellence Considerations
*Vận hành xuất sắc* · trang 291–319 · 5 trụ cột kiến trúc

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Vận hành tốt nhờ tự động hoá, thay đổi nhỏ và đảo ngược được, dự đoán sự cố, học từ lỗi và runbook cập nhật; công cụ quản lý tài sản/cấu hình, giám sát, xử lý cảnh báo, RCA và audit.

## Khái niệm chính
`runbook`, `IT asset management`, `configuration management`, `monitoring`, `incident response`, `RCA`, `IT operations analytics`

## Cấu trúc chương
- Designing principles for operational excellence — *Tổng hợp, chưa đối chiếu với sách*
- Selecting technologies for operational excellence — *Tổng hợp, chưa đối chiếu với sách*
- Achieving operational excellence in the public cloud — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Vận hành tốt = thay đổi nhỏ + quan sát tốt + học từ sự cố
- Mỗi alert phải hành động được
- Đo MTTR để biết vận hành có tiến bộ

## Nội dung theo mục

### Designing principles for operational excellence
*Tổng hợp, chưa đối chiếu với sách*

Nguyên tắc vận hành xuất sắc: tự động hóa việc thủ công, thay đổi nhỏ và đảo ngược được, dự đoán lỗi và chuẩn bị phản ứng, học từ sai lầm, giữ runbook luôn cập nhật.

- Operations as code
- Thay đổi nhỏ, thường xuyên → rủi ro thấp
- Post-mortem không đổ lỗi (blameless)
- Runbook cho thao tác thường; playbook cho điều tra sự cố

### Selecting technologies for operational excellence
*Tổng hợp, chưa đối chiếu với sách*

Công nghệ hỗ trợ theo ba giai đoạn. Lập kế hoạch: quản lý tài sản IT, quản lý cấu hình. Vận hành: giám sát sức khỏe hệ thống, cảnh báo và ứng phó sự cố. Cải tiến: phân tích vận hành IT (ITOA), phân tích nguyên nhân gốc (RCA), audit và báo cáo.

- CMDB / kiểm kê tài nguyên tự động
- Ba trụ observability: metrics, logs, traces
- Alert có mức độ, có owner, dẫn tới runbook
- RCA: 5 Whys, fishbone
- Theo dõi MTTD, MTTR

### Achieving operational excellence in the public cloud
*Tổng hợp, chưa đối chiếu với sách*

Trên public cloud, vận hành dựa vào dịch vụ managed, IaC và công cụ giám sát tích hợp; tập trung vào cấu hình đúng và tự động hóa phản ứng.

- Gắn tag để vận hành theo nhóm tài nguyên
- Tự động vá lỗi và cập nhật
- Dashboard và báo cáo vận hành định kỳ

## Checklist áp dụng
- [ ] Viết runbook cho 5 sự cố thường gặp nhất
- [ ] Tổ chức post-mortem blameless cho sự cố gần nhất
- [ ] Rà alert: xóa alert không ai xử lý

## Dịch vụ cloud liên quan
- CloudWatch, X-Ray
- Systems Manager (runbook, patch)
- AWS Config
- Incident Manager

## Câu hỏi tự kiểm tra
1. MTTD và MTTR là gì?
2. Runbook khác playbook ở đâu?

## Liên kết
- [[ch03-attributes-of-the-solution-architecture|Ch3. Các thuộc tính của kiến trúc giải pháp]] — Maintainability → Vận hành
- [[ch12-devops-and-solution-architecture-framework|Ch12. DevOps & khung kiến trúc]] — Automation → CI/CD, IaC

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch09-architectural-reliability-considerations|Ch9]] · [[../README|Mục lục sách]] · [[ch11-cost-considerations|Ch11]] →
