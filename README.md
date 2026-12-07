# ĐỀ TÀI: NHẬN DIỆN TIN GIẢ (FAKE NEWS DETECTION)

## 1. Giới thiệu đề tài

Đề tài **Nhận diện tin giả (Fake News Detection)** nghiên cứu và xây dựng mô hình học máy nhằm phân biệt các bài báo đáng tin cậy và không đáng tin cậy.

Đề tài sử dụng bộ dữ liệu **ReCOVery News Credibility Dataset**, kết hợp hai nguồn thông tin của bài báo:

- **Văn bản:** Tiêu đề và nội dung bài báo, được trích xuất đặc trưng bằng TF-IDF.
- **Hình ảnh:** Hình ảnh đi kèm bài báo, được trích xuất đặc trưng bằng mô hình MobileNetV2 đã huấn luyện trước.

Các đặc trưng văn bản và hình ảnh được kết hợp để xây dựng mô hình nhận diện tin giả đa phương thức (Multimodal Fake News Detection). Mô hình sử dụng Logistic Regression để đưa ra dự đoán.

## 2. Cấu trúc thư mục

```text
FakeNewsDetection_TieuLuan/
│
├── Code/
│   ├── README.md
│   └── Thuc_nghiem_ReCOVery.ipynb
│
├── Data/
│   ├── README.md
│   └── recovery-news-data.csv
│
└── README.md
```

## 3. Công nghệ sử dụng

- Python
- Google Colab
- Pandas, NumPy
- Scikit-learn
- TensorFlow / Keras
- TF-IDF
- MobileNetV2
- Logistic Regression
- Flask

## 4. Hướng dẫn chạy thực nghiệm

### Bước 1. Mở mã nguồn trên Google Colab

Truy cập notebook thực nghiệm:

[**Mở notebook Thuc_nghiem_ReCOVery.ipynb trên Google Colab**](https://colab.research.google.com/github/thanhlam05/FakeNewsDetection_TieuLuan/blob/main/Code/Thuc_nghiem_ReCOVery.ipynb)

Hoặc mở Google Colab, chọn **File → Open notebook → GitHub**, sau đó tìm repository `thanhlam05/FakeNewsDetection_TieuLuan` và chọn notebook trong thư mục `Code`.

### Bước 2. Chuẩn bị dữ liệu

Khi chạy notebook, tại bước tải dữ liệu, tải lên tệp:

`recovery-news-data.csv`

Tệp dữ liệu được lưu trong thư mục `Data` của repository.

### Bước 3. Chạy chương trình

- Chọn **Runtime → Run all** để chạy toàn bộ notebook.
- Chờ chương trình thực hiện các bước đọc dữ liệu, tiền xử lý văn bản, xử lý hình ảnh, trích xuất đặc trưng và huấn luyện mô hình.
- Tiếp tục chạy các ô lệnh xây dựng website bằng Flask.

**Lưu ý:** Nên chạy toàn bộ notebook từ đầu trong phiên Google Colab mới để tạo đầy đủ dữ liệu, mô hình và các tệp cần thiết cho website. Quá trình chạy có thể mất thời gian do cần xử lý hình ảnh và huấn luyện mô hình.

### Bước 4. Mở website demo

Sau khi chạy đến phần khởi động Flask thành công, notebook sẽ hiển thị đường dẫn truy cập website.

Nhấn vào liên kết **MỞ WEBSITE KIỂM TRA TIN GIẢ** để mở giao diện demo.

## 5. Hướng dẫn sử dụng website

Website gồm hai chức năng chính:

### Chức năng 1. Kiểm tra 275 mẫu dữ liệu

- Chọn một bài báo trong danh sách mẫu kiểm tra.
- Xem tiêu đề và nội dung bài báo.
- Xem nhãn thực tế và nhãn dự đoán của mô hình.
- Theo dõi xác suất dự đoán và kết quả dự đoán đúng hoặc sai.
- Xem hình ảnh đi kèm bài báo nếu có.

### Chức năng 2. Kiểm tra bài báo mới

- Nhập tiêu đề bài báo.
- Nhập nội dung bài báo.
- Tải lên hình ảnh minh họa định dạng PNG, JPG hoặc JPEG.
- Nhấn nút kiểm tra để hệ thống phân tích.
- Website hiển thị kết quả dự đoán và xác suất tương ứng.

Kết quả phân loại gồm:

- **Đáng tin cậy**
- **Không đáng tin cậy**

## 6. Lưu ý khi demo

- Cần có kết nối Internet khi chạy Google Colab.
- Cần tải lên đúng tệp `recovery-news-data.csv` khi notebook yêu cầu.
- Phải chạy các bước tạo mô hình và khởi động Flask trước khi truy cập website.
- Đường dẫn website được tạo bởi Google Colab chỉ có hiệu lực trong thời gian phiên chạy còn hoạt động. Khi phiên Colab kết thúc hoặc bị ngắt kết nối, cần chạy lại notebook để tạo đường dẫn mới.
- Website hiện tại là website demo chạy thông qua Google Colab, chưa phải website được triển khai cố định trên Internet.

## 7. Tác giả

**Phan Thị Thanh Lam**

Repository: [FakeNewsDetection_TieuLuan](https://github.com/thanhlam05/FakeNewsDetection_TieuLuan)
