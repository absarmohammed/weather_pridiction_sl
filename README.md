# Weather Prediction - Sri Lanka

A machine learning project to predict weather conditions across Sri Lankan cities using historical meteorological data and advanced classification techniques.

## 📋 Project Overview

This project analyzes and predicts weather patterns for 30 cities across Sri Lanka using a comprehensive dataset spanning from January 2010 to January 2023. The model leverages multiple machine learning algorithms to classify weather conditions based on various meteorological parameters.

### Key Features
- **Historical Data**: 13+ years of weather observations (2010-2023)
- **Geographic Coverage**: 30 cities across Sri Lanka
- **Weather Parameters**: Temperature, precipitation, wind speed, solar radiation, and more
- **Multiple Models**: Random Forest, Gradient Boosting, and Logistic Regression
- **Comprehensive Analysis**: EDA, feature engineering, and model evaluation

## 🗂️ Project Structure

```
weather_prediction_sl/
├── data/
│   └── SriLanka_Weather_Dataset.csv          # Raw weather dataset (147,482 records)
├── Notebook/
│   └── weather_prediction.ipynb              # Main analysis and modeling notebook
├── Artifacts/
│   ├── figures/                              # Generated visualizations
│   └── model/                                # Trained model files
├── README.md                                 # Project documentation
└── .git/                                     # Version control
```

## 📊 Dataset Description

### Source
- **File**: `SriLanka_Weather_Dataset.csv`
- **Records**: 147,482 daily weather observations
- **Time Period**: January 1, 2010 - January 1, 2023
- **Geographic Scope**: 30 cities across Sri Lanka

### Key Features
| Feature | Description |
|---------|-------------|
| `time` | Date of observation |
| `weathercode` | Classification code for weather conditions |
| `temperature_2m_max` | Maximum daily temperature (°C) |
| `temperature_2m_min` | Minimum daily temperature (°C) |
| `temperature_2m_mean` | Mean daily temperature (°C) |
| `apparent_temperature_*` | "Feels like" temperature variants |
| `precipitation_sum` | Total daily precipitation (mm) |
| `rain_sum` | Total rain (mm) |
| `snowfall_sum` | Total snowfall (mm) |
| `windspeed_10m_max` | Maximum wind speed at 10m (km/h) |
| `windgusts_10m_max` | Maximum wind gusts (km/h) |
| `shortwave_radiation_sum` | Solar radiation (MJ/m²) |
| `et0_fao_evapotranspiration` | Evapotranspiration rate |
| `city` | City name in Sri Lanka |
| `latitude`, `longitude`, `elevation` | Geographic coordinates |

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- Required packages (see `Requirements` section)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd weather_prediction_sl
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn joblib
   ```

3. **Run the notebook**
   - Open `Notebook/weather_prediction.ipynb` in Jupyter Notebook
   - Execute cells sequentially to reproduce the analysis

## 📈 Project Workflow

### 1. **Exploratory Data Analysis (EDA)**
   - Dataset shape and structure analysis
   - Statistical summary and distributions
   - Missing values detection and handling
   - Correlation analysis
   - Geographic and temporal patterns

### 2. **Data Preprocessing**
   - Handling missing values
   - Outlier detection and treatment
   - Feature encoding and normalization
   - Time-based feature extraction

### 3. **Feature Engineering**
   - Feature selection using statistical methods
   - Dimensionality reduction (PCA)
   - Creating derived features
   - Scaling and normalization

### 4. **Model Development**
   - **Random Forest Classifier**: Ensemble method with strong baseline performance
   - **Gradient Boosting Classifier**: Sequential ensemble approach
   - **Logistic Regression**: Baseline linear model
   - Hyperparameter tuning with GridSearchCV
   - Cross-validation for robust evaluation

### 5. **Model Evaluation**
   - Accuracy, Precision, Recall, F1-Score
   - Confusion Matrix Analysis
   - Classification Reports
   - Comparative model performance

### 6. **Results & Visualization**
   - Feature importance plots
   - Confusion matrices
   - ROC curves and performance metrics
   - Prediction distributions

## 📊 Results

The trained models are evaluated on their ability to predict weather conditions (weathercode classification). Key metrics include:

- **Accuracy**: Overall prediction correctness
- **Precision & Recall**: Class-specific performance
- **F1-Score**: Harmonic mean of precision and recall
- **Cross-Validation**: Model robustness assessment

Models are saved in `Artifacts/model/` for future predictions and deployment.

## 🔧 Configuration

**Key Paths** (configured in the notebook):
- `DATA_PATH`: Points to the CSV dataset
- `FIGURES_PATH`: Directory for saving visualizations
- `MODEL_PATH`: Directory for saving trained models

**Settings**:
- Train-Test Split: 80-20
- Random State: Set for reproducibility
- Feature Scaling: StandardScaler normalization

## 📁 Outputs

### Generated Artifacts

**Visualizations** (`Artifacts/figures/`):
- Missing values analysis
- Distribution plots
- Correlation heatmaps
- Model performance comparisons
- Feature importance visualizations

**Models** (`Artifacts/model/`):
- Trained model files (.pkl or .joblib format)
- Model metadata and performance metrics

## 🔍 Key Insights

- Weather patterns show strong seasonal variations in Sri Lanka
- Temperature and precipitation are key predictive features
- Gradient Boosting models typically outperform baseline approaches
- Geographic factors (latitude, elevation) influence weather patterns
- Historical data quality improves prediction accuracy

## 💡 Usage Examples

### Making Predictions
```python
# Load trained model
import joblib
model = joblib.load('../Artifacts/model/best_model.pkl')

# Prepare features and predict
predictions = model.predict(X_test)
```

### Analyzing Results
```python
# Generate classification report
from sklearn.metrics import classification_report
print(classification_report(y_test, predictions))
```

## 📝 Notes

- All temperatures are in Celsius
- Wind speeds are in km/h
- Precipitation measurements are in millimeters
- Solar radiation is in MJ/m²
- The dataset may contain some null values handled during preprocessing

## 🛠️ Future Enhancements

- [ ] Time series forecasting models (LSTM, ARIMA)
- [ ] Multi-step ahead predictions
- [ ] Real-time prediction API deployment
- [ ] Geographic heatmaps and visualizations
- [ ] Ensemble model optimization
- [ ] Integration with weather APIs

## 📄 License

This project is provided as-is for educational and research purposes.

## 👤 Author

Weather Prediction Project - Sri Lanka

## 📧 Contact & Support

For questions or issues, please refer to the project documentation or create an issue in the repository.

---

**Last Updated**: November 2025  
**Dataset Version**: 2010-2023  
**Status**: Active Development
