---
name: add-endpoint
description: Χρησιμοποίησέ το όταν προσθέτεις νέο endpoint στο FastAPI app.
---

# Προσθήκη endpoint

1. Πρόσθεσε το endpoint πρώτα στο SPEC.md (μέθοδος, path, input, output, errors).
2. Φτιάξε Pydantic models στο `app/models.py` για input και output.
3. Γράψε το endpoint στο `app/main.py`:
   - σωστό status code (201 για create, 204 για delete)
   - 404 αν δεν βρεθεί το αντικείμενο
4. Γράψε tests στο `tests/` για:
   - επιτυχία
   - 404
   - λάθος input (422)
5. Τρέξε `uv run pytest` και `uv run ruff check .`, πρέπει να περνάνε.
