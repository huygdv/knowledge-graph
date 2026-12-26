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
status: read   # đã đọc, chỉ giữ tóm lược ngắn
---

# Ch3. Attributes of the Solution Architecture
> **Nguồn:** *Solutions Architect's Handbook*, 2nd ed., Saurabh Shrivastava và Neelanjali Srivastav, Packt, 2022, ISBN 9781801816618. Chương 3, trang 53–77.
> Tóm lược ngắn do người đọc tự viết và tự sắp xếp theo câu hỏi. Không thay cho sách.

**Khái niệm:** `scalability`, `elasticity`, `HA`, `fault tolerance`, `DR`, `portability`, `maintainability`, `security`, `cost`

## Có sự cố thì còn lại gì?
- **High availability (HA):** vẫn phục vụ, có thể gián đoạn ngắn hoặc chậm đi. Đo bằng tỉ lệ thời gian hoạt động.
- **Fault tolerance:** người dùng không nhận ra có hỏng, vì phần còn sống đủ sức gánh toàn bộ tải.
- Chịu được mất một zone là tính chất của thiết kế, cần tắt thử để kiểm chứng. Nó không có nghĩa là HA 100%.
- **Disaster recovery (DR):** mất cả vùng thì dựng lại ở đâu, trong bao lâu (RTO), mất bao nhiêu dữ liệu (RPO). Chưa diễn tập thì hai con số đó mới chỉ là mong muốn.

## Khách đông gấp nhiều lần thì sao?
- Thêm máy (scale ngang) đi được xa hơn đổi máy to (scale dọc), miễn là không máy nào giữ riêng phiên của khách.
- Elasticity là biết co lại. Không co được thì đang trả giá giờ cao điểm cho cả ngày.
- Tệp tĩnh đi lối riêng: CDN lấy thẳng từ object storage. Chỉ request động mới đi qua load balancer.
- Database để sau cùng và đi từ rẻ tới đắt: sửa truy vấn, thêm cache, thêm bản sao chỉ đọc, rồi mới chia shard.

## Người trực đêm có tự xoay xở được không?
- Maintainability đo bằng câu này: biết hỏng ở đâu, lùi lại bằng cách nào, đọc hướng dẫn ở chỗ nào.
- Log, cảnh báo và đường lui viết cùng lúc với tính năng.

## Năm sau muốn thêm hoặc dời đi thì có kẹt không?
- Mỗi việc một dịch vụ lo, gọi nhau qua API giữ lời hứa. Kênh mới chỉ cần gọi vào.
- Nói chuyện được với hệ thống khác (interoperability) gần như luôn cần. Portability thì chỉ nên trả tiền cho phần thật sự có thể phải dời.

## Ai bị thiệt nếu mình làm ẩu?
- Người dùng: ai không dùng chuột hay không nhìn rõ màn hình cũng phải làm xong việc.
- Chủ dữ liệu: security là coi như lớp ngoài đã bị vượt qua, và cấp quyền vừa đủ dùng. Tuân thủ là mức sàn.
- Người trả tiền: cost là một thuộc tính thiết kế. Tài nguyên không có chủ thì tắt.

## Mang vào dự án
- [ ] Tắt thử một zone ở môi trường thử, ghi lại còn bao nhiêu năng lực.
- [ ] Mỗi hệ thống có RTO, RPO và ngày diễn tập gần nhất.
- [ ] Mọi tài nguyên có nhãn chủ và ngày xem lại.

## Tự kiểm tra
1. HA và fault tolerance khác nhau ở trải nghiệm nào của người dùng?
2. Vì sao phải đưa phiên ra ngoài trước khi thêm máy?
3. Hệ thống của bạn mất cả vùng thì ai làm gì trong giờ đầu tiên?

**Đọc tiếp:** [[ch07-performance-considerations|Ch7]] · [[ch08-security-considerations|Ch8]] · [[ch09-architectural-reliability-considerations|Ch9]] · [[ch10-operational-excellence-considerations|Ch10]] · [[ch11-cost-considerations|Ch11]]

---
← [[ch02-solution-architects-in-an-organization|Ch2]] · [[../README|Mục lục sách]] · [[ch04-principles-of-solution-architecture-design|Ch4]] →
