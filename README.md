# Element KandinskySR

One-step x2 and x4 image super-resolution for ComfyUI, powered by [Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0). A single 4.5B Kandinsky 5 transformer serves both factors; its text tower and cross-attention are pre-baked into small per-timestep tables, so there is no prompt and no text encoder. Each 1024 px output tile is encoded with the FLUX VAE, corrected in one step and decoded.

[![Kandinsky Lab](https://img.shields.io/badge/Kandinsky%20Lab-GitHub-blue?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kandinskylab/kandinsky-image-sr)
[![Weights](https://img.shields.io/badge/ImageSR%202.0-HuggingFace-yellow?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)


<img width="1729" height="966" alt="image" src="https://github.com/user-attachments/assets/d541099c-a030-4967-834e-18dd90f90162" />


> [!IMPORTANT]  
> **Why build a new repository instead of using the official ComfyUI extension?**  
> While the [official Kandinsky ComfyUI node](https://github.com/kandinskylab/kandinsky-image-sr/tree/main/comfyui) exists, it requires installing the `diffusers` library, which frequently causes severe dependency conflicts and breaks other nodes in your ComfyUI environment. 
> 
> **This repository is a completely self-contained alternative designed specifically for the ComfyUI ecosystem:**
> * **🚫 Zero Dependency Hell:** Completely rewritten on ComfyUI's native `torch` and attention stacks. **No `diffusers` installation required.**
> * **⚡ Optimized Performance:** Deeply integrated with ComfyUI's memory manager for safer VRAM usage, featuring seamless 1024px tiling and optional `torch.compile` acceleration.
> * **🛠️ Better UX:** Auto-downloads models on first run and supports easy installation via ComfyUI Manager.


## Features

- **x2 and x4 upscaling** - Any `IMAGE` in, any size; batches are upscaled image by image
- **Automatic model download** - The loader fetches the checkpoint from Hugging Face on first run
- **No extra dependencies** - The transformer is reimplemented on ComfyUI's own torch and attention; Diffusers is not needed
- **ComfyUI memory management** - The model loads and offloads through ComfyUI's model manager
- **Seamless tiling** - 1024 px output tiles blended with boundary-aware Hanning windows, as in the reference pipeline
- **Creativity control** - The model's nine calibrated strengths per factor
- **Optional torch.compile** - About 30% faster transformer after a short one-time compile

## Nodes

| Node | Description |
|------|-------------|
| **Element_KandinskySR Model Loader** | Downloads (if needed) and loads the transformer and FLUX VAE |
| **Element_KandinskySR Upscale** | Upscales images x2 or x4 |

Both nodes are grouped under the `Element_KandinskySR` category.

## Installation

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/supElement/ComfyUI_Element_KandinskySR.git
cd ComfyUI_Element_KandinskySR
pip install -r requirements.txt
```

Or search for `ComfyUI_Element_KandinskySR` in ComfyUI Manager.

## Model Files & Directory Structure

On first execution, the **Element_KandinskySR Model Loader** will automatically download the two required weight files from [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0).

If you prefer to manage your models manually, please ensure the files are placed in the exact directory structure shown below:

```text
📂 ComfyUI/
└── 📂 models/
    └── 📂 kandinsky_sr/
        └── 📂 Kandinsky-ImageSR-2.0/
            ├── 📂 transformer/
            │   └── 📄 diffusion_pytorch_model.safetensors (approx. 7.9 GB)
            └── 📂 vae/
                └── 📄 diffusion_pytorch_model.safetensors (approx. 160 MB)
```

**Required Files:**
*   `.../transformer/diffusion_pytorch_model.safetensors` (7.9 GB)
*   `.../vae/diffusion_pytorch_model.safetensors` (160 MB)

> **Note for Manual Installation:**
> If you have already placed the files manually, please set the `download_if_missing` option in the **Element_KandinskySR Model Loader** node to **`False`** (uncheck it) to prevent the node from trying to re-download them.

## Settings

- `upscale_factor`: 4 or 2. The model was trained for both.
- `creativity` (0 to 8, default 4): calibrated one-step strength. Lower stays closer to the input; higher invents more texture.
- `overlap` (default 0.25): tile overlap. More is smoother at the seams and slower.
- `tile_batch_size` (default 1): tiles processed together. The model is compute-bound, so larger batches only add VRAM.
- `precision`: `bf16` matches the reference; `fp32` doubles memory.
- `attention`: `auto` follows ComfyUI's attention setting; `sdpa` and `sage` force one.
- `torch_compile`: needs Triton (`triton-windows` on Windows).

The model is deterministic: there is no noise, so there is no seed.

## Performance

Measured on an RTX PRO 6000 Blackwell Max-Q (bf16, `torch_compile` on, model loaded):

| Input | Output | Tiles | Time |
|---|---|---|---|
| 256x256 | x4, 1024x1024 | 1 | 0.6 s |
| 512x512 | x2, 1024x1024 | 1 | 0.7 s |
| 512x512 | x4, 2048x2048 | 9 | 4.6 s |
| 600x400 | x4, 2400x1600 | 6 | 3.4 s |
| 1024x1024 | x2, 2048x2048 | 9 | 4.9 s |
| 1024x1024 | x4, 4096x4096 | 25 | 10 s |
| 2048x2048 | x2, 4096x4096 | 25 | 12 s |

- About 0.2 s of transformer time per tile, plus 0.25 s of VAE encode and decode. Without `torch_compile` the transformer takes about 0.28 s per tile.
- Peak VRAM is about 11 GB at `tile_batch_size` 1 (7.9 GB of weights). Each extra tile in a batch adds about 2.5 GB.

## Credits

- [Kandinsky ImageSR 2.0](https://github.com/kandinskylab/kandinsky-image-sr) by Kandinsky Lab
- The transformer in `modules/transformer.py` is reimplemented from the upstream code and the Diffusers Kandinsky 5 layers; see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)
- Demo images from the scikit-image sample data (public domain / CC0)

## License

MIT, matching the upstream Kandinsky ImageSR 2.0 code and weights. The bundled VAE is from FLUX.1-schnell (Apache-2.0).
