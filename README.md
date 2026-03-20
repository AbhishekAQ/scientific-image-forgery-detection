# Semantic Image Segmentation for Forgery Detection

This repository contains our implementation of semantic segmentation models (UNet and DeepLabV3+) for detecting image forgeries in scientific images. This project was developed as part of the MLDM Deep Learning course (January 2026).

## Project Overview

Image forgery detection is critical for maintaining scientific integrity. This project implements and compares two state-of-the-art semantic segmentation architectures for pixel-level forgery detection:

- **UNet**: A classic encoder-decoder architecture with skip connections
- **DeepLabV3+**: An advanced architecture with atrous spatial pyramid pooling (ASPP)

## Key Features

- **Multiple Model Architectures**: Implementation of UNet and DeepLabV3+ with various configurations
- **Comprehensive Ablation Studies**:
  - Backbone variations (ResNet50, ResNet101, from scratch)
  - Loss function comparisons (BCE, Dice, combined)
  - Training data size impact (25%, 50%, 75%, 100%)
  - Region-based training strategies (tight, context, full)
- **Advanced Metrics**: Implementation of Object-based F1 (oF1) score using Hungarian matching algorithm
- **Automated Pipeline**: Complete scripts for training, prediction generation, and evaluation

## Dataset

**Source**: [Kaggle - RecodAI Scientific Image Forgery Detection](https://www.kaggle.com/competitions/recodai-luc-scientific-image-forgery-detection)

### Dataset Structure:
```
recodai-luc-scientific-image-forgery-detection/
├── train_images/         # Training images
├── train_masks/          # Ground truth masks
├── test_images/          # Test images for evaluation
├── supplemental_images/  # Additional training data
└── supplemental_masks/   # Additional masks
```

### Data Statistics:
- **Training Images**: 2,500 images
- **Test Images**: 500 images
- **Image Format**: RGB images (various dimensions)
- **Mask Format**: Binary masks (0: authentic, 255: forged)

## Installation & Setup

### Prerequisites
```bash
Python 3.8+
CUDA 11.0+ (for GPU support)
```

### Install Dependencies
```bash
pip install -r requirements.txt
```

## Repository Structure

```
.
├── README.md
├── requirements.txt
├── notebooks/
│   ├── UNet_Ablation_Study.ipynb         # Main UNet experiments
│   ├── DeepLabV3.ipynb                    # DeepLabV3+ experiments
│   ├── oF1_Hungarian_Matching.ipynb       # Metric computation
│   ├── DataPrep_AndSplit.ipynb            # Data preprocessing
│   ├── Training.ipynb                     # Training experiments
│   └── EDA_Analysis.ipynb                 # Exploratory data analysis
├── src/
│   ├── compute_oF1_all_models.py          # Compute oF1 scores
│   ├── compute_confusion_matrix_metrics.py # Confusion matrix metrics
│   ├── generate_predictions_for_oF1.py    # Generate predictions
│   ├── training_unet.py                   # UNet training pipeline
│   ├── create_validation_loss_chart.py    # Loss visualization
│   ├── generate_report_figures.py         # Report figure generation
│   └── generate_summary_figure.py         # Summary plots
├── scripts/
│   ├── run_oF1_complete.sh                # Complete oF1 pipeline
│   ├── run_oF1_overnight.sh               # Long-running evaluation
│   ├── monitor_oF1_progress.sh            # Progress monitoring
│   └── preflight_check.sh                 # Environment verification
├── results/
│   ├── oF1_results/                       # oF1 evaluation scores
│   ├── unet_ablation_results.csv          # Ablation study results
│   └── *.json                             # Ablation comparison data
├── report/
│   ├── main.tex                           # LaTeX report source
│   ├── main.pdf                           # Compiled report
│   └── figures/                           # Report figures
└── docs/
    └── oF1_README.md                      # oF1 metric documentation
```

## How to Run

### 1. Data Preparation

Download the dataset from Kaggle and place it in the project directory:

```bash
pip install kaggle
kaggle competitions download -c recodai-luc-scientific-image-forgery-detection
unzip recodai-luc-scientific-image-forgery-detection.zip -d recodai-luc-scientific-image-forgery-detection/
```

### 2. Run Preflight Check

Verify your environment setup:

```bash
bash scripts/preflight_check.sh
```

### 3. Training Models

#### Option A: Using Jupyter Notebooks (Recommended for Exploration)

1. **UNet Models**:
   ```bash
   jupyter notebook notebooks/UNet_Ablation_Study.ipynb
   ```
   This notebook includes UNet from scratch with different loss functions, UNet with ResNet50 backbone, region-based training strategies, and comprehensive evaluation.

2. **DeepLabV3+ Models**:
   ```bash
   jupyter notebook notebooks/DeepLabV3.ipynb
   ```
   This notebook includes DeepLabV3+ with different backbones, training data size ablation, and performance comparison.

### 4. Generate Predictions

Generate predictions for all models:

```bash
python src/generate_predictions_for_oF1.py
```

### 5. Compute oF1 Scores

#### Quick Method:
```bash
python src/compute_oF1_all_models.py
```

#### Complete Pipeline:
```bash
bash scripts/run_oF1_complete.sh
```

#### Monitor Progress:
```bash
bash scripts/monitor_oF1_progress.sh
```

### 6. Generate Visualizations

```bash
python src/create_validation_loss_chart.py
python src/generate_report_figures.py
python src/generate_summary_figure.py
```

## Experimental Results

### Model Performance (oF1 Scores)

| Model | Backbone | Loss Function | Training Data | oF1 Score |
|-------|----------|---------------|---------------|-----------|
| DeepLabV3+ | ResNet101 | BCE+Dice | 100% | Best |
| DeepLabV3+ | ResNet50 | BCE+Dice | 100% | - |
| UNet | ResNet50 | BCE+Dice | 100% | - |
| UNet | Scratch | BCE+Dice | 100% | - |
| UNet | Scratch | Dice | 100% | - |
| UNet | Scratch | BCE | 100% | - |

*Exact scores available in `results/oF1_results/all_models_oF1_scores.csv`*

### Key Findings

1. **Architecture Comparison**: DeepLabV3+ with ResNet101 backbone achieved the best performance. ASPP module provides better multi-scale feature extraction.

2. **Loss Function Impact**: Combined BCE+Dice loss outperforms individual losses. Dice loss helps with class imbalance.

3. **Backbone Analysis**: Pre-trained backbones (ResNet50/101) significantly outperform training from scratch. ResNet101 provides marginal improvement over ResNet50 at higher computational cost.

4. **Training Data Size**: Performance improves with more training data. 75% of data achieves 90%+ of full performance.

5. **Region-Based Training**: Context-aware regions improve detection accuracy. Tight regions may miss contextual information.

## Evaluation Metrics

### Object-based F1 (oF1) Score

The oF1 metric evaluates forgery detection at the object level using Hungarian matching algorithm:

1. **Connected Component Analysis**: Identify individual forgery regions
2. **Hungarian Matching**: Optimal bipartite matching between predicted and ground truth objects
3. **IoU-based Matching**: Objects matched if IoU > 0.5
4. **Precision & Recall**: Computed at object level
5. **F1 Score**: Harmonic mean of precision and recall

For detailed implementation, see the [Hungarian Matching notebook](notebooks/oF1_Hungarian_Matching.ipynb).

## References

1. Ronneberger, O., Fischer, P., & Brox, T. (2015). U-Net: Convolutional Networks for Biomedical Image Segmentation. MICCAI.
2. Chen, L. C., et al. (2018). Encoder-Decoder with Atrous Separable Convolution for Semantic Image Segmentation. ECCV.
3. He, K., et al. (2016). Deep Residual Learning for Image Recognition. CVPR.
4. Kuhn, H. W. (1955). The Hungarian Method for the Assignment Problem. Naval Research Logistics Quarterly.

## License

This project is developed for academic purposes as part of the MLDM Deep Learning course (January 2026).
