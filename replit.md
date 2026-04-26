# Workspace

## Overview

Python Flask web app template. A minimal starter to build Python web applications with HTML templates and a JSON API endpoint.

## Stack

- **Language**: Python 3.11
- **Web framework**: Flask 3
- **WSGI server**: Waitress (production-ready)
- **Templating**: Jinja2 (built into Flask)

## Project Structure

```
.
├── main.py              # Flask application entry point
├── templates/           # Jinja2 HTML templates
│   └── index.html
├── static/              # Static assets (CSS, JS, images)
│   └── style.css
└── pyproject.toml       # Python dependencies (managed by uv)
```

## Key Commands

- `python main.py` — run the Flask web server (port 5000)

## Routes

- `GET /` — renders `templates/index.html`
- `GET /api/hello` — returns `{"message": "Hello from Flask!"}`

## Notes

- The app reads the `PORT` environment variable, defaulting to 5000.
- Add new routes in `main.py`, new pages in `templates/`, and new assets in `static/`.
- Install additional Python packages with the package management tools.
