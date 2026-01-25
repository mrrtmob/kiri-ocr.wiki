# Quick Start Guide

This guide will help you run your first OCR task with Kiri OCR using both the Command Line Interface (CLI) and Python API.

## 1. Using the CLI

The CLI is the fastest way to test the model on an image.

### Run OCR on an Image

```bash
kiri-ocr predict path/to/document.jpg
```

**What happens?**
1. The model automatically downloads from Hugging Face (first run only).
2. It detects text regions in the image.
3. It recognizes text in each region.
4. Results are printed to the terminal.

### Save Results to File

To save the extracted text and visualizations:

```bash
kiri-ocr predict document.jpg --output results/
```

This creates a `results/` directory containing:
- `extracted_text.txt`: The full text content.
- `ocr_results.json`: Detailed JSON with bounding boxes and confidence scores.
- `ocr_result.png`: The image with recognized text overlaid.
- `boxes.png`: The image with detected bounding boxes.
- `report.html`: An interactive HTML report.

## 2. Using the Python API

For integration into your own applications, use the `OCR` class.

### Basic Extraction

```python
from kiri_ocr import OCR

# Initialize (downloads model automatically)
ocr = OCR()

# Run inference
text, results = ocr.extract_text('document.jpg')

# Print full text
print("--- Extracted Text ---")
print(text)
```

### Advanced Usage with Details

You can access detailed information like bounding boxes and confidence scores:

```python
# Initialize with GPU support
ocr = OCR(device='cuda')

# Get detailed results
text, results = ocr.extract_text('document.jpg')

# Iterate through detected lines
for line in results:
    box = line['box']        # [x, y, w, h]
    conf = line['confidence']
    content = line['text']
    
    print(f"Text: {content}")
    print(f"Confidence: {conf:.2%}")
    print(f"Box: {box}")
    print("-" * 20)
```

### Single Line Recognition

If you already have cropped images of text lines (without need for detection):

```python
# Recognize a single cropped line image
text, confidence = ocr.recognize_single_line_image('line_crop.png')
print(f"Result: {text}")
```
