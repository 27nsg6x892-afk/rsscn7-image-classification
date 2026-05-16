# RSSCN7 Image Classification

## Overview

This project is a deep learning image classification project using the RSSCN7 image dataset. The goal is to classify images into seven scene categories and compare the performance of a Feed Forward Neural Network and a Convolutional Neural Network.

The project includes data loading, image preprocessing, data validation, train/validation/test splitting, data augmentation, model training, model evaluation, and final model comparison.

## Objectives

- Load and explore the RSSCN7 image dataset
- Check for corrupted images and duplicate images
- Apply image preprocessing and normalization
- Use data augmentation on the training set
- Build and train a Feed Forward Neural Network
- Build and train a Convolutional Neural Network
- Compare both models using accuracy, F1-score, validation accuracy, training time, and inference speed

## Dataset

The project uses the RSSCN7 image dataset.

Dataset details:
- Number of images: 2,800
- Number of classes: 7
- Images per class: 400
- Image size after resizing: 224 x 224
- Image format: RGB
- Train/validation/test split: 70% / 15% / 15%
- Training images: 1,960
- Validation images: 420
- Testing images: 420

Note: The full image dataset is not included in this repository because of file size limitations. To run the project, download the RSSCN7 dataset and place it in the expected dataset directory.

## Methods Used

- Image loading using ImageFolder
- Image resizing
- RGB image validation
- Corrupted image checking
- Duplicate image checking
- Stratified train/validation/test split
- Data augmentation
- Normalization
- Feed Forward Neural Network
- Convolutional Neural Network
- Model evaluation

## Models Used

### Feed Forward Neural Network
The FFNN flattens each image into a long feature vector and passes it through fully connected layers with ReLU activation and dropout.

### Convolutional Neural Network
The CNN uses convolution layers, batch normalization, ReLU activation, max pooling, adaptive average pooling, and fully connected layers.

## Results

### FFNN Results
- Test accuracy: 48.57%
- Weighted F1-score: 48.60%
- Best validation accuracy: 47.86%

### CNN Results
- Test accuracy: 80.71%
- Weighted F1-score: 80.38%
- Best validation accuracy: 86.67%

The CNN performed much better than the FFNN because convolutional layers preserve spatial information and learn visual patterns such as edges, textures, and shapes.

## Tools & Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- PIL
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Repository Structure

- image_classification.ipynb
- Intel Image Classification.pdf
- requirements.txt
- README.md

## How to Run

1. Clone the repository:

`git clone https://github.com/27nsg6x892-afk/rsscn7-image-classification.git`

2. Install the required libraries:

`pip install -r requirements.txt`

3. Open the notebook:

`jupyter notebook image_classification.ipynb`

4. Download the RSSCN7 dataset and place it in the correct local dataset folder.

5. Run the notebook cells in order.

## Project Status

Completed as an academic Neural Networks project.

## Author

Mark Samy Sabry
