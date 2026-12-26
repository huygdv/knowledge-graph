---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 12
title: "DevOps and Solution Architecture Framework"
title_vi: "DevOps & khung kiến trúc"
part: P5 - Delivery & Emerging Tech
pages: 341-375
tags: [solution-architecture, ci-cd, iac, devsecops, blue-green, rolling, immutable-deployment]
related: [ch08, ch10, ch04]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch12. DevOps and Solution Architecture Framework
*DevOps & khung kiến trúc* · trang 341–375 · Thực thi & công nghệ mở rộng

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
DevOps và DevSecOps trong vòng đời phát triển: CI/CD, IaC, quản lý cấu hình, các chiến lược triển khai (in-place, rolling, blue-green, red-black, immutable), kiểm thử liên tục, A/B testing và công cụ pipeline.

## Khái niệm chính
`CI/CD`, `IaC`, `DevSecOps`, `blue-green`, `rolling`, `immutable deployment`, `A/B testing`, `pipeline`

## Cấu trúc chương
- Introducing DevOps — *Tổng hợp, chưa đối chiếu với sách*
- Introducing DevSecOps — *Tổng hợp, chưa đối chiếu với sách*
- Combining DevSecOps and CI/CD — *Tổng hợp, chưa đối chiếu với sách*
- Implementing a CD strategy — *Tổng hợp, chưa đối chiếu với sách*
- Continuous testing in the CI/CD pipeline — *Tổng hợp, chưa đối chiếu với sách*
- Using DevOps tools for CI/CD — *Tổng hợp, chưa đối chiếu với sách*
- Implementing DevOps best practices — *Tổng hợp, chưa đối chiếu với sách*
- Building DevOps and DevSecOps in the cloud — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- DevOps đo bằng chỉ số DORA
- Bảo mật dịch sang trái vào pipeline
- Chiến lược deploy quyết định rủi ro và tốc độ rollback

## Nội dung theo mục

### Introducing DevOps
*Tổng hợp, chưa đối chiếu với sách*

DevOps là văn hóa và thực hành gắn phát triển với vận hành để giao giá trị nhanh, ổn định. Thành phần: CI/CD, giám sát và cải tiến liên tục, Infrastructure as Code, quản lý cấu hình.

- Lợi ích: ra bản nhanh, ít lỗi, hồi phục nhanh
- Chỉ số DORA: tần suất deploy, lead time, tỷ lệ thay đổi lỗi, thời gian khôi phục
- IaC: Terraform, CloudFormation; cấu hình: Ansible, Chef, Puppet

### Introducing DevSecOps
*Tổng hợp, chưa đối chiếu với sách*

DevSecOps đưa bảo mật vào toàn bộ vòng đời (shift left) thay vì kiểm tra ở cuối.

- Bảo mật là trách nhiệm chung
- Tự động hóa kiểm tra bảo mật
- Phản hồi sớm cho developer

### Combining DevSecOps and CI/CD
*Tổng hợp, chưa đối chiếu với sách*

Kết hợp DevSecOps với CI/CD: mỗi bước pipeline có cổng bảo mật tự động.

- SAST (quét mã nguồn), SCA (quét thư viện)
- Quét image container, quét IaC
- DAST trên môi trường staging
- Quản lý secret, không để trong mã

### Implementing a CD strategy
*Tổng hợp, chưa đối chiếu với sách*

Chiến lược triển khai liên tục: in-place (cập nhật trên máy hiện có), rolling (lần lượt từng nhóm), blue-green (hai môi trường, chuyển traffic), red-black (như blue-green nhưng chuyển toàn bộ ngay và tắt bản cũ), immutable (tạo hạ tầng mới hoàn toàn).

- In-place: rẻ, có downtime/rủi ro
- Rolling: không downtime, chạy song song hai phiên bản
- Blue-green: rollback tức thì, tốn gấp đôi tài nguyên tạm thời
- Immutable: an toàn nhất, chậm hơn

### Continuous testing in the CI/CD pipeline
*Tổng hợp, chưa đối chiếu với sách*

Kiểm thử liên tục trong pipeline: unit, integration, performance, security, và A/B testing để so sánh phiên bản với người dùng thật.

- Kim tự tháp test: nhiều unit, ít end-to-end
- Fail fast: test nhanh chạy trước
- A/B test cần metric thành công rõ ràng

### Using DevOps tools for CI/CD
*Tổng hợp, chưa đối chiếu với sách*

Bộ công cụ CI/CD: code editor/IDE, quản lý mã nguồn (Git), CI server, công cụ deploy, và pipeline điều phối toàn bộ.

- Git + chiến lược nhánh (trunk-based, GitFlow)
- CI: Jenkins, GitHub Actions, GitLab CI
- Deploy: CodeDeploy, Argo CD, Spinnaker

### Implementing DevOps best practices
*Tổng hợp, chưa đối chiếu với sách*

Thực hành tốt: tự động hóa mọi thứ, version mọi thứ (mã, hạ tầng, cấu hình), thay đổi nhỏ thường xuyên, giám sát sau deploy, rollback tự động.

- Feature flag để tách deploy và release
- Artifact build một lần, promote qua các môi trường
- Pipeline cũng là code

### Building DevOps and DevSecOps in the cloud
*Tổng hợp, chưa đối chiếu với sách*

Trên cloud, DevOps/DevSecOps dùng dịch vụ CI/CD managed, IaC native và quét bảo mật tích hợp.

- Môi trường tạm theo nhánh
- Quyền pipeline theo least privilege
- Giám sát pipeline như một hệ thống production

## Checklist áp dụng
- [ ] Đo 4 chỉ số DORA hiện tại của đội
- [ ] Thêm SAST + SCA vào pipeline
- [ ] Chuyển 1 dịch vụ sang blue-green hoặc canary

## Dịch vụ cloud liên quan
- CodePipeline, CodeBuild, CodeDeploy
- CloudFormation, CDK
- ECR image scanning, Inspector
- AppConfig (feature flag)

## Câu hỏi tự kiểm tra
1. Blue-green khác rolling deployment?
2. Vì sao nên build artifact một lần?

## Liên kết
- [[ch08-security-considerations|Ch8. Bảo mật]] — Security everywhere → DevSecOps
- [[ch10-operational-excellence-considerations|Ch10. Vận hành xuất sắc]] — Automation → CI/CD, IaC
- [[ch04-principles-of-solution-architecture-design|Ch4. Nguyên tắc thiết kế kiến trúc]] — Immutable infra, canary → chiến lược deploy

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch11-cost-considerations|Ch11]] · [[../README|Mục lục sách]] · [[ch13-data-engineering-for-solution-architecture|Ch13]] →
