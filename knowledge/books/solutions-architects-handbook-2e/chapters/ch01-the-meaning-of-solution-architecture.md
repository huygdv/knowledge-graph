---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 1
title: "The Meaning of Solution Architecture"
title_vi: "Ý nghĩa của kiến trúc giải pháp"
part: P1 - Foundations & Role
pages: 1-20
tags: [solution-architecture, nfr, public-private-hybrid-cloud, cloud-native]
related: [ch05]
status: read   # đã đọc, chỉ giữ tóm lược ngắn
---

# Ch1. The Meaning of Solution Architecture
> **Nguồn:** *Solutions Architect's Handbook*, 2nd ed., Saurabh Shrivastava và Neelanjali Srivastav, Packt, 2022, ISBN 9781801816618. Chương 1, trang 1–20.
> Tóm lược ngắn do người đọc tự viết và tự sắp xếp theo câu hỏi. Không thay cho sách.

**Khái niệm:** `solution architecture`, `NFR`, `public/private/hybrid cloud`, `cloud-native`

## Kiến trúc giải pháp là gì, nói ngắn gọn?
Là những quyết định khó đổi về sau, ghi lại kèm lý do: hệ thống gồm phần nào, ghép với nhau ra sao, vì sao chọn cách đó. Nó dính tới tiền, người và vận hành chứ không riêng mã nguồn.

## Khi nào thì đáng bỏ công?
- Nhiều nhóm cùng sửa một hệ thống, hoặc làm sai thì sửa lại rất đắt.
- Thay một hệ thống đang chạy: hỏi trước là sửa dần hay viết lại, và người dùng chịu được gián đoạn tới đâu.
- Việc nhỏ, dễ làm lại thì vài dòng ghi quyết định là đủ.

## Thứ gì hay bị bỏ sót nhất?
Yêu cầu phi chức năng (NFR). Không ai nhắc tới cho đến lúc hệ thống chậm, sập hoặc lộ dữ liệu. Cách tránh là viết mỗi NFR thành một con số đo được, cùng lúc với danh sách tính năng. Luật và chuẩn ngành cũng nên hỏi sớm, vì chúng có thể quyết định luôn nơi đặt dữ liệu.

## Nhiều phương án đều hợp lý thì chọn thế nào?
Viết tiêu chí trước, thử phần rủi ro nhất bằng một PoC nhỏ, rồi chọn theo kết quả đo. Ghi cả phương án bị loại để người sau khỏi tranh luận lại từ đầu.

## Cloud thay đổi điều gì?
- Thử rồi bỏ rẻ hơn nhiều, vì tài nguyên là thứ thuê theo giờ.
- Public cloud là hạ tầng nhiều khách dùng chung. Private cloud là hạ tầng dành riêng, đặt tại chỗ hay thuê ngoài đều được. Hybrid nối hai bên; multi-cloud là dùng nhiều nhà cung cấp.
- Càng thuê ở mức cao (IaaS, PaaS, SaaS) càng ít phải vận hành. Riêng dữ liệu và quyền truy cập thì luôn là việc của mình, kể cả với SaaS.
- Cloud-native là thiết kế để máy nào mất cũng không ai phải thức dậy xử lý.

## Mang vào dự án
- [ ] Mỗi NFR có một con số và một cách đo.
- [ ] Quyết định lớn có một trang ghi bối cảnh, lựa chọn, lý do và cái giá phải trả.
- [ ] Biết rõ lớp nào do đội mình vá và sao lưu.

## Tự kiểm tra
1. Quyết định nào trong hệ thống của bạn sẽ đắt nhất nếu phải đổi sau một năm?
2. Chuyển từ IaaS sang PaaS thì đội bạn bớt được việc gì, việc gì vẫn còn nguyên?
3. Private cloud có bắt buộc nằm trong phòng máy của công ty không?

**Đọc tiếp:** [[ch05-cloud-migration-and-hybrid-cloud-architecture-design|Ch5]]

---
[[../README|Mục lục sách]] · [[ch02-solution-architects-in-an-organization|Ch2]] →
