# SIH_AGROVISION
 An AI-based platform to predict crop yields using historical agricultural data, weather patterns, and soil health metrics. It provide actionable recommendations for farmers to optimize irrigation, fertilization, and pest control, tailored to specific crops and regional conditions.
# AI-Powered Crop Yield Prediction and Optimization (Odisha)

![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)
![Python Version](https://img.shields.io/badge/Python-3.9%2B-blue.svg?style=flat-square)
![Framework](https://img.shields.io/badge/Framework-FastAPI/Flask-green.svg?style=flat-square)
![ML Stack](https://img.shields.io/badge/ML-Scikit--learn%20%7C%20TensorFlow-orange.svg?style=flat-square)

An AI-based platform to predict crop yields for small-scale farmers in Odisha. This system uses historical agricultural data, weather patterns, and soil health metrics to provide actionable recommendations for irrigation, fertilization, and pest control.

Developed for the **Government of Odisha (Electronics & IT Department)** under the **Agriculture, FoodTech & Rural Development** theme.

## Table of Contents
- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Project Workflow](#project-workflow)
- [Screenshots (Mockups)](#screenshots-mockups)
- [Tech Stack](#tech-stack)
- [Dataset](#dataset)
- [Models Used](#models-used)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Training the Models](#training-the-models)
- [Contributing](#contributing)
- [License](#license)

## Project Overview

The core goal of this project is to bridge the information gap for small-scale farmers by providing data-driven, hyperlocal insights. By predicting crop yields and offering precise recommendations, the platform aims to increase farm productivity by at least 10%, optimize resource usage (water, fertilizer), and improve farmer livelihoods. The entire interface is designed to be accessible in regional languages (like Odia) via a simple web or mobile app.

## Key Features

-   🌾 **AI-Powered Yield Prediction:** Predicts end-of-season yield for specific crops (e.g., Rice, Pulses) based on hyperlocal data.
-   💧 **Smart Irrigation Advice:** Recommends *when* and *how much* to irrigate, factoring in soil moisture and rain forecasts.
-   🌱 **Fertilizer Optimization:** Suggests the right NPK (Nitrogen, Phosphorus, Potassium) balance based on soil health metrics and crop stage.
-   🐞 **Pest & Disease Alerts:** Proactively warns farmers of potential pest outbreaks based on weather patterns and crowdsourced reports.
-   🗣️ **Regional Language Support:** Full-featured interface in Odia to ensure maximum accessibility.
-   📱 **Scalable Web & Mobile App:** A single, responsive codebase for both web and mobile deployment.

## Project Workflow

This diagram illustrates the flow of data from input to the farmer's recommendation.

```mermaid
graph TD
    A[Farmer's Device (Web/Mobile)] -->|Input: Crop, Location, Sowing Date| B(Backend Server - FastAPI/Flask);
    
    subgraph "Data Ingestion"
        B --> C{Fetch Real-time Data};
        C --> D[OpenWeatherMap API];
        C --> E[ISRIC SoilGrids API];
        B --> F{Fetch Historical Data};
        F --> G[PostgreSQL DB (Govt. Agri Data, Soil Cards)];
    end
    
    subgraph "AI Core"
        H(Data Preprocessing & Feature Engineering)
        I(Yield Prediction Model)
        J(Recommendation Engine - Rule-Based)
    end

    D & E & G --> H;
    H --> I;
    H --> J;
    
    I --> K[Predicted Yield (e.g., '2.5 tons/acre')];
    J --> L[Actionable Advice (e.g., 'Irrigate 20mm in 2 days')];
    
    subgraph "Farmer-Facing Output"
        K & L --> B;
        B -->|Output: Dashboard & Alerts in Odia| A;
    end
```

## Screenshots (Mockups)

Here are mockups of the final application interface. (Note: Replace these with actual screenshots of your app).

| Prediction Dashboard (Odia) | Recommendation Alert |
| :---: | :---: |
| <img width="1303" height="827" alt="Screenshot 2025-09-16 121903" src="https://github.com/user-attachments/assets/e5a8f13b-9de2-481b-af46-dea56c510a96" />
 | <img width="1269" height="612" alt="Screenshot 2025-09-16 121939" src="https://github.com/user-attachments/assets/727dbda1-d9e9-4a08-8b08-73c911033b76" />


## Tech Stack

-   **Backend:** Python, FastAPI (recommended for async API calls) or Flask.
-   **Frontend:** React (for web) or React Native (for mobile).
-   **Database:** PostgreSQL (for storing user data and historical records).
-   **ML/Data Science:**
    -   Pandas & NumPy for data manipulation.
    -   Scikit-learn for regression models.
    -   TensorFlow / Keras for neural network models.
    -   `joblib` / `pickle` for model serialization.
-   **APIs:**
    -   **Weather:** [OpenWeatherMap API](https://openweathermap.org/api) for real-time forecasts.
    -   **Soil:** [ISRIC SoilGrids](https://www.isric.org/explore/soilgrids) for global soil metrics (pH, organic carbon, etc.).
-   **Deployment:** Docker, Kubernetes (for scalability), Nginx.

## Dataset

This project relies on a combination of static historical data and real-time API data.

### 1. Historical & Static Data
-   **Source:** Government of Odisha (e.g., [data.gov.in](https://data.gov.in/)), [FAOSTAT](http://www.fao.org/faostat/en/#data).
-   **Description:** This should be a primary `.csv` file (`data/processed/final_dataset.csv`) curated manually or via scripts.
-   **Ideal Columns:**
    -   `Year`
    -   `District` / `Block` (Region)
    -   `Crop_Type` (e.g., 'Rice', 'Wheat')
    -   `Soil_pH`
    -   `Soil_Nitrogen`
    -   `Soil_Phosphorus`
    -   `Soil_Potassium`
    -   `Total_Rainfall_mm` (during growing season)
    -   `Avg_Temp_C` (during growing season)
    -   `Fertilizer_Used_kg_ha`
    -   **`Yield_tons_ha` (Target Variable)**

### 2. Real-time API Data
-   **Weather:** Fetched from OpenWeatherMap based on user's GPS location. Provides temperature, humidity, and rainfall forecasts.
-   **Soil:** Fetched from ISRIC SoilGrids based on user's GPS location. Provides baseline soil health metrics if a local soil health card is not available.

## Models Used

We use a combination of models, starting with a simple baseline and moving to more
complex networks.

1.  **Baseline Model: Random Forest Regressor**
    -   **Why:** Excellent performance on tabular data, robust to outliers, and provides "feature importance" (i.e., we can see *why* a prediction was made, e.g., "low rainfall was the main factor").
    -   **Framework:** Scikit-learn (`RandomForestRegressor`).

2.  **Advanced Model: Multilayer Perceptron (MLP)**
    -   **Why:** A simple Neural Network that can capture complex, non-linear relationships between weather, soil, and yield that a Random Forest might miss.
    -   **Framework:** TensorFlow/Keras (`Sequential` model) or Scikit-learn (`MLPRegressor`).

3.  **Experimental Model: LSTM (Long Short-Term Memory)**
    -   **Why:** To treat daily weather data as a *sequence* rather than just an *average*. An LSTM can understand the *pattern* of weather (e.g., a long drought followed by a heavy storm) and its impact on yield.
    -   **Framework:** TensorFlow/Keras (`LSTM` layer).

## Project Structure

```
.
├── data/
│   ├── raw/                 # Raw downloaded CSVs, shapefiles
│   └── processed/           # Cleaned, merged final dataset
├── models/                  # Saved model files (.joblib or .h5)
│   ├── yield_prediction_rf.joblib
│   └── yield_prediction_nn.h5
├── notebooks/
│   ├── 01_Data_Exploration.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   └── 03_Model_Training.ipynb
├── src/
│   ├── app.py               # Main backend API (FastAPI/Flask)
│   ├── data_pipeline.py     # Scripts for ETL
│   ├── model_inference.py   # Class to load and run models
│   ├── recommendations.py   # Logic for fertilizer/irrigation
│   └── utils.py
├── frontend/                # React or React Native app
│   ├── src/
│   └── ...
├── .env.example             # Example environment variables
├── .gitignore
├── README.md                # You are here
└── requirements.txt         # Python dependencies
```

## Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/ai-crop-yield.git](https://github.com/your-username/ai-crop-yield.git)
    cd ai-crop-yield
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up environment variables:**
    -   Copy `.env.example` to a new file named `.env`.
    -   Add your API keys (OpenWeatherMap) and Database URI.
    ```bash
    cp .env.example .env
    # Nano/Vim/Code .env to add your keys
    ```

5.  **Run the backend server:**
    ```bash
    cd src
    uvicorn app:app --reload  # If using FastAPI
    # OR
    flask run               # If using Flask
    ```
    The server will be running at `http://127.0.0.1:8000`.

## Training the Models

You can find the full training process in `notebooks/03_Model_Training.ipynb`. Here is a simplified script (`src/train.py`) to demonstrate the process.

**To run training:**
```bash
python src/train.py
```

**Example `src/train.py`:**
```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.metrics import mean_squared_error, r2_score
import joblib
import os

print("Starting model training script...")

# --- 1. Load Data ---
DATA_PATH = os.path.join('data', 'processed', 'final_dataset.csv')
try:
    data = pd.read_csv(DATA_PATH)
except FileNotFoundError:
    print(f"Error: Dataset not found at {DATA_PATH}")
    print("Please run the data processing pipeline first.")
    exit()

print(f"Data loaded successfully with {len(data)} rows.")

# --- 2. Define Features and Target ---
target = 'Yield_tons_ha'
# Define categorical and numerical features
numerical_features = ['Soil_pH', 'Soil_Nitrogen', 'Total_Rainfall_mm', 'Avg_Temp_C']
categorical_features = ['District', 'Crop_Type']

X = data.drop(target, axis=1)
y = data[target]

# --- 3. Preprocessing Pipeline ---
# Create a transformer for numerical features
numerical_transformer = StandardScaler()

# Create a transformer for categorical features
categorical_transformer = OneHotEncoder(handle_unknown='ignore')

# Bundle transformers into a ColumnTransformer
preprocessor = ColumnTransformer(
    transformers=[
        ('num', numerical_transformer, numerical_features),
        ('cat', categorical_transformer, categorical_features)
    ])

# --- 4. Create Full Model Pipeline ---
# Chain the preprocessor and the model in a Pipeline
model = Pipeline(steps=[
    ('preprocessor', preprocessor),
    ('regressor', RandomForestRegressor(n_estimators=100, random_state=42))
])

# --- 5. Train-Test Split ---
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# --- 6. Train Model ---
print("Training Random Forest model...")
model.fit(X_train, y_train)
print("Model training complete.")

# --- 7. Evaluate Model ---
y_pred = model.predict(X_test)
rmse = mean_squared_error(y_test, y_pred, squared=False)
r2 = r2_score(y_test, y_pred)

print("\n--- Model Evaluation ---")
print(f"Root Mean Squared Error (RMSE): {rmse:.4f}")
print(f"R-squared (R2) Score:         {r2:.4f}")
print("--------------------------")

# --- 8. Save Model ---
MODEL_PATH = os.path.join('models', 'yield_prediction_pipeline.joblib')
joblib.dump(model, MODEL_PATH)
print(f"Model pipeline saved to {MODEL_PATH}")

```

## Contributing

Contributions are welcome! This project is vital for empowering farmers. Please see `CONTRIBUTING.md` for details on how to submit a pull request, report bugs, or suggest features.

1.  Fork the repository.
2.  Create a new feature branch (`git checkout -b feature/MyNewFeature`).
3.  Commit your changes (`git commit -m 'Add some feature'`).
4.  Push to the branch (`git push origin feature/MyNewFeature`).
5.  Open a Pull Request.

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
