# Dog-Cat Image Classifier

A binary image classification project built using **TensorFlow and Keras** to distinguish between images of dogs and cats. The project implements a custom Convolutional Neural Network (CNN) with image preprocessing and data augmentation.

## Overview

This project explores deep learning for image classification by training a CNN to recognize whether an input image belongs to the **Dog** or **Cat** class.

The workflow includes dataset preparation, image cleaning, preprocessing, data augmentation, CNN model development, and model training.

## Dataset

- **Source:** [Dog and Cat Classification Dataset – Kaggle](https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset)
- **Dataset structure:** `PetImages/Dog` and `PetImages/Cat`
- **Images detected before cleaning:** 24,998
- **Training split:** 80%
- **Validation split:** 20%

The notebook removes corrupted or unsupported images before loading the dataset.

## Model Architecture

A custom Sequential CNN is implemented using TensorFlow/Keras.

| Layer | Configuration |
|---|---|
| Data augmentation | Random horizontal flip, rotation and zoom |
| Convolution 1 | 32 filters, 3 × 3, ReLU |
| Max Pooling | 2 × 2 |
| Convolution 2 | 64 filters, 3 × 3, ReLU |
| Max Pooling | 2 × 2 |
| Convolution 3 | 128 filters, 3 × 3, ReLU |
| Max Pooling | 2 × 2 |
| Flatten | Feature vector |
| Dense | 128 units, ReLU |
| Output | 1 unit, sigmoid |

## Preprocessing and Training

- Resizes images to **128 × 128 pixels**
- Normalizes pixel values to the range 0–1
- Applies random flipping, rotation and zoom for augmentation
- Uses a batch size of 32
- Uses the Adam optimizer
- Uses binary cross-entropy loss
- Tracks accuracy during training

## Tech Stack

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab
- Kaggle Dataset

## Run the Project

1. Open the notebook in Google Colab.
2. Download the dataset from Kaggle.
3. Configure Kaggle authentication using Colab Secrets or another secure method.
4. Run the notebook cells in sequence to clean the images, prepare the datasets, build the CNN and train the model.

## Repository Contents

```text
dog-cat-classifier/
├── dog_catClassifier.ipynb
├── README.md
└── requirements.txt
```

*The structure above is the recommended repository layout; include only files that are actually present.*

## Future Improvements

- Evaluate performance on a separate test dataset.
- Add precision, recall, F1-score and a confusion matrix.
- Experiment with transfer learning architectures.
- Build a simple interface for image upload and prediction.

## Project Goal

To understand and implement an end-to-end CNN-based image classification workflow, from image preprocessing to model training and inference.
