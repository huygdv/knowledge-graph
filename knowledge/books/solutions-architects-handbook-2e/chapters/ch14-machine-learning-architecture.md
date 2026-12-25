---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 14
title: "Machine Learning Architecture"
title_vi: "Kiến trúc Machine Learning"
part: P5 - Delivery & Emerging Tech
pages: 415-437
tags: [solution-architecture, supervised-unsupervised, overfitting, ml-lifecycle, reference-architecture, mlops, deep-learning]
related: [ch13]
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch14. Machine Learning Architecture
*Kiến trúc Machine Learning* · trang 415–437 · Thực thi & công nghệ mở rộng

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Khái niệm ML, đánh giá mô hình (overfitting/underfitting), học có/không giám sát; vòng đời xây dựng ML (prepare → build → train → deploy), kiến trúc tham chiếu trên cloud, MLOps và deep learning.

## Khái niệm chính
`supervised/unsupervised`, `overfitting`, `ML lifecycle`, `reference architecture`, `MLOps`, `deep learning`

## Cấu trúc chương
- What is machine learning? — *Tổng hợp, chưa đối chiếu với sách*
- Working with data science and ML — *Tổng hợp, chưa đối chiếu với sách*
- Machine learning in the cloud — *Tổng hợp, chưa đối chiếu với sách*
- Building machine learning architecture — *Tổng hợp, chưa đối chiếu với sách*
- Machine learning reference architecture — *Tổng hợp, chưa đối chiếu với sách*
- Machine learning operations — *Tổng hợp, chưa đối chiếu với sách*
- Deep learning — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- ML là bài toán dữ liệu trước, thuật toán sau
- Mô hình xuống cấp theo thời gian — cần giám sát drift
- MLOps là điều kiện để ML chạy bền trong production

## Nội dung theo mục

### What is machine learning?
*Tổng hợp, chưa đối chiếu với sách*

Machine learning cho máy học mẫu từ dữ liệu để dự đoán hoặc ra quyết định, thay vì lập trình quy tắc tường minh.

- Ứng dụng: gợi ý, phát hiện gian lận, dự báo, xử lý ảnh/văn bản
- Chất lượng dữ liệu quyết định chất lượng mô hình

### Working with data science and ML
*Tổng hợp, chưa đối chiếu với sách*

Làm việc với data science: đánh giá mô hình và chọn thuật toán. Overfitting: học thuộc dữ liệu train, kém trên dữ liệu mới. Underfitting: mô hình quá đơn giản. Học có giám sát dùng dữ liệu có nhãn; không giám sát tìm cấu trúc trong dữ liệu không nhãn.

- Chia train/validation/test
- Chống overfit: regularization, thêm dữ liệu, cross-validation
- Có giám sát: hồi quy, phân loại; không giám sát: phân cụm, giảm chiều
- Metric: accuracy, precision/recall, F1, RMSE

### Machine learning in the cloud
*Tổng hợp, chưa đối chiếu với sách*

ML trên cloud có ba tầng: hạ tầng (GPU/framework), nền tảng ML managed, và dịch vụ AI dựng sẵn qua API.

- Dịch vụ AI dựng sẵn cho bài toán phổ biến
- Nền tảng managed cho mô hình tùy biến
- Trả theo dùng cho huấn luyện tốn GPU

### Building machine learning architecture
*Tổng hợp, chưa đối chiếu với sách*

Vòng đời ML: chuẩn bị và gán nhãn dữ liệu → chọn và xây dựng mô hình → huấn luyện và tinh chỉnh → triển khai và quản lý.

- Feature engineering
- Hyperparameter tuning
- Triển khai: real-time endpoint hoặc batch inference
- Giám sát drift sau triển khai

### Machine learning reference architecture
*Tổng hợp, chưa đối chiếu với sách*

Kiến trúc tham chiếu ML kết nối data lake, feature store, huấn luyện, model registry, inference và giám sát.

- Feature store dùng chung train/serve
- Model registry quản lý phiên bản
- Pipeline tự động huấn luyện lại

### Machine learning operations
*Tổng hợp, chưa đối chiếu với sách*

MLOps áp dụng DevOps cho ML: tự động hóa, version dữ liệu–mã–mô hình, tái lập được, giám sát mô hình trong production.

- CI/CD cho mô hình
- Theo dõi thí nghiệm
- Giám sát data drift và concept drift
- Quản trị: giải thích được, chống thiên lệch

### Deep learning
*Tổng hợp, chưa đối chiếu với sách*

Deep learning dùng mạng nơ-ron nhiều lớp, mạnh với dữ liệu phi cấu trúc (ảnh, giọng nói, văn bản), cần nhiều dữ liệu và GPU.

- CNN cho ảnh, RNN/Transformer cho chuỗi/văn bản
- Transfer learning giảm nhu cầu dữ liệu
- Chi phí huấn luyện và suy luận cần tính trong kiến trúc

## Checklist áp dụng
- [ ] Chọn 1 bài toán có dữ liệu sẵn để thử dịch vụ AI dựng sẵn
- [ ] Thiết lập model registry và quy trình version
- [ ] Định nghĩa metric giám sát mô hình sau triển khai

## Dịch vụ cloud liên quan
- SageMaker (Studio, Pipelines, Feature Store, Model Monitor)
- Rekognition, Comprehend, Textract, Bedrock
- EC2 GPU instances

## Câu hỏi tự kiểm tra
1. Dấu hiệu nhận biết overfitting?
2. Data drift khác concept drift thế nào?

## Liên kết
- [[ch13-data-engineering-for-solution-architecture|Ch13. Kỹ thuật dữ liệu]] — Data pipeline → ML

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch13-data-engineering-for-solution-architecture|Ch13]] · [[../README|Mục lục sách]] · [[ch15-the-internet-of-things-architecture|Ch15]] →
