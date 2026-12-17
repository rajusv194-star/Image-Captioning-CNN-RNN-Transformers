# Transformer Frameworks and CNN-RNN Models for Image Captioning

**Research project by S V Raja and collaborators**

## Overview

This research compares CNN-RNN hybrid architectures and Transformer frameworks for automated image captioning. The paper discusses how visual features are extracted from images and converted into natural-language descriptions.

The paper describes a pipeline using a pretrained ResNet50 feature extractor and compares recurrent caption decoders (LSTM/RNN) with Transformer-based decoding and attention mechanisms.

## Research Paper

The uploaded Word research paper is included as [`Research-Paper.docx`](Research-Paper.docx).

## Key Topics

- Image captioning and vision-language learning
- CNN feature extraction and ResNet50
- RNN/LSTM-based sequential caption generation
- Transformer decoder and self-attention
- Visual attention and positional encoding
- Model efficiency, scalability, and deployment trade-offs

## Architecture

![Conceptual image captioning architecture](docs/architecture.png)

This is a documentation-level conceptual diagram based on the paper's described branches. It is not a verified implementation diagram.

## Datasets Discussed

The paper discusses MS COCO, Conceptual Captions, and NoCaps as image-captioning benchmarks. Confirm the exact dataset versions, splits, and subsets used in any reproducible experiment before publishing code.

## Reported Comparison

The paper reports the following comparative scores:

| Metric | CNN-RNN | Transformer |
|---|---:|---:|
| BLEU | 0.37 | 0.42 |
| METEOR | 0.29 | 0.35 |
| ROUGE-L | 0.52 | 0.56 |
| CIDEr | 0.91 | 0.95 |
| SPICE | 0.18 | 0.22 |

These are values reported in the supplied paper and have not been independently reproduced in this repository.

## Efficiency Discussion

The paper discusses memory-efficient Transformer variants such as Performer and Linformer, along with quantization and pruning. It also notes the trade-off between Transformer caption quality and the lower resource requirements often associated with CNN-RNN models.

## Repository Structure

```text
Image-Captioning-CNN-RNN-Transformers/
├── README.md
├── Research-Paper.docx
├── requirements.txt
├── .gitignore
├── docs/
│   ├── architecture.png
│   └── results/
├── src/
│   ├── preprocessing/
│   ├── cnn_rnn/
│   ├── transformers/
│   └── evaluation/
└── notebooks/
```

## Implementation Status

This repository currently contains the supplied research paper and documentation assets. The executable source code, trained weights, exact package versions, and complete experiment configuration have not been supplied. Add the original implementation before describing this repository as a runnable project.

## Setup

A tested installation or run command cannot be provided until the original source code and environment details are available. Add verified dependencies to `requirements.txt` once the implementation is added.

## Contributors

Add the complete author list exactly as it appears on the final approved paper.

## Citation

Please cite the included research paper. Add the final publication venue, DOI, or proceedings link when confirmed.

## License

No license is included. Choose one only after confirming you have the rights to publish the paper, source code, and associated assets.
