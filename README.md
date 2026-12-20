# TESRECO Machine Learning Labs

Hands-on machine learning examples maintained by TESRECO. The first project is a small regression API that predicts height from weight, packaged as a Docker container.

## Project

### Height prediction linear model

- **Task:** predict height from one or more weight values using a trained linear model and a fitted scaler.
- **Service:** Flask endpoint `POST /predictHeightList`.
- **Artifacts:** `weight_height_model.pkl` and `scaler.pkl`.
- **Container:** Docker image based on Python 3.12 slim, listening on port 5000.

This is an educational demonstration, not a health or fitness tool. The model's training data and evaluation results are not currently documented, so predictions should not be treated as validated estimates.

## Run the API locally

```bash
cd height-prediction-linear-model
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

The API starts at `http://127.0.0.1:5000`. Send a JSON array of weights:

```bash
curl -X POST http://127.0.0.1:5000/predictHeightList \
  -H "Content-Type: application/json" \
  -d '{"weight":[50,60,70]}'
```

For a single weight, pass a one-element array, for example `{"weight":[60]}`. The response includes the input weight values and predicted height.

## Run with Docker

```bash
cd height-prediction-linear-model
docker build -t tesreco-height-prediction .
docker run --rm -p 5000:5000 tesreco-height-prediction
```

Then send the same request to `http://127.0.0.1:5000/predictHeightList`.

## Repository layout

```text
height-prediction-linear-model/
├── app.py
├── Dockerfile
├── requirements.txt
├── weight_height_model.pkl
└── scaler.pkl
```

## Next evidence to add

For a stronger reproducibility record, the next project iteration should include the training data or a documented data source, a training script, explicit train/test evaluation metrics, input validation tests, and CI that runs those tests and builds the container.
