# 🛡️ Phishing Website Detection

A machine learning-based system for detecting phishing websites using real-time feature extraction and ensemble models.

## 📋 Overview

This project implements an end-to-end phishing website detection system that analyzes URLs and website characteristics to identify potentially malicious sites. The system uses two machine learning models (XGBoost and ANN/MLP) trained on various URL, domain, and HTML-based features.

## ✨ Features

- **Real-time Feature Extraction**: Extracts 30+ features from URLs including:
  - URL-based features (IP address, length, shortening services, special characters)
  - Domain-based features (DNS records, SSL certificates, domain age)
  - HTML-based features (iframes, forms, request URLs)
  
- **Dual Model Support**:
  - **XGBoost**: Gradient boosting classifier optimized for phishing detection
  - **ANN (MLP)**: Multi-layer perceptron neural network

- **FastAPI Web Interface**: User-friendly web UI for manual feature input and prediction

- **MLflow Integration**: Experiment tracking and model management

- **Configurable Pipeline**: YAML-based configuration for easy customization

## 🏗️ Project Structure

```
Prj-6.1-Phising-website-detection/
│
├── api/                          # FastAPI application
│   ├── main.py                   # API endpoints and routes
│   └── templates/
│       └── index.html            # Web UI template
│
├── src/                          # Core training pipeline
│   ├── config_loader.py          # Load configuration from YAML
│   ├── data_loader.py            # Data loading utilities
│   ├── preprocessor.py           # Data preprocessing
│   ├── train_xgboost.py          # XGBoost model training
│   ├── train_ann.py              # ANN/MLP model training
│   ├── pipeline.py               # Main training pipeline orchestration
│   └── utils.py                  # Utility functions
│
├── inference/                    # Prediction module
│   └── predictor.py              # Model inference logic
│
├── notebook/                     # Jupyter notebooks
│   ├── EDA.ipynb                 # Exploratory Data Analysis
│   └── phising.csv               # Training dataset
│
├── artifacts/                    # Saved models and scalers
│   ├── scaler.pkl                # Trained StandardScaler
│   ├── xgb_model.pkl             # Trained XGBoost model
│   └── ann_mlp_model.pkl         # Trained ANN model
│
├── data/                         # Dataset directory
│
├── feature_extraction.py         # Real-time feature extraction
├── config.yaml                   # Configuration file
├── requirements.txt              # Python dependencies
├── pyproject.toml                # Project metadata (uv)
└── README.md                     # This file
```

## 🚀 Getting Started

### Prerequisites

- Python 3.12 or higher
- pip or uv package manager

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd Prj-6.1-Phising-website-detection
   ```

2. **Install dependencies**:
   
   Using pip:
   ```bash
   pip install -r requirements.txt
   ```
   
   Or using uv:
   ```bash
   uv sync
   ```

### Training Models

1. **Configure the pipeline**:
   Edit `config.yaml` to set your data paths and model hyperparameters.

2. **Run the training pipeline**:
   ```bash
   python run_pipeline.py
   ```
   
   This will:
   - Load and preprocess the dataset
   - Train both XGBoost and ANN models
   - Save models to the `artifacts/` directory
   - Log experiments to MLflow

### Running the Web Application

1. **Start the FastAPI server**:
   ```bash
   uvicorn api.main:app --reload
   ```

2. **Access the web interface**:
   Open your browser and navigate to `http://localhost:8000`

3. **Make predictions**:
   - Use the web form to input feature values (Yes/No/Unknown)
   - Select the model type (XGBoost or ANN)
   - Click "Predict" to get the classification result

## 🔧 Configuration

The `config.yaml` file contains all configurable parameters:

### Data Configuration
```yaml
data:
  file_path: "path/to/phising.csv"
  target_column: "Result"
  test_size: 0.2
  random_state: 42
```

### XGBoost Parameters
```yaml
xgboost:
  n_estimators: 400
  max_depth: 7
  learning_rate: 0.04
  subsample: 0.9
  colsample_bytree: 0.9
  # ... more parameters
```

### ANN/MLP Parameters
```yaml
mlp:
  hidden_layers: [128, 64, 32]
  activation: "relu"
  solver: "adam"
  learning_rate_init: 0.001
  # ... more parameters
```

## 📊 Features Extracted

The system extracts the following 30 features:

| Feature Name | Description | Values |
|-------------|-------------|--------|
| having_IP_Address | URL contains IP address | 1 (yes) / 0 (no) |
| URL_Length | URL length >= 75 characters | 1 / 0 |
| Shortining_Service | Uses URL shortening service | 1 / 0 |
| having_At_Symbol | Contains @ symbol | 1 / 0 |
| double_slash_redirecting | Contains // after position 7 | 1 / 0 |
| Prefix_Suffix | Domain contains - character | 1 / 0 |
| having_Sub_Domain | Multiple subdomains | 1 / 0 |
| SSLfinal_State | Valid SSL certificate | 1 / 0 |
| Domain_registeration_length | Domain registration >= 1 year | 1 / 0 |
| age_of_domain | Domain age >= 180 days | 1 / 0 |
| DNSRecord | Valid DNS record exists | 1 / 0 |
| Request_URL | External resources loaded | 1 / 0 |
| Submitting_to_email | Form submits to email | 1 / 0 |
| Abnormal_URL | Domain not in HTML | 1 / 0 |
| Iframe | Contains iframe elements | 1 / 0 |
| web_traffic | Web traffic ranking | -1 (unknown) |
| Page_Rank | Google PageRank | -1 (unknown) |
| Google_Index | Indexed by Google | -1 (unknown) |
| Links_pointing_to_page | Backlinks count | -1 (unknown) |
| Statistical_report | Threat reports | -1 (unknown) |

*Note: Some features are marked as -1 (unknown) as they cannot be reliably extracted in real-time.*

## 🔬 API Endpoints

### Web Interface
- `GET /` - Home page with prediction form
- `POST /predict` - Submit form for prediction

### JSON API
- `POST /predict_json` - Programmatic prediction endpoint

**Example Request**:
```json
{
  "model_type": "xgboost",
  "features": {
    "having_IP_Address": "no",
    "URL_Length": "no",
    "Shortining_Service": "no",
    "having_At_Symbol": "no",
    ...
  }
}
```

**Example Response**:
```json
{
  "prediction": "Legitimate",
  "confidence": 0.95,
  "model": "xgboost"
}
```

## 📈 Model Performance

Both models are trained with the following pipeline:
1. Data loading and validation
2. StandardScaler normalization
3. Train/test split (80/20)
4. Model training with configured hyperparameters
5. Evaluation on test set
6. Model serialization to `artifacts/`

MLflow tracks:
- Model parameters
- Training metrics (accuracy, precision, recall, F1-score)
- Model artifacts

## 🛠️ Development

### Running MLflow UI
```bash
mlflow ui
```
Access at `http://localhost:5000` to view experiment tracking.

### Project Dependencies

Key libraries used:
- **FastAPI**: Web framework for API
- **XGBoost**: Gradient boosting model
- **scikit-learn**: ANN/MLP and preprocessing
- **MLflow**: Experiment tracking
- **BeautifulSoup4**: HTML parsing
- **dnspython**: DNS lookups
- **python-whois**: WHOIS queries
- **requests**: HTTP requests

## 📝 Notes

- The feature extraction module (`feature_extraction.py`) can extract features from live URLs
- The web interface currently supports manual feature input
- Future enhancements could include automatic URL-to-prediction pipeline
- Models are saved as pickle files in the `artifacts/` directory