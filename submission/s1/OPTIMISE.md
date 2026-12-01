# S1 · Tối ưu pipeline trên Tesla T4

## Profile trước khi tối ưu

Baseline ghi 5,86 ms chờ batch và 16,84 ms cho khối truyền dữ liệu,
tính toán và đồng bộ. [Profile baseline](../../results/s1/profile_baseline_summary.json)

Khối truyền dữ liệu, tính toán và đồng bộ mất 16,84 ms, lớn hơn 5,86 ms chờ batch. Đây là khối nên xem kỹ trước. Thử tăng DataLoader từ 0 lên 2 worker để kiểm tra xem chuẩn bị batch song song có giảm thời gian cả bước train hay không.

## Kết quả theo lượt đo

| Lượt | Train (ảnh/s) | Inference (ảnh/s) | p95 inference | Khớp dự đoán |
|---|---:|---:|---:|---:|
| `baseline` | 773 | 1.847 | 4,04 ms | 100% |
| `workers2` | 704 | 1.303 | 11,85 ms | 100% |
| `infer-batch32` | 822 | 2.500 | 3,83 ms | 100% |
| `train-batch32` | 1.200 | 1.730 | 5,84 ms | 100% |

## Thay đổi không hiệu quả

`workers2` giảm thời gian chờ batch từ 5,86 xuống 1,42 ms.
Khối truyền dữ liệu, tính toán và đồng bộ tăng từ 16,84 lên 21,53 ms.
Throughput train giảm khoảng 9%. [Profile `workers2`](../../results/s1/profile_workers2_summary.json)

Chờ batch giảm từ 5,86 xuống 1,42 ms, tiết kiệm khoảng 4,44 ms. Nhưng khối truyền, tính toán và đồng bộ tăng khoảng 4,69 ms, lớn hơn phần tiết kiệm. Throughput train thực tế giảm từ 773 xuống 704 ảnh/s. Tranh chấp tài nguyên trên máy 2 vCPU là một giả thuyết. Để kiểm tra, chạy lặp lại với 0 và 2 worker, rồi đối chiếu CPU utilization và trace ở các đoạn copy, chạy kernel và đồng bộ GPU.

## Thay đổi batch và lượt được chọn

- `infer-batch32` đạt 1,35× throughput inference của baseline, với p95 3,83 ms
  và cold start 0,197 s.
- `train-batch32` đạt 1,55× throughput train của baseline, với loss cuối epoch
  giảm từ 1,964 xuống 1,774.

Batch inference lớn hơn có thể chia chi phí gọi kernel và xử lý batch cho nhiều ảnh hơn. Kết quả infer-batch32 đạt 2.500 ảnh/s, p95 3,83 ms và khớp dự đoán tham chiếu 100%. Batch train lớn hơn giúp xử lý nhiều ảnh mỗi bước với ít bước hơn trong một epoch. train-batch32 đạt 1.200 ảnh/s khi train, nhưng inference chỉ đạt 1.730 ảnh/s với p95 5,84 ms. Chọn infer-batch32 vì số export được dùng để thiết kế dịch vụ inference.

[Kết quả đã export](../../results/s1.json)