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
status: read   # đã đọc, chỉ giữ tóm lược ngắn
---

# Ch2. Solution Architects in an Organization
> **Nguồn:** *Solutions Architect's Handbook*, 2nd ed., Saurabh Shrivastava và Neelanjali Srivastav, Packt, 2022, ISBN 9781801816618. Chương 2, trang 21–53.
> Tóm lược ngắn do người đọc tự viết và tự sắp xếp theo câu hỏi. Không thay cho sách.

**Khái niệm:** `enterprise/solution/technical/cloud architect`, `specialist architect`, `stakeholder`, `PoC`, `agile`, `scrum`

## Làm agile thì còn cần kiến trúc không?
Cần, nhưng quyết dần.
- Chốt sớm điều khó đảo ngược, hoãn phần còn lại tới khi biết thêm.
- Trong Scrum, product owner sắp thứ tự ưu tiên còn đội phát triển tự chọn lượng việc cho sprint. Scrum Master giúp quy trình trôi chảy, không chia việc.
- Kiến trúc sư có ích nhất ở hai đầu: lúc làm rõ yêu cầu và lúc xem kết quả.
- Thiết kế hợp với agile là thiết kế đổi ý rẻ: ranh giới rõ, test tự động, triển khai được từng phần.

## Kiến trúc sư làm gì mà không ai khác làm?
- Dịch hai chiều: mong muốn của người trả tiền thành việc kỹ thuật, giới hạn kỹ thuật thành hệ quả mà ai cũng hiểu.
- Giữ những thứ dễ vô chủ: NFR, điểm nối giữa các hệ thống, rủi ro, lý do của từng lựa chọn.
- Ở lại sau ngày ra mắt, vì số liệu chạy thật mới cho biết thiết kế đúng tới đâu.

## Dự án của mình cần kiểu kiến trúc sư nào?
Có người giỏi bề rộng (enterprise, solution, technical, cloud architect) và người giỏi bề sâu (specialist architect cho mạng, dữ liệu, bảo mật…). Mỗi công ty gọi tên một khác. Điều đáng làm rõ là mỗi người được quyết định đến đâu, và ai gánh vai đó khi đội quá nhỏ.

## Khi các bên muốn những điều trái nhau thì sao?
- Lập danh sách bên liên quan (stakeholder): ai trả tiền, ai dùng, ai vận hành, ai có quyền chặn dự án.
- Hỏi từng người điều gì làm họ mất ngủ. Các câu trả lời khác nhau chính là đầu bài.
- Tiền, thời gian, người và phạm vi kéo nhau. Chọn trước thứ được phép co giãn, thường là phạm vi, và báo giá mỗi khi có người xin thêm.

## PoC khác prototype ở đâu?
PoC trả lời "có làm được không?" cho người trong đội. Prototype trả lời "dùng có ổn không?" cho người ngoài. Cả hai viết ra để bỏ đi; đưa thẳng lên production là mang nợ từ ngày đầu.

## Mang vào dự án
- [ ] Có tên người chịu trách nhiệm cho từng NFR.
- [ ] Biết trước ràng buộc nào được nới khi trễ hạn.
- [ ] Tiêu chí "xong" của đội có cả hiệu năng và bảo mật.

## Tự kiểm tra
1. Ai quyết định đội làm bao nhiêu việc trong một sprint?
2. Trong dự án của bạn, ai có quyền chặn mà chưa được hỏi ý kiến?
3. Quyết định nào nên chốt ngay, quyết định nào nên để ngỏ?

**Đọc tiếp:** [[ch18-solution-architecture-document|Ch18]] · [[ch19-learning-soft-skills-to-become-a-better-solution-architect|Ch19]]

---
← [[ch01-the-meaning-of-solution-architecture|Ch1]] · [[../README|Mục lục sách]] · [[ch03-attributes-of-the-solution-architecture|Ch3]] →
