# Todo App

A small to-do list web app built with Flask and SQLite. Built during my
training at MSIT (Master School Institute of Technology).

The starting point was a flat project provided in the course. My task was to
reorganize it into a clean package structure and update the code so that
everything still works.

![Screenshot](docs/todo-screenshot.png)

## Features

- Add, complete and delete to-dos
- To-dos are stored in a SQLite database
- Every action is logged to a CSV file (a JSON logger is included as well)

## Structure

```
todo-app/
    database/       database access (SQLite, optional MySQL)
    log/            loggers for CSV and JSON
    data/           runtime data: database and log files (not in git)
    templates/      HTML template
    static/         CSS and logo
    docs/           screenshot
    main.py         Flask app and routes
```

File paths are built from each module's own location (`__file__`), so the
app finds its data no matter which folder it is started from.

## Setup

1. Create a virtual environment in the project folder and activate it:

       python -m venv .venv
       source .venv/bin/activate      # Windows: .venv\Scripts\activate

2. Install the dependencies:

       pip install -r requirements.txt

3. Start the app:

       python main.py

   Then open http://127.0.0.1:5000 in your browser.
