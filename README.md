# Todo API: starter για Claude Code

Αυτός ο φάκελος έχει μόνο τα αρχεία που «οδηγούν» το Claude.
Τον κώδικα (app/, tests/, pyproject.toml) τον φτιάχνει το Claude.

## Τι είναι το κάθε αρχείο

| Αρχείο | Τι κάνει |
|---|---|
| `SPEC.md` | ΤΙ θέλουμε να φτιαχτεί |
| `CLAUDE.md` | ΠΩΣ θέλουμε να γραφτεί (κανόνες, εντολές). Διαβάζεται πάντα |
| `.claude/settings.json` | Τι επιτρέπεται να τρέξει χωρίς ερώτηση, τι απαγορεύεται |
| `.claude/skills/add-endpoint/SKILL.md` | Συνταγή για προσθήκη νέου endpoint |
| `.claude/agents/code-reviewer.md` | Βοηθός που κάνει review χωρίς να αλλάζει κώδικα |

## Βήματα

1. Αποσυμπίεσε τον φάκελο και μπες μέσα:
   ```bash
   cd todo-api
   git init && git add . && git commit -m "spec"
   ```
2. Άνοιξε το Claude Code:
   ```bash
   claude
   ```
3. Γράψε:
   > Διάβασε το SPEC.md και το CLAUDE.md και υλοποίησε το API.
   > Πρώτα πες μου σύντομα το πλάνο σου, και αφού συμφωνήσω, γράψε τον κώδικα.
4. Έλεγξε το πλάνο και γράψε: «ok, προχώρα».
5. Ζήτα review:
   > Ζήτα review από τον code-reviewer και διόρθωσε ό,τι βρει.
6. Δοκίμασέ το:
   ```bash
   uv run uvicorn app.main:app --reload
   ```
   Άνοιξε http://localhost:8000/docs
7. Commit:
   ```bash
   git add . && git commit -m "todo api v1"
   ```

## Επόμενη αλλαγή (δοκιμή του skill)

> Πρόσθεσε endpoint GET /todos/done που επιστρέφει μόνο τα ολοκληρωμένα.

Το Claude θα χρησιμοποιήσει το skill `add-endpoint` και θα ενημερώσει SPEC, κώδικα και tests.

## Δομή μετά την υλοποίηση

```
todo-api/
├── README.md
├── SPEC.md                ← δικό σου
├── CLAUDE.md              ← δικό σου
├── .claude/
│   ├── settings.json
│   ├── skills/add-endpoint/SKILL.md
│   └── agents/code-reviewer.md
├── pyproject.toml         ← Claude
├── app/
│   ├── main.py            ← Claude
│   └── models.py          ← Claude
└── tests/
    └── test_todos.py      ← Claude
```
