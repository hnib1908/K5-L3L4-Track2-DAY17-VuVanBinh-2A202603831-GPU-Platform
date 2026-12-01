# S2 · Song song, chia shard và autoscale

## Dự đoán và thực đo

Matrix dùng 8 worker theo commit `ce0afd1`. Mỗi ô ghi dự đoán → thực đo,
tính theo tốc độ so với chạy tuần tự.

| Workload | Threads | Processes | Async |
|---|---:|---:|---:|
| W1 · Python thuần | 0,95× → 1,02× | 4,00× → 2,35× | 1,00× → 1,01× |
| W2 · SHA-256 | 3,80× → 5,79× | 3,00× → 2,44× | 1,00× → 1,00× |
| W3 · Chờ IO | 7,00× → 8,21× | 5,80× → 5,39× | 7,50× → 8,63× |

[Dự đoán gốc](predictions.yaml) · [Matrix](../../results/s2/matrix.json)

* W1 processes, 4,00× → 2,35×: Các process chạy được Python thuần trên nhiều lõi. Phép đo cũng tính thời gian tạo pool bằng spawn, gửi tác vụ và nhận kết quả. Với chỉ 16 tác vụ, các chi phí này có thể chiếm tỷ lệ đáng kể.
* W2 threads, 3,80× → 5,79×: Hàm băm SHA-256 nhả GIL khi xử lý khối dữ liệu lớn, nên nhiều thread có thể thực sự làm việc song song. Threads cũng tránh chi phí khởi động process. Kết quả cho thấy dự đoán ban đầu đã đánh giá thấp lợi ích này.
* W3 async, 7,50× → 8,63×: Phần lớn thời gian là chờ IO. Trong lúc một yêu cầu chờ phản hồi, event loop có thể tiến hành yêu cầu khác. Mức 8,63× là tỷ số giữa hai lượt đo. Chênh lệch chi phí mỗi lượt gọi và dao động thời gian phản hồi có thể góp phần làm tỷ số cao hơn 8.

## Scaling W1 và Amdahl

| Số process | Thời gian | Speed-up so với 1 process |
|---:|---:|---:|
| 1 | 2,67 s | 1,00× |
| 2 | 1,47 s | 1,82× |
| 4 | 1,05 s | 2,54× |
| 8 | 0,83 s | 3,22× |

Fit `1/S(n) = 1/n + s(1 − 1/n)` cho `s ≈ 0,187`.
[Đường scaling](../../results/s2/scale_w1_processes.json)

Theo đường fit Amdahl, khoảng 18,7% thời gian là phần không giảm theo số process. Đây là tỷ lệ hiệu dụng, có thể gộp cả việc tuần tự lẫn chi phí quản lý process. Với 8 process, mô hình dự báo khoảng 3,47×, còn thực đo là 3,22×. Vì vậy tăng số process đem lại lợi ích giảm dần.

## Chia shard và so sánh autoscaler

Cả 6.000 kiện được xử lý đúng một lần, độ lệch tải 1,03×.
[Kết quả shard](../../results/s2/shard.json)

Hai policy chạy cùng trace mô phỏng và đều xử lý 1.613 yêu cầu.

| Policy | p95 chờ | Worker-seconds | Chi phí theo công thức lab |
|---|---:|---:|---:|
| CPU | 122 s | 204 | 18.486,2 |
| Queue | 1 s | 300 | 300,4 |

Policy queue dùng thêm 96 worker-seconds, nhưng p95 chờ giảm từ 122 xuống 1 giây. Công thức lab tính cả thời gian khách chờ quá SLO 2 giây, nên khoản phạt giảm đủ để bù tài nguyên tăng thêm. Với workload IO, worker có thể kín việc nhưng dành phần lớn thời gian chờ phản hồi. Trong mô phỏng, một worker bận hoàn toàn chỉ dùng khoảng 15% CPU, thấp hơn mục tiêu 60% của policy CPU. Hàng đợi dài lên là tín hiệu trực tiếp hơn cho biết yêu cầu đến nhanh hơn tốc độ xử lý.

[Kết quả S2](../../results/s2.json)