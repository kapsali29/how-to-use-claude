# Todo API

## Τι θέλω
Ένα απλό REST API για διαχείριση todos.

## Endpoints
- GET    /todos        → λίστα όλων των todos
- POST   /todos        → δημιουργία todo (title υποχρεωτικό)
- GET    /todos/{id}   → ένα todo
- PUT    /todos/{id}   → ενημέρωση (title, done)
- DELETE /todos/{id}   → διαγραφή
- GET    /health       → {"status": "ok"}

## Todo
- id: int (αυτόματο)
- title: string, 1–200 χαρακτήρες
- done: bool, default false

## Συμπεριφορά
- Αν δεν υπάρχει το id → 404
- Λάθος input → 422
- POST επιστρέφει 201, DELETE επιστρέφει 204

## Εκτός scope
- Όχι βάση δεδομένων (αποθήκευση στη μνήμη)
- Όχι authentication
