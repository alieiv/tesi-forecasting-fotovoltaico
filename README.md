Dati
Dataset di produzione (DataSet.csv)

Dati orari di produzione, dal 01/01/2020 al 30/06/2023 (circa 59.800 righe), con queste colonne:

Date and Hour, Date, StartHour, EndHour, Source (Solar / Wind), Production, dayOfYear, dayName, monthName

Il target è la colonna Production.

Dati meteo (scaricati automaticamente)

Il notebook scarica i dati giornalieri da Open-Meteo (archivio ERA5) per 8 città francesi (Parigi, Lione, Marsiglia, Bordeaux, Lille, Tolosa, Strasburgo, Nizza) e ne fa la media come proxy nazionale. Variabili usate:

temperatura media a 2 m
velocità media del vento a 10 m e raffiche massime
radiazione a onde corte cumulata
copertura nuvolosa media
durata dell'insolazione
derivata wind_speed³ (la potenza eolica cresce circa con il cubo della velocità)

È necessaria una connessione a internet per questa fase.

Pipeline
Esplorazione: struttura del dataset, valori mancanti, duplicati.
Normalizzazione temporale: parsing in UTC, indice temporale ordinato, somma dei duplicati orari.
Aggregazione giornaliera: somma giornaliera della produzione.
Gestione dei buchi: interpolazione lineare nel tempo (max 7 giorni), ffill/bfill limitati ai bordi, riempimento stagionale a t−7 e mediana mobile a 7 giorni calcolata solo sul passato.
Feature engineering (tutte calcolate solo con informazioni passate, per evitare data leakage):
Lag: 1, 2, 3, 7, 14, 28, 365 giorni
Rolling: media e mediana a 7 giorni, media e deviazione standard a 30 giorni
Calendario: giorno della settimana, weekend, mese, giorno dell'anno
Codifica ciclica: seno/coseno del giorno dell'anno
Meteo esogeno, con lag/rolling e interazioni meteo
Baseline: Naïve (t−1), stagionale a 7 giorni, stagionale a 365 giorni.
Modello: XGBoost con early stopping.
Validazione: split temporale (ultimi 60 giorni), rolling backtest a 5 fold da 60 giorni e predizioni out-of-fold (OOF).
Tuning: micro-tuning e mini-grid su più fold con early stopping.
Post-processing: correzione del bias (globale e mensile) e intervalli di previsione conformali calcolati dai residui OOF.
Salvataggio del modello e dei metadati, e forecast per periodi futuri (nel notebook: 1–31 ottobre e anno 2026).
Metriche

Il confronto avviene con MAE, RMSE e sMAPE, più una skill score rispetto al Naïve (1 − errore_modello / errore_naive; valori > 0 indicano un miglioramento).

Risultati riportati nel notebook (valori in unità del target giornaliero):

Holdout di 90 giorni (2023-04-02 → 2023-06-30), modello con tuning

Modello	MAE	RMSE	sMAPE
XGBoost + meteo (tuned)	32.629	40.593	11,15 %
Naïve t−1	37.524	47.286	12,60 %
Skill vs Naïve	+0,130	+0,142	+0,115

Predizioni OOF (rolling 5 × 60 giorni): MAE 34.885, RMSE 48.648, sMAPE 11,60 %, con skill di circa +24–26 % rispetto al Naïve.

Rolling backtest a 5 fold: RMSE medio ≈ 50.600 con deviazione standard ≈ 10.000 tra i fold. Gli errori sono più bassi in estate e più alti tra inverno e inizio primavera, quando il meteo è più variabile.

Iperparametri scelti dalla mini-grid

python
{
    "objective": "reg:squarederror",
    "eta": 0.03,
    "max_depth": 5,
    "min_child_weight": 5,
    "subsample": 0.70,
    "colsample_bytree": 0.85,
    "reg_lambda": 5.0,
    "tree_method": "hist",
    "seed": 42,
}
Come eseguire il notebook
Su Google Colab (consigliato)
Apri il notebook in Colab.
Esegui la prima cella per installare le dipendenze.
Quando richiesto, carica DataSet.csv dal tuo computer (cella con files.upload()).
Esegui le celle in ordine.
In locale

Il notebook usa google.colab.files per il caricamento: in locale sostituisci quella cella con la lettura diretta del file (pd.read_csv("DataSet.csv")).

bash
pip install scikit-learn lightgbm xgboost skforecast pmdarima holidays "plotly==5.*" requests pandas numpy matplotlib
jupyter notebook ML_for_forecasting_fotovoltaico_FV.ipynb

Il notebook è stato eseguito con XGBoost 3.1.1.

Limiti e note
Il target combina eolico e fotovoltaico: per un modello solo fotovoltaico va filtrato Source == "Solar" prima dell'aggregazione.
Il meteo è una media di 8 città, quindi è una rappresentazione approssimata del territorio nazionale.
Il numero di fold e la finestra di validazione sono brevi (60 giorni) rispetto alla stagionalità annuale: le metriche cambiano sensibilmente tra stagioni.
Per i periodi futuri la qualità del forecast dipende dalla disponibilità e dall'affidabilità dei dati meteo usati come input.
Le celle finali (salvataggio e forecast) dipendono da variabili create nelle celle precedenti: esegui il notebook dall'inizio, nell'ordine.
Tecnologie

Python · pandas · NumPy · XGBoost · scikit-learn · Open-Meteo (ERA5) · holidays · Matplotlib · Plotly
