# ComfyUI_Element_KandinskySR
One-step x2 and x4 image super-resolution for ComfyUI, powered by [Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0). A single 4.5B Kandinsky 5 transformer serves both factors; its text tower and cross-attention are pre-baked into small per-timestep tables, so there is no prompt and no text encoder.
