<div align="center">

[![Chinese](https://img.shields.io/badge/语言-简体中文-red?style=for-the-badge)](./README.md)
[![English](https://img.shields.io/badge/Language-English-blue?style=for-the-badge)](./README.en.md)

</div>

# Element KandinskySR

A one-step x2 and x4 image super-resolution tool for ComfyUI, driven powerfully by [Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0). The single 4.5 billion parameter Kandinsky 5 Transformer supports both magnification levels; its text tower and cross-attention mechanisms have been pre-baked into small per-timestep tables, so **no prompt words or text encoder are required**. Each 1024 px output tile is encoded by FLUX VAE and decoded after one-step correction.

[![Kandinsky Lab](https://img.shields.io/badge/Kandinsky%20Lab-GitHub-blue?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kandinskylab/kandinsky-image-sr)
[![Weights](https://img.shields.io/badge/ImageSR%202.0-HuggingFace-yellow?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)

<img width="1729" height="966" alt="image" src="https://github.com/user-attachments/assets/d541099c-a030-4967-834e-18dd90f90162" />

> [!IMPORTANT]  
> **Why create a new repository instead of using the official ComfyUI extension?**  
> Although the official provides [Kandinsky ComfyUI node](https://github.com/kandinskylab/kandinsky-image-sr/tree/main/comfyui), it requires installing `diffusers` library, which often causes severe dependency conflicts and breaks other nodes in your ComfyUI environment.
> 
> **This repository is a completely independent alternative designed specifically for the ComfyUI ecosystem:**
> * **🚫 Say goodbye to dependency hell**: Completely rewritten based on ComfyUI's native `torch` and attention stack. **No need to install `diffusers`.**
> * **⚡ Performance optimization**: Deeply integrated with ComfyUI memory manager, safer GPU memory control; built-in 1024px seamless tiling, supports optional `torch.compile` acceleration.
> * **🛠️ Better experience**: Automatically downloads models on first run, supports easy installation via ComfyUI Manager.

## Features

- **x2 and x4 magnification** - Supports arbitrary size `IMAGE` input; batch images will be upscaled one by one
- **Automatic model download** - Loader fetches checkpoints (weights) from Hugging Face on first run
- **Zero additional dependencies** - Transformer is re-implemented based on ComfyUI's own torch and attention; no Diffusers required
- **ComfyUI memory management** - Models are loaded and unloaded via ComfyUI's model manager
- **Seamless tiling** - Uses boundary-aware Hanning windows to blend 1024px output tiles, matching the reference pipeline completely
- **Creativity control** - Supports nine calibration strengths preset for each magnification level
- **Optional torch.compile** - After a brief first compilation, Transformer speed improves by about 30%

## Nodes

| Node | Description |
|------|-------------|
| **Element_KandinskySR Model Loader** | Download (if needed) and load Transformer and FLUX VAE |
| **Element_KandinskySR Upscale** | Upscale images x2 or x4 |

Both nodes are categorized under `Element_KandinskySR`.

## Installation

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/supElement/ComfyUI_Element_KandinskySR.git
cd ComfyUI_Element_KandinskySR
pip install -r requirements.txt
```

Or search `ComfyUI_Element_KandinskySR` in ComfyUI Manager.

## Model Files and Directory Structure

On first execution, **Element_KandinskySR Model Loader** will automatically download two required weight files from [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0).

If you prefer manual model management, ensure files are placed in the exact directory structure shown below:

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

**Required files:**
*   `.../transformer/diffusion_pytorch_model.safetensors` (7.9 GB)
*   `.../vae/diffusion_pytorch_model.safetensors` (160 MB)

> **Manual installation notes:**
> If you have manually placed the files, set the `download_if_missing` option in the **Element_KandinskySR Model Loader** node to **`False`** (uncheck), to prevent the node from trying to re-download them.
## Setup Instructions

- `upscale_factor` (Magnification): 4 or 2. The model has been trained on both.
- `creativity` (Creativity): (0 to 8, default 4): Intensity of one step after calibration. Lower values are closer to the input original; higher values create more texture.
- `overlap` (Overlap): (default 0.25): Overlap degree of tiles. The larger the value, the smoother the seams, but the slower the speed.
- `tile_batch_size` (Tile Batch Size): (default 1): Number of tiles processed together. The model is limited by computation, so larger batches only increase GPU memory usage.
- `precision` (Accuracy): `bf16` is consistent with the reference; `fp32` doubles the memory.
- `attention` (Attention Mechanism): `auto` follows ComfyUI's attention settings; `sdpa` and `sage` force the use of the specified method.
- `torch_compile`: Requires Triton (`triton-windows` on Windows).

The model is deterministic: no noise, so no random seed (seed).

## Performance

Measured on RTX PRO 6000 Blackwell Max-Q (bf16, `torch_compile` enabled, model loaded):

| Input Size | Output Size | Number of Tiles | Time |
|---|---|---|---|
| 256x256 | x4, 1024x1024 | 1 | 0.6 seconds |
| 512x512 | x2, 1024x1024 | 1 | 0.7 seconds |
| 512x512 | x4, 2048x2048 | 9 | 4.6 seconds |
| 600x400 | x4, 2400x1600 | 6 | 3.4 seconds |
| 1024x1024 | x2, 2048x2048 | 9 | 4.9 seconds |
| 1024x1024 | x4, 4096x4096 | 25 | 10 seconds |
| 2048x2048 | x2, 4096x4096 | 25 | 12 seconds |

- Transformer time per tile is about 0.2 seconds, plus 0.25 seconds for VAE encoding and decoding. If `torch_compile` is not enabled, Transformer time per tile is about 0.28 seconds.
- When `tile_batch_size` is 1 (7.9 GB weights), peak GPU memory is about 11 GB. For each additional tile in the batch, GPU memory usage increases by about 2.5 GB.

## License

MIT License, consistent with the original Kandinsky ImageSR 2.0 code and weights. The bundled VAE is from FLUX.1-schnell (Apache-2.0).