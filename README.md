# Omni AI — iPhone Safari website

This is a Python Flask web app designed for iPhone Safari.

## Deploy on Render (important)

1. Extract this ZIP.
2. Create a GitHub repository and upload **the contents of this folder** directly into the repository's top level. The repository top level must contain `app.py`, `requirements.txt`, `render.yaml`, `templates/`, and `static/`.
3. In Render choose **New → Blueprint** and connect that GitHub repository. Render will read `render.yaml` and use the Python runtime.
4. If you instead choose **New → Web Service**, select **Python 3** as the runtime, leave **Root Directory** blank (when the files are at repository top level), set Build Command to `pip install -r requirements.txt`, and set Start Command to `gunicorn app:app`.
5. Do not choose Rust, Docker, or a Rust template. This project is Python and does not contain `Cargo.toml`.
6. After deployment, open the HTTPS service URL in Safari. Use Share → Add to Home Screen.

## Run locally

Requires Python 3.10+.

```bash
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`.

## Features and limitations

- Safari-friendly chat interface and Jarvis-inspired dark design.
- Browser speech recognition where supported; spoken replies use iOS browser voices.
- DuckDuckGo search via the `ddgs` package.
- Image generation via the Pollinations image service and image search links.
- Teach Omni memory is stored in `ai_memory.json` on the server. On Render's free service, local files may be reset when the service restarts or redeploys.
- This is a search-based assistant, not a full LLM. It does not have ChatGPT-level reasoning unless an AI model API is connected.
- Keep the deployment private while testing; this starter version has no user login or authentication.
