<div align="center">

[![中文](https://img.shields.io/badge/语言-简体中文-red?style=for-the-badge)](./README.md)
[![English](https://img.shields.io/badge/Language-English-blue?style=for-the-badge)](./README.en.md)

</div>

# Element KandinskySR

适用于 ComfyUI 的一步式 x2 和 x4 图像超分辨率工具，由 [Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) 强力驱动。单一 45 亿参数的 Kandinsky 5 Transformer 同时支持两种放大倍数；其文本塔（text tower）和交叉注意力机制已被预烘焙（pre-baked）进小型的时间步（per-timestep）表格中，因此**无需提示词，也无需文本编码器**。每个 1024 px 的输出图块通过 FLUX VAE 进行编码，一步修正后解码。

[![Kandinsky Lab](https://img.shields.io/badge/Kandinsky%20Lab-GitHub-blue?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kandinskylab/kandinsky-image-sr)
[![Weights](https://img.shields.io/badge/ImageSR%202.0-HuggingFace-yellow?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)

<img width="1729" height="966" alt="image" src="https://github.com/user-attachments/assets/d541099c-a030-4967-834e-18dd90f90162" />

> [!IMPORTANT]  
> **为什么新建一个仓库，而不是使用官方的 ComfyUI 扩展？**  
> 虽然官方提供了 [Kandinsky ComfyUI 节点](https://github.com/kandinskylab/kandinsky-image-sr/tree/main/comfyui)，但它需要安装 `diffusers` 库，这经常会导致严重的依赖冲突，并破坏你 ComfyUI 环境中的其他节点。
> 
> **本仓库是一个专为 ComfyUI 生态系统设计、完全独立的替代方案：**
> * **🚫 告别依赖地狱**：完全基于 ComfyUI 原生的 `torch` 和 attention 栈重写。**无需安装 `diffusers`。**
> * **⚡ 性能优化**：深度集成 ComfyUI 内存管理器，显存控制更安全；内置 1024px 无缝平铺，支持可选的 `torch.compile` 加速。
> * **🛠️ 更好的体验**：首次运行自动下载模型，支持通过 ComfyUI Manager 轻松安装。

## 功能特性

- **x2 和 x4 放大** - 支持任意尺寸的 `IMAGE` 输入；批次图像将逐张进行放大
- **自动下载模型** - 加载器会在首次运行时从 Hugging Face 获取检查点（权重）
- **零额外依赖** - Transformer 基于 ComfyUI 自身的 torch 和 attention 重新实现；无需 Diffusers
- **ComfyUI 内存管理** - 模型通过 ComfyUI 的模型管理器进行加载和卸载
- **无缝平铺** - 使用边界感知的汉宁窗（Hanning windows）混合 1024px 输出图块，与参考管线完全一致
- **创造力控制** - 支持模型为每种放大倍数预设的九种校准强度
- **可选的 torch.compile** - 经过短暂的首次编译后，Transformer 速度提升约 30%

## 节点

| 节点 | 描述 |
|------|-------------|
| **Element_KandinskySR Model Loader** | 下载（如有需要）并加载 Transformer 和 FLUX VAE |
| **Element_KandinskySR Upscale** | 将图像放大 x2 或 x4 |

两个节点均归类在 `Element_KandinskySR` 类别下。

## 安装

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/supElement/ComfyUI_Element_KandinskySR.git
cd ComfyUI_Element_KandinskySR
pip install -r requirements.txt
```

或在 ComfyUI Manager 中搜索 `ComfyUI_Element_KandinskySR`。

## 模型文件与目录结构

首次执行时，**Element_KandinskySR Model Loader** 将自动从 [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) 下载两个必需的权重文件。

如果你更愿意手动管理模型，请确保文件放置在如下所示的精确目录结构中：

```text
📂 ComfyUI/
└── 📂 models/
    └── 📂 kandinsky_sr/
        └── 📂 Kandinsky-ImageSR-2.0/
            ├── 📂 transformer/
            │   └── 📄 diffusion_pytorch_model.safetensors (约 7.9 GB)
            └── 📂 vae/
                └── 📄 diffusion_pytorch_model.safetensors (约 160 MB)
```

**必需的文件：**
*   `.../transformer/diffusion_pytorch_model.safetensors` (7.9 GB)
*   `.../vae/diffusion_pytorch_model.safetensors` (160 MB)

> **手动安装注意事项：**
> 如果你已手动放置了文件，请将 **Element_KandinskySR Model Loader** 节点中的 `download_if_missing` 选项设置为 **`False`**（取消勾选），以防止节点尝试重新下载它们。

## 设置说明

- `upscale_factor`（放大倍数）：4 或 2。模型对两者均进行了训练。
- `creativity`（创造力）：（0 到 8，默认 4）：校准后的一步强度。较低的值更接近输入原图；较高的值会创造更多纹理。
- `overlap`（重叠度）：（默认 0.25）：图块重叠度。值越大，接缝越平滑，但速度越慢。
- `tile_batch_size`（图块批次大小）：（默认 1）：一起处理的图块数量。模型受计算限制，因此更大的批次只会增加显存占用。
- `precision`（精度）：`bf16` 与参考一致；`fp32` 会使内存翻倍。
- `attention`（注意力机制）：`auto` 遵循 ComfyUI 的注意力设置；`sdpa` 和 `sage` 强制使用指定的方式。
- `torch_compile`：需要 Triton（Windows 上为 `triton-windows`）。

模型是确定性的：没有噪声，因此没有随机种子（seed）。

## 性能表现

在 RTX PRO 6000 Blackwell Max-Q 上测量（bf16，开启 `torch_compile`，模型已加载）：

| 输入尺寸 | 输出尺寸 | 图块数 | 耗时 |
|---|---|---|---|
| 256x256 | x4, 1024x1024 | 1 | 0.6 秒 |
| 512x512 | x2, 1024x1024 | 1 | 0.7 秒 |
| 512x512 | x4, 2048x2048 | 9 | 4.6 秒 |
| 600x400 | x4, 2400x1600 | 6 | 3.4 秒 |
| 1024x1024 | x2, 2048x2048 | 9 | 4.9 秒 |
| 1024x1024 | x4, 4096x4096 | 25 | 10 秒 |
| 2048x2048 | x2, 4096x4096 | 25 | 12 秒 |

- 每个图块的 Transformer 耗时约 0.2 秒，加上 0.25 秒的 VAE 编码和解码时间。如果未开启 `torch_compile`，Transformer 每个图块约需 0.28 秒。
- 当 `tile_batch_size` 为 1 时（7.9 GB 权重），峰值显存约为 11 GB。批次中每增加一个图块，显存占用增加约 2.5 GB。

## 许可证

MIT 许可证，与原版 Kandinsky ImageSR 2.0 代码和权重保持一致。捆绑的 VAE 来自 FLUX.1-schnell（Apache-2.0）。
