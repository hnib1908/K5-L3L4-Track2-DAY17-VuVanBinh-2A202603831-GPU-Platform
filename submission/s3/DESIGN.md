# S3 · Thiết kế mở rộng dịch vụ phân loại ảnh kiện hàng

> Số liệu và giả định dưới đây lấy từ kết quả lab và [design.yaml](design.yaml).

## 1. Ứng dụng và tải

- Tải giả định từ 1 lên 100 trạm camera. Mỗi yêu cầu chứa một ảnh và trả về nhãn của ResNet-18.
- Trung bình `100 × 5 = 500 request/s`. Peak `100 × 20 = 2.000 request/s` khi các trạm gửi ảnh đã đệm.
- SLO giả định là p95 200 ms từ lúc API nhận ảnh đến lúc trả nhãn.

Bộ điều khiển trạm dùng nhãn để chọn nhánh băng chuyền. Nhân viên xử lý các kiện chưa có nhãn hoặc có nhãn không chắc chắn. Mỗi trạm giả định gửi trung bình 5 ảnh/giây và có thể gửi 20 ảnh/giây khi đẩy ảnh đã đệm. Nếu camera cách điểm rẽ 0,5 m và băng chuyền chạy 1 m/s, kiện mất khoảng 500 ms để tới điểm rẽ. Mục tiêu p95 200 ms dành cho dịch vụ phân loại, chừa khoảng 300 ms cho truyền ảnh, xử lý điều khiển và cơ cấu gạt. Khoảng cách và tốc độ băng chuyền cần được xác nhận tại trạm.

## 2. Nút thắt

- S1 đo **2.500,29 ảnh/s** trên Tesla T4 với batch inference 32. Cold start benchmark là **0,197 s**.
- S2 mô phỏng cùng trace và ghi p95 chờ **1 s** với policy queue, **122 s** với policy CPU.

CPU giải mã, kiểm tra và chuẩn hóa ảnh. GPU chạy ResNet-18 theo batch. Việc gửi ảnh qua mạng và đọc, ghi hàng đợi có thể mất thời gian chờ IO. Số 2.500,29 ảnh/s của S1 là mốc năng lực trên Tesla T4 với batch 32. Kết quả S2 1 s so với 122 s cho thấy policy theo hàng đợi phản ứng tốt hơn trong trace mô phỏng đó. Để xác nhận SLO 200 ms, cần đo toàn tuyến với kích cỡ ảnh, phân bố tải và thời gian gom batch thực tế.

[Kết quả S1](../../results/s1.json) · [Kết quả S2](../../results/s2.json)

## 3. Sizing

| Tầng | Replica tại peak, với `ρ = 0,7` | Số yêu cầu đồng thời trung bình tại peak |
|---|---:|---:|
| API/tiền xử lý | `ceil(2000 / (1000 × 0,7)) = 3` | `2000 × 0,010 = 20` |
| GPU inference | `ceil(2000 / (2500,29 × 0,7)) = 2` | `2000 × 0,020 = 40` |

- Cận trên số yêu cầu đến trong cold start GPU ở peak là `2.000 × 10 = 20.000` nếu chưa có replica Ready. Mốc **10 s** là giả định pod-to-Ready.
- Nếu còn một GPU Ready phục vụ theo ngân sách `2.500,29 × 0,7 ≈ 1.750 request/s`, lượng đến vượt ngân sách trong 10 s là khoảng `(2.000 − 1.750) × 10 = 2.500` yêu cầu.

Tải đỉnh cần 3 replica API và 2 replica GPU theo ngân sách sử dụng 70%. Nếu chỉ có một GPU Ready, khoảng 2.500 yêu cầu có thể dồn thêm trong 10 giây chờ GPU thứ hai. Lượng tồn đó tương đương khoảng 1,4 giây xử lý ở mức 1.750 request/s. Vì vậy cần chuẩn bị replica trước peak và giới hạn hàng đợi theo thời gian chờ cho phép. Ví dụ, ngân sách chờ 50 ms tương ứng khoảng 87 yêu cầu với một GPU Ready. Đây là ngưỡng ban đầu để thử tải.

## 4. Kiến trúc và tín hiệu scale

```text
Trạm camera → API/tiền xử lý → Hàng đợi → GPU inference → Nhãn phân loại
```

- Tín hiệu trong cấu hình là CPU cho API và độ dài hàng đợi cho GPU inference.

Theo dõi tốc độ tăng độ dài hàng đợi để phát hiện burst và tuổi của yêu cầu cũ nhất để nhận biết nguy cơ trễ. Với peak dự báo được, khởi động GPU thứ hai trước ít nhất 10 giây theo giả định pod-to-Ready, cộng thêm thời gian đệm cho lập lịch. Nếu burst bất ngờ làm hàng đợi chạm ngưỡng, API giới hạn tiếp nhận để bảo vệ các yêu cầu đã vào hàng đợi. Trạm có thể chuyển kiện sắp quá hạn sang nhánh kiểm tra thủ công.

## 5. Cấp GPU

- Cấu hình cấp **1 Tesla T4 riêng cho mỗi replica**, với **1 GPU tối thiểu** và **2 GPU lúc peak**.

Cấp riêng một Tesla T4 cho mỗi replica giúp tránh tranh chấp GPU với workload khác và dễ đối chiếu năng lực với benchmark S1. Khi có nhiều nhóm dùng chung cluster, có thể đặt quota 2 GPU cho namespace của dịch vụ này để đủ mức peak đã tính, rồi phân bổ quota riêng cho các nhóm khác.

## 6. Manifest

- Nhãn Pod và selector của Service cùng là `app: parcel-inference`. Deployment khai báo `nvidia.com/gpu: 1`.
- Hợp đồng endpoint `/readyz` là trả lỗi cho đến khi weights đã lên GPU và warm-up thành công.

Khi /readyz chưa thành công, Service chỉ gửi lưu lượng đến các pod còn Ready. Pod mới bắt đầu nhận yêu cầu sau khi weights đã được nạp lên GPU và warm-up hoàn tất. Nếu chưa có pod nào Ready, tầng API áp giới hạn chờ hoặc trả lỗi tạm thời theo thời hạn của yêu cầu.

[Deployment](manifests/inference-deployment.yaml) · [Service](manifests/inference-service.yaml)

## 7. Hỏng hóc và xử lý

- Ba tình huống trong mục `failure_modes` của [thiết kế](design.yaml) là ảnh gửi dồn, lỗi nạp weights hoặc thiếu VRAM, và ảnh hỏng hoặc quá lớn.

| Tình huống | Phát hiện | Xử lý và ảnh hưởng |
|---|---|---|
| Nhiều trạm gửi ảnh dồn | Hàng đợi tăng nhanh, yêu cầu cũ nhất chờ lâu | Scale GPU và giới hạn tiếp nhận. Một số kiện có thể phải chuyển sang kiểm tra thủ công. |
| Model lỗi khi nạp hoặc thiếu VRAM | Pod không Ready, log có lỗi nạp weights hoặc CUDA OOM | Giữ lưu lượng trên pod Ready và quay về bản model đang hoạt động. Năng lực phục vụ có thể giảm trong lúc khôi phục. |
| Ảnh hỏng hoặc quá lớn | Tỷ lệ lỗi giải mã hoặc tỷ lệ vượt giới hạn tăng ở một trạm | Từ chối ảnh trước khi đưa vào hàng đợi và báo trạm gửi lại ảnh hợp lệ. |

## 8. Chi phí và đánh đổi

- Luôn chạy một GPU là **24 GPU-giờ/ngày**. Luôn chạy hai GPU là **48 GPU-giờ/ngày**.
- Kịch bản một GPU trong 20 giờ và hai GPU trong 4 giờ dùng `20 × 1 + 4 × 2 = 28 GPU-giờ/ngày`.
- Với **1 USD/GPU-giờ** giả định và `500 × 86.400 = 43.200.000` request/ngày, chi phí riêng GPU là `28 ÷ (43.200.000 ÷ 1.000) ≈ 0,000648 USD/1.000 request`.

Nếu log vận hành cho thấy chỉ cần GPU thứ hai trong 2 giờ mỗi ngày, có thể rút lịch từ 4 xuống 2 giờ. Mức sử dụng giảm từ 28 xuống 26 GPU-giờ/ngày, tiết kiệm 2 USD/ngày theo đơn giá giả định. Đổi lại, burst ngoài khung giờ này sẽ gặp ít công suất dự phòng hơn và có thể phải giới hạn tiếp nhận trong lúc chờ GPU thứ hai Ready.
