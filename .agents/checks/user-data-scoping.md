---
files:
  - "backend/main.py"
  - "backend/database.py"
  - "backend/auth.py"
  - "backend/schema.sql"
---

# Every read and write of user health data is scoped to the signed-in user

Chat sessions, chat messages, reminders and health records are private medical data. Every query on them must be limited to the caller's `user_id` **and** `workplace_id`, both taken from `get_current_user` (the JWT), never from the request body, path or query string.

This requirement is broken when a change:

- adds or edits a function in `backend/database.py` that selects, updates or deletes rows in `chat_sessions`, `reminders` or `health_records` without filtering on both `user_id` and `workplace_id`. The one exception is `get_chat_session_by_id`, which must stay unscoped (selecting by session id alone in both backends) as long as its result is used only to detect a session id collision, as described below;
- scopes the Supabase branch (`.eq("user_id", ...)`, `.eq("workplace_id", ...)`) but not the SQLite branch (`WHERE ... AND user_id = ? AND workplace_id = ?`), or the reverse. Both backends must apply the same filters;
- reads or writes `chat_messages` for a `session_id` without first confirming the session belongs to the caller, for example with `get_chat_session(sid, current_user["id"], current_user["workplace_id"])`;
- reuses a client-supplied `session_id` that belongs to another user instead of issuing a new one. `get_chat_session_by_id` is unscoped and exists only to detect this collision; its result must never be returned to the client or used to read or write messages;
- adds a data endpoint in `backend/main.py` without `Depends(get_current_user)`, or passes an identifier from the request in place of `current_user["id"]` / `current_user["workplace_id"]`.

It matters because a missing filter returns or deletes another patient's chats, vitals or medication reminders, and nothing else in the app would show it.

Incorrect: the record is deleted by id alone, so any signed-in user can delete anyone's record.

```python
def delete_health_record(record_id: int, user_id: str, workplace_id: str) -> None:
    if USING_SUPABASE:
        get_supabase().table("health_records").delete().eq("id", record_id).execute()
        return
    with get_connection() as conn:
        conn.execute("DELETE FROM health_records WHERE id = ?", (record_id,))
```

Correct: both backends filter on the id, the owner and the workplace.

```python
def delete_health_record(record_id: int, user_id: str, workplace_id: str) -> None:
    workplace_id = normalize_workplace_id(workplace_id)
    if USING_SUPABASE:
        get_supabase().table("health_records").delete().eq("id", record_id).eq("user_id", user_id).eq(
            "workplace_id", workplace_id
        ).execute()
        return
    with get_connection() as conn:
        conn.execute(
            "DELETE FROM health_records WHERE id = ? AND user_id = ? AND workplace_id = ?",
            (record_id, user_id, workplace_id),
        )
```

Incorrect: messages are listed without checking who owns the session.

```python
@app.get("/api/sessions/{sid}/messages")
def get_messages(sid: str, current_user: dict = Depends(get_current_user)):
    return list_chat_messages(sid, current_user["workplace_id"])
```

Correct: confirm ownership first, then list.

```python
    session = get_chat_session(sid, current_user["id"], current_user["workplace_id"])
    if not session:
        raise HTTPException(status_code=404, detail="Session not found.")
    return list_chat_messages(sid, current_user["workplace_id"])
```
