# 🎨 Baidu Unlimited-SVG (Image-to-SVG Vectorizer) in Google Colab

This repository provides a ready-to-use, T4-safe Google Colab notebook for running **Baidu Unlimited-SVG** (`baidu/Unlimited-SVG`). Convert raster images—including logos, icons, avatars, diagrams, CAD graphics, and photos—into clean, editable SVG vector files at full **2048×2048** resolution, complete with batch conversion, side-by-side previews, automatic padding cropping, and one-click SVG/ZIP downloads on a free Google Colab T4 GPU.

**🎥 Watch the Tutorial:** [How to Use](https://www.youtube.com/watch?v=rZSmsdhXUug)

**🚀 Run in Colab:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1CryW-EHMOtutpYhkO4ffeL7aV2-EHynv?usp=sharing)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salman02-12/Unlimited-SVG-in-Google-Colab/blob/main/Unlimited_SVG_CoinNoin.ipynb)
[![Get Pro](https://img.shields.io/badge/Get%20Pro-PayPal-blue?logo=paypal)](https://www.paypal.com/ncp/payment/8YKGBR5AMZSCS)

---
<img src="./thumbnail.png" width="100%" />

## ✨ Features Supported in this Notebook

This notebook packages the complete `baidu/Unlimited-SVG` inference pipeline with custom free-tier T4 optimizations into 3 automated cells:

1. **⚙️ Isolated Python 3.12 Environment (No Runtime Restart)**:
   * Uses `uv` to create a clean `/content/.venv-svg-hf` virtual environment with pinned dependencies (`torch==2.6.0+cu124`, `torchvision==0.21.0+cu124`, `transformers==4.46.3`, `huggingface_hub==0.36.0`)—avoiding conflicts with Colab's Python 3.13 host without requiring a runtime restart.
   * Automatically verifies your CUDA GPU, available VRAM, and `bfloat16` support before starting.
2. **🧠 T4-Safe Model Downloader & Custom Runner**:
   * Pre-downloads `baidu/Unlimited-SVG` (~6.7 GB) and builds `/content/infer_hf.py` with specialized memory optimizations for free Colab runtimes:
     * **Chunked SAM ViT-B Global Attention (`chunk_size=128`):** Eliminates the SDPA memory spike so full 2048×2048 inference fits comfortably on a 15 GB Colab T4 GPU.
     * **Low-RAM Safetensors Loader:** Tailored for Colab Free's ~12.7 GB system RAM.
     * **Automatic Alpha Flattening & EXIF Fix:** Composites transparent PNG pixels onto white (preventing black backgrounds) and corrects rotated photos automatically.
     * **Auto `viewBox` Padding Cropper (`CROP_GRAY_PADDING`):** Trims the 2048×2048 letterbox padding directly in the generated SVG `viewBox`.
3. **🎨 Single & Batch Image-to-SVG Conversion (Cell 3)**:
   * **Single or Batch Upload:** Upload 1 image (`.png`, `.jpg`, `.jpeg`, `.webp`) or select multiple images at once—the model loads once per batch with built-in per-image error tolerance.
   * **Precision Controls:** Adjust `TEMPERATURE` (`0.0–0.2` for sharp logos, icons, diagrams, and CAD; `0.5–0.8` for photos or textured art) and `MAX_NEW_TOKENS` (`2048–30000`, default `16384`).
   * **Side-by-Side Preview & Flexible Downloads:** Renders Original vs. SVG preview cards with file size, element count, generation time, and peak VRAM stats, plus 3 download modes (`None`, `Download Latest SVG(s)`, or `Download All SVGs (ZIP)`).

## 🛠️ How to Use

1. Click the **Open in Colab** badge above.
2. Go to **Runtime > Change runtime type** in the top menu and select **T4 GPU** (or L4/A100).
3. Run **Cell 1 (Install Dependencies & Verify T4 GPU)** to build the isolated Python 3.12 environment and verify your GPU—no runtime restart is required.
4. Run **Cell 2 (Download Model & Build T4-Safe Runner)** to cache `baidu/Unlimited-SVG` (~6.7 GB) and create the T4-optimized inference script.
5. Go to **Cell 3 (Upload Image(s) → Editable SVG)**:
   * Set `TEMPERATURE` to `0.0–0.2` for logos, icons, avatars, diagrams, or CAD, or raise it to `0.5–0.8` for photos and textured artwork.
   * Keep `MAX_NEW_TOKENS` at `16384` (use `8192–16384` for faster simple graphics, or raise up to `30000` if a complex SVG cuts off before `</svg>`).
   * Keep `CROP_GRAY_PADDING` checked to trim letterbox padding automatically, and choose your preferred `DOWNLOAD_RESULT` mode.
   * Click **Play**, select 1 or multiple images when prompted, and wait for your side-by-side SVG previews and automatic download!

## 🤝 Credits

* **Notebook Creator:** [@CoinNoin](https://www.youtube.com/@CoinNoin)
* **Base Model:** [baidu / Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)
