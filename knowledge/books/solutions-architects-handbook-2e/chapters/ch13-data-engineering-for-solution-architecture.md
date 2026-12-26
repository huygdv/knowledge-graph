---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 13
title: "Data Engineering for Solution Architecture"
title_vi: "Kỹ thuật dữ liệu"
part: P5 - Delivery & Emerging Tech
pages: 375-415
tags: [solution-architecture, big-data-pipeline, ingestion, nosql, object-storage, data-lake, lakehouse]
related: [ch14, ch15]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch13. Data Engineering for Solution Architecture
*Kỹ thuật dữ liệu* · trang 375–415 · Thực thi & công nghệ mở rộng

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Thiết kế pipeline big data theo các bước ingest → store → process → visualize, lựa chọn kho dữ liệu phù hợp, và các kiến trúc data lake, lakehouse, data mesh, streaming.

## Khái niệm chính
`big data pipeline`, `ingestion`, `NoSQL`, `object storage`, `data lake`, `lakehouse`, `data mesh`, `streaming`

## Cấu trúc chương
- What is big data architecture? — *Tổng hợp, chưa đối chiếu với sách*
- Designing big data processing pipelines — *Tổng hợp, chưa đối chiếu với sách*
- Data ingestion — *Tổng hợp, chưa đối chiếu với sách*
- Storing data — *Tổng hợp, chưa đối chiếu với sách*
- Processing data and performing analytics — *Tổng hợp, chưa đối chiếu với sách*
- Visualizing data — *Tổng hợp, chưa đối chiếu với sách*
- Designing big data architectures — *Tổng hợp, chưa đối chiếu với sách*
- Big data architecture best practices — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Pipeline = ingest → store → process → visualize
- Tách storage và compute là nguyên tắc nền
- Data mesh là thay đổi tổ chức, không chỉ công nghệ

## Nội dung theo mục

### What is big data architecture?
*Tổng hợp, chưa đối chiếu với sách*

Big data đặc trưng bởi khối lượng, tốc độ, đa dạng (và độ tin cậy, giá trị). Kiến trúc big data tách lưu trữ và xử lý để mở rộng độc lập.

- 5V: volume, velocity, variety, veracity, value
- Batch vs streaming
- Schema-on-read thay vì schema-on-write

### Designing big data processing pipelines
*Tổng hợp, chưa đối chiếu với sách*

Pipeline dữ liệu gồm các giai đoạn: thu nhận → lưu trữ → xử lý/phân tích → trực quan hóa. Mỗi giai đoạn chọn công nghệ riêng và nối với nhau bằng storage trung gian.

- Tách lưu trữ và compute
- Mỗi giai đoạn có thể mở rộng riêng
- Theo dõi lineage và chất lượng dữ liệu

### Data ingestion
*Tổng hợp, chưa đối chiếu với sách*

Thu nhận dữ liệu từ database, file, log, thiết bị, ứng dụng SaaS; theo lô hoặc theo luồng; đưa vào cloud qua dịch vụ chuyển dữ liệu.

- Batch: ETL/ELT định kỳ
- Streaming: Kafka, Kinesis
- CDC (change data capture) từ database
- Chuyển khối lớn: thiết bị vận chuyển vật lý

### Storing data
*Tổng hợp, chưa đối chiếu với sách*

Lưu trữ theo loại dữ liệu: có cấu trúc (relational, warehouse), NoSQL, search, phi cấu trúc, object storage, blockchain (sổ cái bất biến), streaming store.

- Object storage là nền của data lake
- Định dạng columnar (Parquet, ORC) cho phân tích
- Phân vùng dữ liệu theo thời gian/khóa

### Processing data and performing analytics
*Tổng hợp, chưa đối chiếu với sách*

Xử lý và phân tích: batch (Spark, Hadoop), truy vấn tương tác (SQL trên data lake), streaming (Flink, Spark Streaming), và ML.

- Serverless query cho phân tích ad-hoc
- Data warehouse cho BI
- Xử lý streaming cho thời gian thực

### Visualizing data
*Tổng hợp, chưa đối chiếu với sách*

Trực quan hóa biến dữ liệu thành insight qua dashboard và báo cáo BI.

- Công cụ: QuickSight, Power BI, Tableau, Superset
- Chọn biểu đồ theo câu hỏi kinh doanh
- Kiểm soát quyền truy cập dữ liệu ở lớp BI

### Designing big data architectures
*Tổng hợp, chưa đối chiếu với sách*

Kiến trúc dữ liệu phổ biến. Data lake: lưu mọi dữ liệu thô giá rẻ. Lakehouse: lake + tính năng warehouse (ACID, schema). Data mesh: phân quyền sở hữu dữ liệu theo domain, dữ liệu như sản phẩm. Streaming: xử lý dữ liệu liên tục thời gian thực.

- Data lake dễ thành 'data swamp' nếu thiếu catalog/governance
- Lakehouse: Delta Lake, Apache Iceberg, Hudi
- Data mesh: domain ownership, data as a product, self-serve platform, federated governance
- Streaming: Kappa/Lambda architecture

### Big data architecture best practices
*Tổng hợp, chưa đối chiếu với sách*

Thực hành tốt: quản trị dữ liệu và catalog, bảo mật và phân quyền mịn, chất lượng dữ liệu, tối ưu chi phí lưu trữ, tự động hóa pipeline.

- Data catalog + lineage
- Phân loại dữ liệu nhạy cảm
- Lifecycle policy cho dữ liệu cũ

## Checklist áp dụng
- [ ] Vẽ pipeline dữ liệu hiện tại theo 4 giai đoạn
- [ ] Xác định owner cho từng tập dữ liệu
- [ ] Lập data catalog tối thiểu

## Dịch vụ cloud liên quan
- Kinesis, MSK, DMS, Glue
- S3, Lake Formation, Redshift
- Athena, EMR
- QuickSight

## Câu hỏi tự kiểm tra
1. Data lake khác lakehouse ở đâu?
2. Bốn nguyên tắc của data mesh?

## Liên kết
- [[ch14-machine-learning-architecture|Ch14. Kiến trúc Machine Learning]] — Data pipeline → ML
- [[ch15-the-internet-of-things-architecture|Ch15. Kiến trúc IoT]] — Analytics → dữ liệu IoT

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch12-devops-and-solution-architecture-framework|Ch12]] · [[../README|Mục lục sách]] · [[ch14-machine-learning-architecture|Ch14]] →
