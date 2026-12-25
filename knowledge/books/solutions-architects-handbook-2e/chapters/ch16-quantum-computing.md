---
type: book-chapter
book: solutions-architects-handbook-2e
chapter: 16
title: "Quantum Computing"
title_vi: "Điện toán lượng tử"
part: P5 - Delivery & Emerging Tech
pages: 457-473
tags: [solution-architecture, qubit, superposition, entanglement, quantum-gates, quantum-circuits]
related: []
status: structured   # tổng hợp theo mục lục, chưa đối chiếu với sách
---

# Ch16. Quantum Computing
*Điện toán lượng tử* · trang 457–473 · Thực thi & công nghệ mở rộng

> **Tổng hợp theo mục lục, chưa đối chiếu với sách.**

## Phạm vi theo mục lục
Giới thiệu đơn giản về qubit, chồng chập, vướng víu, cổng và mạch lượng tử, các loại máy tính lượng tử, ứng dụng thực tế và dịch vụ quantum trên cloud.

## Khái niệm chính
`qubit`, `superposition`, `entanglement`, `quantum gates`, `quantum circuits`

## Cấu trúc chương
- Building blocks of quantum computers — *Tổng hợp, chưa đối chiếu với sách*
- Working mechanism of quantum computers — *Tổng hợp, chưa đối chiếu với sách*
- Types of quantum computers — *Tổng hợp, chưa đối chiếu với sách*
- Quantum computing in real life — *Tổng hợp, chưa đối chiếu với sách*
- Quantum computing in the cloud — *Tổng hợp, chưa đối chiếu với sách*

## Ý chính cần nhớ
- Qubit + chồng chập + vướng víu là nền tảng
- Công nghệ còn sớm, nhưng mật mã hậu lượng tử cần chuẩn bị từ bây giờ
- Cloud là cách rẻ nhất để thử nghiệm

## Nội dung theo mục

### Building blocks of quantum computers
*Tổng hợp, chưa đối chiếu với sách*

Khối xây dựng của máy tính lượng tử: qubit có thể ở trạng thái chồng chập (superposition) của 0 và 1; nhiều qubit có thể vướng víu (entanglement), trạng thái liên kết với nhau.

- Bit cổ điển: 0 hoặc 1; qubit: chồng chập α|0⟩ + β|1⟩ với biên độ phức; bình phương độ lớn của biên độ mới là xác suất khi đo
- Đo qubit làm sụp trạng thái về 0 hoặc 1
- Entanglement cho phép tương quan mà bit cổ điển không có

### Working mechanism of quantum computers
*Tổng hợp, chưa đối chiếu với sách*

Máy tính lượng tử tính toán bằng cổng lượng tử tác động lên qubit, ghép thành mạch lượng tử. Cổng Pauli (X, Y, Z) lật/xoay trạng thái; cổng Hadamard tạo chồng chập.

- Pauli-X tương tự cổng NOT
- Hadamard đưa |0⟩ về chồng chập đều
- CNOT tạo vướng víu giữa hai qubit
- Mạch = chuỗi cổng + phép đo

### Types of quantum computers
*Tổng hợp, chưa đối chiếu với sách*

Các loại máy tính lượng tử theo công nghệ qubit: siêu dẫn, bẫy ion, quang tử, nguyên tử trung hòa; ngoài ra có quantum annealing cho bài toán tối ưu.

- Mỗi công nghệ đánh đổi tốc độ, độ ổn định, khả năng mở rộng
- Hiện ở giai đoạn NISQ: nhiều nhiễu, ít qubit

### Quantum computing in real life
*Tổng hợp, chưa đối chiếu với sách*

Ứng dụng tiềm năng: mô phỏng phân tử (dược, vật liệu), tối ưu hóa (logistics, tài chính), mật mã học, ML lượng tử.

- Thuật toán Shor đe dọa RSA → cần mật mã hậu lượng tử
- Phần lớn ứng dụng còn ở giai đoạn nghiên cứu

### Quantum computing in the cloud
*Tổng hợp, chưa đối chiếu với sách*

Cloud cho phép truy cập máy lượng tử và trình mô phỏng mà không cần sở hữu phần cứng.

- Thử nghiệm trên simulator trước
- SDK: Qiskit, Cirq, Braket SDK
- Mô hình lai cổ điển–lượng tử

## Checklist áp dụng
- [ ] Theo dõi lộ trình mật mã hậu lượng tử cho hệ thống dùng RSA/ECC
- [ ] Chạy thử một mạch Bell trên simulator

## Dịch vụ cloud liên quan
- Amazon Braket
- Azure Quantum
- IBM Quantum

## Câu hỏi tự kiểm tra
1. Cổng Hadamard làm gì?
2. Vì sao máy tính lượng tử ảnh hưởng tới RSA?

## Liên kết
- (chưa có)

## Ghi chú của tôi
- 

## Áp dụng vào dự án
- 

---
← [[ch15-the-internet-of-things-architecture|Ch15]] · [[../README|Mục lục sách]] · [[ch17-rearchitecting-legacy-systems|Ch17]] →
