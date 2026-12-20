# 🌧️ Rainfall Prediction System -- GreenAI

A machine-learning-based rainfall prediction project that uses weather
parameters to classify whether rainfall is expected. The project
includes a model-training script, a saved model, and a FastAPI web
interface for entering weather values and viewing a prediction.

> **Project status:** This repository currently provides a demonstration
> implementation. The training script generates synthetic/random data
> rather than training on verified historical weather observations.
> Predictions should therefore not be treated as operational weather
> forecasts.

## 📌 Project Overview

Rainfall prediction is useful in areas such as agriculture planning,
water-resource management, and disaster preparedness. This project
explores how a machine-learning classification model can use
weather-related inputs to produce a simple **Rainfall** or **No
Rainfall** output.

## ✨ Features

-   Random Forest classification model.
-   Seven weather input parameters.
-   Model persistence using Joblib.
-   FastAPI endpoint for rainfall prediction.
-   Simple browser-based form for entering weather values.
-   Automatic model creation by the web application if the saved model
    files are unavailable.

## 🌦️ Input Parameters

The web interface and API accept these parameters:

  Parameter         Description
  ----------------- -------------------------
  `pressure`        Atmospheric pressure
  `dewpoint`        Dew point temperature
  `humidity`        Relative humidity
  `cloud`           Cloud cover
  `sunshine`        Sunshine duration/value
  `winddirection`   Wind direction
  `windspeed`       Wind speed

The model returns one of two labels: **Rainfall** or **No Rainfall**.

## 🧰 Technologies Used

-   **Python 3.12.x**
-   **Pandas** and **NumPy** -- data handling and numerical operations
-   **Scikit-learn** -- Random Forest model, data splitting, and feature
    scaling in the training script
-   **Joblib** -- saving and loading the trained model
-   **FastAPI** -- backend API and web interface
-   **Pydantic** -- request-data validation
-   **Uvicorn** -- running the FastAPI application
-   **HTML, CSS, JavaScript** -- browser interface

The Jupyter notebook and project requirement notes may also use
analysis/visualisation libraries. The current `Webinterface.py`
implementation uses **FastAPI** (not Flask).

## 📁 Repository Structure

``` text
rainfall_prediction-GreenAI/
│
├── Demonstration of project.mp4
├── Rainfall predicting image.png
├── Rainfall predicting image2.png
├── Rainfall.xls
├── Rainfall_Prediction_using_Machine_Learning.ipynb
├── System Requirement.txt
├── Webinterface.py
├── train_model.py
├── rainfall_prediction_model.joblib
└── rainfall_prediction_model_features.json
```

## ⚙️ Installation and Setup

### 1. Clone the repository

``` bash
git clone https://github.com/sandeep52003/rainfall_prediction-GreenAI.git
cd rainfall_prediction-GreenAI
```

### 2. Create and activate a virtual environment (recommended)

**Windows:**

``` bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install the application dependencies

``` bash
python -m pip install --upgrade pip
pip install fastapi uvicorn pydantic numpy pandas scikit-learn joblib
```

## ▶️ Run the Project

### Option A: Start the web application

From the project directory, run:

``` bash
python Webinterface.py
```

Open the following address in your browser if it does not open
automatically:

``` text
http://127.0.0.1:8000
```

Enter the seven weather parameters in the form and select **Predict**.
The page sends the values to the `/predict` API endpoint and displays
the returned classification.

### Option B: Train and save the model separately

``` bash
python train_model.py
```

This creates or overwrites:

-   `rainfall_prediction_model.joblib`
-   `rainfall_prediction_model_features.json`

Then start the web application:

``` bash
python Webinterface.py
```

## 🔌 API Information

The FastAPI application exposes these routes:

  -----------------------------------------------------------------------
  Method                  Endpoint                Purpose
  ----------------------- ----------------------- -----------------------
  `GET`                   `/`                     Serves the rainfall
                                                  prediction web page

  `POST`                  `/predict`              Accepts weather
                                                  parameters and returns
                                                  a prediction
  -----------------------------------------------------------------------

FastAPI's interactive API documentation is available at:

``` text
http://127.0.0.1:8000/docs
```

### Example request

``` json
{
  "pressure": 1005.0,
  "dewpoint": 18.0,
  "humidity": 75.0,
  "cloud": 80.0,
  "sunshine": 2.0,
  "winddirection": 180.0,
  "windspeed": 12.0
}
```

### Example response

``` json
{
  "prediction": "Rainfall"
}
```

The example values and response illustrate the API format; they are not
a verified forecast.

## 🧠 Model Workflow

1.  Prepare weather input features and the rainfall target.
2.  Split the data into training and testing subsets.
3.  Train a Random Forest classifier.
4.  Save the trained model and feature names.
5.  Load the saved model in the FastAPI application.
6.  Receive weather values through the web form/API.
7.  Return the predicted class: `Rainfall` or `No Rainfall`.

## ⚠️ Important Notes and Current Limitations

-   **Synthetic training data:** `train_model.py` currently creates
    random values and random rainfall labels. It does not train on the
    `Rainfall.xls` file. Consequently, the saved model is a
    demonstration model, not a validated rainfall forecasting model.
-   **Preprocessing consistency:** the training script scales its
    training features with `StandardScaler`, but it does not save the
    scaler. The API currently sends raw input values directly to the
    model. Training and prediction preprocessing should be made
    consistent before relying on results.
-   **Evaluation:** the current training script creates a test split but
    does not report metrics such as accuracy, precision, recall,
    F1-score, or a confusion matrix.
-   **Algorithm description:** the current `train_model.py`
    implementation uses `RandomForestClassifier`. Other algorithms
    listed in `System Requirement.txt` should only be described as
    implemented if they are actually present and evaluated in the
    notebook/code.

For a reliable model, use a real labelled historical rainfall dataset,
perform appropriate preprocessing, save and reuse the fitted
preprocessing pipeline, evaluate on held-out data, and document the
resulting metrics.

## 🚀 Future Improvements

-   Train and validate the model using real historical weather data.
-   Integrate the `Rainfall.xls` dataset into the training pipeline
    after checking its columns and target labels.
-   Save the scaler and model together in a Scikit-learn pipeline.
-   Add model evaluation metrics and visualisations.
-   Add input-range validation and clearer error messages.
-   Improve the interface with prediction confidence and model
    limitations.
-   Deploy the application to a suitable hosting platform.

## 👨‍💻 Author

**Sandeep Y G**

-   GitHub: [@sandeep52003](https://github.com/sandeep52003)

## 📄 License

No license file was visible in the repository when this README was
prepared. Add a `LICENSE` file if you want to specify how others may
use, modify, and distribute this project.
