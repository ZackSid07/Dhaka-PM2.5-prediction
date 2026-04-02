# Dhaka PM2.5 Prediction

This repository contains machine learning models and interactive Jupyter Notebooks for predicting PM2.5 air quality levels across Dhaka, Bangladesh. 

## Project Overview

Air pollution is a critical issue in Dhaka. This project utilizes historical sensory data to accurately generate city-wide spatial grids of PM2.5 concentrations. By utilizing machine learning algorithms, it allows us to visualize PM2.5 levels and better understand the air quality distribution across the city.

## Files in the Repository

- **`Dhaka_PM2_5_prediction_model.ipynb`**: The primary Jupyter Notebook for generating the PM2.5 prediction model. It processes historical air quality data, fits the model, and generates visualization maps for the city grid at different hours.
  <br> [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ZackSid07/Dhaka-PM2.5-prediction/blob/master/Dhaka_PM2_5_prediction_model.ipynb)
- **`ML_project.ipynb`**: Additional analysis and modeling experiments related to the air quality project.
- **`dhaka_authentic_historical_v3.csv`**: The authentic historical air quality dataset for Dhaka. This file contains the readings from active sensors across the region used to train and test our predictive models.

## How to Use

### Run via Google Colab (Recommended)
You can easily explore and run the main prediction model without setting up a local environment. Just click the **Open in Colab** badge above!

### Run Locally
1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/ZackSid07/Dhaka-PM2.5-prediction.git
   cd Dhaka-PM2.5-prediction
   ```
2. Make sure you have Python installed along with Jupyter and required data-science libraries (such as `pandas`, `numpy`, `matplotlib`, `scikit-learn`, etc.).
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open `Dhaka_PM2_5_prediction_model.ipynb` and execute the cells.

## Data Source

The primary dataset `dhaka_authentic_historical_v3.csv` contains historical records tracking PM2.5 factors from various stations. It forms the base features to calibrate the algorithm and generate an interpolated prediction map.
