# Heart Disease Statlog — Multi-Model Benchmark Suite

Cardiology Risk: Side-by-side benchmark across linear, bagging, and boosting families on the Heart Disease Statlog dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`LogisticRegression`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.8519, f1=0.8523 |
| RandomForest | accuracy=0.7963, f1=0.7966 |
| ExtraTrees | accuracy=0.7778, f1=0.7778 |
| HistGradientBoosting | accuracy=0.8333, f1=0.8338 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-06-30`) represent a synthetic retrospective demonstration timeline.
