# Installation

This guide covers the installation of Kiri OCR for various environments.

## Prerequisites

Kiri OCR requires **Python 3.8** or higher. It relies on **PyTorch** for deep learning operations.

## Install via PyPI (Recommended)

The easiest way to install Kiri OCR is through pip:

```bash
pip install kiri-ocr
```

This will automatically install the necessary dependencies, including PyTorch.

## Install from Source

For the latest features or development, you can install directly from the GitHub repository:

```bash
git clone https://github.com/mrrtmob/kiri-ocr.git
cd kiri-ocr
pip install -e .
```

Using `-e` (editable mode) allows you to modify the source code and have changes reflected immediately without reinstalling.

## Dependencies

Kiri OCR installs the following key libraries:

- **torch** & **torchvision**: For deep learning model inference and training.
- **opencv-python**: For image processing.
- **Pillow**: For image handling.
- **transformers** & **huggingface_hub**: For model downloading and management.
- **datasets**: For handling training datasets.
- **safetensors**: For safe and fast model loading.
- **tqdm**: For progress bars.
- **matplotlib**: For visualization.

## Hardware Acceleration (CUDA)

If you have an NVIDIA GPU, ensure you have the correct version of PyTorch installed with CUDA support. Kiri OCR will automatically detect and use CUDA if available when `device='cuda'` is specified.

To verify CUDA availability:

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

If this prints `True`, you are ready to use GPU acceleration!
