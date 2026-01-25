# Model Architecture

Kiri OCR utilizes a state-of-the-art hybrid architecture that combines the strengths of Convolutional Neural Networks (CNNs) and Transformers to achieve high accuracy on both English and Khmer text.

## High-Level Overview

The recognition model consists of three main stages:

1.  **Visual Feature Extraction (CNN)**: Converts the input image into a sequence of feature vectors.
2.  **Sequence Modeling (Transformer)**: Captures global context and dependencies between characters.
3.  **Decoding (Hybrid)**: Two parallel heads decode the features into text:
    - **CTC Head**: Connectionist Temporal Classification.
    - **Attention Head**: Autoregressive sequence generation.

## Detailed Components

### 1. CNN Backbone
The backbone is responsible for extracting visual features from the raw image pixels. It typically uses a ResNet-based architecture to generate a compact feature map that preserves spatial information along the horizontal axis (reading direction).

### 2. Transformer Encoder
The feature sequence from the CNN is fed into a Transformer Encoder. Unlike Recurrent Neural Networks (RNNs/LSTMs), Transformers process the entire sequence in parallel and use **Self-Attention** mechanisms to understand the relationship between distant parts of the image. This is crucial for handling complex Khmer scripts where vowels can be placed before, after, above, or below the consonant.

### 3. Dual Decoder & Training
Kiri OCR employs a multi-task learning approach:

- **CTC Loss**: Maximizes the probability of the correct character sequence without requiring explicit alignment. It is fast and robust.
- **Cross-Entropy Loss (Attention)**: The attention decoder generates characters one by one, attending to specific parts of the feature map.

During training, the model optimizes a weighted sum of both losses:
$$ L = \lambda_{CTC} \cdot L_{CTC} + \lambda_{Attn} \cdot L_{Attn} $$

### 4. Inference Strategies
At inference time, you can choose between:

- **Greedy CTC**: Fastest, simply picks the most likely character at each step.
- **Beam Search**: Explores multiple possible sequences to find the most probable one (enabled by default for higher accuracy).

## Text Detection
For detecting text in full documents, Kiri OCR supports:
- **CRAFT** (Character Region Awareness for Text Detection): Predicts character regions and affinity scores to link them into words/lines.
- **DB** (Differentiable Binarization): Predicts a segmentation map and performs adaptive thresholding.
