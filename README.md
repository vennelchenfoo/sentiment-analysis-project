# Sentiment Analysis Project

A simple machine learning project for binary sentiment classification using Python and scikit-learn.

## Setup

### Option 1: Python venv
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Option 2: Conda
```bash
conda create -n sentiment-env python=3.11 -y
conda activate sentiment-env
pip install -r requirements.txt
```

## Train

Run the training script with the default dataset and output path:
```bash
python src/train.py
```

```bash
python src/train.py --data data/train.csv --out models/sentiment.joblib
```