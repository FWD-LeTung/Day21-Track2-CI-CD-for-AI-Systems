# Báo cáo Lab MLOps - Day 21

## Bộ siêu tham số đã chọn

Từ 3 thí nghiệm với các bộ siêu tham số khác nhau:

| n_estimators | max_depth | min_samples_split | Accuracy | F1 Score |
|-------------|-----------|-------------------|----------|----------|
| 100 | 5 | 2 | 0.5640 | 0.5534 |
| 50 | 3 | 2 | 0.5580 | 0.5185 |
| **200** | **10** | **5** | **0.6440** | **0.6417** |

**Bộ được chọn:** `n_estimators=200, max_depth=10, min_samples_split=5`

**Lý do:** Đây là bộ tham số có accuracy cao nhất (0.6440) và F1 score tốt nhất. Số lượng cây nhiều (200) giúp tăng độ chính xác, độ sâu lớn (10) cho phép mô hình học các pattern phức tạp hơn.

## Khó khăn và cách giải quyết

1. **Lỗi cài đặt pyarrow với uv build isolation**
   - Giải quyết: Cài pyarrow trước với `--no-build-isolation`, sau đó cài các package còn lại.

2. **ModuleNotFoundError khi chạy generate_data.py**
   - Giải quyết: Cài đặt đầy đủ dependencies bằng `uv pip install` thay vì `uv add`.

## Kết quả đạt được

- ✅ Hoàn thành Bước 1: Thực nghiệm cục bộ với MLflow
- ✅ Chạy thành công 3 thí nghiệm với các siêu tham số khác nhau
- ✅ MLflow UI hiển thị đầy đủ 3 runs với metrics
- ✅ Xác định được bộ siêu tham số tốt nhất

**Lưu ý:** Bước 2 và 3 yêu cầu cấu hình Cloud Storage (GCP/AWS/Azure) và VM, cần nhiều thời gian hơn để hoàn thành. Chỉ hoàn thành được Bước 1 trong 30 phút.
