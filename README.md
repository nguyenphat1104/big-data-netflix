# Netflix Recommendation System

Đồ án xây dựng hệ thống gợi ý phim theo Netflix bằng Hadoop HDFS, Apache Spark, TensorFlow và Jupyter Notebook. Dự án được đóng gói bằng Docker Compose để có thể dựng môi trường và chạy notebook ngay trên trình duyệt.

## 1. Yêu cầu

- Docker Desktop hoặc Docker Engine có Docker Compose.
- Máy nên có tối thiểu khoảng 6 CPU cores, 10 GB RAM trống và đủ dung lượng đĩa cho dữ liệu/model/output.
- Trước khi chạy lệnh Docker, cần mở Docker Desktop và chờ Docker daemon sẵn sàng.

## 2. Chuẩn bị dữ liệu

Dữ liệu đã có sẵn trong thư mục data/raw/ml-25m/*, nếu dữ liệu không có thì nên lên kaggle tìm kiếm thông tin về bộ dataset ml-25m này tải xuống và đặt vào vị trí chỉ định để các note book chạy được đúng đường dẫn.

## 3. Dựng hệ thống

Đứng tại thư mục gốc dự án và chạy:

```bash
docker compose up -d
```

Docker Compose sẽ dựng các service:

- `namenode`: Hadoop NameNode.
- `datanode`: Hadoop DataNode.
- `spark-master`: Spark Master.
- `spark-worker`: Spark Worker.
- `notebook`: JupyterLab kèm PySpark và TensorFlow CPU.

Kiểm tra container:

```bash
docker compose ps
```

Xem log nếu cần:

```bash
docker compose logs -f notebook
```

## 4. Truy cập trên trình duyệt

Mở trình duyệt và vào các URL sau:

- JupyterLab: <http://localhost:8888>
- Hadoop NameNode UI: <http://localhost:9870>
- Spark Master UI: <http://localhost:8080>
- Spark Worker UI: <http://localhost:8081>
- Spark Application UI khi notebook đang chạy Spark job: <http://localhost:4040>

JupyterLab được cấu hình không cần token/password. Khi vào JupyterLab, mở thư mục `notebooks`.

## 5. Thứ tự chạy notebook

Nếu muốn chạy lại toàn bộ pipeline từ đầu, chạy notebook theo thứ tự:

1. `notebooks/1_check_environment.ipynb`
2. `notebooks/2_ingest_movielens_to_hdfs.ipynb`
3. `notebooks/3_eda_movielens_spark.ipynb`
4. `notebooks/4_preprocess_feature_engineering.ipynb`
5. `notebooks/5_train_als_spark.ipynb`
6. `notebooks/6_prepare_ncf_dataset.ipynb`
7. `notebooks/7_train_tensorflow_ncf.ipynb`
8. `notebooks/8_evaluate_and_compare_models.ipynb`
9. `notebooks/9_recommendation_result_demo.ipynb`

Các notebook reporting dùng để sinh thêm bảng, hình và nội dung báo cáo:

- `notebooks/2_z_reporting_layer_1_2_environment_ingestion.ipynb`
- `notebooks/3_z_reporting_layer_eda.ipynb`
- `notebooks/7_z_reporting_layer_modeling_pipeline_4567_.ipynb`
- `notebooks/9_z_reporting_layer_final_comparison_demo_89.ipynb`

## 6. Xem biểu đồ, metric và kết quả

Có thể xem trực tiếp trong JupyterLab hoặc mở trên máy host vì các thư mục đã được mount vào container.

Các thư mục kết quả chính:

- `outputs/figures`: biểu đồ EDA, training loss, so sánh model.
- `outputs/metrics`: metric dạng JSON/CSV.
- `outputs/tables`: bảng thống kê dạng CSV.
- `outputs/recommendations`: kết quả gợi ý phim demo.
- `outputs/reporting`: asset phục vụ báo cáo, gồm figures, tables, metrics và markdown.
- `models`: model đã huấn luyện.

Một số metric mẫu đã sinh:

- Spark ALS: RMSE khoảng `0.7780`, MAE khoảng `0.6042`.
- Hybrid TensorFlow NCF: accuracy khoảng `0.9302`, AUC khoảng `0.9747`, loss khoảng `0.1982`.

## 7. Dừng hệ thống

Dừng container:

```bash
docker compose down
```

Nếu muốn xóa luôn volume Hadoop/Spark để chạy lại sạch từ đầu:

```bash
docker compose down -v
```

Lưu ý: `docker compose down -v` sẽ xóa volume HDFS nội bộ của Docker. Dữ liệu local trong `data`, `models` và `outputs` vẫn nằm trong thư mục dự án.
