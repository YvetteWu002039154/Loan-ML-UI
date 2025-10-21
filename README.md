# Streamlit UI Page

The project includes a simple Streamlit frontend at `app.py` that lets you interactively call the loan prediction API I deployed on the Google Cloud.
However, you can also clone the backend repository if you want to run it on your own local machine.

https://github.com/YvetteWu002039154/Loan-ML-Pipeline

What it does
- Renders input widgets (sliders, selectboxes, number inputs) for the feature set used by the model.
- Sends a JSON POST to the FastAPI predict endpoint (configured via `PREDICT_URL` at the top of the file).

Dependencies
- The Streamlit app requires `streamlit` and `requests` (plus the usual data libs if you run locally):

```bash
python -m pip install streamlit requests
```

- Start the Streamlit UI (in another terminal, in project root):

```bash
python -m streamlit run Deployment/frontend_page.py
```

3. Open the browser at the URL shown by Streamlit. The app will post to the `PREDICT_URL` defined at top of `frontend_page.py` — default endpoint: https://loan-api-963580054894.us-central1.run.app/predict.

Quick run (no backend)
- If you only want to demo the UI without a working API, you can still run Streamlit but the predict action will fail unless `PREDICT_URL` points to a live endpoint. For a quick smoke test, set `PREDICT_URL` to a mock endpoint or comment out the POST call and print the constructed JSON instead.