# Paris Housing Price Prediction

## Opis projekta

Projekat se bavi analizom i predviđanjem cena nekretnina u Parizu primenom regresionih algoritama mašinskog učenja.

# Skup podataka

Korišćen je skup podataka [Paris Housing](https://www.kaggle.com/datasets/mssmartypants/paris-housing-price-prediction) sa platforme Kaggle.

Skup sadrži:
- 10.000 primera
- 16 ulaznih atributa
- 1 ciljnu promenljivu ("price")

# Korišćeni modeli

- Baseline (Dummy Regressor)
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- Stacking Regressor

# Metodologija

- Eksplorativna analiza podataka (EDA)
- Podela na trening i test skup
- Petostruka unakrsna validacija
- Optimizacija hiperparametara pomoću Grid Search metode
- Selekcija karakteristika
- Analiza grešaka modela
- Statistička i praktična značajnost rezultata

# Rezultati

Završna evaluacija na test skupu:

| Model |		  | MAE |		 | RMSE |	   | R² |
|Linear Regression |	| 1510.03 | 		| 1922.42 |	| 1.000000 |
|Stacking Regressor| 	| 1510.48 |		| 1923.78 | 	| 1.000000 |

Linear Regression izabran je kao konačni model zbog malo boljih rezultata i jednostavnije strukture.

Bootstrap analizom nije utvrđena statistički značajna razlika između dva konačna modela.

# Struktura projekta


Paris-Housing-Price-Prediction/
├── data/
│   └── archive.zip
│   └── ParisHousing.csv
├── Notebook/
│   └── Paris_Housing_Price_Prediction_Final.ipynb
├── README.md
└── requirements.txt


# Pokretanje projekta

1. Preuzeti repozitorijum.
2. Instalirati potrebne biblioteke:


pip install -r requirements.txt


3. Pokrenuti Jupyter Notebook:


python -m notebook


4. Otvoriti notebook i pokrenuti sve ćelije redom.

# Tehnologije

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

# Ograničenja

Korišćeni skup podataka je sintetički, pa se dobijeni rezultati ne mogu direktno generalizovati na stvarno tržište nekretnina u Parizu.