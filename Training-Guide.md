# Training Guide

This guide details how to fine-tune or train the Kiri OCR recognition model from scratch.

## 1. Prepare Your Data

Kiri OCR supports two data formats:

### Option A: Hugging Face Dataset (Recommended)

Store your dataset on the Hugging Face Hub. The dataset should have:
- An image column (containing image objects or paths).
- A text column (containing the ground truth string).

Example dataset: [mrrtmob/km_en_image_line](https://huggingface.co/datasets/mrrtmob/km_en_image_line)

### Option B: Local Label Files

Organize your local files:
```
data/
├── train/
│   ├── images/
│   │   ├── 001.jpg
│   │   └── ...
│   └── labels.txt
└── val/
    ├── images/
    │   ├── 001.jpg
    │   └── ...
    └── labels.txt
```

**Format of `labels.txt`:**
Each line contains the image path and the text label, separated by a TAB character.
```
data/train/images/001.jpg	Hello World
data/train/images/002.jpg	Khmer Text Here
```

## 2. Start Training

Use the `kiri-ocr train` command.

### Using Hugging Face Dataset

```bash
kiri-ocr train \
    --hf-dataset mrrtmob/km_en_image_line \
    --output-dir output_model \
    --epochs 100 \
    --batch-size 32 \
    --device cuda
```

### Using Local Data

```bash
kiri-ocr train \
    --train-labels data/train/labels.txt \
    --val-labels data/val/labels.txt \
    --output-dir output_model \
    --device cuda
```

## 3. Configuration

You can customize training parameters via command line or a config file.

**Important Parameters:**

- `--height`: Image height (default: 48).
- `--width`: Image width (default: 640).
- `--ctc-weight`: Weight for CTC loss (0.0 to 1.0).
- `--dec-weight`: Weight for Attention Decoder loss (0.0 to 1.0).
- `--lr`: Learning rate.

To generate a full config file:
```bash
kiri-ocr init-config -o my_config.yaml
# Edit my_config.yaml
kiri-ocr train --config my_config.yaml
```

## 4. Monitoring Progress

During training, the system logs:
- **Loss**: Total loss (CTC + Decoder).
- **Val Acc**: Validation accuracy (character-level).

```
Epoch 50/100 | Loss: 0.60 (CTC: 0.7, Dec: 0.5) | Val Acc: 78%
```

## 5. Output Files

The `--output-dir` will contain:

- `model.safetensors`: The best model weights.
- `vocab.json`: The character vocabulary (crucial for inference!).
- `model_meta.json`: Metadata about the model architecture.
- `history.json`: Training metrics log.

## 6. Using Your Custom Model

To use your trained model with the Python API:

```python
from kiri_ocr import OCR

ocr = OCR(model_path="output_model/model.safetensors")
text, _ = ocr.recognize_single_line_image("test_image.jpg")
```
