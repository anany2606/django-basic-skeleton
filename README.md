# Django Basic Project Skeleton

A clean Django starter skeleton with an installed app (`app_dummy`), configured `templates/` and `static/` directories, and a working root view.

## Concepts Covered
- Project and app registration in `INSTALLED_APPS`
- Template and static directory configuration
- Basic URL routing to a landing page

## Getting Started

### 1. Create and activate a virtual environment
```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate
```

### 2. Install dependencies
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Apply migrations
```bash
python manage.py migrate
```

### 4. Run the development server
```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## Notes
- Starter template project ready to extend with models, views, and styles.
- This project is part of a Django learning and practice collection.
