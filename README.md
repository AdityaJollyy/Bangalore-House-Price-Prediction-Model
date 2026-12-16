# Bangalore House Price Prediction

A machine learning web app that estimates the price of a house in Bengaluru from its area, BHK, bathrooms, balconies and location. The model is a **stacking ensemble** (an XGBoost regressor and a Linear Regression model whose predictions are combined by a second Linear Regression) trained on about 13,000 real listings. A Flask server loads the trained model and serves a small HTML/CSS/JavaScript page where you pick the details and get a price in lakh rupees.

Dataset: [Bengaluru House Price Data on Kaggle](https://www.kaggle.com/amitabhajoy/bengaluru-house-price-data) (`Bengaluru_House_Data.csv`, 13,320 rows).

---

## Results

All numbers come from the outputs saved in `model/BHP.ipynb` (80/20 train/test split, `random_state=10`, features scaled with `StandardScaler`).

| Model | Test R² | Test RMSE (lakh ₹) |
| --- | --- | --- |
| Linear Regression | 0.874 | 32.17 |
| Lasso | 0.849 | 35.16 |
| Support Vector Regressor | 0.159 | 82.95 |
| Random Forest | 0.871 | 32.51 |
| XGBoost (default settings) | 0.901 | 28.46 |
| XGBoost (tuned with GridSearchCV) | 0.912 | 26.84 |
| **Stacking: tuned XGBoost + Linear Regression (final model)** | **0.914** | **26.52** |

For the final stacking model:

- Training R² **0.915** vs. testing R² **0.914**, so it is not overfitting.
- Mean 10-fold cross-validation R² **0.855**, the highest of the tuned models (tuned XGBoost alone scored 0.841, and had a training R² of 0.937, a bigger gap to its test score).

The stacking model was picked over the tuned XGBoost because it generalises better, not because it fits the training data better.

## How it works

```mermaid
flowchart LR
    A[Bengaluru_House_Data.csv<br/>13,320 rows] --> B[Cleaning and feature engineering<br/>model/BHP.ipynb]
    B --> C[Outlier removal<br/>7,282 rows left]
    C --> D[One-hot encode location<br/>245 features]
    D --> E[Compare 5 models + GridSearchCV]
    E --> F[Stacking model]
    F --> G[artifacts/<br/>model .pickle, columns.json, cleaned_data.csv]
    G --> H[Flask server<br/>server.py + util.py]
    H <-->|GET /get_location_names<br/>POST /predict_home_price| I[Web page<br/>client/app.html]
```

### 1. Data cleaning (notebook)

- Dropped `area_type`, `society` and `availability`.
- Filled missing values: `bath` and `balcony` with their median, `location` with `Whitefield`, `size` with `2 BHK`.
- Created `bhk` from the `size` text (for example `"3 BHK"` or `"4 Bedroom"` → `3`, `4`).
- Converted `total_sqft`: ranges like `"2100 - 2850"` become their average; values in other units (like `"34.46Sq. Meter"`) become empty.

### 2. Reducing locations

There were 1,294 unique locations after trimming spaces. Every location with 10 or fewer listings was renamed to `other`, which cut this down to 242 categories and kept the one-hot encoding small.

### 3. Removing outliers

| Rule | Rows left |
| --- | --- |
| Start | 13,320 |
| Remove homes with less than 300 sq ft per bedroom | 12,576 |
| Per location, keep only prices per sq ft within one standard deviation of that location's mean | 10,301 |
| Per location, remove *n*-BHK homes that cost less per sq ft than the average (*n*−1)-BHK home there (only where there are more than 5 such (*n*−1)-BHK homes) | 7,361 |
| Keep only homes with fewer than BHK + 2 bathrooms | 7,282 |

A temporary `price_per_sqft` column (price × 100,000 / sq ft) was used for these checks and then dropped.

### 4. Model training

- Features: `total_sqft`, `bath`, `balcony`, `bhk` plus one column per location (the `other` column is dropped to avoid the dummy variable trap). Total: 245 features. Target: `price` in lakh rupees.
- Tried Linear Regression, Lasso, SVR, Random Forest and XGBoost, then tuned XGBoost with two `GridSearchCV` runs (729 and 243 parameter combinations, 5-fold CV).
- Best XGBoost settings: `n_estimators=300`, `max_depth=5`, `learning_rate=0.2`, `subsample=1.0`, `colsample_bytree=0.9`.
- Final model: `StackingRegressor` with that XGBoost and a Linear Regression as base models and a Linear Regression on top. It is saved to `server/artifacts/banglore_home_prices_model.pickle`, and the column order to `server/artifacts/columns.json`.

### 5. Serving predictions

- `util.py` loads the pickled model and `columns.json`, and rebuilds the same `StandardScaler` by fitting it on `cleaned_data.csv` with the same train/test split used in the notebook.
- For a request, it builds one row with `total_sqft`, `bath`, `balcony`, `bhk`, sets the chosen location's column to 1 (all zeros means `other`), scales it and returns the prediction rounded to 2 decimals.
- `server.py` serves the web page and two JSON endpoints.

## Screenshots

**1. Enter the area and pick BHK, bathrooms and balconies**

![Enter area, BHK, bathroom and balcony](client/step1.png)

**2. Choose a location (241 locations are loaded from the server)**

![Select location](client/step2.png)

**3. Click Estimate Price to see the result in lakh rupees**

![Estimated price](client/step3.png)

## Tech stack

| Part | Tools |
| --- | --- |
| Data and model | Python, pandas, NumPy, scikit-learn, XGBoost, Matplotlib, Jupyter |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript, jQuery |

## Project structure

```text
Bangalore-House-Price-Prediction-Model/
├── Bengaluru_House_Data.csv        # Raw dataset (13,320 rows)
├── model/
│   └── BHP.ipynb                   # Cleaning, outlier removal, model comparison, tuning, export
├── server/
│   ├── server.py                   # Flask app: serves the page and the API
│   ├── util.py                     # Loads artifacts, rebuilds the scaler, makes predictions
│   └── artifacts/
│       ├── banglore_home_prices_model.pickle  # Trained stacking model
│       ├── columns.json                       # Feature column order (4 numbers + 241 locations)
│       └── cleaned_data.csv                   # Cleaned training data (used to rebuild the scaler)
├── client/
│   ├── app.html                    # Input form
│   ├── app.css                     # Styles
│   ├── app.js                      # Loads locations, calls the prediction API
│   └── step1.png, step2.png, step3.png
└── requirements.txt
```

## API

| Method | Route | Input | Output |
| --- | --- | --- | --- |
| GET | `/` | – | The web page (`client/app.html`) |
| GET | `/get_location_names` | – | `{ "locations": ["1st Block Jayanagar", ...] }` |
| POST | `/predict_home_price` | Form fields `total_sqft`, `location`, `bhk`, `bath`, `balcony` | `{ "estimated_price": 76.72 }` (lakh ₹) |

Example request:

```bash
curl -X POST http://127.0.0.1:5000/predict_home_price \
  -d total_sqft=1000 -d location="1st Phase JP Nagar" -d bhk=2 -d bath=2 -d balcony=2
```

In the notebook, the final model predicts these prices for a 1,000 sq ft, 2 BHK home with 2 bathrooms and 2 balconies:

| Location | Predicted price |
| --- | --- |
| 1st Phase JP Nagar | 76.72 lakh ₹ |
| Indira Nagar | 140.23 lakh ₹ |
| Any other location (`other`) | 66.96 lakh ₹ |

## Getting started

### 1. Clone and create a virtual environment

```bash
git clone https://github.com/AdityaJollyy/Bangalore-House-Price-Prediction-Model.git
cd Bangalore-House-Price-Prediction-Model

python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 2. Point `util.py` at the cleaned data

`server/util.py` currently reads `cleaned_data.csv` from a fixed path on the author's Windows machine:

```python
path = r"C:\Users\HP\Desktop\look\HPM1\cleaned_data.csv"
```

Change that line to the copy inside this repo before starting the server:

```python
path = "server/artifacts/cleaned_data.csv"
```

### 3. Start the server

Run it from the repo root, because `util.py` loads `./server/artifacts/...` with relative paths:

```bash
python server/server.py
```

Then open `http://127.0.0.1:5000`.

> The model is stored as a pickle, so it needs scikit-learn and XGBoost versions close to the ones it was trained with. If loading fails, re-run `model/BHP.ipynb` to train and export a fresh model with your installed versions (the notebook reads the dataset from a local path in its first cell, so update that too).

### Re-training the model

Open `model/BHP.ipynb` in Jupyter (or VS Code), set `file_path` in the first code cell to `Bengaluru_House_Data.csv`, and run all cells. It writes `cleaned_data.csv`, `banglore_home_prices_model.pickle` and `columns.json`; copy them into `server/artifacts/`.

## Limitations

- Prices come from listing data, so they reflect asking prices in the dataset, not today's market.
- Locations with 10 or fewer listings are all treated as one `other` group, and the dropdown only lists the 241 named locations.
- The page's balcony buttons go from 1 to 5, while the training data only has 0 to 3 balconies.
