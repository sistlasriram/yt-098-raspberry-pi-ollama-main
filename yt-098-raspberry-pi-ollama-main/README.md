# yt-098-raspberry-pi-ollama

## Run locally

Use Python 3.13.

```powershell
py -3.13 -m pip install -r requirements.txt
py -3.13 -m streamlit run app.py
```

Ollama must be running locally and have the `gemma2:2b` model available.

## Deploy to Render

1. Push this project folder to a GitHub or GitLab repository.
2. In Render, choose **New +** → **Blueprint** and connect that repository.
3. Set `OLLAMA_HOST` to the URL of an Ollama server reachable from Render.
   Optionally set `OLLAMA_API_KEY` if that server requires a bearer token.
4. Apply the Blueprint. Render builds and starts the Streamlit web service.

The Ollama server on your computer is not reachable by the deployed service.
The remote Ollama server must have the `gemma2:2b` model available.