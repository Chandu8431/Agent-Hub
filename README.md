# Agent Hub

Two Gemini-powered AI agents in one clean, light Streamlit workspace.

| Agent | What it does |
|---|---|
| **Email Writing Agent** | Creates professional emails and replies, then opens them in your mail app, Gmail or Outlook. |
| **Document Summarizer** | Summarises locally stored TXT and PDF documents and answers questions about them. |

The whole app is a single file: [`agent_hub.py`](agent_hub.py).

## Features

**Email Writing Agent**
- New email or reply (paste the email you received)
- Tone (Professional, Friendly, Formal, Direct), length, and six languages
- Editable subject and body
- One-click rewrites: Shorter, More formal, Friendlier, Fix grammar
- Send buttons for your email app, Gmail and Outlook, with the address, subject and body pre-filled. The app never sends anything itself; you press Send in your mail client.

**Document Summarizer**
- Upload a `.txt` or `.pdf`, or enter a local file path
- Brief, Standard or Detailed summaries as bullets or paragraphs, with an optional focus
- "Ask this document": Action items, Key numbers, Explain simply, or your own question
- Download the summary as a text file

**Interface**: light theme, email and PDF logos, animated cards, shimmer loading and a connection status chip. Motion is disabled for users who prefer reduced motion.

## Quick start

Requires Python 3.10+.

```bash
git clone https://github.com/<your-username>/agent-hub.git
cd agent-hub
python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Get a Gemini API key at [Google AI Studio](https://aistudio.google.com/) and set it as an environment variable. The app does not accept keys through the UI.

```bash
# Windows (Command Prompt)
set GEMINI_API_KEY=your-key
# Windows (PowerShell)
$env:GEMINI_API_KEY="your-key"
# macOS / Linux
export GEMINI_API_KEY=your-key
```

Run it:

```bash
python agent_hub.py          # relaunches itself through Streamlit
# or
streamlit run agent_hub.py
```

## Configuration

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `GEMINI_API_KEY` | yes | none | Gemini API key (`GOOGLE_API_KEY` also works) |
| `GEMINI_MODEL` | no | `gemini-2.5-flash` | Model used for all requests |

## Privacy

Files are read on your computer. The extracted text (up to 60,000 characters per document) and your prompts are sent to the Gemini API to generate results. Do not use documents you are not allowed to share with a third-party API. Never commit your API key; `.env` files are already git-ignored.

## Limitations

- Scanned PDFs have no text layer and need OCR first.
- Documents longer than 60,000 characters are truncated before summarising.
- Drafts and summaries are AI-generated. Review them before sending or relying on them.

## Project structure

```
agent_hub.py             The app (UI, Gemini calls, both agents)
tests/test_smoke.py      UI tests using a fake Gemini client (no network)
docs/Agent_Hub.pptx      Presentation about the project
.github/workflows/ci.yml Runs the tests on every push and pull request
```

## Development

```bash
pip install -r requirements-dev.txt
pytest
```

The tests replace the Gemini client with a fake, so they need no API key and make no network calls.

## License

[MIT](LICENSE)
