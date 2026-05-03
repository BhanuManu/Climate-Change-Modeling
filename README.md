# Climate Change Modeling Machine Learning Project

## Overview
This project involves a machine learning model designed to predict climate change indicators such as temperature changes, sea level rise, and the impact of greenhouse gases. By utilizing historical climate data and various machine learning techniques, the project analyzes trends to make future projections. 

A Flask-based web application is provided to serve the predictions, visualizing the forecasted data.

## Key Features

- **Daily Temperature (USA):** Analyzes short-term and long-term temperature trends using daily data, rolling averages, and year-over-year comparisons to identify anomalies.
- **Yearly Greenhouse Gas (GHG) Concentration (USA):** Studies the impact of GHG emissions (CO2, methane) on temperature and sea level rise using lagged variables.
- **Global Monthly Sea Level Data:** Predicts sea level rise and evaluates its relationship to temperature and GHG emissions, factoring in seasonal effects like thermal expansion.
- **Time Features:** Captures seasonal and long-term climate patterns using day, month, and year features.
- **Interaction Features:** Explores combined effects of multiple climate factors by using interaction terms between temperature and GHG levels.
- **Rolling and Lagged Averages:** Smoothes short-term volatility and tracks delayed effects in climate data.
- **Anomaly Detection:** Detects unusual temperature variations and sea level changes based on historical deviations.

## Directory Structure

```text
Climate-Change-Modeling/
│
├── data/                  # Contains all datasets (.csv, .xlsx)
│   ├── Co2Data.csv
│   ├── Data.csv
│   ├── sea_level_NASA.csv
│   └── ...
│
├── models/                # Contains trained models and scalers (.pkl, .keras)
│   ├── allmodel.pkl
│   ├── co2model.pkl
│   ├── my_model01.keras
│   └── ...
│
├── notebooks/             # Contains Jupyter Notebooks used for exploration and training
│   ├── climate.ipynb
│   └── Climate2.ipynb
│
├── app.py                 # Main Flask application file
├── requirements.txt       # Project Python dependencies
└── plan.txt               # Original project description and plans
```

## Setup and Installation

1. **Clone the repository** (if applicable) or navigate to the project folder:
   ```bash
   cd Climate-Change-Modeling
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

To start the web application and view the climate predictions:

```bash
python app.py
```

The application will run by default on port `4000` (or the port defined in your environment variables). 
Open your web browser and navigate to:
`http://localhost:4000/`

## External APIs Used
- **Visual Crossing Weather API:** Used for fetching up-to-date temperature, humidity, solar energy, and other weather metrics.
