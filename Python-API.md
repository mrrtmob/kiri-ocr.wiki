# Python API Reference

## `kiri_ocr.OCR`

The main class for performing OCR tasks. It orchestrates the detection and recognition pipelines.

```python
from kiri_ocr import OCR

ocr = OCR(model_path="mrrtmob/kiri-ocr", device="cpu")
```

### `__init__`

Initializes the OCR engine, loading detection and recognition models.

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
- `det_model_path` (str, optional): Path to a custom detector model. If `None`, attempts to load default detector for the chosen method.
- `det_method` (str): Text detection method. Options: `'db'` (default, faster), `'craft'` (more precise for curves), `'legacy'` (no ML).
- `det_conf_threshold` (float): Confidence threshold for text detection (0.0 to 1.0). Regions below this are discarded.
- `padding` (int): Pixels to pad around detected text boxes before recognition. Helps context. Default: 10.
- `device` (str): Computation device, either `'cpu'` or `'cuda'`. Auto-detects if `None`.
- `verbose` (bool): If `True`, prints detailed loading and processing logs.
- `use_beam_search` (bool): Use Beam Search decoding (slower, more accurate) instead of Greedy CTC. Defaults to `True`.
- `use_fp16` (bool): Force FP16 precision on CUDA. Auto-enabled for CUDA if supported.

---

### `extract_text`

Extracts all text from a document image as a single string. This is the primary method for full document OCR.

```python
def extract_text(self, image_path, mode="lines", verbose=False)
```

**Parameters:**
- `image_path` (str | Path | np.ndarray | PIL.Image): Input image. Supports file paths or loaded image objects.
- `mode` (str): Detection granularity. `'lines'` (default) groups text into lines. `'words'` keeps words separate.
- `verbose` (bool): Print progress bar and status updates.

**Returns:**
- `full_text` (str): The combined text of the document, lines separated by `\n`.
- `results` (list[dict]): List of dictionary results for each detected region.

**Result Dictionary Structure:**
```python
{
    "box": [x, y, width, height], # Integer coordinates
    "text": "Recognized text",    # String
    "confidence": 0.98,           # Recognition confidence (0.0-1.0)
    "det_confidence": 0.95,       # Detection confidence (0.0-1.0)
    "line_number": 1              # Sort order index
}
```

---

### `process_document`

Alias for `extract_text` but returns *only* the list of results (no combined string). Useful when you only need the structured data.

```python
def process_document(self, image_path, mode="lines", verbose=False) -> list[dict]
```

---

### `recognize_single_line_image`

Recognize text from a cropped image of a single text line (skips detection step).

```python
def recognize_single_line_image(self, image_path)
```

**Parameters:**
- `image_path` (str | Path | np.ndarray | PIL.Image): Path to the cropped image or image object.

**Returns:**
- `text` (str): Recognized text.
- `confidence` (float): Confidence score.

---

### `recognize_region`

Low-level method to recognize text from a pre-processed image tensor. Primarily used internally or for advanced batch processing.

```python
def recognize_region(self, image_tensor)
```

**Parameters:**
- `image_tensor` (torch.Tensor): Pre-processed image tensor with shape `(C, H, W)`.

**Returns:**
- `text` (str): Recognized text string.
- `confidence` (float): Confidence score.
