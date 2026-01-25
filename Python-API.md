# Python API Reference

## `kiri_ocr.OCR`

The main class for performing OCR tasks.

```python
from kiri_ocr import OCR

ocr = OCR(model_path="mrrtmob/kiri-ocr", device="cpu")
```

### `__init__`

```python
def __init__(
    self,
    model_path="mrrtmob/kiri-ocr",
    det_model_path=None,
    det_method="db",
    det_conf_threshold=0.5,
    padding=10,
    device="cpu",
    verbose=False,
    use_beam_search=True,
    use_fp16=None
)
```

**Parameters:**

- `model_path` (str): Path to a local model file (`.safetensors`, `.pt`) or a Hugging Face repository ID. Defaults to the official `mrrtmob/kiri-ocr` model.
- `det_model_path` (str, optional): Path to a custom detector model.
- `det_method` (str): Text detection method (`db` or `craft`). Defaults to `db`.
- `det_conf_threshold` (float): Confidence threshold for text detection (0.0 to 1.0).
- `padding` (int): Pixels to pad around detected text boxes before recognition.
- `device` (str): Computation device, either `'cpu'` or `'cuda'`.
- `verbose` (bool): If `True`, prints detailed loading and processing logs.
- `use_beam_search` (bool): Use Beam Search decoding (slower, more accurate) instead of Greedy CTC. Defaults to `True`.
- `use_fp16` (bool): Force FP16 precision on CUDA.

---

### `extract_text`

Extracts all text from a document image as a single string.

```python
def extract_text(self, image_path, mode="lines", verbose=False)
```

**Parameters:**
- `image_path` (str): Path to the input image.
- `mode` (str): Detection mode, `'lines'` (default) or `'words'`.
- `verbose` (bool): Print progress.

**Returns:**
- `full_text` (str): The combined text of the document.
- `results` (list): List of dictionary results for each detected region.

**Result Dictionary Structure:**
```python
{
    "box": [x, y, w, h],        # Bounding box
    "text": "Recognized text",  # Text string
    "confidence": 0.98,         # Recognition confidence (0-1)
    "det_confidence": 0.95,     # Detection confidence
    "line_number": 1
}
```

---

### `process_document`

Same as `extract_text`, but returns only the list of results (no combined string).

```python
def process_document(self, image_path, mode="lines", verbose=False)
```

---

### `recognize_single_line_image`

Recognize text from a cropped image of a single text line (skips detection).

```python
def recognize_single_line_image(self, image_path)
```

**Parameters:**
- `image_path` (str): Path to the cropped image.

**Returns:**
- `text` (str): Recognized text.
- `confidence` (float): Confidence score.

---

### `recognize_region`

Recognize text from a pre-processed image tensor.

```python
def recognize_region(self, image_tensor)
```

**Parameters:**
- `image_tensor` (torch.Tensor): Pre-processed image tensor (C, H, W).

**Returns:**
- `text` (str)
- `confidence` (float)
