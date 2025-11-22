# CNN2EBSegmentation

A U-Net based Convolutional Neural Network for automated segmentation of small circular structures in DAPI-stained microscopy images.

[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-1.9+-ee4c2c.svg)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

This pipeline implements a U-Net architecture for semantic segmentation of circular structures in microscopy images. The model achieves **82.55% IoU** and **89.80% Dice coefficient** on validation data, making it suitable for automated analysis of DAPI-stained images.

### Key Features

- ✅ **End-to-end automated pipeline** from data loading to prediction
- 🎯 **High accuracy**: 82.55% IoU, 89.80% Dice coefficient
- 📊 **Comprehensive visualization** of training progress and predictions
- 🔄 **Data augmentation** with flips and rotations
- 💾 **Organized output structure** with timestamped runs
- 🧠 **U-Net architecture** with ~7.7M parameters
- 📈 **Training monitoring** with loss curves and metrics

---

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Input Data Format](#input-data-format)
- [Pipeline Workflow](#pipeline-workflow)
- [Output Structure](#output-structure)
- [Model Architecture](#model-architecture)
- [Training Parameters](#training-parameters)
- [Results Interpretation](#results-interpretation)
- [Troubleshooting](#troubleshooting)
- [Citation](#citation)

---

## Installation

### Prerequisites

- Python 3.7 or higher
- CUDA-compatible GPU (optional, but recommended)

### Required Dependencies

```bash
pip install numpy pandas torch torchvision pillow tifffile opencv-python matplotlib scikit-learn
```

Or install from requirements.txt:

```bash
pip install -r requirements.txt
```

### requirements.txt

```
numpy>=1.19.0
pandas>=1.1.0
torch>=1.9.0
torchvision>=0.10.0
pillow>=8.0.0
tifffile>=2021.0.0
opencv-python>=4.5.0
matplotlib>=3.3.0
scikit-learn>=0.24.0
```

---

## Quick Start

### 1. Prepare Your Data

Organize your data as two TIFF stacks:
- **Image stack**: Raw microscopy images (grayscale)
- **Mask stack**: Binary ground truth segmentations

Both stacks must have the same dimensions: `(N, H, W)` where N is the number of slices.

### 2. Update File Paths

Edit the file paths in the main script:

```python
# Update these paths to your data
image_tiff = r'path/to/your/images.tif'
mask_tiff = r'path/to/your/masks.tif'
```

### 3. Run the Pipeline

```bash
python segmentation_pipeline.py
```

### 4. Monitor Progress

The pipeline will automatically:
- Load and process your data
- Split into train/validation sets (80/20)
- Train the U-Net model for 50 epochs
- Generate visualizations and predictions
- Save the trained model

---

## Input Data Format

### Image Stack (`images.tif`)

- **Format**: TIFF stack
- **Dimensions**: `(N, H, W)` - N slices of H×W images
- **Content**: Grayscale microscopy images
- **Example**: 296 slices of 50×50 pixel images
- **Pixel values**: Any range (will be normalized to 0-255)

### Mask Stack (`masks.tif`)

- **Format**: TIFF stack
- **Dimensions**: Must match image stack `(N, H, W)`
- **Content**: Binary segmentation masks
- **Pixel values**: 0 (background) or 255 (foreground)
- **Example**: 296 slices of 50×50 pixel binary masks

### Example

```
Images shape: (296, 50, 50)  # 296 images, each 50×50 pixels
Masks shape: (296, 50, 50)   # 296 masks, each 50×50 pixels
```

---

## Pipeline Workflow

### Step 1: Data Preparation

Loads TIFF stacks and creates individual PNG files for each slice pair.

```
=== Loading TIFF stacks ===
Images shape: (296, 50, 50)
Masks shape: (296, 50, 50)

✓ Processed 296 image-mask pairs
  - Slices with masks: 295
  - Slices without masks: 1
  - Avg mask pixels: 84.9
```

### Step 2: Data Splitting

Divides data into training (80%) and validation (20%) sets.

```
Train set: 236 samples
Val set: 60 samples
```

### Step 3: Dataset Creation

Creates PyTorch datasets with:
- Resizing to 64×64 pixels
- Data augmentation (training only)
- Normalization to [0, 1] range

### Step 4: Model Initialization

Initializes U-Net architecture with:
- 1 input channel (grayscale)
- 1 output channel (binary mask)
- ~7.7 million parameters

### Step 5: Training

Trains for 50 epochs with:
- Combined BCE + Dice loss
- Adam optimizer (lr=0.001)
- Learning rate scheduling
- IoU and Dice metrics tracking

### Step 6: Prediction & Evaluation

Generates predictions on validation set and creates visualizations.

---

## Output Structure

All outputs are saved to `segmentation_output/run_YYYYMMDD_HHMMSS/`:

```
segmentation_output/
└── run_20251117_141114/
    ├── 1_processed_data/
    │   ├── images/              # Individual image slices (PNG)
    │   ├── masks/               # Individual mask slices (PNG)
    │   └── dataset_info.csv     # Dataset statistics
    │
    ├── 2_visualizations/
    │   └── dataset_samples.png  # Sample image-mask pairs
    │
    ├── 3_training/
    │   ├── training_history.csv # Epoch-by-epoch metrics
    │   └── training_curves.png  # Loss and metric plots
    │
    ├── 4_predictions/
    │   └── predictions_visualization.png  # Model predictions
    │
    └── 5_model/
        ├── best_model.pth           # Best model (highest val IoU)
        ├── final_model.pth          # Final model after 50 epochs
        └── model_architecture.txt   # Model structure
```

### Key Output Files

#### 1. Processed Data (`1_processed_data/`)

![Processed Data Example](https://github.com/user-attachments/assets/365f45c1-89d9-4ec8-a18d-e2ed84fcfdfb)
<img width="1664" height="760" alt="image" src="https://github.com/user-attachments/assets/e7b4a7d7-4ba6-4f7e-950d-c45af982a5e3" />


- **images/**: 296 individual image files (image_0000.png to image_0295.png)
- **masks/**: 296 corresponding mask files (mask_0000.png to mask_0295.png)
- **dataset_info.csv**: Metadata including mask pixel counts

#### 2. Dataset Visualizations (`2_visualizations/`)

![Dataset Samples](https://github.com/user-attachments/assets/2416f005-36e8-48dc-aa18-48411998dd66)

Shows sample image-mask pairs with overlays to verify data quality.

#### 3. Training History (`3_training/`)

![Training Curves](https://github.com/user-attachments/assets/bd0af062-880c-4807-81ef-581bd6174a5c)

**training_curves.png** displays:
- Loss progression (train and validation)
- IoU metric evolution
- Dice coefficient trends

**training_history.csv** contains epoch-by-epoch metrics:
```csv
epoch,train_loss,val_loss,train_iou,val_iou,train_dice,val_dice
1,0.6164,0.6389,0.4222,0.2522,0.3471
...
50,0.0429,0.0606,0.8550,0.8249,0.8980
```

#### 4. Model Predictions (`4_predictions/`)

![Predictions](https://github.com/user-attachments/assets/75a2dcd5-9e24-42cf-be3d-f14d0ff14979)

Visualization showing:
- Input image
- Ground truth mask
- Predicted mask with IoU score
- Overlay with Dice coefficient

#### 5. Saved Models (`5_model/`)

- **best_model.pth**: Model checkpoint with highest validation IoU (82.55%)
- **final_model.pth**: Model state after final epoch
- **model_architecture.txt**: Complete model structure

---

## Model Architecture

### U-Net Overview

The model uses a classic U-Net architecture:

```
Input (1×64×64)
    ↓
[Encoder Block 1] → 64 channels
    ↓ MaxPool
[Encoder Block 2] → 128 channels
    ↓ MaxPool
[Encoder Block 3] → 256 channels
    ↓ MaxPool
[Bottleneck] → 512 channels
    ↓ Upsample
[Decoder Block 3] ← Skip connection → 256 channels
    ↓ Upsample
[Decoder Block 2] ← Skip connection → 128 channels
    ↓ Upsample
[Decoder Block 1] ← Skip connection → 64 channels
    ↓
Output (1×64×64)
```

### Components

- **Encoder**: 3 downsampling blocks (Conv→BN→ReLU→Conv→BN→ReLU→MaxPool)
- **Bottleneck**: Deepest layer with 512 channels
- **Decoder**: 3 upsampling blocks with skip connections
- **Output**: 1×1 convolution + sigmoid activation

**Total Parameters**: 7,701,825

---

## Training Parameters

### Default Configuration

```python
epochs = 50
learning_rate = 0.001
batch_size = 8
image_size = (64, 64)
train_split = 0.8
val_split = 0.2
```

### Loss Function

Combined Binary Cross-Entropy (BCE) and Dice Loss:
```python
loss = 0.5 × BCE_loss + 0.5 × Dice_loss
```

### Optimizer

Adam optimizer with ReduceLROnPlateau scheduler:
- Initial learning rate: 0.001
- Patience: 5 epochs
- Reduction factor: 0.5

### Data Augmentation (Training Only)

- Random horizontal flip (50% probability)
- Random vertical flip (50% probability)
- Random 90° rotation (0°, 90°, 180°, 270°)

---

## Results Interpretation

### Final Performance Metrics

```
📊 Dataset:
   Total samples: 296
   Train samples: 236
   Val samples: 60

🎯 Performance:
   Best validation IoU: 0.8255 (82.55%)
   Best validation Dice: 0.8980 (89.80%)
   Final validation IoU: 0.8249 (82.49%)
```

### Metric Explanations

#### Intersection over Union (IoU)

Measures overlap between predicted and ground truth masks:
```
IoU = (Prediction ∩ Ground Truth) / (Prediction ∪ Ground Truth)
```
- Range: 0.0 to 1.0
- **0.8255** indicates 82.55% overlap
- Higher is better

#### Dice Coefficient

Similar to IoU but gives more weight to true positives:
```
Dice = 2 × (Prediction ∩ Ground Truth) / (Prediction + Ground Truth)
```
- Range: 0.0 to 1.0
- **0.8980** indicates 89.80% similarity
- Higher is better

### Training Progress Example

| Epoch | Train Loss | Val Loss | Val IoU | Val Dice |
|-------|-----------|----------|---------|----------|
| 1     | 0.6164    | 0.6389   | 0.2522  | 0.3471   |
| 10    | 0.0874    | 0.1224   | 0.6638  | 0.7385   |
| 20    | 0.0690    | 0.0706   | 0.7985  | 0.8823   |
| 30    | 0.0594    | 0.0802   | 0.7828  | 0.8655   |
| 40    | 0.0489    | 0.0612   | 0.8132  | 0.8892   |
| 50    | 0.0429    | 0.0606   | 0.8249  | 0.8980   |

The model shows consistent improvement with best performance at epoch 48.

---

## Troubleshooting

### Common Issues

#### 1. CUDA Out of Memory

**Error**: `RuntimeError: CUDA out of memory`

**Solution**: Reduce batch size
```python
train_loader = DataLoader(train_dataset, batch_size=4, ...)  # Default: 8
```

#### 2. Mismatched Image/Mask Dimensions

**Error**: `AssertionError: Image and mask must have same number of slices!`

**Solution**: Verify your TIFF stacks have identical dimensions:
```python
import tifffile
images = tifffile.imread('images.tif')
masks = tifffile.imread('masks.tif')
print(f"Images: {images.shape}, Masks: {masks.shape}")  # Should match
```

#### 3. CPU Training Too Slow

**Issue**: Training on CPU takes very long

**Solution**: 
- Use a GPU if available (automatically detected)
- Reduce number of epochs for testing
- Use smaller image size

#### 4. Poor Model Performance

**Possible causes**:
- Insufficient training data (< 100 samples)
- Low-quality masks
- Inappropriate image size

**Solutions**:
- Collect more training data
- Verify mask quality in visualizations
- Adjust augmentation parameters

---

## Customization

### Adjusting Hyperparameters

Edit these values in the main script:

```python
# Training duration
history = train_segmentation_model(
    model, train_loader, val_loader, output_mgr,
    epochs=100,        # Increase for better convergence
    lr=0.0005,         # Lower for more stable training
    device=device
)

# Image size
train_dataset = SegmentationDataset(train_df, image_size=(128, 128), ...)

# Batch size
train_loader = DataLoader(train_dataset, batch_size=16, ...)
```

### Using the Trained Model

```python
import torch
from PIL import Image
import numpy as np

# Load trained model
model = UNet(in_channels=1, out_channels=1)
model.load_state_dict(torch.load('path/to/best_model.pth'))
model.eval()

# Predict on new image
image = Image.open('new_image.png').convert('L')
image = image.resize((64, 64))
image_tensor = torch.from_numpy(np.array(image) / 255.0).unsqueeze(0).unsqueeze(0)

with torch.no_grad():
    prediction = model(image_tensor)
    mask = (prediction.squeeze().numpy() > 0.5).astype(np.uint8) * 255

Image.fromarray(mask).save('predicted_mask.png')
```

---

## System Requirements

### Minimum

- CPU: Intel Core i5 or equivalent
- RAM: 8 GB
- Storage: 1 GB free space
- OS: Windows 10, macOS 10.14+, or Linux

### Recommended

- GPU: NVIDIA GPU with 4+ GB VRAM
- RAM: 16 GB
- Storage: 5 GB free space (for outputs)

---

## Citation

If you use this code in your research, please cite:

```bibtex
@software{cnn2ebsegmentation,
  title = {CNN2EBSegmentation: U-Net for DAPI-Stained Image Segmentation},
  author = {Your Name},
  year = {2025},
  url = {https://github.com/yourusername/CNN2EBSegmentation}
}
```

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- U-Net architecture based on [Ronneberger et al. (2015)](https://arxiv.org/abs/1505.04597)
- PyTorch deep learning framework
- DAPI staining methodology for microscopy

---

## Contact

For questions or issues, please open an issue on GitHub or contact [your.email@example.com]

---

## Changelog

### Version 1.0.0 (2025-11-17)
- Initial release
- U-Net implementation with ~7.7M parameters
- Achieved 82.55% IoU and 89.80% Dice on validation set
- Comprehensive visualization pipeline
- Organized output directory structure
