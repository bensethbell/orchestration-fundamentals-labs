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

*Written for you, like Unit 1. Read it, then write Units 3 and 4 yourself.*

**Description:** Make every task endpoint respect workspaces and roles. In
`app/routes.py`, every `/api/tasks` endpoint (list, create, edit, and a new
`DELETE /api/tasks/<id>`) takes the workspace from a `?workspace_id=` query
parameter. The current user comes from an `X-User-Id` request header, or,
if there is no header, from `session["user_id"]` (which the page's login
route sets). Role checks use `get_member_role()` from Unit 1. Add small
helpers to `app/db.py` only where needed (`get_user`, `delete_task`, and a
`workspace_id` filter on `list_tasks`), and don't change the schema.

**Acceptance criteria:**

- No identified user (no header, no session, or an unknown id) gets 401.
- A user who isn't a member of the workspace gets 403, with no task data
  in the response body.
- Admins can list, create, edit any task, and delete (204).
- Members can list and create, and can edit only tasks assigned to them;
  editing someone else's task or deleting any task gets 403.
- A task created without an `owner_id` is owned by its creator. Assigning a
  task to someone who isn't a member of that workspace gets 400.
- A task that belongs to a different workspace than `?workspace_id=` gets
  404.
- New tests in `tests/test_workspace_permissions.py` cover each rule above.
  Update `tests/test_tasks.py` so its four tests run as an admin inside a
  workspace; they still check the same things.

**Depends on:** Unit 1 (the workspace tables and `get_member_role`).

**Blocks:** nothing. It shares `app/routes.py` with Unit 3 and the
`create_task`/`update_task` functions in `app/db.py` with Unit 4, so expect
to check those by hand when merging.

**Verify:** `python -m unittest discover -s tests -v`, then the curl steps
in Lab 3's "Demo it" section.

## Unit 3 — Frontend workspace switcher

**Description:** (2–4 sentences: what the user sees on the page, how they
switch workspaces, how the page knows which workspace is selected, and
which files you expect to touch. The page also needs a way to log in: Lab
3's demo opens `/login/<user_id>`, which should remember that user in
`session["user_id"]`, the same key Unit 2 reads.)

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
