# Explainable Multi-Class Weather Image Classification Using MiT-B0

## 1. Introduction

This repository provides the updated implementation of an explainable multi-class weather image classification framework based on the MiT-B0 (Mix Transformer) Vision Transformer.

The proposed framework recognizes eleven weather categories from images and integrates Local Interpretable Model-Agnostic Explanations (LIME) to interpret model predictions. A predefined rule-based decision support mechanism is also included to demonstrate context-specific recommendations for different environments.

The decision support component is demonstrated through software-based simulation. Physical IoT devices, communication protocols, and actual device actuation are not implemented.

## 2. Dataset

The weather image dataset used in this research was obtained from Kaggle.

**Dataset Name:** Weather Dataset

**Dataset Source:**  
https://www.kaggle.com/datasets/jehanbhathena/weather-dataset

The dataset contains 6,862 images belonging to eleven weather categories:

1. Dew
2. Fog/Smog
3. Frost
4. Glaze
5. Hail
6. Lightning
7. Rain
8. Rainbow
9. Rime
10. Sandstorm
11. Snow

## 3. Proposed Methodology

The framework consists of the following main components:

- Weather image dataset preparation.
- Image resizing and normalization.
- MiT-B0 Vision Transformer-based image classification.
- Model training and performance evaluation.
- LIME-based visual explanation.
- Rule-based decision support for simulated IoT applications.

## 4. Model Configuration

| Parameter | Configuration |
|---|---|
| Model | MiT-B0 Vision Transformer |
| Task | Multi-class weather image classification |
| Number of classes | 11 |
| Image resolution | 128 × 128 pixels |
| Optimizer | Adam |
| Learning rate | 0.0001 |
| Batch size | 32 |
| Training epochs | 10 |
| Loss function | CrossEntropyLoss |
| Explainability | LIME |

## 5. Model Evaluation

The classification model is evaluated using the following performance measures:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Receiver Operating Characteristic (ROC) curves
- Matthews Correlation Coefficient (MCC)
- Cohen's Kappa
- Hamming Loss

The notebook also includes additional visual analyses to examine the classification performance across the eleven weather categories.

## 6. Explainable Artificial Intelligence

LIME is integrated to explain individual weather image classification predictions. It highlights the image regions that contribute to the model's predicted weather category, providing visual insights into the model's decision process.

## 7. Rule-Based Decision Support

The framework includes a predefined rule-based mechanism that maps predicted weather categories to suggested actions for different environments:

- Residential buildings
- Offices
- Animal farms
- Healthcare centres

The mechanism identifies relevant device-action recommendations using predefined conditional rules. The resulting actions are demonstrated through software-based simulation rather than physical IoT device control.

## 8. Jupyter Notebook

The updated implementation and experimental workflow are available in the following notebook:

**Notebook:** `updated_Clean_weatherImageForIOT.ipynb`

[View the Updated Jupyter Notebook](https://github.com/SaqibSheikhSaqi/weatherImageForIOT/blob/main/updated_Clean_weatherImageForIOT.ipynb)

## 9. How to Run the Implementation

1. Download the weather image dataset from Kaggle.
2. Open the Jupyter Notebook in Google Colab or a compatible Jupyter environment.
3. Upload or mount the dataset in the required directory.
4. Update the dataset paths according to your environment.
5. Install the required Python libraries if they are not already available.
6. Execute the notebook cells sequentially.

## 10. Repository

**GitHub Repository:**  
https://github.com/SaqibSheikhSaqi/weatherImageForIOT

**Dataset Source:**  
https://www.kaggle.com/datasets/jehanbhathena/weather-dataset

## 11. Research Article

**Title:** Explainable Multi-Class Weather Image Classification Using MiT-B0 with a Rule-Based Decision Support System.

This repository provides the updated implementation and experimental notebook associated with the research.
