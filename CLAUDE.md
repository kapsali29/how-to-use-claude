# Κανόνες project

## Εργαλεία
- Python 3.12, FastAPI, Pydantic v2
- uv για dependencies
- pytest για tests, ruff για lint

## Εντολές
- Εγκατάσταση: `uv sync`
- Εκκίνηση: `uv run uvicorn app.main:app --reload`
- Tests: `uv run pytest`
- Lint: `uv run ruff check .`

## Κανόνες
- Κώδικας μέσα στον φάκελο `app/`, tests στον `tests/`
- Pydantic models για input/output
- Κάθε endpoint έχει test
- Μην κάνεις αλλαγές εκτός όσων ορίζει το SPEC.md χωρίς να ρωτήσεις
- Πριν πεις ότι τελείωσες: τρέξε tests και lint, πρέπει να περνάνε
