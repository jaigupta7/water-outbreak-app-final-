# 🛡 Swasthya Alert: Water-Borne Disease Outbreak Prediction

A Streamlit web app that predicts whether a region is at **high or low risk of a water-borne disease (typhoid) outbreak**, using a trained **Random Forest** classifier on water-quality, health and socio-economic indicators.

## What it does
- Web form with 22 inputs grouped in three columns
- Sends them to the trained model (`typhoid_rf_model.pkl`)
- Shows **HIGH RISK: outbreak likely** (class 1) or **LOW RISK** (class 0)

## Input features (22)
- **Water quality:** contaminant level (ppm), pH, turbidity (NTU), dissolved oxygen (mg/L), nitrate, lead concentration, bacteria count
- **Water access & treatment:** clean water access %, treatment method (boiling / chlorination / filtration / unknown, one-hot encoded)
- **Health:** diarrhea cases, cholera cases, infant mortality
- **Socio-economic & environment:** year, GDP per capita, healthcare access index, urbanization %, sanitation coverage %, rainfall (mm), temperature (°C), population density

## Model
Read from the saved model file:
- scikit-learn `RandomForestClassifier`
- 300 trees, Gini criterion, no max depth
- Trained on the same 22 features, in the order used by `app.py`

## Dataset
- Tabular dataset of water-quality and water-borne disease records (region and year level)
- _TODO (Jai): add dataset name / source link_

## Results
- _TODO (Jai): add test accuracy / precision / recall / F1 from the training notebook_

## How to run
```bash
git clone https://github.com/jaigupta7/water-outbreak-app-final-.git
cd water-outbreak-app-final-
pip install -r requirements.txt
streamlit run app.py
```
Opens at http://localhost:8501

## Tech stack
Python · scikit-learn (Random Forest) · pandas · NumPy · joblib · Streamlit

## Files
- `app.py`: Streamlit UI and prediction logic
- `typhoid_rf_model.pkl`: trained Random Forest model
- `requirements.txt`: Python dependencies

## Related
- LSTM version of this project: [water-outbreak-app](https://github.com/jaigupta7/water-outbreak-app)

> Academic project for early-warning research. Not a public-health decision tool.
