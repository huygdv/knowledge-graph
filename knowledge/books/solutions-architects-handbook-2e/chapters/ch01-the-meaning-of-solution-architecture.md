---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 1
title: "The Meaning of Solution Architecture"
title_vi: "Ý nghĩa của kiến trúc giải pháp"
part: P1 - Foundations & Role
pages: 1-20
tags: [solution-architecture, solution-architecture, nfr, public-private-hybrid-cloud, cloud-native]
related: [ch05]
status: read   # ghi chú từ sách, tr. 1–20
pages_read: 1–20
---

# Ch1. The Meaning of Solution Architecture
*Ý nghĩa của kiến trúc giải pháp* · trang 1–20 · Nền tảng & vai trò

> **Đã có ghi chú từ sách** (tr. 1–20).

## Tóm tắt
Chương mở đầu định nghĩa kiến trúc giải pháp là nền móng của việc phát triển giải pháp trong tổ chức, và đặt việc định nghĩa kiến trúc làm bước đầu tiên của dự án. Người làm SA phối hợp với các bên liên quan: phân tích yêu cầu chức năng, định nghĩa yêu cầu phi chức năng để tránh bất ngờ, cân nhắc ràng buộc (chi phí, ngân sách, thời gian, quy định) khi chọn công nghệ, làm PoC và prototype để đánh giá nền tảng, rồi kèm cặp đội phát triển và hướng dẫn duy trì, mở rộng sau khi ra mắt.

## Khái niệm chính
`solution architecture`, `NFR`, `public/private/hybrid cloud`, `cloud-native`

## Cấu trúc chương
- What is solution architecture? — *Từ sách*
- The evolution of solution architecture — *Từ sách*
- Why is solution architecture important? — *Từ sách*
- The benefits of solution architecture — *Từ sách*
- Solution architecture in the public cloud — *Từ sách*

## Ý chính cần nhớ
- SA vừa chiến lược (tầm nhìn dài hạn) vừa giao dịch (đáp ứng tải và nghiệp vụ hôm nay), và phạm vi vượt ra ngoài phần mềm
- Định nghĩa kiến trúc là bước đầu tiên; NFR phải đi cùng yêu cầu kinh doanh ngay từ thiết kế
- Một vấn đề có nhiều lời giải; chọn bằng PoC thực hành, đo bằng tiêu chí định tính và định lượng
- Cloud-native = scale theo nhu cầu + thiết kế phân tán + thay thế thay vì sửa + dịch vụ managed

## Nội dung theo mục

### What is solution architecture?
*Từ sách, tr. 2–6*

Hỏi mười người có thể nhận mười định nghĩa khác nhau, và tất cả đều đúng trong ngữ cảnh tổ chức của họ. Sách tóm lại: SA là việc định nghĩa và lường trước nhiều khía cạnh của một giải pháp kinh doanh, ở cả góc nhìn chiến lược lẫn giao dịch, và không chỉ gói gọn trong phần mềm.

- Chiến lược (strategic): tầm nhìn dài hạn để ứng dụng còn phù hợp khi tải và nhu cầu tính năng tăng
- Giao dịch (transactional): xử lý tốt tải hiện tại và nghiệp vụ hằng ngày
- Phạm vi gồm hạ tầng, mạng, bảo mật, tuân thủ, vận hành, chi phí, độ tin cậy
- Hai tình huống chính: nâng cấp hệ thống hiện có (thay phần cứng hoặc tái kiến trúc phần mềm) và xây mới từ đầu (tự do chọn công nghệ hơn)
- Khi nâng cấp phải giảm tác động lên môi trường đang chạy; nếu tái kiến trúc không đáng thì xây lại toàn bộ
- Thiết kế ban đầu có thể hình thành ngay từ pre-sales (RFP, RFI), sau đó làm prototype/PoC để tìm rủi ro và quyết định tự xây hay mua

#### Đội ngũ phân tán toàn cầu
Sản phẩm có người dùng khắp nơi, đội phát triển thường theo mô hình onshore–offshore qua nhiều múi giờ. Thiết kế phát triển và vận hành không được phụ thuộc vào cá nhân mà phải dựa vào công cụ để cộng tác bất kể địa điểm.

#### Tuân thủ theo quốc gia và ngành
Mỗi vùng có luật riêng: FedRAMP và DoD SRG (Mỹ), GDPR (châu Âu), IRAP (Úc), FISC (Nhật), MTCS (Singapore), G-Cloud (Anh), IT-Grundschutz (Đức), MLPS cấp 3 (Trung Quốc). Mỗi ngành cũng có chuẩn riêng, ví dụ PCI DSS cho tài chính, HIPAA cho y tế. Tuân thủ phải được tính ngay ở giai đoạn thiết kế.

#### Chi phí và ngân sách
Kiến trúc cho phép ước lượng tổng chi phí để lập ngân sách, gồm CapEx (chi phí đầu tư ban đầu) và OpEx (chi phí vận hành liên tục) cho nhân sự, hạ tầng và license.

#### Thành phần triển khai
Cho cái nhìn tổng quan về các thành phần của sản phẩm từ trước, giúp lập kế hoạch thực thi.

#### Yêu cầu kinh doanh
Bao gồm yêu cầu chức năng (tính năng người dùng tương tác trực tiếp) và phi chức năng (không hướng tới người dùng nhưng quyết định hiệu năng, khả năng mở rộng, tính sẵn sàng). SA đảm bảo các yêu cầu tương thích với nhau, chuyển được thành triển khai kỹ thuật và cân bằng giữa các bên.

#### Hạ tầng IT
Xác định cần compute, storage, network gì để chạy dự án và lập kế hoạch tài nguyên hiệu quả.

#### Lựa chọn công nghệ
Làm prototype theo yêu cầu doanh nghiệp rồi đề xuất công nghệ và công cụ; đồng thời định nghĩa chuẩn phần mềm trong toàn tổ chức.

#### Yêu cầu người dùng cuối
Chú ý tới người sẽ thực sự dùng sản phẩm để phát hiện yêu cầu ẩn mà product owner có thể bỏ sót; dùng tài liệu và ngôn ngữ chuẩn để kiểm tra mọi yêu cầu đã được đáp ứng.

#### Bảo trì giải pháp
Không dừng ở thiết kế và triển khai: lo cả hoạt động sau ra mắt như mở rộng, khôi phục thảm họa, vận hành.

#### Tiến độ dự án
Bố cục chi tiết từng thành phần theo độ phức tạp, từ đó xác định mốc, timeline, ước lượng nguồn lực và rủi ro.

### The evolution of solution architecture
*Từ sách, tr. 6–7*

Thiết kế kiến trúc thay đổi mạnh trong khoảng hai thập kỷ nhờ internet, mạng băng thông cao, lưu trữ rẻ và năng lực tính toán sẵn có.

- Trước thời internet: ứng dụng desktop 'thick client', chạy được với băng thông thấp và khi offline
- SOA mở đường cho thiết kế phân tán; ứng dụng chuyển từ monolith sang n-tier, mỗi tầng (frontend, application server, database) có compute và storage riêng
- SOA chủ yếu dùng SOAP (giao thức nhắn tin dựa trên XML), theo mô hình client–server
- Thời kỳ số hóa: microservices với JSON và REST, gọi qua các động từ HTTP, không cần giao thức web service dựa trên XML
- Microservices đáp ứng yêu cầu thay đổi liên tục trong môi trường agile, khác chu kỳ dài của waterfall
- Tài nguyên gần như không giới hạn của cloud, scale trong vài phút hoặc vài giây, giúp thử nghiệm và chấp nhận thất bại mà không ảnh hưởng nghiệp vụ

### Why is solution architecture important?
*Từ sách, tr. 7–8*

SA là một phần nền móng của giải pháp phần mềm doanh nghiệp. Dự án càng lớn, đội càng phân tán toàn cầu thì càng cần kiến trúc để bền vững lâu dài.

- Đặc tả và tài liệu hóa nền tảng công nghệ, thành phần ứng dụng, yêu cầu dữ liệu, yêu cầu tài nguyên và NFR (scalability, reliability, performance, throughput, availability, security, maintainability)
- Thiếu kiến trúc, dự án dễ trễ, vượt ngân sách hoặc thiếu chức năng
- Giữ mọi bên, từ business phi kỹ thuật tới đội phát triển, cùng một hiểu biết; giữ đúng tiến độ và tối đa ROI
- SA cần nhiều bộ kỹ năng: từ lãnh đạo kỹ thuật tới phân tích nghiệp vụ và quản lý dự án
- Một vấn đề có nhiều lời giải, mỗi lời giải có ràng buộc; SA chọn lời giải tốt nhất bằng PoC thực hành

### The benefits of solution architecture
*Từ sách, tr. 8–14*

Sách liệt kê các lợi ích của kiến trúc giải pháp đối với tổ chức (Hình 1.2) rồi đi vào từng khía cạnh.

- Giá trị công nghệ: đánh giá ROI theo lựa chọn công nghệ và xu hướng thị trường; chọn công nghệ bền vững, dễ bảo trì, đội làm quen được
- Mục tiêu kinh doanh: chuyển mục tiêu thành tầm nhìn kỹ thuật, đủ linh hoạt khi yêu cầu thay đổi nhanh
- Ngày mục tiêu: đặt chuẩn quy trình, giữ khớp với mục tiêu và lịch ra mắt để hạn chế trễ hạn
- Tăng ROI: đo được thành công, giảm chi phí và lãng phí quy trình nhờ tự động hóa
- Cơ hội thị trường: theo dõi xu hướng liên tục, hỗ trợ ra sản phẩm mới
- Ngân sách và nguồn lực: đầu tư cho ước lượng để dự báo ngân sách và lập kế hoạch nhân lực
- Timeline: xác định nguồn lực và công sức ngay ở giai đoạn thiết kế

#### Đáp ứng nhu cầu kinh doanh và chất lượng bàn giao
Giai đoạn khó nhất là xác định bản chất yêu cầu khi nhiều yêu cầu cạnh tranh ưu tiên và mỗi bên nhìn khác nhau (business nhìn trang theo trải nghiệm, developer nhìn theo tính khả thi và độ trễ). SA thu hẹp khoảng cách bằng một chuẩn chung. Product owner thu thập yêu cầu chức năng (ví dụ thương mại điện tử: lịch sử đơn, tìm hàng, giỏ hàng, thanh toán), còn SA đảm bảo thiết kế mở rộng được theo nhu cầu. Kiến trúc tốt định nghĩa tiêu chí thành công định tính (phản hồi, phân tích cảm xúc người dùng) và định lượng (độ trễ, thời gian tải; doanh số), và cải tiến liên tục theo phản hồi.

#### Chọn nền tảng công nghệ tốt nhất
Thách thức lớn là luôn dùng đúng công nghệ trong thị trường cạnh tranh. SA thẩm định nhu cầu, đánh giá theo nhiều tham số, khảo sát nhiều chiến lược kiến trúc dựa trên kinh nghiệm và tái sử dụng mã, rồi xác nhận bằng prototype theo yêu cầu kinh doanh, độ linh hoạt, tốc độ và bảo mật.

#### Xử lý ràng buộc và vấn đề
Cân bằng nguồn lực, công nghệ, chi phí, chất lượng, time to market và yêu cầu thay đổi. Các tác vụ phụ thuộc nhau nên một việc trễ có thể làm lỡ cửa sổ thị trường. Phần lớn vấn đề thường gặp liên quan tới NFR; lập kế hoạch nguồn lực và ngân sách tốt giúp giảm thiểu. SA đào sâu từng thành phần và chuẩn bị phương án dự phòng (ví dụ cho khôi phục thảm họa).

#### Quản lý nguồn lực và chi phí
Giảm bất định bằng hướng dẫn về ưu tiên, dịch vụ giao tiếp và chi tiết từng thành phần. Tạo tài liệu giữ hệ thống cập nhật (sơ đồ triển khai, bản vá, phiên bản phát hành) và runbook cho sự cố thường gặp và kinh doanh liên tục; tính cả chi phí gián tiếp như khả năng mở rộng tính năng và mở rộng tải.

#### Quản lý bàn giao và vòng đời dự án
Bắt đầu ở góc nhìn chiến lược rồi cung cấp đầu vào kỹ thuật chi tiết dần. Đặt chuẩn quy trình cho các giai đoạn, áp dụng toàn tổ chức, và đồng bộ các nhóm phụ thuộc: bảo mật, tuân thủ, hạ tầng, quản lý dự án, hỗ trợ.

#### Xử lý yêu cầu phi chức năng
NFR ảnh hưởng rộng tới toàn dự án, có thể giữ hoặc mất người dùng: bảo mật, sẵn sàng, độ trễ, bảo trì, logging, che dữ liệu nhạy cảm, hiệu năng, tin cậy, mở rộng, khả dụng. Sáu NFR phổ biến ở Hình 1.3 (chi tiết ở Ch3). Kiến trúc được xây dựng liên tục qua PoC và kiểm thử cho tới khi đạt chất lượng mong muốn.

### Solution architecture in the public cloud
*Từ sách, tr. 14–20*

Kiến trúc trên cloud đã thành 'bình thường mới'. Cloud giúp startup tăng trưởng mà không cần vốn đầu tư lớn ban đầu, và cho cái nhìn đầu-cuối về mọi thành phần: frontend, nền tảng phát triển, server, storage, database, tự động hóa, bàn giao và mạng.

- Public cloud: nhà cung cấp cho thuê máy ảo, ứng dụng, lưu trữ qua internet, theo nhu cầu, trả theo dùng (pay-as-you-go), giảm thời gian tài nguyên nằm không
- Ví như điện lưới: bật thì trả tiền theo số điện, tắt thì thôi, không cần biết cách phát điện
- Mô hình triển khai: private (một tổ chức sở hữu), public (nhiều khách thuê chung, có tùy chọn máy chủ vật lý riêng), hybrid, multi-cloud
- Kiến trúc public cloud: ảo hóa hoàn toàn, multi-tenancy cách ly ở mức phần mềm và mạng logic; VPC tương đương một data center logic; độ bền nhờ nhiều data center và sao chép dữ liệu
- Mô hình dịch vụ: IaaS, PaaS, SaaS và mô hình mới FaaS (serverless, ví dụ AWS Lambda)
- Cloud-native: scale theo nhu cầu, thiết kế phân tán, thay thế thành phần hỏng thay vì sửa; dùng dịch vụ managed (Lambda, DynamoDB)
- Nhà cung cấp chính: AWS, GCP, Azure, Alibaba Cloud; hạ tầng toàn cầu, free tier để học

#### Private, public, hybrid và multi-cloud
Private cloud (on-premises) thuộc riêng một tổ chức, là bản sao hoặc phần mở rộng của data center. Hybrid dành cho doanh nghiệp đang chuyển dần: còn ứng dụng cũ chưa lên cloud được, ứng dụng có license phải chạy tại chỗ, hoặc dữ liệu phải giữ tại chỗ vì tuân thủ; đôi khi đưa dev/test lên cloud và giữ production tại chỗ. Multi-cloud phân bổ workload cho nhiều nhà cung cấp để tận dụng thế mạnh từng bên hoặc theo kỹ năng của đội (chi tiết ở Ch5).

#### IaaS, PaaS, SaaS, FaaS
IaaS: nhà cung cấp lo compute, mạng, lưu trữ dưới dạng dịch vụ, khách hàng không phải lo làm mát, lắp đặt, an ninh vật lý. PaaS: thêm hệ điều hành, bảo trì và vá phần mềm nền, đội chỉ tập trung vào logic nghiệp vụ và dữ liệu. SaaS: phần mềm dùng ngay, trả tiền theo dịch vụ (ví dụ email). FaaS: chạy hàm theo sự kiện, nền của kiến trúc serverless (chi tiết ở Ch6).

#### Tư duy cloud-native
Kiến trúc on-premises xây cho hạ tầng cố định, thêm tài nguyên tốn thời gian, chi phí và công sức mua sắm. Cloud tính tiền theo dùng và scale tự động. Kiến trúc cloud-native liên tục tự động hóa khôi phục, mở rộng, tự phục hồi, HA, CI/CD, hạ tầng, và tối ưu chi phí, hiệu năng bằng các tính năng cloud mới.

#### Nhà cung cấp và dịch vụ
Bảng điều khiển AWS (Hình 1.5) cho thấy dải dịch vụ rộng; ví dụ EC2 tạo máy ảo trong vài phút. Ngoài hạ tầng còn có analytics, ML, blockchain, robotics, phát triển ứng dụng, email, bảo mật, giám sát, cảnh báo, giúp đội tiếp cận năng lực mới và rút ngắn time to market. Hạ tầng toàn cầu cho phép đặt ứng dụng gần người dùng.

## Hình trong sách (dựng lại)

### Hình 1.1. Vòng tròn kiến trúc giải pháp
```mermaid
mindmap
  root((Solution Architecture))
    Technology Selection
    Infrastructure Requirement
    End User Requirement
    Solution Maintenance
    Project Timeline
    Global Teams
    Business Requirement
    Global Compliances
    Budget
    Solution Implementation
```

### Hình 1.2. Các thuộc tính lợi ích của kiến trúc giải pháp
```mermaid
mindmap
  root((Solution Architecture))
    Market Opportunity
    Technology Values & Requirement
    Project Timeline
    Increased ROI
    Business Goal
    Budget
    Resourcing
    Target Dates
```

### Hình 1.3. Thuộc tính phi chức năng
```mermaid
mindmap
  root((Non-functional requirements))
    Disaster recovery
    Security & compliance
    High availability
    Scalability
    Application performance
    Network & request response latency
```

### Hình 1.4. Phân chia trách nhiệm theo mô hình điện toán
| Lớp | On-premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Application & Data | Khách hàng | Khách hàng | Khách hàng | Nhà cung cấp |
| OS & Runtime | Khách hàng | Khách hàng | Nhà cung cấp | Nhà cung cấp |
| Server & Virtualization | Khách hàng | Nhà cung cấp | Nhà cung cấp | Nhà cung cấp |
| Storage | Khách hàng | Nhà cung cấp | Nhà cung cấp | Nhà cung cấp |
| Network | Khách hàng | Nhà cung cấp | Nhà cung cấp | Nhà cung cấp |


## Ghi chú hiệu đính
- Sách xếp ISO 9001 vào nhóm y tế, thiết bị y tế, ô tô, hàng không. Thực ra ISO 9001 là chuẩn quản lý chất lượng chung cho mọi ngành; chuẩn chuyên biệt là ISO 13485 (thiết bị y tế), IATF 16949 (ô tô), AS9100 (hàng không).
- Sách viết 'HIPPA'; tên đúng là HIPAA (Health Insurance Portability and Accountability Act).
- Sách liệt kê động từ HTTP gồm 'UPDATE'; chuẩn HTTP dùng PUT hoặc PATCH để cập nhật.
- Sách nói SA hướng tới tự xây (in-house) thay vì mua công cụ bên thứ ba. Chương 2 (ràng buộc Technology) lại đặt câu hỏi build hay mua; thực tế đây là quyết định theo từng trường hợp.

## Checklist áp dụng
- [ ] Dùng 10 khía cạnh ở Hình 1.1 làm checklist khi nhận dự án mới
- [ ] Với khách hàng nước ngoài, xác định chuẩn tuân thủ theo vùng và ngành ngay từ thiết kế (ví dụ FISC cho tài chính Nhật, G-Cloud cho khu vực công Anh, GDPR)
- [ ] Phân loại dự án: nâng cấp hệ thống hiện có hay xây mới; với nâng cấp, đánh giá tái kiến trúc so với xây lại
- [ ] Đặt tiêu chí thành công gồm cả định tính (phản hồi người dùng) và định lượng (latency, thời gian tải, doanh số)
- [ ] Dùng bảng Hình 1.4 khi chọn mức dịch vụ để biết đội mình còn phải vận hành những lớp nào

## Dịch vụ cloud liên quan
- Amazon EC2
- AWS Lambda
- Amazon DynamoDB
- Amazon VPC

## Câu hỏi tự kiểm tra
1. 'Strategic' và 'transactional' trong định nghĩa SA khác nhau thế nào?
2. Hai tình huống chính để xây dựng kiến trúc giải pháp là gì? Khi nào nên xây lại thay vì tái kiến trúc?
3. Trong IaaS khách hàng còn quản lý những lớp nào? PaaS thì sao?
4. Ba đặc điểm cốt lõi của kiến trúc cloud-native theo chương này?
5. Kể tên 6 NFR trong Hình 1.3.

## Liên kết
- [[ch05-cloud-migration-and-hybrid-cloud-architecture-design|Ch5. Di chuyển lên cloud & kiến trúc hybrid]] — Tư duy cloud-native → migration

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
[[../README|Mục lục sách]] · [[ch02-solution-architects-in-an-organization|Ch2]] →
