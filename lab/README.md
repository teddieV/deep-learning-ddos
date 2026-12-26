# Các bài lab

<img src="../assets/lab.svg" alt="Sáu bài lab: Perceptron, Tensor, Huấn luyện, MLP, Lightning, CNN" width="100%">

Sáu bài lab đi từ đơn giản đến phức tạp. Mỗi bài trả lời một câu hỏi, và kết quả của bài trước là nền cho bài sau. Kiến thức từ lab 3, 4 và 5 được dùng trực tiếp trong [đồ án phát hiện DDoS](../do-an-ddos/README.md).

Trong trang này, **độ chính xác** là tỉ lệ mẫu mô hình đoán đúng. **Tập kiểm tra** là phần dữ liệu mô hình chưa từng thấy khi học.

## Tóm tắt kết quả

| Lab | Bài toán | Độ chính xác |
|:---:|---|---|
| 1 | Tách hai nhóm điểm trên mặt phẳng | 100% (dữ liệu sạch), 90,5% (có nhiễu) |
| 2 | Bài toán của lab 1, viết lại bằng tensor | 100% |
| 3 | Phân biệt tiền thật và tiền giả | 98,18% (tập kiểm định) |
| 4 | Nhận dạng chữ số viết tay / ảnh quần áo | 97,38% / 85,65% (tập kiểm tra) |
| 5 | Nhận dạng chữ số viết tay | 96,86% (tập kiểm tra) |
| 7 | Nhận dạng chữ số viết tay bằng CNN | 98,60% (tập kiểm tra) |

Repo không có lab 6.

## Lab 1: Perceptron

**Câu hỏi:** một nơ-ron học được gì, và không học được gì?

Perceptron là mô hình nơ-ron đơn giản nhất. Nó học cách kẻ một đường thẳng để chia dữ liệu thành hai nhóm.

**Kết quả:** khi hai nhóm tách rời nhau, Perceptron phân loại đúng 100% sau 4 lượt học. Khi thêm nhiễu làm hai nhóm chồng lên nhau, không đường thẳng nào chia được hoàn toàn và mô hình dừng ở 90,5%.

[Mở notebook](lab01-perceptron/lab01_perceptron.ipynb)

## Lab 2: Tensor với PyTorch

**Câu hỏi:** dữ liệu được biểu diễn và tính toán như thế nào?

Tensor là bảng số nhiều chiều. PyTorch dùng tensor cho mọi phép tính, trên cả CPU và GPU.

**Kết quả:** viết lại Perceptron bằng tensor, dự đoán nhiều mẫu cùng lúc thay vì từng mẫu. Bài cũng phân tích ba lỗi phổ biến: sai kích thước, sai kiểu số và để dữ liệu trên hai thiết bị khác nhau.

[Mở notebook](lab02-tensor/lab02_pytorch_tensor.ipynb)

## Lab 3: Huấn luyện mô hình

**Câu hỏi:** vì sao cần chuẩn hóa dữ liệu và chọn tốc độ học?

Chuẩn hóa là đưa các cột số liệu về cùng một thang đo. Tốc độ học quyết định mô hình điều chỉnh nhiều hay ít sau mỗi bước.

**Kết quả:** mô hình phân biệt tiền thật và tiền giả đạt 98,18%. Nếu chuẩn hóa khi học nhưng quên chuẩn hóa khi đánh giá, độ chính xác giảm còn 80,36% mà chương trình không báo lỗi nào.

[Mở notebook](lab03-huan-luyen/lab03_model_training.ipynb)

## Lab 4: Mạng nơ-ron đa tầng (MLP)

**Câu hỏi:** thêm tầng ẩn thì mô hình làm được thêm điều gì?

Mạng đa tầng xếp nhiều nơ-ron thành các tầng nối tiếp, nhờ vậy học được những quy luật mà một đường thẳng không mô tả được.

**Kết quả:** với bài toán XOR, mô hình một tầng chỉ đúng 47,79%, tương đương đoán ngẫu nhiên. Khi được cung cấp thêm một đặc trưng phù hợp, nó đạt 100%. Tầng ẩn giúp mạng tự tìm ra những đặc trưng như vậy. Trên chữ số viết tay (MNIST), mạng đa tầng đạt 97,38%.

[Mở notebook](lab04-mlp/lab04_multilayer_network.ipynb)

## Lab 5: PyTorch Lightning

**Câu hỏi:** tổ chức mã nguồn huấn luyện sao cho gọn và tái lập được?

PyTorch Lightning tách mã nguồn thành ba phần: dữ liệu, mô hình và quá trình huấn luyện. Các công việc lặp lại như chạy trên GPU hay lưu mô hình tốt nhất được thư viện đảm nhận.

**Kết quả:** đạt 96,86% trên MNIST. Mô hình lưu ra rồi nạp lại cho đúng cùng một kết quả, và hai lần chạy với cùng hạt giống ngẫu nhiên cho kết quả giống nhau.

[Mở notebook](lab05-pytorch-lightning/lab05_pytorch_lightning.ipynb)

## Lab 7: Thị giác máy tính

**Câu hỏi:** vì sao mạng tích chập (CNN) hợp với ảnh?

CNN quét những bộ lọc nhỏ trên khắp bức ảnh để tìm nét, góc và hình dạng, thay vì xem mỗi điểm ảnh là một con số riêng lẻ.

**Kết quả:** trên MNIST, CNN đạt 98,60% với 6.178 tham số, trong khi MLP đạt 97,99% với 84.360 tham số. CNN chính xác hơn dù nhỏ hơn gần 14 lần.

**Phần chưa hoàn thành:** phần 5 (tăng cường dữ liệu) chưa chạy xong; phần 6 (học chuyển giao) và phần 8 (triển khai) mới có mã nguồn. Các con số 0,8125, 0,8924, 0,844, 0,755 và 0,951 ghi trong notebook là của tài liệu gốc, không phải kết quả của bài này.

[Mở notebook](lab07-thi-giac-may-tinh/lab07_computer_vision.ipynb)

## Chạy lại các lab

Mở notebook bằng Google Colab hoặc máy đã cài PyTorch, rồi chạy các ô từ trên xuống. Lab 5 và 7 nên dùng GPU.

Lab 1 cần file `perceptron_toydata-truncated.txt` đặt cạnh notebook; file này thuộc tài liệu môn học nên không có trong repo. Các lab còn lại có sẵn dữ liệu hoặc tự tải về khi chạy.
