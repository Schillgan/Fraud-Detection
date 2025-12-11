📌 Bank Account Fraud Detection using Machine Learning

Dieses Projekt befasst sich mit der automatisierten Erkennung betrügerischer Kontoanträge im Bankensektor.
Mit Hilfe von Machine-Learning-Modellen werden verdächtige Anträge identifiziert, um finanzielle Schäden zu reduzieren und die Sicherheit digitaler Kontoeröffnungen zu erhöhen.

🚀 1. Einführung & Motivation

In der digitalen Finanzwelt stellen Betrugsfälle bei Online-Kontoeröffnungen eine zunehmende Herausforderung dar.
Während digitale Antragsprozesse Kund:innen mehr Komfort bieten, eröffnen sie gleichzeitig neue Möglichkeiten für Betrüger, falsche Identitäten oder manipulierte Daten einzusetzen.

Ziel dieses Projekts:
Ein ML-Modell zu entwickeln, das Kontoanträge automatisch als Betrug (1) oder kein Betrug (0) klassifiziert, indem historische Muster analysiert werden.

📊 2. Datengrundlage & Feature Engineering

Das Projekt verwendet einen simulierten Bankkonto-Datensatz mit realistischen Betrugs- und Kundenmerkmalen.

🔑 Wichtige Features

Finanzielle Merkmale:
income, proposed_credit_limit, credit_risk_score

Verhaltensmerkmale:
session_length_in_minutes, device_distinct_emails_8w

Betrugsspezifische Indikatoren:
device_fraud_count

Historische Muster:
velocity_6h, velocity_24h, velocity_4w

🛠️ Datenvorverarbeitung

One-Hot-Encoding für kategoriale Variablen

Normalisierung numerischer Features

Umgang mit fehlenden Werten (Median, Mean)

Erstellung neuer Features auf Basis historischer Muster

🤖 3. Modellierung & Algorithmen

Folgende ML-Modelle wurden trainiert und verglichen:

Decision Tree

Random Forest

XGBoost

LightGBM

✨ Dimensionalitätsreduktion (PCA)

PCA1–PCA4 enthalten den größten Informationsgehalt

Eine PCA-Heatmap zeigt, welche Variablen am stärksten zur Variationsaufklärung beitragen

⚖️ 4. Umgang mit Klassenungleichgewicht

Betrug ist ein seltenes Ereignis → Datenbalancierung entscheidend.

Verwendete Techniken:

NearMiss: Under-Sampling der Mehrheitsklasse

SMOTENC: Over-Sampling für gemischte numerische & kategoriale Daten

Pipeline-Integration: Resampling erfolgt direkt innerhalb der Training-Pipeline

📈 5. Evaluierung & Metriken

Zur Bewertung wurde Stratified K-Fold Cross-Validation genutzt.

Wichtige Metriken:

ROC-AUC – Erkennungsfähigkeit des Modells

Precision-Recall – besonders relevant bei Imbalanced Data

False Positive Rate – zu hoch → legitime Kund:innen werden zu Unrecht blockiert

Erkenntnis:
Der optimale Schwellenwert variiert je nach Risikoappetit der Bank und kann die Balance zwischen Sicherheit und Kundenfreundlichkeit verbessern.

🔌 6. Integration & Praktische Anwendung

Das Modell kann in Banksysteme integriert werden, um:

Neue Kontoanträge automatisch zu bewerten

Echtzeit-Fraud-Scoring über API bereitzustellen

Verdächtige Fälle für manuelle Überprüfung zu markieren

Typische Einsatzszenarien:

🔍 Risikobewertung neuer Kunden

⚡ Echtzeit-Betrugserkennung

🧾 Automatisierte Entscheidungsunterstützung

🧭 7. Fazit & Zukunftsaussichten

✔ Robuste, skalierbare Lösung zur Erkennung betrügerischer Kontoanträge
✔ Reduziert finanzielle Verluste und entlastet Fraud-Teams
✔ Kundenfreundlichkeit bleibt erhalten
✔ Erweiterbar durch:

Deep Learning

Anomalieerkennung

Graph-basierte Fraud Detection (z. B. Device Networks)



├── data/
│   ├── raw/
│   ├── processed/
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_evaluation.ipynb
├── src/
│   ├── models/
│   ├── preprocessing/
│   ├── utils/
├── README.md
└── requirements.txt



Author

Omid Moghaddas
Data Analyst with focus on Machine Learning & Financial Data
