---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 8
title: "Security Considerations"
title_vi: "Bảo mật"
part: P4 - Architecture Pillars
pages: 229-269
tags: [solution-architecture, iam, sso, saml, oauth-oidc, jwt, owasp]
related: [ch03, ch12]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch8. Security Considerations
*Bảo mật* · trang 229–269 · 5 trụ cột kiến trúc

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Nguyên tắc bảo mật kiến trúc (kiểm soát xác thực/phân quyền, bảo mật mọi tầng, giảm blast radius, giám sát & audit, tự động hoá, bảo vệ dữ liệu, ứng phó sự cố), IAM & SSO, web security, hardening hạ tầng, bảo vệ dữ liệu, compliance và mô hình shared responsibility trên cloud.

## Khái niệm chính
`IAM`, `SSO`, `SAML`, `OAuth/OIDC`, `JWT`, `OWASP`, `IDS/IPS`, `encryption at rest/in transit`, `compliance`, `shared responsibility`

## Cấu trúc chương
- Designing principles for architectural security — *Tổng hợp, chưa đối chiếu với sách*
- Selecting technology for architectural security — *Tổng hợp, chưa đối chiếu với sách*
- Security and compliance certifications — *Tổng hợp, chưa đối chiếu với sách*
- The cloud's shared security responsibility model — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Defense in depth: không dựa vào một lớp bảo vệ
- Định danh là vành đai mới trên cloud
- Trách nhiệm chung — cấu hình sai là rủi ro số một

## Nội dung theo mục

### Designing principles for architectural security
*Tổng hợp, chưa đối chiếu với sách*

Nguyên tắc bảo mật kiến trúc: kiểm soát xác thực/phân quyền chặt, bảo mật ở mọi lớp, giảm blast radius, giám sát và audit mọi thứ, tự động hóa kiểm soát, bảo vệ dữ liệu, và chuẩn bị ứng phó sự cố.

- Least privilege, phân tách nhiệm vụ
- Tách tài khoản/môi trường để giới hạn blast radius
- Log tập trung, không thể sửa
- Policy as code, kiểm tra tự động
- Playbook ứng phó sự cố được diễn tập

### Selecting technology for architectural security
*Tổng hợp, chưa đối chiếu với sách*

Chọn công nghệ bảo mật theo lớp. Định danh: IAM, SSO, federation (Kerberos, Active Directory, SAML, OAuth 2.0/OpenID Connect, JWT). Web: chống lỗ hổng OWASP Top 10, WAF. Ứng dụng & hạ tầng: hardening, secure coding, firewall, IDS/IPS. Dữ liệu: phân loại, mã hóa khi lưu và khi truyền.

- SAML: SSO doanh nghiệp dựa trên XML; OIDC: định danh trên nền OAuth 2.0 cho web/mobile
- OAuth 2.0 là ủy quyền, không phải xác thực
- JWT: token tự chứa, cần ký và kiểm tra hạn
- Chống XSS, SQL injection, CSRF; WAF + rate limit chống DDoS
- IDS phát hiện, IPS chặn
- Mã hóa: TLS khi truyền, KMS quản lý khóa khi lưu

### Security and compliance certifications
*Tổng hợp, chưa đối chiếu với sách*

Chứng nhận và tuân thủ: tổ chức phải đáp ứng chuẩn theo ngành và vùng — PCI DSS (thẻ thanh toán), HIPAA (y tế Mỹ), GDPR (dữ liệu cá nhân EU), SOC 2, ISO 27001.

- Xác định chuẩn áp dụng từ giai đoạn yêu cầu
- Cloud provider có chứng nhận cho hạ tầng, khách hàng vẫn chịu trách nhiệm phần mình
- Tự động thu thập bằng chứng tuân thủ

### The cloud's shared security responsibility model
*Tổng hợp, chưa đối chiếu với sách*

Mô hình trách nhiệm chung: nhà cung cấp cloud bảo mật 'của' cloud (hạ tầng vật lý, ảo hóa); khách hàng bảo mật 'trong' cloud (dữ liệu, IAM, cấu hình, ứng dụng). Ranh giới dịch chuyển theo IaaS/PaaS/SaaS.

- IaaS: khách hàng lo cả hệ điều hành và vá lỗi
- Managed service: provider lo nhiều hơn
- Phần lớn sự cố cloud do cấu hình sai phía khách hàng

## Checklist áp dụng
- [ ] Rà quyền IAM theo least privilege, xóa khóa truy cập lâu năm
- [ ] Bật mã hóa mặc định cho storage và database
- [ ] Bật audit log tập trung + cảnh báo hành vi bất thường

## Dịch vụ cloud liên quan
- IAM, IAM Identity Center, Cognito
- WAF, Shield, Security Groups/NACL
- KMS, Secrets Manager, Macie
- CloudTrail, GuardDuty, Security Hub, Config

## Câu hỏi tự kiểm tra
1. OAuth 2.0 và OpenID Connect khác nhau thế nào?
2. Trong IaaS, ai chịu trách nhiệm vá hệ điều hành?

## Liên kết
- [[ch03-attributes-of-the-solution-architecture|Ch3. Các thuộc tính của kiến trúc giải pháp]] — Security & compliance → Bảo mật
- [[ch12-devops-and-solution-architecture-framework|Ch12. DevOps & khung kiến trúc]] — Security everywhere → DevSecOps

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch07-performance-considerations|Ch7]] · [[../README|Mục lục sách]] · [[ch09-architectural-reliability-considerations|Ch9]] →
