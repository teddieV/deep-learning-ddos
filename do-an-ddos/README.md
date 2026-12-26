# Phát hiện và phân loại tấn công DDoS bằng học sâu

<img src="../assets/hero.svg" alt="Phát hiện và phân loại tấn công DDoS bằng mạng nơ-ron và PyTorch Lightning. Mỗi nhân vật đại diện cho một loại tấn công." width="100%">

Đồ án môn Học sâu ứng dụng, thực hiện theo nhóm. Trong các hình minh họa, mỗi nhân vật đại diện cho một loại tấn công; nhân vật màu xanh ngọc là lưu lượng bình thường.

[Vấn đề](#vấn-đề) · [Cách hoạt động](#cách-hoạt-động) · [Kết quả](#kết-quả) · [Hạn chế](#hạn-chế) · [Chạy lại](#chạy-lại) · [Thuật ngữ](#thuật-ngữ)

## Tóm tắt

- **Mục tiêu:** nhận biết lưu lượng mạng nào là tấn công DDoS và thuộc loại nào.
- **Dữ liệu:** 399.953 luồng mạng từ bộ dữ liệu công khai CIC-DDoS2019.
- **Mô hình:** hai mạng nơ-ron nhỏ viết bằng PyTorch Lightning; mô hình phân loại có 17.868 tham số.
- **Kết quả:** phát hiện tấn công gần như chính xác (F1 0,9993). Phân loại 12 lớp đạt accuracy 0,9724, nhưng năm loại tấn công ít dữ liệu vẫn hay bị nhầm (macro-F1 0,7654).

## Vấn đề

Một máy chủ chỉ phục vụ được một số lượng yêu cầu nhất định cùng lúc. **Tấn công từ chối dịch vụ phân tán (DDoS)** lợi dụng điều này: kẻ tấn công điều khiển nhiều máy cùng gửi yêu cầu giả, khiến máy chủ quá tải và người dùng thật không truy cập được.

Để ngăn chặn, người quản trị cần biết hai điều:

1. **Có đang bị tấn công không?** Nếu báo nhầm, người dùng thật bị chặn. Nếu bỏ sót, hệ thống ngừng hoạt động.
2. **Đó là loại tấn công nào?** Mỗi loại lợi dụng một dịch vụ khác nhau nên cần biện pháp xử lý khác nhau.

Lượng lưu lượng quá lớn để con người theo dõi thủ công. Đồ án này dùng học sâu để trả lời cả hai câu hỏi một cách tự động.

<details>
<summary><b>11 loại tấn công trong dữ liệu</b></summary>

| Loại | Cách tấn công |
|---|---|
| NTP, DNS, LDAP, SNMP, MSSQL, NetBIOS, Portmap, TFTP | **Tấn công phản xạ.** Kẻ tấn công giả địa chỉ của nạn nhân rồi gửi yêu cầu nhỏ đến các máy chủ trung gian. Các máy chủ này gửi câu trả lời, thường lớn hơn nhiều, về phía nạn nhân. Tên loại là tên dịch vụ bị lợi dụng. |
| Syn | Gửi hàng loạt yêu cầu mở kết nối nhưng không hoàn tất, khiến máy chủ phải giữ chỗ chờ. |
| UDP | Gửi ồ ạt gói tin UDP để làm nghẽn đường truyền. |
| UDPLag | Làm chậm hoặc gián đoạn kết nối UDP giữa máy khách và máy chủ. |

Ngoài ra có lớp **BENIGN**, là lưu lượng bình thường.

</details>

## Cách hoạt động

<img src="../assets/hai-buoc.svg" alt="Bước 1 hỏi luồng có phải tấn công không; nếu không thì đó là lưu lượng bình thường. Bước 2 xác định tấn công thuộc loại nào trong 11 loại." width="100%">

**Đầu vào.** Hệ thống không đọc nội dung người dùng gửi. Nó xem các **luồng mạng**: mỗi luồng là một cuộc trao đổi giữa hai máy, được tóm tắt bằng 65 con số như thời lượng, số gói tin và kích thước gói.

**Bước 1: phát hiện.** Mô hình thứ nhất tính xác suất luồng là tấn công. Nếu xác suất từ 0,5 trở lên, luồng được chuyển sang bước 2.

**Bước 2: phân loại.** Mô hình thứ hai xác định luồng thuộc loại tấn công nào.

**Huấn luyện và kiểm tra.** Dữ liệu được chia ba phần: 70% để học, 15% để chọn phiên bản tốt nhất, 15% để kiểm tra lần cuối. Mọi kết quả bên dưới đều đo trên phần cuối, gồm 59.993 luồng mô hình chưa từng thấy.

<details>
<summary><b>Chi tiết kỹ thuật</b></summary>

```
65 đặc trưng → 128 nơ-ron → 64 nơ-ron → 12 lớp        (17.868 tham số)
Mỗi tầng ẩn: Linear → BatchNorm → ReLU → Dropout
```

| Thành phần | Lựa chọn |
|---|---|
| Tổ chức mã nguồn | `LightningDataModule`, `LightningModule`, `Trainer` |
| Tối ưu | AdamW, OneCycleLR |
| Siêu tham số | 20 lần thử tự động, chọn theo macro-F1 trên tập kiểm định |
| Chọn mô hình | `ModelCheckpoint` giữ epoch có macro-F1 kiểm định cao nhất |
| Hạn chế quá khớp | BatchNorm, Dropout, weight decay, label smoothing, dừng sớm |
| Phần cứng | GPU Tesla T4, mixed precision; khoảng 2 phút huấn luyện mô hình 12 lớp |

Dữ liệu được chia ngẫu nhiên có phân tầng. Thông số chuẩn hóa chỉ tính từ tập huấn luyện để tránh rò rỉ thông tin sang tập kiểm tra.

</details>

## Kết quả

<img src="../assets/so-lieu.svg" alt="Phát hiện tấn công: F1 0,9993. Phân loại 12 lớp: accuracy 0,9724, macro-F1 0,7654." width="100%">

### Phát hiện tấn công: gần như chính xác

| Trên tập kiểm tra | Tổng số | Mô hình sai | Tỉ lệ sai |
|---|---:|---:|---:|
| Luồng bình thường bị báo nhầm là tấn công | 14.185 | 11 | 0,078% |
| Luồng tấn công bị bỏ sót | 45.808 | 53 | 0,116% |

### Phân loại: tốt ở loại phổ biến, yếu ở loại hiếm

Hai con số 0,9724 và 0,7654 cùng đo một mô hình nhưng trả lời hai câu hỏi khác nhau:

- **Accuracy 0,9724:** trong tất cả các luồng, mô hình đoán đúng bao nhiêu? Các loại có nhiều dữ liệu quyết định gần hết con số này.
- **Macro-F1 0,7654:** nếu coi mọi loại quan trọng như nhau, mô hình làm tốt đến đâu? Loại hiếm cũng có trọng số bằng loại phổ biến, nên điểm yếu hiện rõ.

Dữ liệu rất mất cân bằng: loại NTP có 100.000 luồng, còn Portmap chỉ có 685. Vì vậy macro-F1 phản ánh chất lượng phân loại trung thực hơn.

<img src="../assets/f1-tung-lop.svg" alt="F1 từng lớp: BENIGN 0,997; NTP 0,996; TFTP 0,996; Syn 0,993; UDP 0,943; MSSQL 0,876; UDPLag 0,831; SNMP 0,633; LDAP 0,539; Portmap 0,524; NetBIOS 0,455; DNS 0,401" width="100%">

### Mô hình nhầm ở đâu

<img src="../assets/nham-lan.svg" alt="Các cặp hay nhầm: DNS thành LDAP 29%, LDAP thành SNMP 22%, SNMP thành LDAP 21%, NetBIOS thành Portmap 28%, Portmap thành NetBIOS 21%, UDPLag thành UDP 18%" width="100%">

Mô hình đoán sai 1.653 luồng (2,8%). Phần lớn là nhầm giữa hai loại tấn công; chỉ 77 lỗi là nhầm giữa tấn công và bình thường. Hình trên cho thấy các cặp nhầm chính. Ngoài ra, khoảng một phần năm số luồng DNS và NetBIOS bị đoán thành MSSQL.

Một cách giải thích là các loại này đều thuộc nhóm tấn công phản xạ nên tạo ra lưu lượng giống nhau, trong khi dữ liệu đưa vào mô hình không có số hiệu cổng, thông tin giúp phân biệt dịch vụ. Đây là giả thuyết, đồ án chưa kiểm chứng.

### So sánh với phương pháp khác

| Mô hình | F1 phát hiện | Accuracy 12 lớp | Macro-F1 12 lớp |
|---|---:|---:|---:|
| Logistic Regression | 0,9937 | 0,9428 | 0,6517 |
| Random Forest | **0,9996** | **0,9742** | 0,7589 |
| Mạng nơ-ron của đồ án | 0,9993 | 0,9724 | **0,7654** |

Mạng nơ-ron và Random Forest cho kết quả gần như ngang nhau. Đồ án không kết luận học sâu tốt hơn trong bài toán này: với dữ liệu dạng bảng, các mô hình cây như Random Forest vẫn là lựa chọn rất mạnh.

<details>
<summary><b>Kiểm tra quá khớp và tác dụng của regularization</b></summary>

- **Không thấy dấu hiệu quá khớp.** Trong cả 20 epoch, độ chính xác trên tập huấn luyện không cao hơn tập kiểm định. Macro-F1 kiểm định (0,7616) gần bằng macro-F1 kiểm tra (0,7654).
- **Mô hình có thể còn cải thiện nếu học lâu hơn.** Kết quả tốt nhất nằm ở epoch cuối cùng.
- **Regularization gần như không tạo khác biệt.** Khi thêm dần từng kỹ thuật, macro-F1 kiểm định chỉ dao động từ 0,742 đến 0,746.

</details>

<details>
<summary><b>Biểu đồ chi tiết</b></summary>

**Ma trận nhầm lẫn.** Mỗi hàng là một loại thật, mỗi cột là loại mô hình đoán. Ô trên đường chéo càng đậm thì mô hình đoán đúng càng nhiều.

![Ma trận nhầm lẫn](outputs/figures/confusion_multiclass.png)

**Quá trình học.** Kết quả sau mỗi epoch trên tập huấn luyện và tập kiểm định.

![Đường học](outputs/figures/curves_multiclass.png)

**Đánh giá bước phát hiện**

![Đánh giá nhị phân](outputs/figures/binary_eval.png)

**Thí nghiệm regularization**

![Ablation](outputs/figures/ablation.png)

</details>

## Hạn chế

- **Kết quả có thể lạc quan hơn thực tế.** Dữ liệu được chia ngẫu nhiên nên tập kiểm tra khá giống tập huấn luyện. Lưu lượng trong một hệ thống khác, hoặc ở thời điểm khác, có thể cho kết quả thấp hơn.
- **Mới chạy với một hạt giống ngẫu nhiên**, nên chưa biết kết quả dao động bao nhiêu giữa các lần huấn luyện.
- **Năm loại tấn công còn yếu:** DNS, NetBIOS, Portmap, LDAP và SNMP.
- **Chưa thử trên lưu lượng thời gian thực.** Hệ thống hiện đọc dữ liệu từ file CSV.

**Hướng phát triển:** bổ sung dữ liệu cho các loại hiếm, thử hàm mất mát focal loss, đặt ngưỡng riêng cho từng loại, và đánh giá theo ngày thu thập dữ liệu.

## Chạy lại

### Dùng thử mô hình đã huấn luyện

1. Mở `notebooks/DDoS_Inference_final.ipynb` trên Google Colab.
2. Thêm một ô ở đầu notebook và chạy:

   ```python
   !git clone https://github.com/teddieV/deep-learning-ddos.git
   import os
   os.environ["DDOS_ROOT"] = "/content/deep-learning-ddos/do-an-ddos"
   ```

3. Chạy các ô từ trên xuống. Với file mẫu mặc định `demo_input_4.csv`, phần đối chiếu nhãn phải cho accuracy khoảng 0,79.
4. Ở ô cuối, giao diện web mở ra. Tải lên một file `demo_input_*.csv` trong thư mục `demo/` rồi bấm **Submit**.

Mỗi file demo có 480 luồng, chia đều cho 12 lớp. Vì vậy accuracy trên file demo (0,77 đến 0,83) thấp hơn trên tập kiểm tra: các loại khó chiếm tỉ lệ lớn hơn nhiều.

### Huấn luyện lại từ đầu

1. Tải bộ dữ liệu CIC-DDoS2019 từ Canadian Institute for Cybersecurity. Dữ liệu không nằm trong repo vì dung lượng lớn.
2. Mở `notebooks/DDoS_CIC2019_PyTorch_Lightning_final.ipynb`, bật GPU và đặt `DDOS_ROOT` theo nơi lưu dữ liệu.
3. Chạy các ô từ trên xuống. Để ghi đè mô hình đã lưu, đổi `ALLOW_OVERWRITE_MODEL` thành `True`.

Đồ án dùng một bản dữ liệu đã rút gọn (400.004 luồng, bỏ 51 luồng WebDDoS vì quá ít mẫu), nên kết quả từ dữ liệu tải ở nguồn khác có thể hơi khác.

<details>
<summary><b>Cấu trúc thư mục</b></summary>

```
do-an-ddos/
├── notebooks/
│   ├── DDoS_CIC2019_PyTorch_Lightning_final.ipynb   huấn luyện và đánh giá
│   ├── DDoS_Inference_final.ipynb                   dự đoán bằng mô hình đã lưu, giao diện web
│   └── DDoS_Create_Demo_Datasets.ipynb              tạo file demo
├── outputs/
│   ├── results.json                                 toàn bộ số liệu
│   ├── preprocessing.joblib                         thông số chuẩn hóa
│   ├── model/                                       hai mô hình đã huấn luyện
│   └── figures/                                     biểu đồ
└── demo/                                            dữ liệu mẫu và nhãn để đối chiếu
```

Notebook tạo file demo cần `outputs/cache_sampled.parquet`, file này sinh ra khi chạy notebook huấn luyện.

</details>

## Thuật ngữ

| Thuật ngữ | Giải thích |
|---|---|
| Luồng mạng (flow) | Một cuộc trao đổi dữ liệu giữa hai máy, được tóm tắt bằng các con số thống kê |
| Lớp | Một nhóm mà mô hình phải phân biệt. Ở đây có 12 lớp: bình thường và 11 loại tấn công |
| Tham số | Những con số bên trong mô hình, được điều chỉnh trong quá trình học |
| Epoch | Một lượt mô hình học qua toàn bộ dữ liệu huấn luyện |
| Precision | Trong những lần mô hình báo là loại X, bao nhiêu lần đúng |
| Recall | Trong tất cả luồng thật sự thuộc loại X, mô hình tìm ra được bao nhiêu |
| F1 | Điểm kết hợp precision và recall, từ 0 đến 1, càng cao càng tốt |
| Macro-F1 | Trung bình F1 của các lớp, mỗi lớp có trọng số như nhau |
| Quá khớp (overfitting) | Mô hình ghi nhớ dữ liệu đã học nhưng làm kém trên dữ liệu mới |
| Regularization | Các kỹ thuật giúp hạn chế quá khớp |

## Tài liệu tham khảo

- I. Sharafaldin, A. H. Lashkari, S. Hakak, A. A. Ghorbani. *Developing Realistic Distributed Denial of Service (DDoS) Attack Dataset and Taxonomy*. IEEE ICCST, 2019.
- [Tài liệu PyTorch Lightning](https://lightning.ai/docs/pytorch/stable/)
- [Tài liệu TorchMetrics](https://lightning.ai/docs/torchmetrics/stable/)
