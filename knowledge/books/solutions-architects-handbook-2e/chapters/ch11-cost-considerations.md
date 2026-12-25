---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 11
title: "Cost Considerations"
title_vi: "Chi phí"
part: P4 - Architecture Pillars
pages: 319-341
tags: [solution-architecture, tco, budget-forecast, service-catalog, cost-tagging, governance, finops]
related: [ch03]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch11. Cost Considerations
*Chi phí* · trang 319–341 · 5 trụ cột kiến trúc

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Tối ưu chi phí mà không hy sinh tốc độ kinh doanh: TCO, ngân sách & dự báo, service catalog, theo dõi chi tiêu; giảm độ phức tạp, tăng hiệu suất IT, chuẩn hoá & governance (cost tagging) và cost optimization trên cloud.

## Khái niệm chính
`TCO`, `budget & forecast`, `service catalog`, `cost tagging`, `governance`, `FinOps`

## Cấu trúc chương
- Design principles for cost optimization — *Tổng hợp, chưa đối chiếu với sách*
- Techniques for cost optimization — *Tổng hợp, chưa đối chiếu với sách*
- Cost optimization in the public cloud — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Chi phí là quyết định kiến trúc, không chỉ việc của tài chính
- Không đo được thì không tối ưu được — tag là nền tảng
- Tối ưu chi phí là liên tục

## Nội dung theo mục

### Design principles for cost optimization
*Tổng hợp, chưa đối chiếu với sách*

Nguyên tắc tối ưu chi phí: tính tổng chi phí sở hữu (TCO), lập ngân sách và dự báo, quản lý nhu cầu qua danh mục dịch vụ, theo dõi chi tiêu, và tối ưu liên tục.

- TCO gồm cả chi phí ẩn: nhân sự vận hành, license, điện, nâng cấp
- Dự báo theo xu hướng sử dụng
- Service catalog: các cấu hình chuẩn đã duyệt
- Showback/chargeback theo đội

### Techniques for cost optimization
*Tổng hợp, chưa đối chiếu với sách*

Kỹ thuật tối ưu: giảm độ phức tạp kiến trúc, tăng hiệu suất sử dụng IT, chuẩn hóa và governance (gắn tag chi phí), giám sát và báo cáo chi phí.

- Right-sizing theo số liệu sử dụng thật
- Tắt môi trường dev/test ngoài giờ
- Bắt buộc tag (dự án, môi trường, owner)
- Cảnh báo vượt ngân sách

### Cost optimization in the public cloud
*Tổng hợp, chưa đối chiếu với sách*

Trên public cloud: chọn mô hình giá phù hợp (on-demand, cam kết dài hạn, spot), dùng serverless/managed, chọn lớp lưu trữ theo tần suất truy cập, và áp dụng FinOps.

- Reserved/Savings Plans cho tải ổn định (giảm đáng kể so với on-demand)
- Spot cho tải chịu gián đoạn
- Lifecycle policy chuyển dữ liệu sang lớp rẻ
- Chú ý chi phí truyền dữ liệu ra ngoài

## Checklist áp dụng
- [ ] Bật chính sách tag bắt buộc
- [ ] Rà 10 tài nguyên tốn nhất, right-size
- [ ] Đặt budget alert cho từng dự án

## Dịch vụ cloud liên quan
- Cost Explorer, Budgets, Cost & Usage Report
- Compute Optimizer, Trusted Advisor
- Savings Plans, Spot
- S3 Intelligent-Tiering

## Câu hỏi tự kiểm tra
1. TCO gồm những thành phần nào ngoài giá hạ tầng?
2. Khi nào dùng spot instance?

## Liên kết
- [[ch03-attributes-of-the-solution-architecture|Ch3. Các thuộc tính của kiến trúc giải pháp]] — Cost & budget → Chi phí

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch10-operational-excellence-considerations|Ch10]] · [[../README|Mục lục sách]] · [[ch12-devops-and-solution-architecture-framework|Ch12]] →
