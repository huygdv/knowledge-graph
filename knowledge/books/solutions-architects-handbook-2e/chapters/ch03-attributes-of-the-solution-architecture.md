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
status: read   # ghi chú từ sách, tr. 53–76
pages_read: 53–76
---

# Ch3. Attributes of the Solution Architecture
*Các thuộc tính của kiến trúc giải pháp* · trang 53–77 · Thuộc tính & nguyên tắc thiết kế

> **Đã có ghi chú từ sách** (tr. 53–76).

## Tóm tắt
Một thiết kế có thể ảnh hưởng nhiều dự án trong tổ chức, nên SA phải đánh giá kỹ và cân bằng các thuộc tính kiến trúc. Các thuộc tính này chính là yêu cầu phi chức năng (NFR); chương trình bày từng thuộc tính, quan hệ giữa chúng và cách chúng cùng tồn tại trong một thiết kế. Ví dụ xuyên suốt là một website thương mại điện tử trên AWS.

## Khái niệm chính
`scalability`, `elasticity`, `HA`, `fault tolerance`, `DR`, `portability`, `maintainability`, `security`, `cost`

## Cấu trúc chương
- Scalability and elasticity — *Từ sách*
- High availability and resiliency — *Từ sách*
- Fault tolerance and redundancy — *Từ sách*
- Disaster recovery and business continuity — *Từ sách*
- Extensibility and reusability — *Từ sách*
- Usability and accessibility — *Từ sách*
- Portability and interoperability — *Từ sách*
- Operational excellence and maintainability — *Từ sách*
- Security and compliance — *Từ sách*
- Cost optimization and budget — *Từ sách*

## Ý chính cần nhớ
- Thuộc tính kiến trúc chính là NFR; chúng ảnh hưởng lẫn nhau và đều có giá, nên phải cân bằng
- Scale ngang rẻ và linh hoạt hơn scale dọc; elasticity nghĩa là co cả hai chiều
- Scale từng lớp: CDN + object storage cho nội dung tĩnh, tách session để tầng app stateless, read replica + cache + sharding cho database
- 100% HA vẫn có thể chỉ 50% FT; DR chọn theo RTO/RPO và chi phí, và phải diễn tập
- Bảo mật phủ 5 lớp; chi phí là quyết định liên tục (tài nguyên ma, build hay mua, CapEx hay OpEx)

## Nội dung theo mục

### Scalability and elasticity
*Từ sách, tr. 54–60*

Scalability là khả năng xử lý tải tăng, áp dụng cho nhiều lớp (app server, web, database). Elasticity là co giãn hai chiều: thêm khi cần và bớt để khỏi tốn tiền; với cloud, elasticity đang dần thay cho scalability thuần.

- Scale ngang: thêm server; ví dụ 2 instance chịu 1.000 req/s, tải lên 2.000 req/s thì tăng lên 4
- Scale dọc: nâng CPU, RAM, storage của cùng một instance; chi phí tăng rất nhanh và có trần; thường dùng cho database quan hệ
- Bài toán capacity: mùa cao điểm có thể gấp 10–20 lần (Black Friday, Cyber Monday, Boxing Day); phần cứng on-prem mất 4–6 tháng mới sẵn sàng
- Auto-scaling theo metric, ví dụ CPU trên 60% thêm 3 server, dưới 30% bớt 2
- SA cân nhắc CDN, load balancer, auto-scaling, cache, object storage, NoSQL, read replica, sharding

#### Bài toán capacity
Dự phòng thừa thì hạ tầng nằm không gần cả năm; thiếu thì trải nghiệm kém đúng lúc bán chạy nhất. Cloud cho phép thuê thêm tài nguyên ngay, trong thời gian ngắn, nên SA thiết kế workload co giãn.

#### Scale kiến trúc 3 tầng (Hình 3.3)
Kiến trúc thương mại điện tử trên AWS: Route 53 (DNS), CloudFront (CDN), Elastic Load Balancing, EC2 cho web và app trong Auto Scaling group trải trên 2 AZ, RDS với read replica, S3 cho nội dung tĩnh, tất cả trong VPC. Người dùng gọi qua load balancer tới web server; auto-scaling thêm hoặc bớt server ở cả hai tầng theo tải.

#### Scale nội dung tĩnh
Ảnh, video sản phẩm làm tầng web nặng về đọc và tốn dung lượng; để trên web server vừa khó scale lưu trữ vừa chậm. Dùng CDN cache ở edge gần người dùng (Akamai, CloudFront, Azure CDN, Google CDN) và object storage như S3 (hoặc custom origin on-prem) để lưu trữ tăng độc lập với compute, rẻ hơn, và phục vụ được cả trang HTML tĩnh.

#### Co giãn tầng ứng dụng
Tầng app xử lý nghiệp vụ và nói chuyện với database. Scale ngang mà không xử lý session sẽ làm mất giỏ hàng của người dùng. Bước đầu là tách session khỏi instance, đưa vào lớp riêng như NoSQL key-value (DynamoDB, MongoDB), vốn hợp với dữ liệu bán cấu trúc và scale ngang tốt. Sau đó đặt load balancer phía trước và bật auto-scaling.

#### Scale database
Database quan hệ không scale ngang được nếu không sharding và sửa ứng dụng, rất tốn công. Nên giảm tải từ sớm: session ra NoSQL, nội dung tĩnh ra object storage, thêm cache ngoài (Memcached, Redis) cho truy vấn lặp lại; giữ primary cho ghi, đẩy đọc sang read replica (có độ trễ đồng bộ cỡ mili giây). Khi vượt khả năng thì thiết kế lại và chia shard theo partition key; ví dụ theo chữ cái đầu của user_name: A–E vào shard 1, F–I vào shard 2.

### High availability and resiliency
*Từ sách, tr. 60–62*

Downtime làm mất doanh thu và niềm tin. Mức uptime cần thiết tùy ứng dụng: hệ thống hướng ra ngoài với nhiều người dùng (thương mại điện tử, mạng xã hội) cần gần 100%, còn hệ thống nội bộ (HR, blog) chịu được ngừng ngắn. HA tốn tiền nên phải thiết kế đúng mức, tránh over-architecting.

- Đặt workload ở các vị trí vật lý tách biệt; một nơi sự cố thì bản sao ở nơi khác vẫn chạy
- Hình 3.4: web và app fleet (ECS) trên 2 AZ; load balancer chuyển tải khi AZ 1 mất điện hoặc mạng; database có standby ở AZ 2 đồng bộ liên tục và tự failover
- Resiliency: self-healing, tự hồi phục không cần người can thiệp
- Load balancer theo dõi sức khỏe instance, loại instance hỏng, auto-scaling tạo instance thay thế
- Chủ động thêm instance khi CPU trên 70% hoặc RAM trên 80%
- HA và resiliency cũng giúp tiết kiệm: tải thấp thì bớt server

### Fault tolerance and redundancy
*Từ sách, tr. 62–64*

HA là ứng dụng vẫn phục vụ được, có thể với hiệu năng giảm; fault tolerance là giữ nguyên năng lực khi có sự cố. Fault tolerance đầy đủ cần dư thừa nên đắt.

- Cần 4 server: chia 2+2 ở hai data center, mất một nơi còn 50% năng lực → 100% HA nhưng chỉ 50% FT
- Muốn 100% FT phải nhân đôi: 4+4 (Hình 3.5)
- Thương mại điện tử có thể cần 100% FT vì chậm là mất doanh thu
- Hệ thống bảng lương dùng cuối tháng chịu được chậm một lúc
- Quyết định theo mức độ quan trọng của ứng dụng và người dùng

### Disaster recovery and business continuity
*Từ sách, tr. 64–66*

Khi cả một vùng sập (mất điện diện rộng, động đất, lũ), doanh nghiệp vẫn phải chạy: cần kế hoạch DR với tài nguyên ở vùng, châu lục hoặc quốc gia khác. Hai chỉ số quyết định: RTO (thời gian ngừng chấp nhận được) và RPO (lượng dữ liệu mất chấp nhận được); giảm hai chỉ số này thì tốn tiền hơn.

- Ứng dụng giao dịch chứng khoán không được mất dữ liệu; tín hiệu đường sắt không được ngừng vì liên quan tính mạng
- Hình 3.6: data center chính on-prem ở Ireland, site DR trên AWS (N. Virginia), đồng bộ dữ liệu, Route 53 chuyển hướng; multi-site cho RTO/RPO gần 0
- Bốn chiến lược theo chi phí tăng dần và RTO/RPO giảm dần: backup & restore, pilot light, warm standby, multi-site (xem bảng)
- Tổ chức thường chọn phương án rẻ hơn nhưng phải kiểm thử failover định kỳ, coi đó là checkpoint vận hành

### Extensibility and reusability
*Từ sách, tr. 66–67*

Doanh nghiệp lớn lên thì vừa phải scale vừa phải thêm tính năng. Thiết kế phải mở rộng được và tái sử dụng được, thường bằng kiến trúc ghép lỏng qua REST hoặc hàng đợi.

- Hình 3.7: các dịch vụ độc lập (catalog, order, payment, shipping) dùng chung cho app web/mobile và app POS tại cửa hàng
- Đơn tại cửa hàng không cần shipping vì khách nhận tại chỗ; payment service được dùng lại cho cả online và cửa hàng, sau này cho thẻ quà tặng hay dịch vụ ăn uống
- Reward API cho bên thứ ba: giữ chân và thu hút khách bằng ưu đãi
- Ở mức framework API: dùng OOAD (kế thừa, containment) để mở rộng dịch vụ

### Usability and accessibility
*Từ sách, tr. 68–69*

Usability là người dùng học được cách điều hướng nhanh, sửa sai nhanh và làm việc hiệu quả; accessibility là ai cũng dùng được, kể cả mạng chậm, thiết bị cũ hay hạn chế thể chất. Sự hài lòng của khách hàng nằm ở giao của hai yếu tố này trong trải nghiệm người dùng (Hình 3.8).

- Nghiên cứu người dùng trước khi thiết kế: phỏng vấn, khảo sát, lấy phản hồi trên mock giao diện, cùng product owner
- Thành phần accessibility: nhận dạng giọng nói, điều hướng bằng giọng, phóng to màn hình, đọc nội dung
- Localization cho từng vùng (ví dụ tiếng Tây Ban Nha, Quan Thoại, Đức, Hindi, Nhật)
- Có khi phải làm một phiên bản riêng cho mạng chậm hoặc thiết bị yếu
- Sau ra mắt: A/B test với một phần nhỏ traffic, kênh phản hồi liên tục (form, hỗ trợ khách hàng)

### Portability and interoperability
*Từ sách, tr. 69–70*

Interoperability là ứng dụng trao đổi được với hệ thống khác qua định dạng hoặc giao thức chuẩn; portability là chạy được ở môi trường khác mà không sửa hoặc sửa rất ít.

- Ví dụ chuỗi cung ứng: ERP, quản lý vận tải, hãng vận chuyển, quản lý đơn, kho, nhân lực phải trao đổi trơn tru từ đặt hàng tới giao hàng
- Xác định phụ thuộc hệ thống ngay khi thiết kế; mỗi ngành có chuẩn trao đổi dữ liệu riêng
- JSON hoặc XML; REST và microservices hỗ trợ sẵn cả hai
- Portability: Java chạy trên nhiều hệ điều hành; React Native cho mobile đa nền tảng (iOS, Android)
- Interoperability tăng khả năng mở rộng, portability tăng usability; bỏ qua lúc thiết kế thì chi phí về sau rất lớn

### Operational excellence and maintainability
*Từ sách, tr. 70–71*

Vận hành xuất sắc giúp dịch vụ ổn định, ít sự cố và đội hỗ trợ làm việc hiệu quả; khả năng bảo trì đi cùng nó, giảm chi phí và lỗi. SA thiết kế cho vận hành: workload được triển khai, cập nhật và vận hành lâu dài thế nào.

- Lên kế hoạch logging, giám sát, cảnh báo; tự động hóa cả hạ tầng lẫn thay đổi code để tránh lỗi người
- Đưa phương thức triển khai và chiến lược tự động hóa vào thiết kế để rút ngắn time to market
- Tính cả yếu tố bảo mật và tuân thủ vì quy định thay đổi theo thời gian
- Bảo trì chủ động hoặc bị động; thay đổi nhỏ, có phương án rollback, qua CI/CD; ra mắt bằng A/B hoặc blue-green
- Runbook cho việc thường ngày, playbook cho sự cố, phân tích nguyên nhân gốc sau sự cố
- Mỗi sự cố là cơ hội học và cải tiến

### Security and compliance
*Từ sách, tr. 71–74*

Bảo mật là thuộc tính thiết yếu: vi phạm làm mất niềm tin và uy tín. Chuẩn ngành bắt buộc như PCI (tài chính), HIPAA (y tế), GDPR (EU), SOC; phải tuân thủ luật địa phương. Bảo mật ứng dụng phủ 5 khía cạnh (Hình 3.9).

- Xác thực và phân quyền: bắt đầu từ quyền tối thiểu rồi mở thêm theo vai trò; nội bộ dùng federation (Active Directory, SAML 2.0, LDAP); ứng dụng đại chúng dùng OAuth 2.0 và OpenID với tài khoản Facebook, Google, Amazon, Twitter; giám sát và audit liên tục
- Web: chống XSS, SQL injection, DDoS; dùng WAF (chặn malware, SQL injection, chặn theo quốc gia hoặc IP xấu), kết hợp WAF với CDN để chống DDoS; có kế hoạch ứng phó sự cố
- Mạng: giảm bề mặt phơi ra internet, đặt sau firewall; web server không ra internet trực tiếp, chỉ load balancer; dùng IDS và IPS
- Hạ tầng: data center riêng thì lo an ninh vật lý; thuê thì nhà cung cấp lo vật lý, mình lo truy cập logic qua firewall
- Dữ liệu: mã hóa khi truyền (SSL/TLS) và khi lưu (đối xứng hoặc bất đối xứng), quản lý khóa bằng HSM hoặc dịch vụ cloud, quyền tối thiểu; phát hiện vi phạm tự động (DevSecOps); audit log mọi giao dịch theo PCI DSS; mã hóa và hạn chế truy cập dữ liệu cá nhân (PII)
- On-prem thì tổ chức tự lo bảo mật và chứng nhận; trên cloud nhà cung cấp lo hạ tầng, khách hàng chia sẻ trách nhiệm phần ứng dụng

### Cost optimization and budget
*Từ sách, tr. 74–75*

Mọi giải pháp đều bị giới hạn bởi ngân sách và nhà đầu tư muốn ROI tối đa. Tối ưu chi phí là việc liên tục từ lúc làm pilot tới triển khai và ra mắt; tiết kiệm luôn có đánh đổi với tốc độ bàn giao và hiệu năng.

- Chi phí đội lên do cấp thừa tài nguyên và bỏ sót chi phí mua sắm; tránh tài nguyên dùng dưới mức
- Tự động phát hiện tài nguyên ma (môi trường dev/test bị bỏ quên); kiểm kê IT tự động vào một database trung tâm
- Đánh giá build và mua: dùng công cụ bên thứ ba khi thiếu chuyên môn và tự xây đắt (ví dụ phân tích log, BI); tính cả độ dễ học và độ phức tạp triển khai
- So CapEx và OpEx: data center cần vốn lớn trả trước; chọn public, private, multi-cloud hoặc hybrid
- Tự động hóa cảnh báo theo mức tiêu ngân sách; phân bổ chi phí theo đơn vị và workload; tối ưu dần theo dữ liệu lịch sử

## Hình trong sách (dựng lại)

### Hình 3.1–3.2. Scale ngang và scale dọc
|  | Scale ngang (horizontal) | Scale dọc (vertical) |
|---|---|---|
| Cách làm | Thêm server | Nâng CPU, RAM, storage của cùng server |
| Ví dụ trong sách | 2 → 4 instance khi tải từ 1.000 lên 2.000 req/s | Đổi sang instance lớn hơn |
| Chi phí | Compute ngày càng rẻ | Tăng rất nhanh theo cấu hình |
| Giới hạn | Cần ứng dụng stateless, xử lý session | Có trần của một máy |
| Hay dùng cho | Tầng web và ứng dụng | Database quan hệ (trước khi phải shard) |

### Hình 3.3. Scale kiến trúc 3 tầng trên AWS
```mermaid
flowchart LR
  S0["Route 53 (DNS)"]
  S1["CloudFront (CDN) + S3 (nội dung tĩnh)"]
  S2["Elastic Load Balancing"]
  S3["Auto Scaling: web fleet (EC2, 2 AZ)"]
  S4["Auto Scaling: app fleet (EC2, 2 AZ)"]
  S5["RDS primary + read replica"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

### Hình 3.5. HA và fault tolerance (cần 4 server cho đủ tải)
| Cấu hình | AZ 1 | AZ 2 | Mất 1 AZ còn | HA | FT |
|---|---|---|---|---|---|
| Tối thiểu | 2 | 2 | 2/4 server (50%) | 100% | 50% |
| Dư thừa đủ | 4 | 4 | 4/4 server (100%) | 100% | 100% |

### Bảng bốn chiến lược khôi phục thảm họa (tổng hợp từ tr. 65–66)
| Chiến lược | Ở site DR | Khi có thảm họa | Chi phí | RTO/RPO |
|---|---|---|---|---|
| Backup & restore | Machine image và snapshot database | Dựng lại từ backup | Thấp nhất | Lớn nhất |
| Pilot light | Image sẵn; database nhỏ đồng bộ liên tục; dịch vụ thiết yếu (AD) chạy nhỏ | Bật server từ image, nâng cấu hình database | Cao hơn | Thấp hơn |
| Warm standby | Toàn bộ app server và database chạy ở công suất thấp, đồng bộ | Scale up tất cả | Cao hơn nữa | Thấp hơn nữa |
| Multi-site | Bản sao đủ công suất, đang phục vụ traffic | Chuyển toàn bộ traffic | Cao nhất | Gần 0 |

### Hình 3.7. Kiến trúc API mở rộng được (thương mại điện tử)
**Kênh**
- Web and Browser App
- Store Point of Sale App

**Dịch vụ**
- Product Catalog Service → Inventory DB
- Order Service → Order DB
- Payment Service → Payment DB
- Shipping Service
- Reward API (bên thứ ba)


### Hình 3.9. Các khía cạnh bảo mật trong thiết kế
```mermaid
mindmap
  root((Application Security))
    Authentication & Authorization
    Web Security
    Network Security
    Infrastructure Security
    Data Security
```


## Ghi chú hiệu đính
- Sách viết 'Amazon Elastic Cloud Compute'; tên đúng là Amazon Elastic Compute Cloud (EC2).
- Sách nói RDS hỗ trợ tối đa 6 read replica. Từ tháng 10/2022, RDS for MySQL, MariaDB và PostgreSQL hỗ trợ tới 15 read replica mỗi instance (gồm tối đa 5 replica khác vùng); hạn mức hiện tại là 15 replica cho mỗi primary.
- Ví dụ sharding theo chữ cái đầu của tên dễ lệch tải vì một số chữ cái phổ biến hơn nhiều; thực tế thường dùng hash của khóa hoặc chia khoảng có cân bằng lại.
- Sách gọi 'Backup and Store' và 'Pilot Lite'; thuật ngữ phổ biến (và cách mục lục Ch9 dùng) là Backup and Restore, Pilot Light.
- Sách hẹn chi tiết các kế hoạch DR ở Ch12, nhưng theo mục lục, phần RTO/RPO và lập kế hoạch DR nằm ở Ch9.
- Sách viết 'matrix-like CPU utilization'; ý đúng là metric (chỉ số) như mức dùng CPU.

## Checklist áp dụng
- [ ] Ghi rõ mức HA và FT của hệ thống hiện tại: mất một AZ thì còn bao nhiêu phần trăm năng lực
- [ ] Đưa session ra Redis hoặc DynamoDB trước khi bật auto-scaling cho tầng app
- [ ] Đặt ngưỡng auto-scaling cụ thể (thêm khi CPU cao, bớt khi thấp) và kiểm tra trong load test
- [ ] Gán RTO/RPO và chọn 1 trong 4 chiến lược DR cho từng hệ thống; lên lịch diễn tập failover
- [ ] Quét tài nguyên ma định kỳ ở môi trường dev/test

## Dịch vụ cloud liên quan
- Amazon EC2, Auto Scaling, Elastic Load Balancing
- Route 53, CloudFront, S3
- RDS/Aurora (read replica, Multi-AZ), DynamoDB
- Amazon ECS, ElastiCache (Redis/Memcached)
- AWS WAF, KMS/CloudHSM

## Câu hỏi tự kiểm tra
1. 4 server chia đều 2 AZ thì HA và FT là bao nhiêu? Muốn 100% FT cần gì?
2. Vì sao phải tách session trước khi scale ngang tầng app?
3. Pilot light khác warm standby ở điểm nào?
4. Khi nào scale dọc database, khi nào phải shard?
5. Ứng dụng nội bộ và ứng dụng đại chúng nên dùng cơ chế xác thực nào?

## Liên kết
- [[ch07-performance-considerations|Ch7. Hiệu năng]] — Scalability → đào sâu ở Hiệu năng
- [[ch08-security-considerations|Ch8. Bảo mật]] — Security & compliance → Bảo mật
- [[ch09-architectural-reliability-considerations|Ch9. Độ tin cậy]] — HA, fault tolerance, DR → Độ tin cậy
- [[ch10-operational-excellence-considerations|Ch10. Vận hành xuất sắc]] — Maintainability → Vận hành
- [[ch11-cost-considerations|Ch11. Chi phí]] — Cost & budget → Chi phí

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch02-solution-architects-in-an-organization|Ch2]] · [[../README|Mục lục sách]] · [[ch04-principles-of-solution-architecture-design|Ch4]] →
