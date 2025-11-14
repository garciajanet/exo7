## Exoplanet Transit Classifier

### Training
```
./venv/bin/python main.py
```
This retrains the RandomForest model on `KOI.csv` and overwrites `model.joblib`.

### Model artifact size
`model.joblib` is now saved with LZMA compression so it remains below Hugging Face's 10 MiB limit.
If you retrain, verify the size before pushing:
```
ls -lh model.joblib
```
