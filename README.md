# Breast Cancer Image Classification Convnext From Scratch
This repository provides a simple implementation of breast cancer histopathology image classification using ConvNeXt trained from scratch. The project is designed to examine how a modern convolutional architecture learns discriminative medical visual patterns without relying on pretrained weights or prior knowledge from large-scale natural image datasets.

The notebook follows a complete end-to-end pipeline, starting from loading images from external storage, performing preprocessing and resizing, defining the ConvNeXt architecture, initializing parameters randomly, and conducting supervised training and validation. The framework enables observation of learning behavior, convergence characteristics, and baseline performance under a pure training-from-scratch setting.

The experiments are primarily intended to run in Google Colab, but the same implementation can also be executed in a local Jupyter Notebook environment with minimal path configuration.

# 📂 Dataset

Because of storage limitations, the datasets are hosted externally and must be downloaded or mounted prior to running the code.

- BreakHis 200× dataset : https://drive.google.com/drive/folders/1fHrMNHqArqTD9XtANHzNlNDq41q9nxqj?usp=sharing
- BreastCancerImager dataset : https://drive.google.com/drive/folders/1hV7RVMtem8z2GUffm1_T3exBM32qE5zz?usp=sharing

After accessing the data, place them inside a directory such as data/ or adjust the file paths in the notebook accordingly.

This project serves as a foundational baseline implementation, useful for educational purposes and for systematic comparison with transfer learning approaches.

# 🧠 Implementation Overview

The notebook includes:

1. Data Preparation

- Loading image files from Google Drive
- Preprocessing such as resizing and normalization
- Data augmentation for better generalization

2. Model Setup

- Building a ConvNeXt architecture
- Initializing model parameters from scratch (no pretrained weights)
- Configuring the final classification head for binary or multiclass prediction

3. Training and Evaluation

- Training the model end-to-end using supervised learning
- Monitoring training and validation loss
- Tracking accuracy across epochs
- Calculating classification performance metrics

This project is intended to be a simple and reproducible baseline implementation, suitable for learning and preliminary research, and for comparison with transfer learning settings.
