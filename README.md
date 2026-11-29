# WanderlustAI

A Flask travel planner with a conversational travel assistant, personalized itinerary builder, destination shortlist, trip budget estimator, and transport guide. The AI features use IBM watsonx.ai; the budget calculator and destination guides work locally.

## Run locally

Python 3.10 or newer is recommended.

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Add your watsonx.ai API key and project ID to `.env` to enable AI chat and itinerary generation. The app still opens without those credentials, but those two AI features will return a setup message. Start the server:

```powershell
python app.py
```

Then visit http://127.0.0.1:5000.

## Configuration

Set these values in `.env`:

```env
WATSONX_API_KEY=your_ibm_cloud_api_key
WATSONX_PROJECT_ID=your_watsonx_project_id
WATSONX_URL=https://us-south.ml.cloud.ibm.com
WATSONX_MODEL_ID=ibm/granite-3-3-8b-instruct
FLASK_SECRET_KEY=replace_with_a_long_random_secret
```

`WATSONX_MODEL_ID` defaults to `ibm/granite-3-3-8b-instruct`. Choose a model available in your watsonx.ai region and project. Never commit `.env` or publish credentials.

## Project layout

```text
app.py                 Flask routes and watsonx.ai integration
templates/index.html   Travel planner interface
static/css/style.css   Responsive visual design
static/js/app.js       Chat, planner, budget and guide interactions
```

## API

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/health` | App and watsonx configuration status |
| POST | `/api/chat` | Chat with the travel assistant |
| POST | `/api/generate-plan` | Generate an itinerary |
| POST | `/api/calculate-cost` | Estimate trip costs in USD |
| GET | `/api/bucket-list` | Curated destination ideas |
| GET | `/api/travel-modes` | Compare transport options |
| POST | `/api/clear-chat` | Clear the current chat session |

For production, set a strong `FLASK_SECRET_KEY`, disable Flask debug mode, and serve the app with a production WSGI server such as Gunicorn.
