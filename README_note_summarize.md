# Note Summarizes

A simple note-taking web app built with **FastAPI** that lets users sign up, log in, create and manage personal notes, and generate AI-powered summaries of any note using a **BERT-based summarization model**.

## Features

- **User authentication** — signup and login with session-based auth (`SessionMiddleware`)
- **Per-user notes** — each user only sees and manages their own notes
- **CRUD for notes** — create, view, update, and delete notes
- **AI summarization** — summarize any note's description on demand using a Transformer/BERT model
- **Server-rendered UI** — Jinja2 templates for all pages (login, signup, note list, note form, summary view, 404 page)
- **Custom 404 handling** via a Starlette exception handler

## Tech Stack

| Layer | Technology |
|---|---|
| Web framework | [FastAPI](https://fastapi.tiangolo.com/) + [Uvicorn](https://www.uvicorn.org/) |
| Templating | Jinja2 |
| Database ORM | SQLAlchemy |
| Auth/session | Starlette `SessionMiddleware` |
| Summarization model | Hugging Face `transformers` + `torch` (BERT-based), with `accelerate` / `bitsandbytes` for efficient inference |
| Config | `python-dotenv` |
| DB driver | `psycopg2-binary` (PostgreSQL) |

## Project Structure

```
note_summarizes/
├── app.py                 # FastAPI application and route definitions
├── db/
│   └── db_connection.py   # Database session/connection dependency
├── models/
│   ├── get_model.py        # SQLAlchemy models (Items, Login)
│   ├── schemas.py          # Pydantic schemas (e.g., ItemResponse)
│   └── bert_model.py       # text_summarization() — BERT-based summarizer
├── Templates/              # Jinja2 HTML templates
│   ├── login.html
│   ├── signup.html
│   ├── get_note.html
│   ├── post_note.html
│   ├── summarize_note.html
│   └── 404.html
├── static/                 # Static assets (CSS/JS/images)
├── requirements.txt
├── test.db                 # Local SQLite/dev database
└── test_code.py             # Test script
```

## Routes

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Redirects to `/login` |
| `GET` | `/signup/` | Render signup page |
| `POST` | `/signup/` | Create a new user account |
| `GET` | `/login/` | Render login page |
| `POST` | `/login/` | Authenticate user and start session |
| `GET` | `/logout` | Clear session and log out |
| `GET` | `/all_notes` | List the logged-in user's notes |
| `GET` | `/notes` | Render "add note" form |
| `POST` | `/notes` | Create a new note |
| `POST` | `/update/{note_id}` | Update an existing note |
| `POST` | `/delete/{note_id}` | Delete a note |
| `GET` | `/summarize/{note_id}` | Generate and display an AI summary of a note |

All note-related routes require an active session; unauthenticated requests are redirected to `/login/`.

## Getting Started

### Prerequisites

- Python 3.9+
- A configured database connection (see `db/db_connection.py`) — PostgreSQL is supported via `psycopg2-binary`, though a local `test.db` is included for quick testing
- (Recommended) A CUDA-capable GPU for faster summarization inference, though CPU also works

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/shubham201004/note_summarizes.git
   cd note_summarizes
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   Create a `.env` file in the project root with your database connection details (used by `python-dotenv` / `db/db_connection.py`), for example:
   ```
   DATABASE_URL=postgresql://user:password@localhost:5432/note_summarizes
   ```

5. **Run the application**
   ```bash
   python app.py
   ```
   or
   ```bash
   uvicorn app:app --host 127.0.0.1 --port 8000 --reload
   ```

6. **Open the app**
   Navigate to `http://127.0.0.1:8000` in your browser — you'll be redirected to the login page.

## Usage

1. **Sign up** for a new account (or log in if you already have one).
2. **Add notes** with a title and description from the "New Note" form.
3. View all your notes on the **My Notes** page.
4. Click **Summarize** on any note to generate a concise AI summary of its content.
5. **Edit** or **delete** notes as needed.
6. **Log out** when finished — this clears your session.

## Notes on Configuration

- The session middleware currently uses a placeholder secret key (`"your-secret-key"`) in `app.py`. **Replace this with a strong, secret value stored in an environment variable before deploying to production.**
- Passwords are compared directly against the stored value in the `Login` model — for production use, passwords should be hashed (e.g., with `passlib`/`bcrypt`) rather than stored/compared in plain text.
- The summarization model is loaded via `models/bert_model.py`; ensure `torch` and `transformers` (and optionally `accelerate`/`bitsandbytes` for optimized loading) are properly installed for your hardware (CPU vs GPU).

## License

No license file is currently included in this repository. Add one (e.g., MIT, Apache 2.0) if you intend to share or accept contributions.

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.
