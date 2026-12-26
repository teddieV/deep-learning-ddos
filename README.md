# Học sâu ứng dụng

Các bài lab và đồ án môn Học sâu ứng dụng, viết bằng PyTorch và PyTorch Lightning.

## Đồ án: phát hiện và phân loại tấn công DDoS

Mạng MLP 17.868 tham số trên CIC-DDoS2019. Trên tập test: F1 phát hiện tấn công **0,9993**, accuracy 12 lớp **0,9724**, macro-F1 **0,7654**.
Điểm yếu: năm lớp tấn công phản xạ (DNS, NetBIOS, Portmap, LDAP, SNMP) còn kém, và MLP không hơn Random Forest rõ rệt.

→ [Chi tiết đồ án](do-an-ddos/README.md)

## Lab

| Lab | Chủ đề | Notebook |
|:---:|---|---|
| 1 | Perceptron | [lab01](lab/lab01-perceptron/lab01_perceptron.ipynb) |
| 2 | Tensor với PyTorch | [lab02](lab/lab02-tensor/lab02_pytorch_tensor.ipynb) |
| 3 | Huấn luyện mô hình trong PyTorch | [lab03](lab/lab03-huan-luyen/lab03_model_training.ipynb) |
| 4 | Mạng nơ-ron đa tầng | [lab04](lab/lab04-mlp/lab04_multilayer_network.ipynb) |
| 5 | Tổ chức mã nguồn với PyTorch Lightning | [lab05](lab/lab05-pytorch-lightning/lab05_pytorch_lightning.ipynb) |
| 7 | Học sâu cho thị giác máy tính | [lab07](lab/lab07-thi-giac-may-tinh/lab07_computer_vision.ipynb) |

Các lab là bài làm dựa trên tài liệu hướng dẫn của môn học. Tài liệu hướng dẫn và các file dữ liệu đi kèm không nằm trong repo, nên một số notebook cần bạn tự đặt file dữ liệu cạnh notebook trước khi chạy.
