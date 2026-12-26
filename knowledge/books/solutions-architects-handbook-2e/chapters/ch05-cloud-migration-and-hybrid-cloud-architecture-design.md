---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 5
title: "Cloud Migration and Hybrid Cloud Architecture Design"
title_vi: "Di chuyển lên cloud & kiến trúc hybrid"
part: P3 - Cloud & Patterns
pages: 103-145
tags: [solution-architecture, 7r, lift-and-shift, migration-plan, cutover, hybrid-cloud, multi-cloud]
related: [ch01, ch17]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch5. Cloud Migration and Hybrid Cloud Architecture Design
*Di chuyển lên cloud & kiến trúc hybrid* · trang 103–145 · Cloud & mẫu kiến trúc

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Lợi ích cloud-native, các chiến lược migration (họ 'R': rehost, replatform, relocate, refactor, repurchase, retain, retire), quy trình migration từng bước, và thiết kế hybrid / multi-cloud.

## Khái niệm chính
`7R`, `lift and shift`, `migration plan`, `cutover`, `hybrid cloud`, `multi-cloud`

## Cấu trúc chương
- Benefits of cloud native architecture — *Tổng hợp, chưa đối chiếu với sách*
- Popular public cloud choices — *Tổng hợp, chưa đối chiếu với sách*
- Creating a cloud migration strategy — *Tổng hợp, chưa đối chiếu với sách*
- Steps for cloud migration — *Tổng hợp, chưa đối chiếu với sách*
- Creating hybrid cloud architecture — *Tổng hợp, chưa đối chiếu với sách*
- Taking a multi-cloud approach — *Tổng hợp, chưa đối chiếu với sách*
- Designing cloud native architecture — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Không có chiến lược migration duy nhất — quyết định theo từng ứng dụng
- Discovery và phân tích phụ thuộc quyết định thành công
- Migration xong mới là bắt đầu tối ưu

## Nội dung theo mục

### Benefits of cloud native architecture
*Tổng hợp, chưa đối chiếu với sách*

Kiến trúc cloud-native tận dụng tối đa đặc tính của cloud: co giãn, managed service, trả theo dùng, triển khai toàn cầu nhanh.

- Giảm CAPEX, chuyển sang OPEX
- Tốc độ thử nghiệm và ra mắt nhanh
- Tự động hóa và độ tin cậy cao hơn

### Popular public cloud choices
*Tổng hợp, chưa đối chiếu với sách*

Các nhà cung cấp lớn có dịch vụ tương đương nhau ở lớp lõi (compute, storage, database, network) và khác nhau ở hệ sinh thái, giá và dịch vụ chuyên biệt.

- AWS: danh mục rộng nhất
- Azure: mạnh với doanh nghiệp dùng Microsoft
- GCP: mạnh về data/analytics, Kubernetes
- Chọn theo kỹ năng đội, hợp đồng, dịch vụ cần thiết

### Creating a cloud migration strategy
*Tổng hợp, chưa đối chiếu với sách*

Chiến lược migration theo họ 'R'. Lift & shift: rehost (đưa nguyên trạng), replatform (đổi một phần nền tảng, ví dụ sang managed DB), relocate (chuyển cả nền ảo hóa). Cloud-native: refactor (viết lại kiến trúc), repurchase (đổi sang SaaS). Ngoài ra retain (giữ lại) hoặc retire (bỏ đi).

- Rehost: nhanh, ít rủi ro, lợi ích cloud thấp
- Replatform: cân bằng công sức/lợi ích
- Refactor: lợi ích cao nhất, tốn công nhất
- Retire: thường bỏ được 10–20% ứng dụng không còn dùng

### Steps for cloud migration
*Tổng hợp, chưa đối chiếu với sách*

Quy trình migration: khám phá workload → phân tích → lập kế hoạch → thiết kế → chuyển dữ liệu và máy chủ → tích hợp, kiểm thử, cutover → vận hành → tối ưu.

- Discovery: kiểm kê ứng dụng, phụ thuộc, hiệu năng
- Gom ứng dụng thành 'wave' theo phụ thuộc
- Data migration: offline (vận chuyển vật lý) hoặc online (đồng bộ liên tục)
- Cutover có kế hoạch rollback
- Sau migration: right-size, chuyển sang managed service

### Creating hybrid cloud architecture
*Tổng hợp, chưa đối chiếu với sách*

Hybrid cloud kết hợp on-premise và cloud, kết nối bằng VPN hoặc đường truyền riêng. Phù hợp khi có dữ liệu phải giữ tại chỗ, đầu tư hiện có, hoặc chuyển dần.

- Kết nối: Site-to-Site VPN, Direct Connect / ExpressRoute
- Quản lý định danh thống nhất
- Cloud bursting cho tải đột biến

### Taking a multi-cloud approach
*Tổng hợp, chưa đối chiếu với sách*

Multi-cloud dùng nhiều nhà cung cấp để tránh lock-in, đáp ứng quy định hoặc chọn dịch vụ tốt nhất mỗi bên. Đánh đổi là độ phức tạp vận hành và kỹ năng.

- Cần lớp trừu tượng: Kubernetes, Terraform
- Chi phí truyền dữ liệu giữa cloud
- Bảo mật và giám sát phải thống nhất

### Designing cloud native architecture
*Tổng hợp, chưa đối chiếu với sách*

Thiết kế cloud-native: microservices, container/serverless, managed data, event-driven, IaC, CI/CD và observability.

- 12-factor app
- Stateless compute, state trong dịch vụ managed
- Thiết kế cho lỗi ở mức AZ/region

## Checklist áp dụng
- [ ] Phân loại danh mục ứng dụng theo 7R
- [ ] Vẽ sơ đồ phụ thuộc trước khi chia wave
- [ ] Lập kế hoạch cutover kèm tiêu chí rollback

## Dịch vụ cloud liên quan
- AWS Migration Hub, Application Discovery Service
- AWS Application Migration Service, DMS
- Snowball (offline data)
- Direct Connect, Outposts

## Câu hỏi tự kiểm tra
1. Khác biệt rehost và replatform?
2. Khi nào nên 'retain' một ứng dụng?

## Liên kết
- [[ch01-the-meaning-of-solution-architecture|Ch1. Ý nghĩa của kiến trúc giải pháp]] — Tư duy cloud-native → migration
- [[ch17-rearchitecting-legacy-systems|Ch17. Tái kiến trúc hệ thống cũ]] — Chiến lược R → hiện đại hoá legacy

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch04-principles-of-solution-architecture-design|Ch4]] · [[../README|Mục lục sách]] · [[ch06-solution-architecture-design-patterns|Ch6]] →
