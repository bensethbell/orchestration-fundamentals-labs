# Task Decomposition - Taskboard (reference)

A complete reference decomposition for Labs 4a and 4b. If you finished
your own in Lab 1, you may copy yours over this file instead.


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

**Description:** Make every task endpoint respect workspaces and roles. In
`app/routes.py`, every `/api/tasks` endpoint (list, create, edit, and a new
`DELETE /api/tasks/<id>`) takes the workspace from a `?workspace_id=` query
parameter. The current user comes from `identity.get_current_user_id()`
(already in the app: an `X-User-Id` header, or the session set by
`/login/<user_id>`). Role checks use `get_member_role()` from Unit 1. Add
small helpers to `app/db.py` only where needed (`get_user`, `delete_task`,
and a `workspace_id` filter on `list_tasks`), and don't change the schema.

**Acceptance criteria:**

| Request | Admin | Member | Not a member | No user |
|---|---|---|---|---|
| List tasks | 200 | 200 | 403 | 401 |
| Create a task | 201 | 201 | 403 | 401 |
| Edit a task they own | 200 | 200 | 403 | 401 |
| Edit someone else's task | 200 | 403 | 403 | 401 |
| Delete a task | 204 | 403 | 403 | 401 |

Other rules:

- A 403 response has no task data in its body.
- An unknown user id counts as no user (401).
- A request with no `?workspace_id=` gets 400.
- A task created without an `owner_id` is owned by its creator.
- Assigning a task (on create or edit) to someone who isn't a member of
  that workspace gets 400.
- A task that belongs to a different workspace than `?workspace_id=` gets
  404, so its existence doesn't leak.
- New tests in `tests/test_workspace_permissions.py` cover every row of the
  table and each rule above. Update `tests/test_tasks.py` so its four tests
  run as an admin inside a workspace; they still check the same things.

**Depends on:** Unit 1 (the workspace tables and `get_member_role`).

**Blocks:** nothing. It shares `app/routes.py` with Unit 3 (keep to the
`/api/tasks` handlers), and the `create_task`/`update_task` functions in
`app/db.py` with Unit 4 (change only their signatures and SQL).

**Verify:** `python -m unittest discover -s tests -v`, then one curl per
table row, for example:

```
curl -i "http://localhost:5001/api/tasks?workspace_id=1" -H "X-User-Id: 3"
```

should return 403 (Grace isn't in Engineering), and the same request with
no header should return 401.

## Unit 3 — Frontend workspace switcher

**Description:** Let a logged-in user see their workspaces and switch
between them. Add `GET /api/my-workspaces` to `app/routes.py`, returning
`list_workspaces_for_user()` for the current user (401 if nobody is logged
in). Change `index()` in `app/routes.py` and `app/templates/index.html` so
the page shows who is logged in, a list of links to the user's workspaces
(`/?workspace_id=<id>`), and only the selected workspace's tasks. With no
`workspace_id` in the URL, select the user's first workspace. The current
user comes from `identity.get_current_user_id()`, set by visiting
`/login/<user_id>`.

**Acceptance criteria:**

- Logged in as Ada (`/login/1`), the page lists Engineering and Marketing
  with her role in each, and shows Engineering's tasks by default.
- `/?workspace_id=2` shows only Marketing's tasks; a task in Engineering
  is not on the page.
- Logged in as Grace (`/login/3`), who is in no workspace, the page shows
  "You're not in a workspace yet" (status 200, not an error).
- With nobody logged in, the page says how to log in (status 200).
- A `workspace_id` in the URL that isn't one of the user's workspaces shows
  a "not a member" message and no tasks.
- `GET /api/my-workspaces` returns the user's workspaces with their role,
  and 401 with nobody logged in.
- Tests in `tests/test_frontend.py` cover the cases above using the Flask
  test client.

**Depends on:** Unit 1 (`list_workspaces_for_user`, and the
`workspace_id` column for filtering tasks).

**Blocks:** nothing. It shares `app/routes.py` with Unit 2: touch only
`index()` and the new `/api/my-workspaces` route.

**Verify:** `python -m unittest discover -s tests -v`, then in a browser:
`/login/1` then `/` (switcher, Engineering selected), `/?workspace_id=2`
(Marketing only), and `/login/3` then `/` (empty state).

## Unit 4 — Assignment notifications

**Description:** Notify a user when a task is assigned to them. Add
`app/notifications.py` with `notify(user, task)`, which logs (doesn't
send email) a line like `Notifying ada@example.com: assigned to 'Ship the
feature'` at INFO level on a module logger (`logging.getLogger(__name__)`);
`run.py` already prints INFO lines. Call it from `create_task` (when the
task has an owner) and `update_task` (when `owner_id` changes) in
`app/db.py`.

**Acceptance criteria:**

- Creating a task with an owner logs one notification, to that owner's
  email.
- Changing a task's `owner_id` to a different user logs one notification,
  to the new owner.
- No notification when a task has no owner, when an edit doesn't touch
  `owner_id`, or when `owner_id` is set to the user who already owns it.
- `notify()` only logs; no real email, no new dependencies.
- New tests in `tests/test_notifications.py` cover each case above, using
  `self.assertLogs("app.notifications", level="INFO")` (and
  `assertNoLogs` for the cases that shouldn't notify).

**Depends on:** Unit 1 (users and tasks exist; nothing workspace-specific
is needed).

**Blocks:** nothing. It shares `create_task` and `update_task` in
`app/db.py` with Unit 2: add only the notify calls there, after the
database write.

**Verify:** `python -m unittest discover -s tests -v`, then run
`python run.py`, create or reassign a task with curl, and look for the
`Notifying ...` line in the server's terminal.

## Dependency graph

```
Unit 1 (schema)
   |
   +--> Unit 2 (API & permissions)     \
   +--> Unit 3 (frontend switcher)      >  independent of each other
   +--> Unit 4 (notifications)         /
```

Unit 1 is strictly sequential. Units 2, 3, and 4 don't depend on each
other, so they can run in parallel worktrees. They do share two files:

- `app/routes.py`: Unit 2 changes the `/api/tasks` handlers; Unit 3 changes
  `index()` and adds `/api/my-workspaces`.
- `app/db.py`: Unit 2 changes `create_task`/`update_task`'s signatures and
  SQL; Unit 4 adds notify calls to the same two functions.

Merge Units 3 and 4 first, then Unit 2, and check `create_task` and
`update_task` by hand afterwards: they should have both Unit 2's workspace
changes and Unit 4's notify calls.

## Open questions worth surfacing (and a reasonable resolution for each)

- **What happens to a task when its owner is removed from the workspace?**
  Reasonable default: the task's `owner_id` is cleared (set to null) rather
  than the task being deleted or the removal being blocked.
- **Can a user with zero workspaces still use the app?** Reasonable
  default: yes, they see an empty state prompting them to be invited to a
  workspace, rather than an error page.
- **Can a member reassign their own task to someone else?** Reasonable
  default: yes, as long as the new owner is a member of the workspace;
  they're allowed to edit tasks assigned to them, and the owner is part of
  the task.
- **Which workspace does the page show first?** Reasonable default: the
  user's first workspace by name, until they pick another.
