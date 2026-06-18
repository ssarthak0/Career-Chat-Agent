# Career Chat Agent

An AI-powered chat agent that represents you on a personal website. Visitors can ask about your career, background, skills, and experience—and the agent answers in your voice using your LinkedIn profile and a short personal summary.

Built with [Gradio](https://gradio.app/), [Groq](https://groq.com/) (Llama 3.3 70B), and OpenAI-compatible tool calling for lead capture and follow-up on unanswered questions.

---

## Features

- **Conversational career Q&A** — Answers questions about your professional background using your LinkedIn PDF and summary text.
- **In-character responses** — Stays professional and engaging, as if speaking to a potential client or employer.
- **Lead capture** — Collects visitor email addresses when they want to get in touch.
- **Unknown-question logging** — Records questions the agent cannot answer so you can follow up later.
- **Push notifications** — Optional [Pushover](https://pushover.net/) alerts when someone shares contact details or asks something the agent could not answer.

---

## Default profile (Ed Donner)

This project includes sample data from **Ed Donner**.  The `me/` folder contains:


| File              | Purpose                                                             |
| ----------------- | ------------------------------------------------------------------- |
| `me/linkedin.pdf` | Exported LinkedIn profile (full career history, skills, experience) |
| `me/summary.txt`  | Short personal bio and talking points for the agent                 |


The agent reads both files at startup and injects them into the system prompt. Replace these with your own files to build a chat agent about yourself.

---

## Customize for yourself

To turn this into **your** career chat agent:

### 1. Add your LinkedIn PDF

1. Open your [LinkedIn](https://www.linkedin.com/) profile.
2. Export or save your profile as a **PDF** (e.g. **More → Save to PDF** on your profile page).
3. Save the file as `me/linkedin.pdf` in this project.

The app extracts text from every page of the PDF and uses it as context for answering questions.

### 2. Write your personal summary

Edit `me/summary.txt` with a concise bio: who you are, what you do, location, interests, and anything you want the agent to emphasize. This complements the LinkedIn PDF with tone and personality.

### 3. Set your display name

In `app.py`, update the `name` field in the `Me` class to your name:

```python
self.name = "Your Name"
```

### 4. Configure environment variables

Copy the example env file and add your API keys:

```bash
cp .env.example .env
```

Edit `.env` with your credentials (see [Environment variables](#environment-variables) below).

---

## Prerequisites

- **Python 3.11+**
- **[uv](https://docs.astral.sh/uv/)** — fast Python package and project manager
- **Groq API key** — [console.groq.com](https://console.groq.com/)
- **Pushover account** (optional) — for mobile notifications

---

## Installation

Clone the repository and install dependencies with **uv**:

```bash
git clone <your-repo-url>
cd Career-Chat-Agent
```

If the project already has a `pyproject.toml`:

```bash
uv sync
```

If you are setting up from scratch with uv:

```bash
uv init --no-readme
uv add python-dotenv openai requests pypdf gradio
uv sync
```

Copy and fill in your environment file:

```bash
cp .env.example .env
```

---

## Environment variables


| Variable         | Required | Description                                       |
| ---------------- | -------- | ------------------------------------------------- |
| `GROQ_API_KEY`   | Yes      | API key for Groq (powers the Llama 3.3 70B model) |
| `PUSHOVER_TOKEN` | No       | Pushover application token for notifications      |
| `PUSHOVER_USER`  | No       | Pushover user key for notifications               |


Without Pushover credentials, the chat still works; lead capture and unknown-question tools simply will not send notifications.

---

## Running the app

Start the Gradio chat interface:

```bash
uv run python app.py
```

Gradio will print a local URL (typically `http://127.0.0.1:7860`). Open it in your browser to chat with the agent.

---

## Project structure

```
Career-Chat-Agent/
├── app.py              # Main application — Gradio UI, Groq client, tools
├── me/
│   ├── linkedin.pdf    # Your LinkedIn profile export (add this file)
│   └── summary.txt     # Short personal summary for the agent
├── .env.example        # Template for environment variables
├── .env                # Your secrets (create from .env.example; do not commit)
└── README.md
```

---

## How it works

1. On startup, the `Me` class loads `me/linkedin.pdf` and `me/summary.txt`.
2. Each chat message is sent to Groq’s `llama-3.3-70b-versatile` model with a system prompt that includes your summary and LinkedIn text.
3. The model can call two tools:
  - `**record_user_details**` — Saves a visitor’s email (and optional name/notes) via Pushover.
  - `**record_unknown_question**` — Logs questions the agent could not answer.
4. Replies are streamed back through the Gradio chat interface.

---

## License

Use and adapt this project for your own personal site or portfolio. Replace the `me/` content and configuration before deploying publicly.