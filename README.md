# Insurance Premium Category Predictor

A Random Forest model that predicts a premium category (Low / Medium / High), served with FastAPI and a Streamlit frontend. All files are in [`Insurance_premium_category`](Insurance_premium_category).

**Status:** learning project with known bugs (below). Do not rely on its predictions.

## Run it

```bash
cd Insurance_premium_category
uv sync
uv run uvicorn app:app --reload
# in a second terminal
uv run streamlit run frontend.py
```

## Known issues

1. **Height units differ.** The notebook computes BMI with height in centimetres, but the API expects metres. The API therefore sends BMI values the model never saw in training.
2. **Occupation values differ.** The API accepts values such as `student` or `private_job`, while the training data uses job titles such as `Teacher` or `Nurse`. Only `Businessman` appears in both, and the encoder rejects unknown values.
3. The frontend offers `business_owner`, which the API does not accept.

The 80.75% test accuracy in the notebook was measured with the notebook's features, so it does not describe the API's behaviour.

## Planned fixes

- Compute features with one shared function for training and serving
- Use the same occupation list in the data, API and frontend
- Retrain and re-evaluate the model
