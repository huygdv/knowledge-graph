---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 2
title: "Solution Architects in an Organization"
title_vi: "Solution Architect trong tổ chức"
part: P1 - Foundations & Role
pages: 21-53
tags: [solution-architecture, enterprise-solution-technical-cloud-architect, specialist-architect, stakeholder, poc, agile, scrum]
related: [ch18, ch19]
status: structured   # toc-only → structured → reading → done
---

# Ch2. Solution Architects in an Organization
*Solution Architect trong tổ chức* · trang 21–53 · Nền tảng & vai trò

## Tóm tắt
Phân loại vai trò kiến trúc sư (tổng quát và chuyên sâu), trách nhiệm cụ thể của SA từ phân tích yêu cầu tới vận hành sau go-live, và cách SA hoạt động trong tổ chức agile.

## Khái niệm chính
`enterprise/solution/technical/cloud architect`, `specialist architect`, `stakeholder`, `PoC`, `agile`, `scrum`

## Cấu trúc chương
- Types of roles for a solution architect
- Understanding a solution architect's responsibilities
- Solution architects in an agile organization

## Nội dung theo mục

### Types of roles for a solution architect
Vai trò kiến trúc sư chia làm hai nhóm. Nhóm tổng quát (enterprise, solution, technical, cloud architect, evangelist) bao quát nhiều lớp. Nhóm chuyên sâu (infrastructure, network, data, ML, security, DevOps) đào sâu một lĩnh vực.

- Enterprise architect: chiến lược và chuẩn hóa toàn tổ chức
- Solution architect: một giải pháp đầu-cuối, cân bằng các bên
- Technical architect: chi tiết kỹ thuật của một stack
- Specialist: chuyên gia một miền, tư vấn cho SA

### Understanding a solution architect's responsibilities
Trách nhiệm của SA trải suốt vòng đời: hiểu yêu cầu, định nghĩa NFR, làm việc với stakeholder, xử lý ràng buộc, chọn công nghệ, làm PoC/prototype, thiết kế và đi cùng đội tới khi bàn giao, đảm bảo vận hành sau go-live.

- Phân tích yêu cầu: hỏi 'vì sao' để tìm vấn đề thật
- NFR phải đo được: ví dụ p95 latency < 300 ms, availability 99.9%
- PoC kiểm chứng giả định rủi ro nhất; prototype kiểm chứng trải nghiệm
- Không 'thiết kế rồi biến mất': SA chịu trách nhiệm tới khi hệ thống chạy ổn

### Solution architects in an agile organization
Trong tổ chức agile, kiến trúc tiến hóa dần thay vì thiết kế toàn bộ trước (big design up front). SA tham gia các nghi thức Scrum, giữ 'đường ray' kiến trúc và để đội tự quyết trong phạm vi đó.

- Agile manifesto: cá nhân & tương tác, phần mềm chạy được, hợp tác khách hàng, đáp ứng thay đổi
- Scrum: sprint planning, daily, review, retrospective
- Waterfall phù hợp khi yêu cầu cố định và chi phí thay đổi rất cao
- Agile architecture: quyết định ở 'thời điểm có trách nhiệm cuối cùng', ghi lại bằng ADR

## Ý chính cần nhớ
- SA là người cân bằng giữa các bên, không chỉ người vẽ sơ đồ
- NFR có số đo là sản phẩm quan trọng nhất của giai đoạn đầu
- Trong agile, kiến trúc là guardrail + tiến hóa liên tục

## Checklist áp dụng
- [ ] Dùng ADR (Architecture Decision Record) cho mỗi quyết định lớn
- [ ] Lập ma trận stakeholder: ai quyết, ai cần được hỏi, ai chỉ cần biết
- [ ] Mỗi PoC có tiêu chí thành công/thất bại viết trước

## Câu hỏi tự kiểm tra
1. PoC khác prototype ở điểm nào?
2. Làm sao giữ kiến trúc nhất quán khi nhiều đội tự chủ?

## Liên kết
- [[ch18-solution-architecture-document|Ch18. Tài liệu kiến trúc giải pháp (SAD)]] — Trách nhiệm SA → tài liệu SAD
- [[ch19-learning-soft-skills-to-become-a-better-solution-architect|Ch19. Kỹ năng mềm của Solution Architect]] — Vai trò SA → kỹ năng mềm

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch01-the-meaning-of-solution-architecture|Ch1]] · [[../README|Mục lục sách]] · [[ch03-attributes-of-the-solution-architecture|Ch3]] →
