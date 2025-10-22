# 🌤️ Weather Image Classification

A lightweight machine learning project for classifying weather images (e.g., *sunny*, *cloudy*, *rainy*) using **Img2Vec** for image feature extraction and a **Random Forest Classifier** for prediction.

---

## Features

- **Transfer Learning with Img2Vec** – converts images into 512/2048-dimensional feature vectors.  
- **Random Forest Classifier** – a fast and robust model for classification tasks.  
- **Accuracy Evaluation** – uses `scikit-learn`’s `accuracy_score` on validation data.  
- **Model Persistence** – saves the trained model as a `.p` (pickle) file for later use.  
- **Easy Inference** – predict a new image with a single line of code.

---

## Program Workflow Summary

### 1. **Feature Extraction**
- Load training and validation images.
- Convert each image to an RGB tensor.
- Use **Img2Vec** (ResNet pretrained) to extract feature embeddings.

### 2. **Model Training**
- Train a **RandomForestClassifier** using the extracted embeddings and labels.
- Evaluate accuracy on validation data.
- Save the model (`model.p`) using `pickle`.

### 3. **Inference / Prediction**
- Load the trained model.
- Extract features from a new image.
- Predict and display the most likely weather class.

---

## File Overview

| File | Description |
|------|--------------|
| `main.py` | Trains the model and saves it as `model.p`. |
| `infer.py` | Loads the saved model and predicts new images. |
| `model.p` | Pickle file containing the trained Random Forest model. |

## Data

data from https://data.mendeley.com/datasets/4drtyfjtfy/1
