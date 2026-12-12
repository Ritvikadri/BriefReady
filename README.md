# BriefReady

Audit a client request before you build it.

**Live demo:** [https://briefreadyai-z1sc.onrender.com](https://briefreadyai-z1sc.onrender.com)

> The app runs on Render's free tier, so the first load after a period of inactivity can take 30 to 60 seconds.

Paste a client's message or email and BriefReady separates what the client **actually said** from what is vague or missing. Every confirmed point is tied to the client's exact words. Anything the AI cannot prove from the text is removed and flagged as "To be confirmed" instead of guessed.

## What you get

- **Review**: confirmed requirements (with verbatim quotes), unclear wording (with the risk and the decision needed), and missing decisions.
- **Draft brief**: built only from verified facts. Editable, with open fields marked.
- **Deliverables checklist**: tasks that trace back to confirmed wording. Check off, edit, or add your own.
- **Questions for the client**: prioritized, polite, and editable, ready to copy and send.
- **Highlighted original**: the client's text with clear and vague phrases marked, linked to their review items.

## How it works

1. The frontend sends the pasted text to `POST /analyze`.
2. The backend asks a Gemini model for structured JSON (requirements, vague phrases, gaps, checklist, questions).
3. A deterministic guardrail then checks every claim against the original text:
   - Quotes are matched after normalizing case, whitespace, and smart quotes, then replaced with the exact original slice.
   - A confirmed requirement whose quote is not found is dropped and moved to **Missing decisions** as "To be confirmed". Vague phrases and checklist tasks that cannot be matched are dropped. All of these count toward "unsupported claims removed".
   - The project overview is rejected if it contains numbers that appear nowhere in the request.
   - Deadline, budget, content provider, and definition of done are always surfaced when still unknown.
4. The frontend renders the result. Edits are saved in the browser's `localStorage`.

The model is treated as untrusted: the request is passed as data, and nothing it returns reaches the UI without verification.

## Project structure

```
.
├── main.py            # FastAPI app, Gemini call, grounding guardrail
├── index.html         # Single-file frontend (served by FastAPI)
├── requirements.txt
├── render.yaml        # Optional Render blueprint (not needed for manual deploys)
├── .gitignore
└── .env               # Local only, never commit
```

## Requirements

- Python 3.10+
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/)

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Set your key, either in a `.env` file next to `main.py`:

```
GEMINI_API_KEY=your_key
```

or in your shell:

```bash
export GEMINI_API_KEY=your_key     # PowerShell: $env:GEMINI_API_KEY="your_key"
```

Start the server:

```bash
uvicorn main:app --reload --port 8000
```

Open **http://localhost:8000**.

> Open the app through the FastAPI server. The page calls `/analyze` with a relative URL, so opening `index.html` as a file or through VS Code Live Server will fail with an empty-response error.

## Configuration

| Variable | Required | Description |
| --- | --- | --- |
| `GEMINI_API_KEY` | Yes | Gemini API key. `GOOGLE_API_KEY` also works. |

The model is set by the `MODEL` constant near the top of `main.py` (currently `gemini-3.5-flash-lite`). To switch models, edit that line.

To host the frontend separately from the API, set `window.BRIEFREADY_API = "https://your-api-url"` before the app script runs. CORS is open (`*`) by default, so restrict `allow_origins` in `main.py` for production.

## API

### `GET /`

Returns the web app to browsers. For API clients it returns a health check:

```json
{ "status": "ok", "service": "BriefReady", "model": "gemini-3.5-flash-lite", "gemini_configured": true }
```

### `POST /analyze`

Request:

```json
{ "raw_request": "Need an app like Uber but for dog walkers..." }
```

`raw_request` must be 5 to 10,000 characters.

Response fields: `original_request`, `confirmed_requirements`, `unclear_wording`, `missing_decisions`, `draft_brief`, `deliverables_checklist`, `client_questions`, `verification_stats`.

Errors: `422` for invalid input, `502` if the AI service fails after two attempts, `503` if no API key is configured.

```bash
curl -X POST http://localhost:8000/analyze \
  -H "Content-Type: application/json" \
  -d '{"raw_request": "Please build a 5-page website. Budget is $1,200 fixed."}'
```

## Deploy to Render

FastAPI serves `index.html` itself, so you deploy one service.

**With the blueprint** (requires a `render.yaml` in the repo; the app only needs the `GEMINI_API_KEY` variable)

1. Push the repo to GitHub (without `.env`).
2. On Render, choose **New → Blueprint** and select the repo.
3. Paste your `GEMINI_API_KEY` when prompted.

**Manually**

1. Choose **New → Web Service** and connect the repo.
2. Runtime: Python 3
3. Build command: `pip install -r requirements.txt`
4. Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add `GEMINI_API_KEY` under **Environment**.

The free tier sleeps after inactivity, so the first request can take 30 to 60 seconds. Railway and Fly.io work with the same start command.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `Unexpected end of JSON input` | The page is not served by FastAPI. Open the uvicorn URL, and check that uvicorn is running. |
| `Server returned 502` | The Gemini call failed. Check the model name and quota, and read the server logs. |
| `GEMINI_API_KEY is not configured` | The key is missing on the server. Set it in `.env` or your host's environment settings. |
| Empty "Confirmed" list | Expected for vague requests. The tool reports an honest empty list rather than guessing. |

Quick backend check: `curl http://localhost:8000/` should return `"gemini_configured": true`.

## Notes and limits

- Results depend on the model, but the guardrail ensures every quote shown exists in the original text.
- The guardrail verifies quotes, not meaning. Review the summaries before relying on them.
- Client text is sent to the Gemini API. Avoid pasting confidential material you cannot share with that provider.
- State is stored only in your browser. The hold-to-clear button wipes it.
