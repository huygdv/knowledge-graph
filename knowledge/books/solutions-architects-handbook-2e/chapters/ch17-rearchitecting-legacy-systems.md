---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 17
title: "Rearchitecting Legacy Systems"
title_vi: "Tái kiến trúc hệ thống cũ"
part: P5 - Delivery & Emerging Tech
pages: 473-497
tags: [solution-architecture, legacy-modernization, encapsulation, rearchitecting, mainframe-migration, decoupling, message-queue]
related: [ch05]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch17. Rearchitecting Legacy Systems
*Tái kiến trúc hệ thống cũ* · trang 473–497 · Thực thi & công nghệ mở rộng

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Thách thức của hệ thống legacy và động lực hiện đại hoá; đánh giá ứng dụng, chọn cách tiếp cận (encapsulate/rehost/replatform, refactor/rearchitect, redesign/replace), chiến lược lên cloud và di chuyển mainframe, tách ứng dụng dùng chung code.

## Khái niệm chính
`legacy modernization`, `encapsulation`, `rearchitecting`, `mainframe migration`, `decoupling`, `message queue`

## Cấu trúc chương
- Challenges of legacy systems — *Tổng hợp, chưa đối chiếu với sách*
- Benefits of system modernization — *Tổng hợp, chưa đối chiếu với sách*
- Defining a strategy for system modernization — *Tổng hợp, chưa đối chiếu với sách*
- Legacy system modernization techniques — *Tổng hợp, chưa đối chiếu với sách*
- Cloud migration strategy for legacy systems — *Tổng hợp, chưa đối chiếu với sách*
- Mainframe migration with the public cloud — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Đánh giá từng ứng dụng, không áp một chiến lược cho tất cả
- Strangler fig giảm rủi ro so với 'big bang rewrite'
- Tách phụ thuộc là bước đầu khi rời mainframe

## Nội dung theo mục

### Challenges of legacy systems
*Tổng hợp, chưa đối chiếu với sách*

Thách thức của hệ thống cũ: khó đáp ứng nhu cầu người dùng mới, chi phí bảo trì cao, thiếu người có kỹ năng và tài liệu, lỗ hổng bảo mật, khó tích hợp với hệ thống khác.

- Công nghệ hết hỗ trợ → không có bản vá
- Kiến thức nằm trong đầu vài người
- Thay đổi nhỏ cũng tốn kém và rủi ro

### Benefits of system modernization
*Tổng hợp, chưa đối chiếu với sách*

Lợi ích hiện đại hóa: tốc độ phát triển nhanh hơn, chi phí vận hành thấp hơn, bảo mật tốt hơn, dễ tích hợp, mở đường cho dữ liệu và ML.

- Giảm chi phí license và phần cứng
- Trải nghiệm người dùng tốt hơn
- Dễ tuyển người

### Defining a strategy for system modernization
*Tổng hợp, chưa đối chiếu với sách*

Chiến lược hiện đại hóa bắt đầu bằng đánh giá ứng dụng (giá trị kinh doanh, sức khỏe kỹ thuật, chi phí, rủi ro) rồi chọn cách tiếp cận phù hợp cho từng ứng dụng.

- Ma trận giá trị kinh doanh × chất lượng kỹ thuật
- Ưu tiên ứng dụng giá trị cao, kỹ thuật kém
- Đặt tiêu chí thành công đo được

### Legacy system modernization techniques
*Tổng hợp, chưa đối chiếu với sách*

Kỹ thuật hiện đại hóa theo mức độ can thiệp tăng dần: encapsulation (bọc bằng API), rehosting, replatforming; refactoring, rearchitecting; redesigning, replacing (viết lại hoặc mua mới).

- Encapsulation: nhanh, mở dữ liệu cho hệ thống mới, không sửa lõi
- Strangler fig: thay dần từng phần sau một façade
- Replace bằng SaaS khi chức năng không tạo lợi thế cạnh tranh

### Cloud migration strategy for legacy systems
*Tổng hợp, chưa đối chiếu với sách*

Chiến lược đưa hệ thống cũ lên cloud kết hợp các 'R' với hiện đại hóa; tài liệu hóa và hỗ trợ là phần không thể thiếu.

- Tài liệu hóa trước khi di chuyển
- Đào tạo đội vận hành
- Kế hoạch hỗ trợ song song giai đoạn chuyển

### Mainframe migration with the public cloud
*Tổng hợp, chưa đối chiếu với sách*

Di chuyển mainframe lên cloud: ứng dụng độc lập có thể chuyển nguyên khối; ứng dụng dùng chung mã cần tách ra trước bằng API độc lập, thư viện dùng chung, hoặc hàng đợi message.

- Chuyển COBOL/batch: emulation, chuyển đổi mã tự động, hoặc viết lại
- Tách bằng API: hệ thống mới gọi qua interface
- Tách bằng message queue: giao tiếp bất đồng bộ, giảm phụ thuộc

## Checklist áp dụng
- [ ] Chấm điểm danh mục ứng dụng theo giá trị × kỹ thuật
- [ ] Chọn 1 hệ thống cũ để bọc API (encapsulation)
- [ ] Tài liệu hóa kiến thức đang nằm trong đầu người

## Dịch vụ cloud liên quan
- AWS Mainframe Modernization
- API Gateway (façade)
- Amazon MQ, SQS

## Câu hỏi tự kiểm tra
1. Strangler fig pattern hoạt động thế nào?
2. Khi nào nên replace thay vì refactor?

## Liên kết
- [[ch05-cloud-migration-and-hybrid-cloud-architecture-design|Ch5. Di chuyển lên cloud & kiến trúc hybrid]] — Chiến lược R → hiện đại hoá legacy

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch16-quantum-computing|Ch16]] · [[../README|Mục lục sách]] · [[ch18-solution-architecture-document|Ch18]] →
