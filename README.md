# MindMetric

A small machine-learning web application that estimates a student wellness score from lifestyle and social-media inputs. This is an educational prototype, not a clinical screening or diagnostic tool.

**Live demo:** [Frontend](https://mindmetric-frontend-henna.vercel.app/) · [API](https://mindmetric-r2fo.onrender.com/)

## What it contains

- A notebook for exploratory analysis, feature engineering, preprocessing, and regression-model training.
- A scikit-learn model served through a FastAPI `POST /predict` endpoint.
- A responsive HTML, CSS, and JavaScript questionnaire that displays the estimate.
- A mock API mode in the frontend for UI review without a running backend.

## Architecture

```text
Questionnaire → FastAPI validation → saved scikit-learn pipeline → estimated score
```

The API accepts 12 input fields. The backend groups countries outside its configured list into `Other`, builds a one-row DataFrame, and passes it to the saved model. Preprocessing is part of the saved pipeline.

## Data and limitations

The repository includes `Student Social Media And Mental Health Impact.csv` and describes it as 5,000 student records. The repository does not currently document the dataset’s original source or license; add that provenance before treating the project as research evidence.

The target is a dataset score inferred from self-reported habits. The demo does not establish that social-media use causes a health outcome, and its predictions should not guide care or individual decisions. The notebook should be used to inspect the modeling choices and evaluation, not as evidence of clinical validity.

## Stack

- **Modeling:** Python, pandas, scikit-learn, joblib
- **API:** FastAPI, Pydantic
- **Interface:** HTML, CSS, vanilla JavaScript
- **Hosting:** Render API and Vercel frontend

## Run locally

### Backend

Python 3.10+ is recommended.

```bash
cd backend
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

The API is available at `http://127.0.0.1:8000`; interactive API docs are at `http://127.0.0.1:8000/docs`.

### Frontend

In a second terminal:

```bash
cd frontend
python -m http.server 8080
```

Open `http://127.0.0.1:8080`. By default, the frontend calls `http://127.0.0.1:8000`. The saved model file is loaded relative to the backend working directory, so start Uvicorn from `backend` as shown above.

To preview the UI without the API, set `USE_MOCK_API = true` in `frontend/script.js`.

## API

### `POST /predict`

Example request:

```json
{
  "age": 20,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 5.2,
  "daily_unlocks": 82,
  "study_hours": 4.5,
  "physical_activity_hours": 1.0,
  "sleep_hours_per_night": 7.2,
  "stress_level": "Medium"
}
```

Example response shape:

```json
{ "predicted_mental_health_score": 7.82 }
```

The number above illustrates the response format; it is not a benchmark result.

## Repository layout

```text
├── ML_Project.ipynb
├── Student Social Media And Mental Health Impact.csv
├── backend/
│   ├── main.py
│   ├── mental_health_model.pkl
│   └── requirements.txt
└── frontend/
    ├── index.html
    ├── script.js
    └── style.css
```

