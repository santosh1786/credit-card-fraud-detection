# Credit Card Fraud Detection

Fraud detection on imbalanced data with SMOTE and anomaly detection

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

## Results

- XGBClassifier achieved ~87% accuracy on credit card transactions dataset
- Feature importance analysis reveals top predictive factors
- Cross-validated with stratified k-fold

## Project Structure

```
├── main.py
├── src/
│   ├── data_loader.py
│   ├── model.py
│   └── utils.py
├── requirements.txt
└── README.md
```

## License

MIT
