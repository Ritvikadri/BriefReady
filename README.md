# BriefReady

BriefReady is a scope-auditing tool with a Web UI and Gemini API that turns vague client requests into clear, editable project briefs without inventing assumptions.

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
├── .gitignore
└── .env               # Local only, never commit
```

## Requirements

- Python 3.10+
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/)
