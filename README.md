# Task Manager

A small Flask app for tracking personal tasks. Each task has a category, due date and status. Sign in to move your own tasks from **To Do** to **In Progress** and **Done**.

## How it works

- [app.py](app.py) defines the Flask routes, SQLAlchemy models and Flask-Login session handling. The dashboard filters tasks by the signed-in user's ID.
- [The dashboard template](templates/dashboard.html) renders the task list and its actions. [The edit form](templates/edit_task.html) handles changes to a task.
- [config.py](config.py) configures a local SQLite database. Running the app creates missing tables.

## Run a fresh demo

Use Python 3.11 or newer. For a fresh local database, check out the source, templates and styles in a new directory. The following commands leave the repository's existing instance files out of the working tree.

```sh
git clone --sparse https://github.com/callmeHeinHtet/task_manager.git
cd task_manager
git sparse-checkout set static templates
python -m venv .venv
```

Activate the virtual environment with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS and Linux. Then run the following commands.

```sh
python -m pip install -r requirements.txt
python app.py
```

Visit [localhost:5000](http://localhost:5000). Use fictional accounts and sample tasks. The development server runs with debugging enabled. Keep it local and leave the generated database, virtual environment and local configuration out of commits.

## Check the workflow

1. Register a demo account and add a task called **Review notes** with a due date.
2. Start the task, edit its category and mark it done.
3. Reload the page and confirm that its new category and status persist.
4. Sign out and register a second demo account. Its dashboard should start empty.
