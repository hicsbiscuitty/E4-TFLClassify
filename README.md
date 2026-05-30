# 基于 TensorFlow Lite 和 CameraX 的实时花卉识别应用

根据教程最终实现了，Android应用通过摄像头实时捕捉画面，并能够识别出 **雏菊 (Daisy)**、**蒲公英 (Dandelion)**、**玫瑰 (Roses)**、**向日葵 (Sunflowers)** 和 **郁金香 (Tulips)**。
**结果截图**：<img width="1080" height="2400" alt="Screenshot_20260527_122134" src="https://github.com/user-attachments/assets/fcd643e4-8167-43d8-a3d8-b50c876ab914" />
             <img width="1080" height="2400" alt="Screenshot_20260529_145759" src="https://github.com/user-attachments/assets/c2d9fa7b-24a9-4b0a-95c4-033738ac5be4" />
             <img width="1080" height="2400" alt="Screenshot_20260529_145905" src="https://github.com/user-attachments/assets/394bbd37-96db-4f4e-b8ea-7bd69edb9fd2" />

## 核心功能

- **1**：利用 AndroidX CameraX 库实现每秒多帧的实时分析。
- **2**：自动检测设备硬件环境，支持通过 GPU 加速 TFLite 模型运行，降低延迟。
- **3**：采用 `ImageAnalysis.Analyzer` 异步分析，预览画面与 AI 推理互不干扰。
- **4**：通过 RecyclerView 实时刷新识别类别及置信度百分比。

## 技术架构

### 1. 机器学习 (TensorFlow Lite)
- **模型封装**：使用 TFLite Model Maker 训练的 `.tflite` 模型，通过 ML Model Binding 自动生成封装类。
- **数据管线**：实现从 `ImageProxy` -> `Bitmap` -> `TensorImage` 的高效转换。

### 2. 相机框架 (CameraX)
- **生命周期绑定**：使用 `ProcessCameraProvider` 将相机取景、预览与推理分析绑定至生命周期。
- **异步处理**：利用 `ImageAnalysis` 提取帧数据，确保 UI 线程的流畅度。

