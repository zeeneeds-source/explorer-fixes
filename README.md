# Kogenta Explorer Lite

Demo FastAPI + Leaflet app with POI search (ASDA, etc.), **Now** busyness, **Flows**, and **Forecast**.

## Local run
```bash
pip install -r requirements.txt
uvicorn api.main:app --host 0.0.0.0 --port 8000
# open http://localhost:8000/web/
```

## Render deployment
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn api.main:app --host 0.0.0.0 --port $PORT`
- Health check path: `/web/`

## Notes
- Tabs (Now/Flows/Forecast) are wired in app.js (see "Tab switching" section).
