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
status: read   # ghi chú từ sách, tr. 21–51
pages_read: 21–51
---

# Ch2. Solution Architects in an Organization
*Solution Architect trong tổ chức* · trang 21–53 · Nền tảng & vai trò

> **Đã có ghi chú từ sách** (tr. 21–51).

## Tóm tắt
SA hiểu nhu cầu và mục tiêu của tổ chức với tư cách một thành viên của đội; bên liên quan, quy trình, các nhóm và ban lãnh đạo đều định hình vai trò này. Ban điều hành dựa vào kinh nghiệm và quyết định của SA để hiểu tầm nhìn kỹ thuật. SA còn phải đánh giá rủi ro, lên kế hoạch giảm thiểu, quản lý chất lượng, có mặt suốt vòng đời từ thu thập yêu cầu tới ra mắt, và sau ra mắt có thể làm evangelist cùng đội sales.

## Khái niệm chính
`enterprise/solution/technical/cloud architect`, `specialist architect`, `stakeholder`, `PoC`, `agile`, `scrum`

## Cấu trúc chương
- Types of roles for a solution architect — *Từ sách*
- Understanding a solution architect's responsibilities — *Từ sách*
- Solution architects in an agile organization — *Từ sách*

## Ý chính cần nhớ
- Kiến trúc sư chia hai nhóm: tổng quát (bề rộng) và chuyên sâu (chiều sâu); SA tổng quát phối hợp chuyên gia theo độ phức tạp dự án
- SA là cầu nối business và kỹ thuật, có mặt từ trước kickoff tới sau go-live
- NFR dễ bị bỏ quên khi đội chỉ lo tính năng; SA phải bảo vệ chúng
- 8 ràng buộc phụ thuộc lẫn nhau; scope creep là rủi ro lan rộng nhất
- Chọn công nghệ theo tiêu chí rõ ràng; PoC kiểm chứng bằng tập con chức năng quan trọng
- Vòng đời bàn giao là vòng lặp 8 bước; SA sở hữu tài liệu chuẩn, high-level design, tích hợp, giám sát, ưu nhược lựa chọn và yêu cầu tuân thủ
- Kiến trúc agile = giảm chi phí thay đổi + ghép lỏng + tự động hóa, không phải thiết kế qua loa

## Nội dung theo mục

### Types of roles for a solution architect
*Từ sách, tr. 22–32*

Dự án nhỏ có thể không cần SA, nhưng dự án lớn bắt buộc phải có người chuyên trách, và thành bại của kế hoạch phụ thuộc vào SA. Kiến trúc sư chia hai nhóm: tổng quát có bề rộng nhiều miền, chuyên sâu có chiều sâu một lĩnh vực (big data, bảo mật, mạng). SA tổng quát phối hợp với chuyên gia theo yêu cầu và độ phức tạp của dự án; vai trò có thể chồng lấn tùy cơ cấu tổ chức.

- Tổng quát: Enterprise SA, Solution Architect, Technical Architect, Cloud Architect, Architect Evangelist
- Chuyên sâu: Infrastructure, Network, Data, Machine Learning, Security, DevOps Architect
- Ngoài ra còn migration architect, storage architect… tùy tổ chức
- Một người có thể kiêm nhiều vai trò, hoặc nhiều SA có trách nhiệm chồng lấn

#### Enterprise solution architect
Định ra best practice, văn hóa và công nghệ phù hợp; cùng bên liên quan, chuyên gia và lãnh đạo xây chiến lược IT khớp với quy tắc kinh doanh. Lập kế hoạch dài hạn, chốt công nghệ công ty dùng và đảm bảo dùng nhất quán. Thường kiêm business architecture (chức danh business architect): biến chiến lược thành hành động thực thi được.

#### Solution architect
Thiết kế tổng thể hệ thống và cách các hệ thống tích hợp giữa các nhóm; làm rõ kết quả mong đợi với business và mục tiêu bàn giao cho đội kỹ thuật. Kết nối các nhóm để tránh vấn đề phát sinh muộn, định nghĩa giám sát và cảnh báo cho vận hành sau ra mắt, tư vấn ước lượng nguồn lực, chi phí, thời gian. Ở mức chiến thuật hơn enterprise architect, đôi khi kiêm vai trò đó.

#### Technical architect
Còn gọi là application hoặc software architect; chịu trách nhiệm thiết kế và phát triển phần mềm, chi tiết kỹ thuật cho đội. Lo chi tiết thiết kế API, hiệu năng và khả năng scale của API; đảm bảo phần mềm nhất quán với chuẩn tổ chức và dễ tích hợp với ứng dụng khác. Là đầu mối kỹ thuật, xử lý sự cố, kèm cặp đội. Ở dự án nhỏ, kỹ sư senior thường kiêm vai trò này.

#### Cloud architect
Vai trò hình thành trong thập kỷ gần đây và đang rất cần. Lập kế hoạch, thiết kế môi trường cloud, triển khai và quản lý chiến lược cloud. Với doanh nghiệp có hệ thống cũ: chiến lược migration và kiến trúc hybrid, cách on-premises kết nối với cloud. Với startup: thiết kế cloud-native, trả theo dùng, tận dụng tự động hóa. Cloud là phần thiết yếu của chiến lược doanh nghiệp.

#### Architect evangelist
Còn gọi là technology evangelist: chuyên gia giúp khách hàng ra quyết định khi áp dụng nền tảng phức tạp. Thiết kế theo yêu cầu khách hàng để giải quyết điểm đau, là cố vấn tin cậy cho khách hàng và đối tác, thúc đẩy doanh thu. Viết blog, whitepaper, nói ở hội nghị, tổ chức workshop; cần kỹ năng viết và nói tốt.

#### Infrastructure architect
Tập trung vào thiết kế hạ tầng IT doanh nghiệp, bảo mật và vận hành data center. Quy hoạch toàn bộ tài nguyên IT từ server lưu trữ tới máy trạm; lập kế hoạch mua sắm và dựng hạ tầng; định chuẩn phần mềm, vá lỗi, cập nhật; lo bảo mật hạ tầng, DR và backup. Bài toán mùa cao điểm thương mại điện tử (Thanksgiving, Boxing Day, Diwali) có thể gấp 10 lần bình thường, nên dùng cloud để scale theo nhu cầu thay vì để máy chủ nằm không cả năm.

#### Network architect
Kết nối doanh nghiệp có nhiều văn phòng hoặc cửa hàng: thiết kế LAN, WAN, internet, intranet; đảm bảo độ trễ thấp, hiệu năng cao; kết nối an toàn qua VPN. Cùng đội bảo mật thiết kế firewall, giám sát mạng bằng packet monitoring, port scanning, IDS/IPS. Cần hiểu topology, cân bằng tải, DNS routing.

#### Data architect
Định ra quy tắc, chính sách, chuẩn và mô hình cho dữ liệu; thiết kế data model, data lake để đo KPI và chuyển đổi dữ liệu; đảm bảo chất lượng dữ liệu. Phục vụ lãnh đạo (BI), business analyst (data warehouse), data engineer (ETL), data scientist (ML), đội phát triển. Trách nhiệm: chọn database, kho có cấu trúc và phi cấu trúc, xử lý streaming và batch, data lake tập trung, schema quan hệ, data warehouse, datamart, bảo mật, mã hóa và tuân thủ dữ liệu.

#### Machine learning architect
Đưa ML vào stack doanh nghiệp bằng tư duy hệ thống; chọn công cụ ML/AI; kiến trúc dữ liệu cho ML; điều chỉnh stack hiện có để tích hợp ML; vận hành ML với giám sát và cải tiến liên tục. Không phải bài toán nào cũng giải bằng AI/ML.

#### Security architect
Bảo mật là ưu tiên hàng đầu; sự cố có thể làm mất niềm tin và kéo theo rắc rối pháp lý. Tuân thủ SOC 2, PCI, HIPAA. Trách nhiệm: triển khai bảo mật mạng và máy tính; kiểm thử lỗ hổng, phân tích rủi ro, audit; duyệt firewall, VPN, router; kiểm thử quy trình bảo mật; hướng dẫn đội bảo mật; đảm bảo tuân thủ và mã hóa dữ liệu.

#### DevOps architect
Tự động hóa là bắt buộc để nhanh và giảm lỗi người. Định nghĩa CI/CD; tự động hóa triển khai hạ tầng bằng Infrastructure as Code (Chef, Puppet, Ansible, Terraform); giám sát và cảnh báo tự động; lên kế hoạch DR qua phương thức triển khai. RPO là lượng dữ liệu mất mà tổ chức chấp nhận được; RTO là thời gian ứng dụng được phép mất để khôi phục.

### Understanding a solution architect's responsibilities
*Từ sách, tr. 32–43*

SA là lãnh đạo kỹ thuật trong vai trò tiếp xúc khách hàng; nhiệm vụ chính là biến tầm nhìn kinh doanh thành giải pháp kỹ thuật và làm cầu nối giữa business và kỹ thuật. Ở công ty tư vấn, SA thường gắn với một dự án và khách hàng; ở công ty sản phẩm, SA làm với nhiều khách hàng để hướng dẫn và review thiết kế.

- Trước kickoff: cùng business chuẩn bị và đánh giá tài liệu đề xuất (sách gọi là RFR – request for response)
- Sau kickoff: phân tích tính khả thi, định nghĩa NFR, hiểu ràng buộc, chọn công nghệ qua PoC
- Trong phát triển: kèm cặp đội, điều chỉnh theo nhu cầu kỹ thuật và kinh doanh
- Sau ra mắt: kiểm tra ứng dụng đạt NFR, xác định vòng lặp tiếp theo từ phản hồi người dùng
- Mô hình trách nhiệm (Hình 2.2) gồm 8 nhóm việc
- Vòng đời bàn giao 8 bước (Hình 2.5) là vòng lặp: phản hồi sau go-live sinh yêu cầu mới
- Sau ra mắt: scale, HA, chạy DR theo RTO/RPO, điều chỉnh NFR theo hành vi người dùng

#### Phân tích yêu cầu người dùng
Yêu cầu kinh doanh là trung tâm và lúc đầu thường còn thô. Nên có SA tham gia ngay khi viết tài liệu yêu cầu để tiết kiệm công sức. Phân tích yêu cầu là kỹ năng then chốt: SA cần kỹ năng của business analyst, hiểu miền nghiệp vụ, làm việc với product manager và giúp phát hiện yêu cầu ẩn mà người không làm kỹ thuật bỏ sót.

#### Định nghĩa yêu cầu phi chức năng
NFR không hiện ra trực tiếp nhưng thiếu chúng thì trải nghiệm và kinh doanh bị ảnh hưởng. Hình 2.3 có 8 nhóm: hiệu năng, bảo mật và tuân thủ, khả năng khôi phục, khả năng bảo trì, độ tin cậy, tính sẵn sàng, scalability, usability; mỗi nhóm đi kèm câu hỏi cụ thể (xem mục Hình). Dự án có thể có NFR riêng, ví dụ độ rõ giọng cho call center. NFR dễ bị trôi khi đội chỉ lo tính năng; SA phải truyền đạt tầm quan trọng của NFR và đảm bảo chúng được hiện thực.

#### Làm việc với các bên liên quan
Stakeholder là bất kỳ ai có lợi ích trực tiếp hay gián tiếp: nội bộ (đội dự án, nhà tài trợ, nhân viên, lãnh đạo) và bên ngoài (khách hàng, nhà cung cấp, đối tác, cổ đông, kiểm toán, cơ quan nhà nước). Mỗi bên hiểu cùng vấn đề theo ngữ cảnh riêng (developer nhìn theo mã, kiểm toán nhìn theo tuân thủ). SA cần kỹ năng giao tiếp và đàm phán, lấp khoảng cách giữa business (nhìn tính năng) và đội kỹ thuật (nghiêng về phi chức năng), vì khoảng cách này thường là nguyên nhân thất bại.

#### Xử lý ràng buộc kiến trúc
Tám ràng buộc ở Hình 2.4 (chi phí, chất lượng, thời gian, phạm vi, công nghệ, rủi ro, nguồn lực, tuân thủ) phụ thuộc lẫn nhau: nhấn mạnh một cái sẽ đẩy cái khác lên. Ví dụ: cắt nguồn lực để tiết kiệm làm chậm tiến độ; ép lịch với ít người làm giảm chất lượng, kéo theo chi phí sửa lỗi. Scope creep là tình huống khó nhất vì ảnh hưởng mọi ràng buộc; kiểm soát được nó giúp giao đúng hạn. Có thể có ràng buộc riêng như nơi lưu trữ dữ liệu theo luật quốc gia.

#### Lựa chọn công nghệ
Phần phức tạp nhất của vai trò. SA cần bề rộng lẫn chiều sâu kiến thức; đặt tiêu chí lựa chọn dựa trên yêu cầu chức năng và NFR, xét khả năng tích hợp với framework và API, hiệu năng, bảo mật. Công nghệ được chọn phải đáp ứng hiện tại và mở rộng được cho tương lai.

#### Làm PoC và prototype
Phần thú vị nhất của vai trò. PoC đánh giá các stack bằng một tập con chức năng quan trọng để quyết định công nghệ; vòng đời ngắn, chỉ chuyên gia nội bộ review. Sau PoC, SA có thể làm prototype trên stack đã chọn để trình diễn cho khách hàng và xin ngân sách. Cả hai còn xa mới tới mức production-ready vì chức năng hạn chế.

#### Thiết kế và đồng hành tới bàn giao
Thiết kế dựa trên yêu cầu chức năng, NFR, ràng buộc và công nghệ đã chọn; trong agile đây là vòng lặp vì yêu cầu thay đổi. Thiết kế phải bền với tương lai: tải tăng 10 lần vẫn scale được mà không đổi lớn kiến trúc; công nghệ mới (ML, blockchain) vẫn gắn thêm được, ví dụ thêm gợi ý sản phẩm bằng AI trên dữ liệu thương mại điện tử sẵn có. Tránh thay đổi yêu cầu quá đột ngột, có kế hoạch giảm rủi ro. Ví dụ thiết kế bền: microservices ghép lỏng qua REST API. SA đi cùng mọi giai đoạn của vòng đời bàn giao (Hình 2.5) và sở hữu chính 8 việc: tài liệu chuẩn giải pháp, thiết kế high-level, tích hợp liên hệ thống, phân giai đoạn, cách triển khai, cách giám sát và cảnh báo, ưu nhược của từng lựa chọn, yêu cầu audit và tuân thủ. Ngoài ra hỗ trợ PM ước lượng nguồn lực, chi phí, mốc, kế hoạch phát hành và hỗ trợ.

#### Đảm bảo vận hành sau ra mắt
Biết cách scale khi người dùng tăng và giữ HA mà không ảnh hưởng trải nghiệm. Khi có sự cố, hướng dẫn đội hạ tầng, hỗ trợ IT, triển khai chạy kế hoạch DR và đáp ứng RPO (lượng dữ liệu được phép mất, ví dụ 15 phút dữ liệu) và RTO (thời gian để chạy lại). Khi chậm do tải tăng: scale ngang để gỡ nút cổ chai ứng dụng, scale dọc cho nút cổ chai database. Điều chỉnh NFR theo hành vi người dùng thực tế, ví dụ người dùng rời trang nếu tải quá 3 giây.

#### Làm technology evangelist
Phần hào hứng nhất: tăng mức áp dụng sản phẩm qua diễn đàn công khai, blog về cách triển khai, workshop trình diễn lợi ích. Tạo sự ủng hộ rộng và góp phần lập chuẩn; cần đam mê công nghệ, nói trước công chúng và viết tốt.

### Solution architects in an agile organization
*Từ sách, tr. 43–50*

Trong thị trường cạnh tranh, tổ chức phải đổi nhanh và giao kết quả sớm; điều đó chỉ khả thi khi mọi bộ phận, kể cả kiến trúc, đều linh hoạt. SA cần tư duy agile và cách bàn giao nhanh bằng việc làm việc liên tục với các bên.

- Agile làm việc theo timebox, chu kỳ ngắn, lặp dần thay vì giao cả sản phẩm một lần
- Khách hàng và các bên tham gia mọi giai đoạn; phản hồi được đưa ngay vào yêu cầu
- Phá tư duy silo, cả đội hướng một mục tiêu; công cụ phổ biến: JIRA, VersionOne, Rally
- Kiến trúc agile: lặp tái kiến trúc theo nguyên tắc inspect and adapt, không phải nộp toàn bộ thiết kế ngay

#### Vì sao cần agile
Doanh nghiệp hướng khách hàng lấy phản hồi thường xuyên để mở rộng tập người dùng, trong khi mọi thứ đều ưu tiên cao. Ban lãnh đạo bỏ vốn cần minh bạch về ngân sách và tiến độ; SA lấy niềm tin bằng cách cho thấy sản phẩm tăng dần qua từng bản demo, với phát triển và kiểm thử trong cùng một chu kỳ.

#### Bốn giá trị của Agile Manifesto
Con người và tương tác hơn quy trình và công cụ (công cụ hỗ trợ, nhưng việc giao dự án dựa vào con người và sự cộng tác). Phần mềm chạy được hơn tài liệu đầy đủ (vẫn cần tài liệu, nhưng chỉ phần thiết yếu cho việc giao liên tục). Cộng tác với khách hàng hơn đàm phán hợp đồng (hợp đồng trọn gói hay theo giờ trước đây để khách đứng ngoài, tới lúc ra mắt thì thị trường đã đổi). Đáp ứng thay đổi hơn bám kế hoạch (sprint 1–3 tuần, thay đổi được nhận và thể hiện ở buổi demo).

#### Quy trình và vai trò Scrum
Sprint thường 2 tuần (1–3 tuần): phân tích, phát triển, kiểm thử và giao một tính năng chạy được. Yêu cầu viết thành user story theo persona khách hàng. Scrum team gồm product owner, Scrum Master và đội phát triển (analyst, technical architect, kỹ sư, tester, kỹ sư triển khai). Scrum Master điều phối nghi thức, gỡ vướng và phối hợp với SA cho các trở ngại kỹ thuật. Product owner là người của business đại diện khách hàng, đặt ưu tiên; SA giữ tầm nhìn business khớp với góc nhìn kỹ thuật. Đội phát triển là đội đa chức năng, giao tăng dần.

#### Nghi thức Scrum
Backlog grooming: PO, SA và business thảo luận, ưu tiên story và thống nhất phạm vi sprint. Sprint planning: Scrum Master giao story đã grooming theo năng lực đội. Daily standup: khoảng 15 phút, nêu việc hôm qua, kế hoạch hôm nay, vướng mắc; là kênh SA làm việc với đội. Sprint demo: các bên xem kết quả, chấp nhận hoặc từ chối story; SA kiểm tra yêu cầu chức năng và NFR. Sprint retrospective: cuối sprint, nhìn lại điều tốt, điều cần giữ và cần cải thiện.

#### Công cụ và thuật ngữ
Planning poker: ước lượng story point bằng so sánh độ phức tạp. Burndown chart: theo dõi phần việc còn lại trong sprint và dùng lại để ước lượng tốt hơn. Product backlog: epic (yêu cầu cấp cao) tách thành user story, rồi đội tách thành task. Sprint board: story của sprint hiện tại, minh bạch tiến độ. Definition of Done do SA và PO đặt cùng các bên: code được review chéo, có unit test, đủ tài liệu về luồng code và thiết kế API, chất lượng và cách viết code đạt chuẩn của đội và tổ chức.

#### Agile và waterfall
Waterfall xoay quanh dự án và tài liệu, khách hàng chỉ tham gia cuối; phù hợp khi yêu cầu rõ ràng và thứ tự bàn giao đã biết. Agile hợp với công ty cần theo kịp thị trường, chịu áp lực khách hàng và cần ra bản sớm: giao từng phần nhỏ chất lượng cao, mỗi sprint có bản có thể phát hành, có checkpoint mỗi sprint, khách hàng cùng PO xem sản phẩm liên tục. Waterfall chu kỳ dài, ít chỗ cho thay đổi và thiếu checkpoint nên khó biết có đúng hạn.

#### Kiến trúc agile
Ngộ nhận thường gặp: kiến trúc quá phức tạp cho agile, phải nộp thiết kế ngay trong sprint tới, hoặc kiến trúc agile không đủ vững và không kiểm thử được. Thực tế, nền móng của kiến trúc agile là giảm chi phí thay đổi, chất vấn để cắt yêu cầu không cần thiết, và có khung để đảo ngược nhanh yêu cầu sai. SA làm prototype để giảm rủi ro, cân bằng nhu cầu các bên, thiết kế ghép lỏng; ưu tiên interface tách rời và mở rộng được, tự động hóa, triển khai nhanh với pipeline và test tự động, giám sát.

## Hình trong sách (dựng lại)

### Hình 2.1. Các loại kiến trúc sư
**Tổng quát**
- Enterprise Solution Architect: chiến lược tổ chức, business architecture
- Solution Architect: thiết kế giải pháp, tích hợp hệ thống
- Technical Architect: thiết kế và phát triển phần mềm
- Cloud Architect: chiến lược cloud, migration
- Architect Evangelist: đại diện sản phẩm, nội dung kỹ thuật, diễn thuyết

**Chuyên sâu**
- Infrastructure Architect: thiết kế hạ tầng, chuẩn hóa và vá phần mềm
- Network Architect: thiết kế mạng, chiến lược và vận hành
- Data Architect: data engineering và phân tích, data science
- Security Architect: an ninh mạng, tuân thủ
- DevOps Architect: tự động hóa, CI, CD


### Hình 2.2. Mô hình trách nhiệm của SA
```mermaid
mindmap
  root((Solution Architect Responsibilities))
    Analyze functional requirement
    Define non-functional requirement
    Understand and engage stakeholders
    Understand constraints
    Technology selection
    Prototyping and proof-of-concept
    Solution design and delivery
    Solution scaling and technology evangelist
```

### Hình 2.3. 8 nhóm NFR và câu hỏi gợi ý
**Hiệu năng**
- Thời gian tải với người dùng là bao nhiêu?
- Xử lý độ trễ mạng thế nào?

**Bảo mật và tuân thủ**
- Chặn truy cập trái phép thế nào?
- Chống tấn công độc hại ra sao?
- Đáp ứng luật địa phương và yêu cầu audit thế nào?

**Khả năng khôi phục**
- Khôi phục sau sự cố ngừng dịch vụ thế nào?
- Rút ngắn thời gian khôi phục ra sao?
- Lấy lại dữ liệu bị mất thế nào?

**Khả năng bảo trì**
- Giám sát và cảnh báo thế nào?
- Hỗ trợ ứng dụng ra sao?

**Độ tin cậy**
- Làm sao ứng dụng chạy ổn định nhất quán?
- Phát hiện và sửa lỗi bất thường thế nào?

**Tính sẵn sàng**
- Đảm bảo HA thế nào?
- Làm ứng dụng chịu lỗi ra sao?

**Scalability**
- Đáp ứng nhu cầu tài nguyên tăng dần thế nào?
- Scale khi tải tăng đột biến ra sao?

**Usability**
- Đơn giản hóa cách dùng thế nào?
- Trải nghiệm liền mạch ra sao?
- Tiếp cận được với nhiều nhóm người dùng?


### Hình 2.4. 8 ràng buộc kiến trúc và câu hỏi gợi ý
**Chi phí**
- Có bao nhiêu ngân sách?
- ROI kỳ vọng là gì?

**Chất lượng**
- Kết quả phải khớp yêu cầu chức năng và phi chức năng tới mức nào?
- Đảm bảo và theo dõi chất lượng thế nào?

**Thời gian**
- Khi nào phải giao?
- Có linh hoạt về thời hạn không?

**Phạm vi**
- Kỳ vọng chính xác của business và khách hàng?
- Xử lý khoảng trống yêu cầu thế nào?

**Công nghệ**
- Dùng được công nghệ nào?
- Công nghệ cũ và mới linh hoạt tới đâu?
- Tự xây hay mua?

**Rủi ro**
- Điều gì có thể hỏng và giảm thiểu thế nào?
- Mức chấp nhận rủi ro của các bên?

**Nguồn lực**
- Cần gì để hoàn thành?
- Ai sẽ triển khai?

**Tuân thủ**
- Yêu cầu pháp lý địa phương nào ảnh hưởng?
- Yêu cầu audit và chứng nhận nào?


### Hình 2.5. Vòng đời bàn giao giải pháp
```mermaid
flowchart LR
  S0["Business Requirement and Vision"]
  S1["Requirement Analysis and Technical Vision"]
  S2["Prototyping and Recommendation"]
  S3["Solution Design"]
  S4["Development"]
  S5["Integration and Testing"]
  S6["Implementation"]
  S7["Operations and Maintenance"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
  S6 --> S7
  S7 --> S0
```

### Bảng so sánh agile và waterfall (tổng hợp từ tr. 48–49)
| Tiêu chí | Agile | Waterfall |
|---|---|---|
| Trọng tâm | Giá trị kinh doanh, cộng tác khách hàng | Dự án và tài liệu |
| Khách hàng tham gia | Mọi bước, xem demo mỗi sprint | Chủ yếu ở cuối |
| Chu kỳ | Sprint 1–3 tuần, bản có thể phát hành mỗi sprint | Dài, sản phẩm cuối mới thấy |
| Checkpoint | Mỗi sprint | Thưa, khó biết có đúng hạn |
| Phù hợp khi | Thị trường thay đổi, cần ra bản sớm | Yêu cầu rõ, thứ tự bàn giao cố định |


## Đoạn bạn đã tô (diễn giải)
- Enterprise architect định ra best practice, văn hóa, công nghệ phù hợp và cùng các bên xây chiến lược IT khớp quy tắc kinh doanh
- Solution architect thiết kế tổng thể và cách các hệ thống tích hợp; làm rõ kết quả mong đợi và mục tiêu bàn giao
- Technical architect (application/software architect) chịu trách nhiệm thiết kế, phát triển phần mềm, lo hiệu năng và scale của API, giữ chuẩn và khả năng tích hợp
- Cloud architect thiết kế cloud-native cho startup; cloud là phần bắt buộc của chiến lược doanh nghiệp
- Infrastructure architect: thiết kế hạ tầng, bảo mật, vận hành data center; quy hoạch tài nguyên IT; chuẩn phần mềm, vá lỗi, cập nhật; DR và backup
- Network architect: kết nối doanh nghiệp nhiều địa điểm; LAN, WAN, internet, intranet; độ trễ thấp, hiệu năng cao
- Data architect: quy tắc, chính sách, chuẩn, mô hình dữ liệu và danh sách trách nhiệm từ chọn database tới tuân thủ dữ liệu
- Năm trách nhiệm của ML architect, từ tư duy hệ thống tới vận hành ML liên tục
- Security architect: SOC 2, PCI, HIPAA và danh sách trách nhiệm bảo mật
- DevOps architect: IaC, DR qua phương thức triển khai, định nghĩa RPO và RTO
- Phân tích yêu cầu là kỹ năng then chốt; SA cần kỹ năng business analyst và giúp phát hiện yêu cầu ẩn
- NFR gồm hiệu năng, độ trễ, scale, HA, DR; SA chịu trách nhiệm truyền đạt và đảm bảo NFR được hiện thực
- Stakeholder là bất kỳ ai có lợi ích trực tiếp hoặc gián tiếp; mỗi bên hiểu vấn đề theo ngữ cảnh riêng; khoảng cách giao tiếp là nguyên nhân thất bại
- Ràng buộc: cân bằng đánh đổi (cắt chi phí ảnh hưởng tiến độ; ít nguồn lực làm giảm chất lượng và tăng chi phí sửa lỗi); kiểm soát scope creep giúp giao đúng hạn

## Ghi chú hiệu đính
- Sách dùng 'RFR (request for response)' cho tài liệu giai đoạn ủ dự án. Thuật ngữ phổ biến là RFI, RFP, RFQ (xem Ch18).
- Sách lại viết 'HIPPA'; tên đúng là HIPAA.
- Sách mô tả CI là build và test tự động trước khi merge vào repo trung tâm. Thực tế CI chạy cả trên pull request lẫn sau khi merge vào nhánh chính.
- Tr. 40 dẫn tới 'Figure 4.5' cho vòng đời bàn giao; hình thực tế là Hình 2.5.
- Sách gọi 'sprint retrospect'; thuật ngữ chuẩn của Scrum là sprint retrospective.
- Sách chỉ nêu 4 giá trị của Agile Manifesto; bản gốc còn 12 nguyên tắc đi kèm.

## Checklist áp dụng
- [ ] Dùng bộ câu hỏi 8 nhóm NFR (Hình 2.3) làm template cho buổi workshop yêu cầu
- [ ] Dùng bộ câu hỏi 8 ràng buộc (Hình 2.4) ở buổi kickoff và ghi câu trả lời vào tài liệu kiến trúc
- [ ] Lập bản đồ stakeholder nội bộ và bên ngoài cho dự án hiện tại
- [ ] Trong đội nhỏ, xác định rõ ai kiêm vai trò technical architect và ai liên lạc với các vai trò chuyên sâu
- [ ] Viết tiêu chí lựa chọn công nghệ trước khi so sánh phương án
- [ ] Đưa 8 việc SA sở hữu khi thiết kế (tr. 42) thành checklist cho tài liệu thiết kế của đội
- [ ] Viết Definition of Done cho đội theo 5 tiêu chí ở tr. 48 rồi bổ sung tiêu chí NFR (hiệu năng, bảo mật)
- [ ] Mỗi sprint demo, kiểm tra cả NFR chứ không chỉ tính năng

## Câu hỏi tự kiểm tra
1. Enterprise architect và solution architect khác nhau ở mức nào?
2. Technical architect chịu trách nhiệm gì về API?
3. RPO và RTO khác nhau thế nào?
4. Kể 8 nhóm NFR và một câu hỏi cho mỗi nhóm.
5. Vì sao scope creep ảnh hưởng tới mọi ràng buộc khác?
6. Bốn giá trị của Agile Manifesto là gì?
7. Khi nào waterfall phù hợp hơn agile?
8. Kể các tiêu chí Definition of Done mà sách gợi ý.

## Liên kết
- [[ch18-solution-architecture-document|Ch18. Tài liệu kiến trúc giải pháp (SAD)]] — Trách nhiệm SA → tài liệu SAD
- [[ch19-learning-soft-skills-to-become-a-better-solution-architect|Ch19. Kỹ năng mềm của Solution Architect]] — Vai trò SA → kỹ năng mềm

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch01-the-meaning-of-solution-architecture|Ch1]] · [[../README|Mục lục sách]] · [[ch03-attributes-of-the-solution-architecture|Ch3]] →
