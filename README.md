# Instacart Reorder Prediction using Deep Learning

## Overview
This project predicts whether a user will reorder a product using historical Instacart data. 
A deep neural network is trained using engineered user, product, and interaction features.

## Dataset
- Instacart Market Basket Analysis Dataset
- Orders, products, aisles, and departments
- Feature engineering performed using prior orders only (to prevent data leakage)

## Feature Engineering
- User-level features
- Product-level features
- User-product interaction features

## Model
- Feedforward Neural Network
- Hidden layers: 128 → 64 → 32 → 16 → 8 → 2
- ReLU activation (hidden layers)
- Sigmoid activation (output)
- Binary Cross-Entropy loss
- Adam optimizer

## Evaluation Metrics
- ROC-AUC
- Accuracy
- Precision
- Recall
- F1-score

## Results
The model achieved strong ROC-AUC and F1-score, demonstrating effective learning of reorder behavior.

## Files
- `instacart_model.ipynb` – Model development and training
- `presentation.pptx` – Project presentation
- `report.pdf` – Detailed project report

## Author
< Dhanu Malayan>
