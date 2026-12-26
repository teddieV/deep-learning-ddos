<div align="center">

# 🛡️ Phát hiện và phân loại tấn công DDoS bằng học sâu

Đồ án môn Học sâu ứng dụng (bài làm nhóm)

**Mạng MLP nhỏ (17.868 tham số) trên bộ dữ liệu CIC-DDoS2019, viết bằng PyTorch Lightning**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Lightning-792EE5?logo=pytorch&logoColor=white)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-CIC--DDoS2019-0A66C2)

| F1 phát hiện tấn công | Accuracy 12 lớp | Macro-F1 12 lớp |
|:---:|:---:|:---:|
| **0,9993** | **0,9724** | **0,7654** |

</div>

---

## 📌 Dự án làm gì?

Một hệ thống nhận vào các luồng mạng (network flow) và trả lời hai câu hỏi liên tiếp:

1. **Luồng này là bình thường hay là tấn công?** (phát hiện, nhị phân)
2. **Nếu là tấn công, thì thuộc loại nào trong 11 loại DDoS?** (phân loại đa lớp)

Đồ án làm trên bộ dữ liệu **CIC-DDoS2019** (Canadian Institute for Cybersecurity), gồm 399.953 luồng sau khi làm sạch, 65 đặc trưng thống kê cho mỗi luồng và 12 lớp: `BENIGN` cùng 11 kiểu tấn công `NTP, TFTP, Syn, UDP, MSSQL, UDPLag, SNMP, LDAP, Portmap, NetBIOS, DNS`.

## 🧭 Luồng xử lý

```mermaid
flowchart LR
    A[Luồng mạng<br/>65 đặc trưng] --> B[Tiền xử lý<br/>chuẩn hóa theo tập train]
    B --> C{Mô hình nhị phân<br/>xác suất tấn công ≥ 0,5?}
    C -- Không --> D[BENIGN]
    C -- Có --> E[Mô hình 12 lớp]
    E --> F[Loại tấn công<br/>NTP, Syn, DNS, ...]
```

Chia hai bước giúp mô hình phát hiện tập trung vào việc quan trọng nhất (có tấn công hay không), còn mô hình phân loại chỉ phải xử lý các luồng đã bị nghi ngờ.

## 🧠 Mô hình

Mạng nơ-ron nhiều lớp (MLP) rất nhỏ:

```
65 đầu vào → 128 → 64 → 12 đầu ra        (17.868 tham số)
mỗi lớp ẩn: Linear → BatchNorm → ReLU → Dropout
```

| Thành phần | Lựa chọn |
|---|---|
| Framework | PyTorch Lightning (`LightningDataModule`, `LightningModule`, `Trainer`) |
| Tối ưu | AdamW kết hợp OneCycleLR |
| Chống overfit | BatchNorm, Dropout, label smoothing, cắt gradient, dừng sớm (thí nghiệm ablation cho thấy tác dụng nhỏ, xem phần Kết quả) |
| Tăng tốc | GPU, mixed precision (16-mixed) |
| Chọn mô hình | `ModelCheckpoint` giữ epoch có macro-F1 tốt nhất trên tập validation |
| Siêu tham số | Tìm kiếm tự động rồi chọn theo macro-F1 trên validation |
| Đo lường | TorchMetrics (accuracy, precision, recall, F1) |

**Chia dữ liệu:** 70% train, 15% validation, 15% test, chia ngẫu nhiên có phân tầng. Thông số chuẩn hóa chỉ tính từ tập train, nên tập test không bị rò rỉ thông tin.

## 📊 Kết quả

### Phát hiện tấn công (nhị phân)

| Chỉ số | Giá trị |
|---|---|
| F1 | **0,9993** |
| Báo động giả (FPR) | 0,078%, tức 11 trên 14.185 luồng bình thường |
| Bỏ sót tấn công (FNR) | 0,116%, tức 53 trên 45.808 luồng tấn công |

### Phân loại 12 lớp

| Chỉ số | Giá trị |
|---|---|
| Accuracy trên tập test | **0,9724** |
| Macro-F1 trên tập test | **0,7654** |
| Số luồng dự đoán sai | 1.653 (2,8%), trong đó chỉ 77 lỗi là nhầm giữa BENIGN và ATTACK |

### F1 theo từng lớp

| Lớp | F1 | | Lớp | F1 |
|---|:---:|---|---|:---:|
| BENIGN | 0,997 | | SNMP | 0,633 |
| NTP | 0,996 | | LDAP | 0,539 |
| TFTP | 0,996 | | Portmap | 0,524 |
| Syn | 0,993 | | NetBIOS | 0,455 |
| UDP | 0,943 | | DNS | 0,401 |
| MSSQL | 0,876 | | | |
| UDPLag | 0,831 | | | |

### Đọc kết quả thế nào?

- **Accuracy 97,24% nhìn rất đẹp, nhưng macro-F1 chỉ 0,7654.** Dữ liệu rất lệch: vài lớp lớn chiếm gần hết số mẫu. Accuracy bị các lớp này kéo lên, còn macro-F1 tính trung bình đều cho cả 12 lớp nên lộ ra các lớp yếu.
- **Bốn lớp lớn gần hoàn hảo** (BENIGN, NTP, TFTP, Syn, F1 từ 0,99). **Năm lớp tấn công phản xạ còn yếu** (SNMP, LDAP, Portmap, NetBIOS, DNS). Phần lớn lỗi là nhầm giữa hai loại tấn công với nhau, ví dụ DNS bị đoán thành LDAP.
- **Giả thuyết chưa kiểm chứng:** dữ liệu không có số hiệu cổng, và các kiểu tấn công phản xạ UDP có hình dạng luồng khá giống nhau. Số mẫu ít cũng chưa giải thích hết, vì DNS có 3.667 luồng mà vẫn kém nhất.
- **Không thấy dấu hiệu overfit:** độ chính xác train luôn thấp hơn hoặc xấp xỉ validation, và validation (0,7616) gần với test (0,7654). Mô hình tốt nhất xuất hiện ở epoch 19, nghĩa là có lẽ vẫn chưa hội tụ hết.
- **So với Random Forest, MLP không hơn rõ rệt.** Random Forest nhỉnh hơn ở accuracy (0,9742 so với 0,9724) và F1 nhị phân (0,9996 so với 0,9993). MLP chỉ nhỉnh hơn ở macro-F1 (0,7654 so với 0,7589). Trên dữ liệu dạng bảng, mô hình cây vẫn là đối thủ rất mạnh, và dự án không kết luận MLP tốt hơn.
- **Regularization gần như không có tác dụng đo được.** Thí nghiệm bỏ từng thành phần (ablation) cho macro-F1 trên tập validation chỉ dao động từ 0,742 đến 0,746, nên với bài toán này các kỹ thuật chống overfit không tạo khác biệt rõ.

## 📈 Biểu đồ

### Ma trận nhầm lẫn 12 lớp
![Ma trận nhầm lẫn](outputs/figures/confusion_multiclass.png)

### Đường học
![Đường học](outputs/figures/curves_multiclass.png)

### Đánh giá nhị phân
![Đánh giá nhị phân](outputs/figures/binary_eval.png)

### Ablation
![Ablation](outputs/figures/ablation.png)

## 🗂️ Cấu trúc thư mục

```
.
├── notebooks/
│   ├── DDoS_CIC2019_PyTorch_Lightning_final.ipynb   # huấn luyện, tuning, đánh giá
│   ├── DDoS_Inference_final.ipynb                   # nạp mô hình đã lưu, dự đoán, giao diện Gradio
│   └── DDoS_Create_Demo_Datasets.ipynb              # tạo các file CSV demo
├── outputs/                                         # kết quả lần chạy chính
│   ├── results.json                                 # số liệu tổng hợp
│   ├── model/multiclass_best.ckpt                   # mô hình 12 lớp tốt nhất
│   ├── model/binary_best.ckpt                       # mô hình nhị phân tốt nhất
│   ├── model/model_info.json                        # phiên bản thư viện, danh sách đặc trưng
│   ├── preprocessing.joblib                         # thông số chuẩn hóa, danh sách lớp, đặc trưng
│   └── figures/*.png                                # biểu đồ (confusion matrix, đường học, ...)
├── demo/
│   ├── demo_input_{1..4}.csv                        # dữ liệu mẫu, chưa có nhãn
│   └── demo_labels_{1..4}.csv                       # nhãn thật để đối chiếu
└── README.md
```

## 🚀 Chạy lại

### 1. Chỉ dự đoán bằng mô hình đã lưu (nhanh, không cần huấn luyện)

1. Mở `notebooks/DDoS_Inference_final.ipynb` trên Google Colab.
2. Đặt biến môi trường `DDOS_ROOT` trỏ vào thư mục `do-an-ddos/` (chạy notebook ngay trong `notebooks/` trên máy thì không cần). Trên Colab, clone repo rồi chạy `import os; os.environ["DDOS_ROOT"] = "/content/<tên-repo>/do-an-ddos"` trước ô cấu hình.
3. Chạy các ô theo thứ tự. Notebook nạp `multiclass_best.ckpt`, `binary_best.ckpt` và `preprocessing.joblib`, rồi dự đoán.
4. Ô "khớp" so số liệu tính lại với `results.json`. Nếu khớp (accuracy 0,9724 và macro-F1 0,7654) là mô hình được nạp đúng.
5. Ô Gradio mở giao diện web. Kéo một file `demo_input_*.csv` vào rồi bấm **Submit** để xem dự đoán từng luồng.

> File demo cân bằng 12 lớp × 40 luồng, nên accuracy trên bốn file demo (0,77 đến 0,83) **không so sánh trực tiếp** được với 0,9724 trên tập test. Macro-F1 trên các file này là 0,76 đến 0,82.
> Xác suất mô hình in ra thường chạm trần khoảng 0,95 do label smoothing, nên nên so sánh tương đối giữa các lớp, không đọc như xác suất đã hiệu chỉnh.

### 2. Huấn luyện lại từ đầu

1. Tải bộ **CIC-DDoS2019** từ trang của Canadian Institute for Cybersecurity (University of New Brunswick) và đặt vào thư mục dữ liệu của bạn.
2. Mở `notebooks/DDoS_CIC2019_PyTorch_Lightning_final.ipynb` trên Colab (nên bật GPU) và đặt `DDOS_ROOT` (hoặc sửa `DATA_DIR`, `OUT_DIR`) theo nơi bạn để dữ liệu.
3. Chạy tuần tự. Mô hình tốt nhất được lưu bằng `ModelCheckpoint`.
4. Biến `ALLOW_OVERWRITE_MODEL` mặc định là `False` để tránh ghi đè mô hình đã lưu. Chỉ bật khi thật sự muốn huấn luyện lại.

Dữ liệu gốc **không** nằm trong repo vì dung lượng lớn. Số liệu ở đây được tính trên một bản CSV đã rút gọn (400.004 luồng, bỏ 51 luồng `WebDDoS` vì quá ít mẫu), nên tải dữ liệu từ nguồn khác có thể cho số hơi khác.

> Notebook tạo file demo cần `outputs/cache_sampled.parquet`, được sinh ra khi chạy notebook huấn luyện.

## ⚠️ Hạn chế

- Chia dữ liệu **ngẫu nhiên** và chạy với **một hạt giống**, nên số liệu có thể hơi lạc quan so với đánh giá theo từng ngày thu thập.
- Năm lớp phản xạ UDP vẫn yếu. Dữ liệu không có số hiệu cổng nên mô hình khó phân biệt.
- Chưa làm: bản đồ tương quan đặc trưng, so sánh Adam với SGD, thử mạng 1D-CNN.

## 🔭 Hướng cải thiện

- Thêm mẫu hoặc lấy mẫu lại cho các lớp yếu, thử focal loss.
- Đặt ngưỡng quyết định riêng cho từng lớp.
- Thống kê các mẫu có nhãn mâu thuẫn trong dữ liệu.
- Đánh giá theo ngày thu thập để kiểm tra khả năng tổng quát hóa.

## 📚 Tài liệu tham khảo

- Sharafaldin, Lashkari, Hakak, Ghorbani. *Developing Realistic Distributed Denial of Service (DDoS) Attack Dataset and Taxonomy*. IEEE ICCST, 2019. Bộ dữ liệu CIC-DDoS2019.
- [PyTorch Lightning](https://lightning.ai/docs/pytorch/stable/)
- [TorchMetrics](https://lightning.ai/docs/torchmetrics/stable/)
