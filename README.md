# UIO Demand Forecast Streamlit App

This is the faster version of the app.

It avoids creating a full UIO × Product × VMT row-level table. Instead, it:

1. Calculates compact weighted rates by Vehicle Age × Product Category
2. Applies those rates to aggregated UIO
3. Creates downloadable outputs

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Files to upload

- UIO_Age_Summary.csv
- Incidence_By_Mileage.csv
- Units_Per_Repair.csv
- VMT_Distribution.csv optional

## Required UIO columns

- CBSA
- Forecast Year
- Vehicle Age
- Calibrated Retained UIO Rounded

## Incidence and units format

Both should be wide tables:

Product Category | 0 To 9,999 | 10,000 To 14,999 | ...
