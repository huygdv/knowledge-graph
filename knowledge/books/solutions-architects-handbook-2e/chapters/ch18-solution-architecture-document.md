---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 18
title: "Solution Architecture Document"
title_vi: "Tài liệu kiến trúc giải pháp (SAD)"
part: P6 - Documentation & Soft Skills
pages: 497-517
tags: [solution-architecture, sad, architecture-views, information-application-data-integration-infrastructure-security-architecture, rfp, rfi, rfq]
related: [ch02]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch18. Solution Architecture Document
*Tài liệu kiến trúc giải pháp (SAD)* · trang 497–517 · Tài liệu & kỹ năng mềm

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Mục đích, các góc nhìn (views) và cấu trúc chuẩn của SAD — từ tổng quan, bối cảnh kinh doanh đến các lớp kiến trúc (thông tin, ứng dụng, dữ liệu, tích hợp, hạ tầng, bảo mật), triển khai và quản lý; cùng tài liệu mua sắm IT như RFP/RFI/RFQ.

## Khái niệm chính
`SAD`, `architecture views`, `information/application/data/integration/infrastructure/security architecture`, `RFP`, `RFI`, `RFQ`

## Cấu trúc chương
- Purpose of the SAD — *Tổng hợp, chưa đối chiếu với sách*
- Views of the SAD — *Tổng hợp, chưa đối chiếu với sách*
- Structure of the SAD — *Tổng hợp, chưa đối chiếu với sách*
- IT procurement documentation — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- SAD phục vụ người đọc — viết theo view của từng stakeholder
- Ghi lý do quyết định quan trọng hơn mô tả kết quả
- RFI/RFP/RFQ khác nhau ở mức độ rõ ràng của yêu cầu

## Nội dung theo mục

### Purpose of the SAD
*Tổng hợp, chưa đối chiếu với sách*

SAD (Solution Architecture Document) ghi lại kiến trúc để các bên cùng hiểu, ra quyết định và triển khai nhất quán; cũng là tài liệu tham chiếu cho vận hành và kiểm toán.

- Ngôn ngữ chung giữa business và kỹ thuật
- Ghi lại quyết định và lý do
- Tài liệu sống, cập nhật theo thay đổi

### Views of the SAD
*Tổng hợp, chưa đối chiếu với sách*

SAD trình bày nhiều góc nhìn (views) cho các đối tượng khác nhau: business, logic, process, deployment, data, security.

- Mô hình 4+1 view (Kruchten)
- C4 model: context, container, component, code
- Mỗi view trả lời câu hỏi của một nhóm stakeholder

### Structure of the SAD
*Tổng hợp, chưa đối chiếu với sách*

Cấu trúc SAD điển hình: tổng quan giải pháp, bối cảnh kinh doanh, tổng quan khái niệm, kiến trúc giải pháp (thông tin, ứng dụng, dữ liệu, tích hợp, hạ tầng, bảo mật), triển khai, quản lý, phụ lục.

- Business context: mục tiêu, phạm vi, yêu cầu, ràng buộc
- Integration architecture: giao diện, giao thức, luồng dữ liệu
- Solution management: vận hành, giám sát, hỗ trợ
- Phụ lục: NFR chi tiết, rủi ro, giả định, ADR

### IT procurement documentation
*Tổng hợp, chưa đối chiếu với sách*

Tài liệu mua sắm IT: RFI (thu thập thông tin nhà cung cấp), RFP (đề xuất giải pháp chi tiết), RFQ (báo giá cho yêu cầu đã rõ). SA tham gia viết yêu cầu và đánh giá phản hồi.

- RFI → RFP → RFQ theo mức độ rõ ràng tăng dần
- Tiêu chí đánh giá có trọng số
- SA kiểm tra tính khả thi kỹ thuật của đề xuất

## Checklist áp dụng
- [ ] Tạo template SAD của đội theo cấu trúc trên
- [ ] Dùng C4 model cho sơ đồ
- [ ] Gắn ADR vào phụ lục SAD

## Câu hỏi tự kiểm tra
1. RFP khác RFQ ở đâu?
2. Vì sao SAD cần nhiều view?

## Liên kết
- [[ch02-solution-architects-in-an-organization|Ch2. Solution Architect trong tổ chức]] — Trách nhiệm SA → tài liệu SAD

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch17-rearchitecting-legacy-systems|Ch17]] · [[../README|Mục lục sách]] · [[ch19-learning-soft-skills-to-become-a-better-solution-architect|Ch19]] →
