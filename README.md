# EV Charging Station Availability Tracking

A comprehensive machine learning project for analyzing and forecasting EV charging station availability using time-series data, featuring professional EDA, modeling, and forecasting workflows.

## 📊 Dataset

**Source:** [EV Charging Station Availability Tracking](https://www.kaggle.com/datasets/likithagedipudi/ev-charging-station-availability-tracking/data)  
**Dataset Owner:** [Likitha Gedipudi](https://www.kaggle.com/likithagedipudi)  
**License:** Please refer to the original dataset page for licensing information

The dataset contains 1.3M+ time-series records tracking EV charging station availability across 150 stations from 8 major charging networks in 15 US metropolitan areas over 6 months (July - December 2025).

### Dataset Credits

This project uses the dataset created by **Likitha Gedipudi**. We acknowledge and appreciate their contribution to the data science community.

- **Dataset Page:** https://www.kaggle.com/datasets/likithagedipudi/ev-charging-station-availability-tracking/data
- **Creator:** [@likithagedipudi](https://www.kaggle.com/likithagedipudi)

## 📁 Project Structure

```
.
├── Dataset/
│   └── ev_charging_station_data.csv       # Main dataset
├── Notebook/
│   ├── EV_Charging_Station_EDA.ipynb      # Exploratory Data Analysis
│   ├── EV_Charging_Station_Modeling.ipynb # Baseline & ML Models
│   └── EV_Charging_Station_Forecasting.ipynb  # Time-Series Forecasting
├── AboutDataset.rtf                        # Dataset documentation
└── README.md                               # This file
```

## 🎯 Notebooks Overview

### 1. EDA Notebook
- Comprehensive exploratory data analysis
- Statistical summaries and data quality checks
- Time-series patterns and geographic visualizations
- Interactive plots using Plotly (when available)
- Support for both local and Kaggle environments

### 2. Modeling Notebook
- Time-aware train/validation/test splits
- Feature engineering with leakage prevention
- Baseline models (Ridge, Logistic Regression)
- Advanced models (Random Forest)
- Classification and regression tasks
- Feature importance analysis

### 3. Forecasting Notebook
- Station-level time-series forecasting
- Lag and rolling window features
- Backtesting and evaluation metrics
- Actual vs forecast visualizations

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn plotly missingno
```

### Usage

Each notebook automatically detects the data path:
- **Local:** `../Dataset/ev_charging_station_data.csv`
- **Kaggle:** `/kaggle/input/ev-charging-station-availability-tracking/ev_charging_station_data.csv`

Simply run the cells sequentially. For memory-constrained environments, adjust `READ_NROWS` in the data loading cells.

## 📈 Key Features

- **Professional EDA** with industry-standard visualizations
- **Leakage-safe feature engineering** with proper time-based splits
- **Multiple modeling approaches** (regression, classification, forecasting)
- **Production-ready code** with error handling and documentation
- **Kaggle-compatible** path detection for seamless workflow

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📝 License

This project is provided as-is for educational and research purposes. Dataset usage should comply with the original dataset license terms.

## 🙏 Acknowledgments

Special thanks to **Likitha Gedipudi** for creating and sharing this comprehensive EV charging station dataset on Kaggle.
