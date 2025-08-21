# Bulldozer Price Prediction  

## 📌 Project Overview  
This project predicts the **future sale price of bulldozers** using historical auction data. It is based on the Kaggle competition **Blue Book for Bulldozers**. The notebook walks through the full end-to-end machine learning workflow, including:  

- Problem definition  
- Data collection and preprocessing  
- Exploratory data analysis (EDA)  
- Feature engineering  
- Model building and training  
- Evaluation using **Root Mean Squared Log Error (RMSLE)**  

---

## 📊 Dataset  
The dataset comes from the [Blue Book for Bulldozers Kaggle competition](https://www.kaggle.com/c/bluebook-for-bulldozers).  

- **Train.csv**: Historical data including sale prices  
- **Valid.csv / Test.csv**: Validation and test sets  
- **Evaluation metric**: RMSLE (Root Mean Squared Log Error)  

---

## ⚙️ Installation & Requirements  
Make sure you have the following dependencies installed:  

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```
## 🚀 Usage

Clone this repository or download the notebook.

Open the Jupyter Notebook:

jupyter notebook bulldozerPricePrediction.ipynb


Run the cells step by step to:

Load and preprocess the data

Explore data with visualizations

Train ML models (Random Forest Regressor, etc.)

Evaluate performance with RMSLE

## 🧠 Machine Learning Workflow

Problem Definition: Predict bulldozer sale price given past auction data.

Data Preprocessing: Handle missing values, parse dates, and encode categorical variables.

Feature Engineering: Extract time-based features (year, month, day), normalize numerical features.

Modeling:

Baseline model

Improved model with hyperparameter tuning

Evaluation: Use RMSLE to compare predicted vs actual prices.

## 📈 Results

Achieved competitive RMSLE on validation set.

Feature importance analysis shows which factors drive price predictions (e.g., sale year, product size, machine hours).

## 📂 Project Structure
```
.
├── bulldozerPricePrediction.ipynb   # Main notebook
├── data/                            # Dataset (downloaded)
└── README.md                        # Project documentation
```
## 🔮 Future Improvements

Experiment with Gradient Boosted Trees (XGBoost, LightGBM, CatBoost).

Deploy the trained model as a web app (Streamlit/FastAPI).

Automate preprocessing pipeline with scikit-learn’s Pipeline.

## 📜 Acknowledgements

Kaggle: Blue Book for Bulldozers

Inspired by Daniel Bourke’s ML tutorials
