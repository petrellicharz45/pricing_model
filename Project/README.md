# Project (Django ML Pricing App)

Minimal Django app for estimating LLR and managing projections, with CSV upload, model training, and evaluation plots.

## Features
- Login-protected pages
- Upload CSV, train multiple regressors, pick best model
- Save best model to `model/best_model.joblib` (ignored by git)
- Forecast/projection management
- Export to Excel

## Requirements
- Python 3.10+ (tested on 3.13)
- Git

Optional (only if you need PDF generation features):
- `wkhtmltopdf` for `pdfkit` (see `requirements_pdf.txt`)

## Quickstart

1) Clone and enter the project

```bash
git clone <your-repo-url>.git
cd Project
```

2) Create and activate a virtual environment

```bash
# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

3) Install dependencies

```bash
pip install -r requirements.txt
```

If you don't have a `requirements.txt` yet, generate from your venv and commit it:

```bash
pip freeze > requirements.txt
```

4) Apply migrations and create a superuser

```bash
python manage.py migrate
python manage.py createsuperuser
```

5) Optional: cap CSV training row processing to control memory

```bash
# Windows PowerShell
$env:UPLOAD_MAX_ROWS="20000"

# macOS/Linux
export UPLOAD_MAX_ROWS=20000
```

6) Run the development server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` and log in.

## Large files and Git
This repo includes a `.gitignore` that excludes:
- Virtualenvs (`venv/`, `.venv/`), SQLite DB, collected static files, media
- Data directories: `data/`, `datasets/`, `uploads/`
- Model artifacts (`model/`, `*.joblib`, `*.pkl`, etc.)

If you need to include small sample datasets, put them in `data/samples/` or `datasets/samples/` (these are allowlisted).

## Push to GitHub (commands)
Initialize the repo, commit, and push to a new GitHub repository.

```bash
# From the project root
git init
git add .
git commit -m "Initial commit"

# Create a repo on GitHub named Project (or any name)
# Then set your remote and push:
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

If you use GitHub CLI:

```bash
gh repo create <your-repo> --source=. --public --push
```

## Notes
- To regenerate `requirements.txt` after changes:
  ```bash
  pip freeze > requirements.txt
  ```
- If you need PDF features, also install from `requirements_pdf.txt` and set up `wkhtmltopdf`.


