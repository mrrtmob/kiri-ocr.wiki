# Detector Training Guide

Kiri OCR uses the **CRAFT** (Character Region Awareness for Text Detection) or **DB** (Differentiable Binarization) algorithm for text detection. While the pre-trained detector works well for general documents, you may need to train a custom detector for specific layouts or languages.

## 1. Generate Training Data

Training a detector requires images with character-level or word-level bounding boxes. Kiri OCR provides a tool to generate synthetic detector datasets.

**Prerequisites:**
- A text file containing sample lines (`data.txt`).
- A directory of TrueType fonts (`.ttf`).

**Command:**
```bash
kiri-ocr generate-detector \
    --text-file data.txt \
    --fonts-dir fonts/ \
    --output my_detector_data \
    --num-train 1000 \
    --num-val 200
```

This will create a `my_detector_data` directory structured for training.

## 2. Train the Detector

Use the `train-detector` command to start training.

```bash
kiri-ocr train-detector \
    --data-yaml my_detector_data/data.yaml \
    --epochs 50 \
    --batch-size 8 \
    --name my_custom_detector
```

This will train the model and save checkpoints to `runs/detect/my_custom_detector/`.

## 3. Use Custom Detector

Load your custom detector in the `OCR` class:

```python
from kiri_ocr import OCR

ocr = OCR(
    det_model_path="runs/detect/my_custom_detector/weights/best.pth",
    det_method="craft"  # or 'db' depending on what was trained
)

results = ocr.process_document("document.jpg")
```
