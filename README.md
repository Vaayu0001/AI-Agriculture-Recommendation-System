# 🌱 AI-Based Smart Agriculture Recommendation System

## Overview

This project is a Machine Learning based intelligent agriculture assistant that helps farmers make data-driven decisions.

The system provides:

- Crop Recommendation
- Fertilizer Recommendation
- Crop Market Price Prediction

The application is deployed using Streamlit and integrates multiple trained machine learning models.


## Features

### 🌾 Crop Recommendation

Predicts the most suitable crop based on:

- Nitrogen
- Phosphorus
- Potassium
- Temperature
- Humidity
- Soil pH
- Rainfall


### 🧪 Fertilizer Recommendation

Suggests suitable fertilizer using:

- Soil nutrients
- Soil properties
- Crop type
- Weather conditions
- Previous farming data


### 💰 Crop Price Prediction

Predicts crop market prices using:

- Location data
- Commodity information
- Market history


## Machine Learning Models Used

Models experimented:

- Decision Tree
- Random Forest
- Extra Trees
- XGBoost
- CatBoost
- Gradient Boosting
- SVM
- Ensemble Models


## Technology Stack

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- CatBoost
- Joblib


## Project Structure

```
ML_Project

├── app.py
├── requirements.txt
├── models/
├── datasets/
├── graphs/
├── results/
├── crops_training/
├── fertilizer_training/
└── price_training/
```

## Run Application

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Streamlit application:

```bash
streamlit run app.py
```

## Results

The system successfully integrates three machine learning modules:

- Crop Recommendation System
- Fertilizer Recommendation System
- Crop Price Prediction System

The application provides an interactive user interface for smart agriculture decision support.

## Future Improvements

- Add real-time weather API integration
- Add farmer location-based recommendation
- Deploy application on cloud platform
- Improve model performance using larger datasets