# AI Code Explainer Agent — MVP (Phase 1)

A minimal but production-shaped FastAPI service that explains code snippets
using Claude. This is Phase 1 of a bigger plan — a snippet explainer you can
run and test locally in a few minutes.

## Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate        # on Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# then edit .env and add your real ANTHROPIC_API_KEY
```

Load the env var before running (or use python-dotenv — see note below):

```bash
export ANTHROPIC_API_KEY="sk-ant-your-real-key"
```

## Run the backend

```bash
python main.py
```

This starts the server at `http://localhost:8000`.
Check it's alive: open `http://localhost:8000/health` — should return `{"status": "ok"}`.

## Test it

Just open `frontend_test.html` directly in your browser (double-click it,
or `open frontend_test.html` on Mac). Paste code, hit "Explain Code".

No build step needed — it's a single static HTML file that calls your
local backend directly.

## API Reference

**POST** `/explain`

```json
{
  "code": "def add(a, b): return a + b",
  "language": "python",       // or "auto"
  "detail_level": "standard"  // "brief" | "standard" | "deep"
}
```

Response:
```json
{
  "language_detected": "python",
  "explanation": "## What it does\n..."
}
```

## Next steps (Phase 2+)

- [ ] Accept file uploads (.py, .js, .ts) instead of just pasted text
- [ ] Parse code structure with `tree-sitter` before sending to the LLM
      (better for large/complex files)
- [ ] Accept a GitHub repo URL, clone it, and let the agent navigate
      multiple files with tools (search, read_file, trace_calls)
- [ ] Swap the static HTML test page for a proper Next.js frontend with
      syntax highlighting and a chat-style follow-up interface
- [ ] Add Supabase pgvector for embedding + retrieving code chunks in
      large codebases

## Notes

- `main.py` currently reads the API key straight from the environment.
  If you'd rather use a `.env` file automatically, add these two lines
  near the top of `main.py`:
  ```python
  from dotenv import load_dotenv
  load_dotenv()
  ```
- CORS is wide open (`allow_origins=["*"]`) for local testing. Lock this
  down to your actual frontend domain before deploying.
