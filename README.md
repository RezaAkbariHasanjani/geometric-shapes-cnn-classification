# geometric-shapes-cnn-classification
A CNN-based image classification project using TensorFlow and Keras to classify eight geometric shapes: circle, kite, parallelogram, rectangle, rhombus, square, trapezoid, and triangle.



# Geometric Shapes Classification Using CNN

## Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify images of eight geometric shapes.

The model is designed to recognize the following categories:

- Circle
- Kite
- Parallelogram
- Rectangle
- Rhombus
- Square
- Trapezoid
- Triangle

The project covers dataset preparation, image preprocessing, CNN architecture design, model training, validation, and performance evaluation.

## Dataset

The dataset is obtained from Kaggle:

[Geometric Shapes Mathematics Dataset](https://www.kaggle.com/datasets/reevald/geometric-shapes-mathematics)

It contains 20,000 images divided into three subsets:

| Dataset | Number of Images |
|---|---:|
| Training | 12,000 |
| Validation | 4,000 |
| Testing | 4,000 |
| **Total** | **20,000** |

Each subset contains eight classes, with 1,500 training images and 500 images in each of the validation and test sets per class.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

## Data Preprocessing

The images are loaded using `image_dataset_from_directory()`.

The preprocessing configuration includes:

- Image size: 224 × 224 pixels
- Color mode: RGB
- Batch size: 64
- Pixel normalization using `Rescaling(1./255)`
- Aspect ratio handling using `crop_to_aspect_ratio=True`

## CNN Architecture

A Sequential CNN model is implemented with the following main components:

1. Input layer (224 × 224 × 3)
2. Rescaling layer
3. Convolutional layers with 32, 64, and 128 filters
4. Batch Normalization
5. ReLU activation
6. Max Pooling layers
7. Global Average Pooling
8. Fully Connected Dense layers
9. Dropout layers for regularization
10. Output layer with 8 neurons and Softmax activation

The model contains **130,904 parameters**.

## Model Compilation

The model is compiled using:

- Optimizer: Adam
- Learning rate: 0.001
- Loss function: Sparse Categorical Crossentropy
- Evaluation metric: Accuracy

## Model Training

The model is trained for a maximum of 40 epochs.

Validation data is used during training, and Early Stopping is applied to monitor validation loss and restore the best model weights.

## Evaluation

The model is evaluated using a separate test dataset.

The current experiment produced the following results:

| Metric | Result |
|---|---:|
| Best recorded Validation Accuracy | 48.27% |
| Test Accuracy | 42.00% |
| Test Loss | 2.1246 |

These results represent the current baseline experiment. Further model optimization is required to improve classification performance and generalization.

## Performance Visualization

Training and validation performance are visualized using Matplotlib:

- Training vs. Validation Accuracy
- Training vs. Validation Loss
- Accuracy comparison across Training, Validation, and Test sets
- Loss comparison across Training, Validation, and Test sets

## Project Structure

```text
Geometric-Shapes-CNN/
│
├── Geometric_Shapes.ipynb
├── README.md
│
└── dataset/
    ├── train/
    │   ├── circle/
    │   ├── kite/
    │   ├── parallelogram/
    │   ├── rectangle/
    │   ├── rhombus/
    │   ├── square/
    │   ├── trapezoid/
    │   └── triangle/
    │
    ├── val/
    │   └── ...
    │
    └── test/
        └── ...
```

## Future Improvements

Potential improvements include:

- Experimenting with different CNN architectures.
- Applying data augmentation.
- Tuning hyperparameters and learning rates.
- Investigating overfitting.
- Improving validation and test accuracy.
- Comparing the CNN with transfer learning models.

## License

The dataset is listed under the CC0-1.0 license on Kaggle. Check the dataset page for details.

---

**Project:** Geometric Shapes Image Classification  
**Framework:** TensorFlow / Keras  
**Model:** Convolutional Neural Network (CNN)
