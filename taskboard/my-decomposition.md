# Task Decomposition - Taskboard


## Unit 1 — Workspace and membership schema

**Description:** Add the data model that everything else depends on. In
`app/db.py`, add a `workspace` table (`id`, `name`) and a
`workspace_member` join table (`workspace_id`, `user_id`, `role`, where
`role` is `admin` or `member`), following the existing style — plain
`sqlite3`, schema in the `SCHEMA` string, accessor functions below it, no
ORM. Add a nullable `workspace_id` column to the existing `task` table so
current rows don't break. `taskboard.db` already exists, so `init_db()`
must also add the column to existing databases: if `task` has no
`workspace_id` column, run `ALTER TABLE task ADD COLUMN workspace_id
INTEGER`. Add accessor functions: `create_workspace(name)`,
`add_member(workspace_id, user_id, role)`,
`list_workspaces_for_user(user_id)`, `get_member_role(workspace_id,
user_id)`.

**Acceptance criteria:**
- `SCHEMA` defines `workspace` and `workspace_member`, and `task` gains a
  nullable `workspace_id` column.
- All four existing tests in `tests/test_tasks.py` still pass unmodified.
- `create_workspace`, `add_member`, `list_workspaces_for_user`, and
  `get_member_role` all exist and behave as named (e.g.
  `get_member_role` returns `None` for a non-member rather than raising).
- A new `tests/test_workspaces.py` covers: creating a workspace, adding a
  member with a role, listing workspaces for a user who belongs to
  several, and confirming a non-member gets no role back.
- No changes to `app/routes.py` or templates in this unit — scope stays in
  `app/db.py` and its test file.
- Against the existing `taskboard.db` (without deleting it), existing tasks
  are kept, `task` has a `workspace_id` column, and `python seed_demo.py`
  runs cleanly and reports the Engineering and Marketing workspaces.

**Depends on:** nothing — this is the foundation.
**Blocks:** Units 2, 3, and 4 — none of them can be written against real
tables until this lands.

**Verify:** `python -m unittest discover -s tests -v` — expect the
original 4 tests plus the new workspace tests, all green. Then, against the
existing database:

```
python seed_demo.py
python -c "import sqlite3; print([r[1] for r in sqlite3.connect('taskboard.db').execute('PRAGMA table_info(task)')])"
```

`seed_demo.py` should report the Engineering and Marketing workspaces, and
the column list should end with `workspace_id`.

## Unit 2 — API & permission enforcement

**Description:** (2–4 sentences: which endpoints change, how a request
says which workspace it's for, how the app knows who is asking, and which
files you expect to touch.)

**Acceptance criteria:** Fill in the `?` cells with the status code each
caller should get, then add any rules the table doesn't cover (for
example: who owns a task created without an owner? What happens if a task
is assigned to someone outside the workspace?).

**Status codes used here** (the number an HTTP API sends back to say how
the request went):

| Code | Name | Use it when |
|---|---|---|
| 200 | OK | It worked, and the response has the result |
| 201 | Created | It worked, and something new was created |
| 204 | No Content | It worked, and there's nothing to send back (e.g. a delete) |
| 400 | Bad Request | The request itself is invalid (missing or wrong data) |
| 401 | Unauthorized | The app doesn't know who is asking (no user given) |
| 403 | Forbidden | The app knows who is asking, and they aren't allowed to do this |
| 404 | Not Found | The thing asked for doesn't exist |

401 and 403 are easy to mix up: 401 means "who are you?", 403 means "I know
who you are, and the answer is no."

| Request | Admin | Member | Not a member | No user |
|---|---|---|---|---|
| List tasks | 200 | 200 | ? | 401 |
| Create a task | 201 | 201 | ? | ? |
| Edit a task they own | 200 | 200 | ? | ? |
| Edit someone else's task | 200 | ? | ? | ? |
| Delete a task | 204 | ? | ? | ? |

Other rules:
-
-

**Depends on:** (Which unit must land first, and what does this unit use
from it?)
**Blocks:** (Does anything wait on this? Which files does it share with
other units?)

**Verify:** (How will *you* check it? Hint: each table row is one curl
command.)

## Unit 3 — Frontend workspace switcher

**Description:** (2–4 sentences: what the user sees on the page, how they
switch workspaces, how the page knows which workspace is selected, and
which files you expect to touch.)

**Acceptance criteria:** (3–5 things you could check by looking at the
page or running a test. Think about the edge cases too: a user in no
workspace, a user who isn't logged in, a workspace in the URL that isn't
theirs.)
-
-
-

**Depends on:** (Which unit must land first, and what does this unit use
from it?)
**Blocks:** (Does anything wait on this? Which files does it share with
other units?)

**Verify:** (How will *you* check it? Which users would you log in as, and
what should each one see?)

## Unit 4 — Assignment notifications

**Description:** (2–4 sentences: what triggers a notification, what
"sending" it means in this app, where the hook goes, and which files you
expect to touch.)

**Acceptance criteria:** (3–5 things a test could check. Cover when it
*should* notify and when it *shouldn't*: no owner, the same owner again,
an edit that doesn't change the owner.)
-
-
-

**Depends on:** (Which unit must land first, and what does this unit use
from it?)
**Blocks:** (Does anything wait on this? Which files does it share with
other units?)

**Verify:** (How will *you* check it? Where would you look to see that a
notification happened?)
