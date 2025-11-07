## Nandia's Garden — Learning project: Django forms

![alt text](static/cover.png)

This small Django project is a learning sandbox for understanding and practising Django forms and formsets. It contains a simple `pizza` app that demonstrates model/forms usage, form rendering in templates, and handling formsets in views.

Contents of interest
- `pizza/models.py` — model definitions used by the forms.
- `pizza/forms.py` — form and formset definitions (where the learning focus should be).
- `pizza/views.py` — view functions that construct the form/formset, validate input, and save data.
- `pizza/templates/pizza/` — templates that render forms (`pizzas.html`, `order.html`, `home.html`).
- `urls.py` (project-level) — URL patterns; look for named patterns like `pizzas`, `order`, `home` used by templates.

## Quick setup (macOS / zsh)

1. Create and activate a virtual environment (optional but recommended):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies if you have a `requirements.txt` (project currently doesn't include one by default):

```bash
pip install -r requirements.txt
```

3. Run migrations and start the dev server:

```bash
python manage.py migrate
python manage.py runserver
```

4. Open the site at http://127.0.0.1:8000/ and follow links to the pizza pages.
