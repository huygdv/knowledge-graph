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
status: partial   # ghi chú từ sách tr. 21–39, phần còn lại là tổng hợp
pages_read: 21–39
---

# Ch2. Solution Architects in an Organization
*Solution Architect trong tổ chức* · trang 21–53 · Nền tảng & vai trò

> **Ghi chú từ sách một phần** (tr. 21–39).

## Tóm tắt
SA hiểu nhu cầu và mục tiêu của tổ chức với tư cách một thành viên của đội; bên liên quan, quy trình, các nhóm và ban lãnh đạo đều định hình vai trò này. Ban điều hành dựa vào kinh nghiệm và quyết định của SA để hiểu tầm nhìn kỹ thuật. SA còn phải đánh giá rủi ro, lên kế hoạch giảm thiểu, quản lý chất lượng, có mặt suốt vòng đời từ thu thập yêu cầu tới ra mắt, và sau ra mắt có thể làm evangelist cùng đội sales.

## Khái niệm chính
`enterprise/solution/technical/cloud architect`, `specialist architect`, `stakeholder`, `PoC`, `agile`, `scrum`

## Cấu trúc chương
- Types of roles for a solution architect — *Từ sách*
- Understanding a solution architect's responsibilities — *Từ sách (một phần)*
- Solution architects in an agile organization — *Tổng hợp, chưa đối chiếu sách*

## Ý chính cần nhớ
- Kiến trúc sư chia hai nhóm: tổng quát (bề rộng) và chuyên sâu (chiều sâu); SA tổng quát phối hợp chuyên gia theo độ phức tạp dự án
- SA là cầu nối business và kỹ thuật, có mặt từ trước kickoff tới sau go-live
- NFR dễ bị bỏ quên khi đội chỉ lo tính năng; SA phải bảo vệ chúng
- 8 ràng buộc phụ thuộc lẫn nhau; scope creep là rủi ro lan rộng nhất
- Chọn công nghệ theo tiêu chí rõ ràng; PoC kiểm chứng bằng tập con chức năng quan trọng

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
*Từ sách (một phần), tr. 32–39*

SA là lãnh đạo kỹ thuật trong vai trò tiếp xúc khách hàng; nhiệm vụ chính là biến tầm nhìn kinh doanh thành giải pháp kỹ thuật và làm cầu nối giữa business và kỹ thuật. Ở công ty tư vấn, SA thường gắn với một dự án và khách hàng; ở công ty sản phẩm, SA làm với nhiều khách hàng để hướng dẫn và review thiết kế.

- Trước kickoff: cùng business chuẩn bị và đánh giá tài liệu đề xuất (sách gọi là RFR – request for response)
- Sau kickoff: phân tích tính khả thi, định nghĩa NFR, hiểu ràng buộc, chọn công nghệ qua PoC
- Trong phát triển: kèm cặp đội, điều chỉnh theo nhu cầu kỹ thuật và kinh doanh
- Sau ra mắt: kiểm tra ứng dụng đạt NFR, xác định vòng lặp tiếp theo từ phản hồi người dùng
- Mô hình trách nhiệm (Hình 2.2) gồm 8 nhóm việc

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

#### Làm PoC và prototype (một phần)
Phần thú vị nhất của vai trò. PoC đánh giá các stack bằng một tập con chức năng quan trọng để quyết định công nghệ; vòng đời ngắn, chỉ chuyên gia trong đội hoặc tổ chức review. Phần còn lại của mục này ở tr. 40 trở đi, chưa có ảnh.

> Chưa có ảnh tr. 40–43: phần còn lại của PoC/prototype, thiết kế và đồng hành tới bàn giao, vận hành sau ra mắt, vai trò technology evangelist.

### Solution architects in an agile organization
*Tổng hợp, chưa đối chiếu sách*

Trong tổ chức agile, kiến trúc tiến hóa dần thay vì thiết kế toàn bộ trước (big design up front). SA tham gia các nghi thức Scrum, giữ 'đường ray' kiến trúc và để đội tự quyết trong phạm vi đó.

- Agile manifesto: cá nhân & tương tác, phần mềm chạy được, hợp tác khách hàng, đáp ứng thay đổi
- Scrum: sprint planning, daily, review, retrospective
- Waterfall phù hợp khi yêu cầu cố định và chi phí thay đổi rất cao
- Agile architecture: quyết định ở 'thời điểm có trách nhiệm cuối cùng', ghi lại bằng ADR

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

## Checklist áp dụng
- [ ] Dùng bộ câu hỏi 8 nhóm NFR (Hình 2.3) làm template cho buổi workshop yêu cầu
- [ ] Dùng bộ câu hỏi 8 ràng buộc (Hình 2.4) ở buổi kickoff và ghi câu trả lời vào tài liệu kiến trúc
- [ ] Lập bản đồ stakeholder nội bộ và bên ngoài cho dự án hiện tại
- [ ] Trong đội nhỏ, xác định rõ ai kiêm vai trò technical architect và ai liên lạc với các vai trò chuyên sâu
- [ ] Viết tiêu chí lựa chọn công nghệ trước khi so sánh phương án

## Câu hỏi tự kiểm tra
1. Enterprise architect và solution architect khác nhau ở mức nào?
2. Technical architect chịu trách nhiệm gì về API?
3. RPO và RTO khác nhau thế nào?
4. Kể 8 nhóm NFR và một câu hỏi cho mỗi nhóm.
5. Vì sao scope creep ảnh hưởng tới mọi ràng buộc khác?

## Liên kết
- [[ch18-solution-architecture-document|Ch18. Tài liệu kiến trúc giải pháp (SAD)]] — Trách nhiệm SA → tài liệu SAD
- [[ch19-learning-soft-skills-to-become-a-better-solution-architect|Ch19. Kỹ năng mềm của Solution Architect]] — Vai trò SA → kỹ năng mềm

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch01-the-meaning-of-solution-architecture|Ch1]] · [[../README|Mục lục sách]] · [[ch03-attributes-of-the-solution-architecture|Ch3]] →
