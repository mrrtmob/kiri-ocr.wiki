# Installation

This guide covers the installation of Kiri OCR for various environments.

## Prerequisites

- **Python**: 3.8 or higher
- **OS**: Linux, macOS, or Windows
- **Memory**: At least 4GB RAM recommended (8GB+ for training)

## 1. Install via PyPI (Recommended)

The easiest way to install Kiri OCR is through pip:

```bash
pip install kiri-ocr
```

This will automatically install the necessary dependencies, including PyTorch.

## 2. Install from Source

For the latest features, bug fixes, or development, you can install directly from the GitHub repository:

```bash
# Clone the repository
git clone https://github.com/mrrtmob/kiri-ocr.git
cd kiri-ocr

# Install in editable mode
pip install -e .
```

Using `-e` (editable mode) allows you to modify the source code and have changes reflected immediately without reinstalling.

## 3. Hardware Acceleration (CUDA)

Kiri OCR supports GPU acceleration for significantly faster inference and training. It relies on PyTorch's CUDA support.

### Checking GPU Availability

After installation, verify if CUDA is available:

```bash
python -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}')"
```

If this prints `True`, you are ready to use GPU acceleration!

### Installing PyTorch with CUDA

If `pip install kiri-ocr` installed the CPU-only version of PyTorch, or if you need a specific CUDA version, follow the instructions at [pytorch.org](https://pytorch.org/get-started/locally/).

For example, to install PyTorch with CUDA 11.8:

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

## 4. Dependencies

Kiri OCR relies on the following key libraries:

| Library | Purpose |
| :--- | :--- |
| **torch** & **torchvision** | Deep learning framework for model inference and training. |
| **opencv-python** | Image processing and manipulation. |
| **Pillow** | Image loading and format handling. |
| **transformers** | Interaction with Hugging Face Hub. |
| **huggingface_hub** | Downloading models and datasets. |
| **datasets** | Efficient data loading for training. |
| **safetensors** | Safe and fast model serialization. |
| **tqdm** | Progress bars for long-running operations. |
| **matplotlib** | Visualization of results and benchmarks. |
| **shapely** | Geometric operations for text detection polygons. |

## 5. Troubleshooting

### "ImportError: libGL.so.1: cannot open shared object file"

This is a common issue with `opencv-python` on minimal Linux environments (like Docker containers).

**Fix (Ubuntu/Debian):**
```bash
apt-get update && apt-get install -y libgl1-mesa-glx
```

### "RuntimeError: CUDA out of memory"

This happens if your GPU doesn't have enough VRAM for the batch size or image size.

**Fix:**
- Reduce batch size (e.g., `--batch-size 8`).
- Reduce image dimensions (e.g., `--height 32`).
- Use a smaller model architecture.
