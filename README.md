# Học sâu ứng dụng

<img src="assets/bia.svg" alt="Học sâu ứng dụng: sáu bài lab và một đồ án phát hiện tấn công DDoS" width="100%">

**Học sâu** (deep learning) là cách dạy máy tính nhận ra quy luật từ dữ liệu bằng mạng nơ-ron nhiều tầng, thay vì viết sẵn từng quy tắc. Repo này ghi lại quá trình học môn Học sâu ứng dụng, từ một nơ-ron đơn lẻ đến một hệ thống phát hiện tấn công mạng hoàn chỉnh.

| Nội dung | Mô tả | Đọc tiếp |
|---|---|---|
| **Đồ án** | Phát hiện tấn công DDoS trong lưu lượng mạng và xác định loại tấn công | [Xem đồ án](do-an-ddos/README.md) |
| **Lab** | Sáu bài thực hành, mỗi bài giải quyết một câu hỏi cơ bản của học sâu | [Xem các lab](lab/README.md) |

## Đồ án: phát hiện và phân loại tấn công DDoS

Tấn công DDoS làm một trang web hoặc máy chủ ngừng phục vụ bằng cách gửi tới nó lượng truy cập giả khổng lồ. Đồ án huấn luyện một mạng nơ-ron nhỏ để trả lời hai câu hỏi: lưu lượng này có phải tấn công không, và nếu có thì thuộc loại nào trong 11 loại.

<img src="assets/so-lieu.svg" alt="Phát hiện tấn công: F1 0,9993. Phân loại 12 lớp: accuracy 0,9724, macro-F1 0,7654." width="100%">

- **Phát hiện tấn công rất tốt.** Trên 59.993 luồng mạng dùng để kiểm tra, mô hình bỏ sót 53 luồng tấn công và báo nhầm 11 luồng bình thường.
- **Phân loại tấn công chưa đồng đều.** Mô hình nhận ra tốt các loại có nhiều dữ liệu, nhưng còn nhầm lẫn giữa năm loại hiếm hơn.

Cách làm, ý nghĩa của từng con số và các hạn chế được trình bày trong [trang đồ án](do-an-ddos/README.md).

## Các bài lab

<img src="assets/lab.svg" alt="Sáu bài lab: Perceptron, Tensor, Huấn luyện, MLP, Lightning, CNN" width="100%">

| Lab | Chủ đề | Câu hỏi chính |
|:---:|---|---|
| [1](lab/lab01-perceptron/lab01_perceptron.ipynb) | Perceptron | Một nơ-ron học được gì, và không học được gì? |
| [2](lab/lab02-tensor/lab02_pytorch_tensor.ipynb) | Tensor với PyTorch | Dữ liệu được biểu diễn và tính toán như thế nào? |
| [3](lab/lab03-huan-luyen/lab03_model_training.ipynb) | Huấn luyện mô hình | Vì sao cần chuẩn hóa dữ liệu và chọn tốc độ học? |
| [4](lab/lab04-mlp/lab04_multilayer_network.ipynb) | Mạng nơ-ron đa tầng | Thêm tầng ẩn thì mô hình làm được thêm điều gì? |
| [5](lab/lab05-pytorch-lightning/lab05_pytorch_lightning.ipynb) | PyTorch Lightning | Tổ chức mã nguồn huấn luyện sao cho gọn và tái lập được? |
| [7](lab/lab07-thi-giac-may-tinh/lab07_computer_vision.ipynb) | Thị giác máy tính | Vì sao mạng tích chập hợp với ảnh? |

## Công cụ

Python, PyTorch, PyTorch Lightning, TorchMetrics, scikit-learn và Google Colab.

Tài liệu hướng dẫn của môn học và dữ liệu gốc không nằm trong repo.
