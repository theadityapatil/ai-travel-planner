# AI Travel Planner

A simple Flask-based travel itinerary generator that uses Google's Gemini (via `google-generativeai`) to produce day-by-day travel plans and estimated costs. The app stores users and generated trips in a local SQLite database and can export itineraries as PDFs.

Author: Aditya B. Patil

Repository: ai-travel-planner (suggested)

## Features
- User registration and login
- Generate AI-powered itineraries using Gemini API
- Save itineraries to SQLite
- Export itineraries as PDF (WeasyPrint)
- Admin panel to view users and their trips


## Quick start (development)

1. Create a virtual environment and activate it (Windows PowerShell):

```powershell
python -m venv venv
; .\venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Create a `.env` file in the project root with the following keys (do NOT commit this file):

```
GEMINI_API_KEY=your_gemini_api_key
UNSPLASH_ACCESS_KEY=your_unsplash_key (optional)
SECRET_KEY=your_flask_secret
```

4. Initialize the database (this project includes `init_db.py` which will create `database.db`):

```powershell
python init_db.py
```

5. Run the app:

```powershell
python app.py
```

Open http://127.0.0.1:5000 in your browser.

## Make this repository ready and publish to GitHub

Below are step-by-step, copy-paste PowerShell commands and tips to name the repo, initialize git, create a remote repository (web or GitHub CLI), and push your project.

1) Choose a repository name

- Suggested name: `ai-travel-planner`
- You can pick any name; keep it short and kebab-case (lowercase with hyphens) for readability.

2) Initialize a local git repository and make the first commit

```powershell
cd "D:\ai_travel_planner (5)\ai_travel_planner"
git init -b main
git add .
git commit -m "Initial commit: AI Travel Planner"
```

3A) Create a remote repo using the GitHub website

- Go to https://github.com/new
- Enter the repository name (e.g., `ai-travel-planner`), choose Public or Private, and click Create repository.
- GitHub will show you the remote URL (HTTPS or SSH). Copy it and run:

```powershell
# Example using HTTPS
git remote add origin https://github.com/<your-username>/ai-travel-planner.git
git branch -M main
git push -u origin main
```

3B) OR create the remote repo using GitHub CLI (if installed)

- Install GitHub CLI: https://cli.github.com/
- Authenticate with `gh auth login` if you haven't already.

```powershell
gh repo create <your-username>/ai-travel-planner --public --source=. --remote=origin --push
```

4) After pushing

- Go to your repo page `https://github.com/<your-username>/ai-travel-planner` and verify files are present.
- Enable GitHub Pages or add a README screenshot if you want a project preview.

Troubleshooting and tips
- If `git push` fails due to authentication, use the SSH remote or authenticate via `gh auth login`.
- Add an appropriate `.gitignore` (already prepared) and ensure `.env` and `database.db` are not committed.

Useful links
- Create GitHub repo (web): https://github.com/new
- GitHub CLI: https://cli.github.com/
- Git documentation (init/push): https://git-scm.com/docs

Checklist before publishing
- [ ] `README.md` filled with author and description (done)
- [ ] `LICENSE` present (MIT added)
- [ ] `requirements.txt` present (done)
- [ ] `.env.example` present and `.env` excluded (done)
- [ ] No local binaries or private files committed (check `git status`)



## Files to keep
- `app.py` — main Flask application
- `init_db.py` — creates SQLite schema
- `check_models.py` — helper to verify Gemini models
- `templates/` — HTML templates
- `static/` — CSS & assets
- `.env` — local environment variables (do not commit)


## Files you should NOT commit to GitHub
- `database.db` (SQLite database)
- `.env` (secrets)
- any local sqlite3 binaries like `sqlite3.exe` (excluded from .gitignore)


## Suggested .gitignore additions
This repo's `.gitignore` already excludes `.env` and `database.db`. I added `sqlite3.exe`, `venv/`, and `.vscode/`.


## Dependencies
See `requirements.txt` for the list of Python packages.


## License
This project is licensed under the MIT License. See `LICENSE`.


## Secrets and API keys (important)

This project requires a few API keys and a Flask secret key. Do NOT commit these values to GitHub. Instead:

1. Create a file named `.env` in the project root. Add the variables below (example):

```
# .env (DO NOT COMMIT)
GEMINI_API_KEY=your_gemini_api_key_here
UNSPLASH_ACCESS_KEY=your_unsplash_key_here
SECRET_KEY=replace_with_a_secure_random_string
ADMIN_PASSWORD=replace_with_a_secure_admin_password
```

2. How to generate a secure `SECRET_KEY` (PowerShell)

```powershell
# Generate a 50-character random secret
[System.Convert]::ToBase64String((New-Object System.Security.Cryptography.RNGCryptoServiceProvider).GetBytes(32))
```

Or use Python:

```powershell
python - <<'PY'
import secrets
print(secrets.token_urlsafe(48))
PY
```

3. After creating `.env`, the app will read these variables using `python-dotenv` on startup. Example variables:

- `GEMINI_API_KEY` — API key for Google Gemini (stored in env)
- `UNSPLASH_ACCESS_KEY` — Unsplash API key (optional)
- `SECRET_KEY` — Flask secret key for session signing
- `ADMIN_PASSWORD` — Admin panel password (optional; defaults to a dev value)

4. If you accidentally committed keys, revoke them immediately and rotate the keys at the provider.

## Database Setup

This project uses SQLite for the database. The initial database setup is automated, but here are the details:

- **Database file**: `database.db` (included in `.gitignore`)
- **Schema initialization**: `init_db.py` creates the schema
- **Admin user**: After the first run, an admin user is created with a hashed password. Change this password in `.env` (`ADMIN_PASSWORD`) before deploying.

## Troubleshooting

Common issues and their solutions:

- **ModuleNotFoundError**: Ensure your virtual environment is activated and all dependencies are installed.
- **Database locked**: This may occur if another process is using the database. Ensure no other instances of the app are running.
- **Gemini API errors**: Check your API key and quota. The API key should have access to the Gemini service.

For further assistance, open an issue in the GitHub repository with details of your problem.

