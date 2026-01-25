# Data Generation

To train a robust recognition model, you need a large and diverse dataset. Kiri OCR includes a synthetic data generator that creates realistic images of text lines from text files and fonts.

## Prerequisites

1.  **Text Source**: A `.txt` file containing the text content you want to generate images for (one sample per line).
2.  **Fonts**: A directory containing `.ttf` or `.otf` font files.

## Generating Data

Use the `generate` command:

```bash
kiri-ocr generate \
    --train-file corpus.txt \
    --fonts-dir my_fonts/ \
    --output generated_data/ \
    --height 32 \
    --width 512
```

### Key Arguments

- `--augment`: Number of variations to generate for each line of text.
- `--random-augment`: Applies random transformations like rotation, blur, and noise to make the model more robust.
- `--language`: Can be `english`, `khmer`, or `mixed`. This guides some rendering logic.

## Output Structure

The command creates a directory (e.g., `generated_data/`) containing:

- `images/`: Folder containing the generated images.
- `labels.txt`: Mapping file `path/to/image.jpg <TAB> label`.

This output is directly compatible with the `train` command.

## Tips for Better Data

1.  **Diverse Fonts**: Use as many different fonts as possible to make the model font-agnostic.
2.  **Realism**: Use `--random-augment` to simulate scanning artifacts and camera noise.
3.  **Content**: Ensure your `corpus.txt` covers the vocabulary and character combinations expected in real documents.
