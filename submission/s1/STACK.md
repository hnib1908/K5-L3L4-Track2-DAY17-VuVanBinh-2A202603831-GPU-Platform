# Stack GPU của S1

```text
NVIDIA Tesla T4 · 15.360 MiB VRAM · compute capability 7.5 (sm_75)
  → Driver NVIDIA 580.82.07 trên Linux
  → CUDA runtime 13.0 và thư viện cuDNN (mã phiên bản 92800)
  → PyTorch 2.14.1+cu130 trên Python 3.13.16
  → ResNet-18 trong pipeline của bài lab
```

`nvidia-smi` ghi tên GPU, dung lượng VRAM và phiên bản driver. PyTorch ghi phiên bản CUDA của bản build, phiên bản cuDNN và `cuda_available: true`. Benchmark baseline sử dụng thiết bị `cuda` cho cả train và inference. [Kiểm tra môi trường](../../results/env.json) · [Benchmark baseline](../../results/s1/bench_baseline.json)

## Nếu driver quá cũ so với CUDA runtime của wheel

Khi khởi tạo CUDA, runtime có thể trả `cudaErrorInsufficientDriver` (mã 35) nếu driver không hỗ trợ runtime mà ứng dụng nạp. Đây là lỗi tương thích ở ranh giới giữa runtime CUDA và driver NVIDIA. [CUDA Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__TYPES.html)

## Nếu image chỉ chứa kernel build cho `sm_90`

Tesla T4 có compute capability 7.5, còn `sm_90` nhắm tới compute capability 9.0. Nếu image chỉ có kernel `sm_90` và không có mã tương thích cho T4, lệnh khởi chạy kernel sẽ thất bại với lỗi như `cudaErrorNoKernelImageForDevice`. Kernel cần được build với target tương thích, chẳng hạn `sm_75`. [Hopper Compatibility Guide](https://docs.nvidia.com/cuda/hopper-compatibility-guide/) · [CUDA Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__TYPES.html)
