# Heart Stroke Prediction Dashboard

## Project Overview

This project is a simple, interactive web application that predicts the likelihood of heart disease or stroke risk based on user-provided health details. It combines a machine learning model with a user-friendly interface so people can quickly see whether their basic health metrics indicate a higher or lower risk.

The main user-facing component is a Streamlit app, while the supporting notebook shows how the data was explored, cleaned, and used to train the model.

## Problem It Solves

Heart disease is one of the leading causes of health risk worldwide. This project helps users evaluate their personal heart risk using common measurements such as age, blood pressure, cholesterol, and heart rate.

It is useful because it provides a fast, visual way for users or learners to:

- understand how a model can use health metrics to estimate risk
- experiment with different values to see risk changes
- demonstrate a complete end-to-end machine learning workflow

## Key Features

- Interactive web interface built with Streamlit
- User input for common health metrics: age, sex, blood pressure, cholesterol, and more
- Real-time risk prediction using a pre-trained machine learning model
- Clear result display using colored success/error messages
- Notebook-based data exploration, cleaning, and model training workflow

## How It Works

1. The user opens the Streamlit app in a browser.
2. The app shows form controls for entering health information.
3. When the user clicks "Predict", the app converts the input into the format expected by the model.
4. The app scales the input values using a saved standard scaler.
5. The saved KNN model makes a prediction: low risk or high risk.
6. The app displays the prediction result immediately.

## User Journey

1. Start the app using `streamlit run app.py`.
2. Enter your age, sex, and heart-related health measurements.
3. Click the `Predict` button.
4. See an immediate prediction:
   - `✅ Low Risk of Heart Disease`
   - `⚠️ High Risk of Heart Disease`

This workflow is designed to be easy for non-technical users, while still being transparent enough for technical users to inspect and learn from.

## Architecture & Technical Design

The system is a simple local application composed of two major parts:

- `app.py` — a Streamlit-based web interface for collecting inputs and displaying predictions.
- `HeartdiseaseFinal.ipynb` — an analysis notebook that documents data exploration, preprocessing, model training, and artifact creation.

### Major Components

- `app.py`
  - Provides the website UI.
  - Loads saved artifacts: `knn_heart_model.pkl`, `heart_scaler.pkl`, and `heart_columns.pkl`.
  - Accepts health metrics from the user.
  - Builds a numeric input vector for the model.
  - Outputs risk classification.

- `HeartdiseaseFinal.ipynb`
  - Loads a heart disease dataset to explore and visualize patterns.
  - Cleans missing or invalid values in cholesterol and blood pressure.
  - Encodes categorical variables into binary indicator columns.
  - Trains several machine learning models and evaluates accuracy.
  - Saves the final KNN model and preprocessing objects.

- Model artifact files
  - `knn_heart_model.pkl` — the trained K-Nearest Neighbors classifier.
  - `heart_scaler.pkl` — the scaler used to normalize numeric inputs.
  - `heart_columns.pkl` — the exact column order expected by the app.

### Data Flow

- User inputs values in the Streamlit interface.
- The app maps those values into the expected feature columns.
- Missing columns are added with zero values to maintain the correct input shape.
- The app scales numeric values with the saved scaler.
- The model predicts risk and returns a label.
- The UI displays the result.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Primary programming language |
| Streamlit | Builds the interactive web app |
| pandas | Handles data manipulation and input formatting |
| joblib | Loads saved machine learning artifacts |
| scikit-learn | Used in the notebook for training the KNN model and scaling data |
| matplotlib / seaborn | Used in the notebook for data visualization |

### Why These Technologies

- `Python` is widely used for data science and web prototypes.
- `Streamlit` makes it easy to build a web UI without writing HTML or JavaScript.
- `pandas` simplifies data handling for both the app and notebook.
- `joblib` efficiently saves and loads the trained model and preprocessing steps.
- `scikit-learn` provides standard machine learning tools for training and evaluation.
- `matplotlib` and `seaborn` help visualize data in the notebook.

## Project Structure

```text
Machine-Learning-Part-3/
├── .git/                          # Git repository metadata
├── app.py                         # Streamlit app for risk prediction
├── HeartdiseaseFinal.ipynb        # Notebook for data exploration and model training
├── heart_columns.pkl              # Expected feature column order
├── heart_scaler.pkl               # Saved scaler used for preprocessing
└── knn_heart_model.pkl            # Saved KNN prediction model
```

### Important Files

- `app.py` — The key runnable application file.
- `HeartdiseaseFinal.ipynb` — Notebook documenting the data science workflow.
- `*.pkl` files — required model artifacts the app loads at runtime.

## Database Design

This project does not include a database.

Instead of a database, it uses:

- a saved dataset reference inside the notebook (`heart.csv`) for training and analysis, and
- locally saved model artifacts for prediction.

> Note: The `heart.csv` dataset referenced in the notebook is not included in this repository.

## Setup & Installation

### Prerequisites

- Python 3.8 or later installed on your machine
- `pip` package manager available

### Install Required Packages

From the project folder, install the needed packages:

```bash
pip install streamlit pandas joblib scikit-learn matplotlib seaborn
```

### Run the App

From the `Machine-Learning-Part-3` folder:

```bash
streamlit run app.py
```

Then open the local browser page shown by Streamlit.

### If the notebook is needed

Open `HeartdiseaseFinal.ipynb` in Jupyter Notebook or JupyterLab to view the data exploration and training steps.

## Usage Guide

### Using the app

1. Open the Streamlit app.
2. Adjust the sliders and dropdowns to enter your health data.
3. Click the `Predict` button.
4. Read the result on the screen.

### Example workflow

- Enter your age, cholesterol, and blood pressure values.
- Choose your chest pain type and whether you have exercise-induced angina.
- Observe whether the result shows a low or high risk.

### Intended audience

- Non-technical users who want a simple risk assessment demo
- Students learning how machine learning can be applied to health data
- Developers exploring a Streamlit-based predictive app

## API Documentation

This project does not expose external REST APIs.

The application is a local interactive web app. Inputs are collected directly in the browser interface and passed to the machine learning model inside `app.py`.

### App Inputs

| Input field | Description | Example values |
| --- | --- | --- |
| Age | The user age in years | 18 to 100 |
| Sex | User biological sex | `M`, `F` |
| Chest Pain Type | Type of chest pain | `ATA`, `NAP`, `TA`, `ASY` |
| Resting Blood Pressure | Blood pressure in mm Hg | 80 to 200 |
| Cholesterol | Blood cholesterol mg/dL | 100 to 600 |
| Fasting Blood Sugar | Indicates blood sugar over 120 mg/dL | `0`, `1` |
| Resting ECG | Resting electrocardiogram result | `Normal`, `ST`, `LVH` |
| Max Heart Rate | Maximum heart rate achieved | 60 to 220 |
| Exercise Angina | Chest pain during exercise | `Y`, `N` |
| Oldpeak | ST depression induced by exercise | 0.0 to 6.0 |
| ST Slope | Slope of the ST segment | `Up`, `Flat`, `Down` |

### Prediction Output

- `✅ Low Risk of Heart Disease`
- `⚠️ High Risk of Heart Disease`

## Screenshots & Visuals

Add screenshots in this README to show:

- the Streamlit app form filled with sample values
- the prediction result screen
- the notebook visualization output for exploratory analysis

A screenshot location could be added below this section when available.

## Challenges & Solutions

- `Challenge:` converting user inputs into the exact feature set expected by the model.
  - `Solution:` the app builds a dictionary of raw values, fills missing indicator columns with zeros, and reorders columns using `heart_columns.pkl`.

- `Challenge:` keeping the app and model preprocessing aligned.
  - `Solution:` the app loads the same saved scaler and feature mapping used during model training.

## Future Improvements

- Add a proper dataset file and data import step for the notebook.
- Include a requirements file such as `requirements.txt`.
- Add explanations for why the model chose a high/low risk result.
- Improve the UI to show risk factors and visual charts.
- Add a REST API wrapper around the prediction logic for integration with other systems.
- Add unit tests for input conversion, scaling, and prediction logic.

## Conclusion

This project is a compact example of how a machine learning model can be turned into a usable web app. It demonstrates the full path from data exploration and training to a self-contained prediction experience.

For non-technical users, it shows how a health risk prediction can be delivered in a simple form. For technical users, it documents the training and inference workflow needed to reproduce and extend the solution.
