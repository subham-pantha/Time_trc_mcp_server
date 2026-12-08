# TimeTrack

TimeTrack is a small time-entry application built with FastAPI and SQLite. It provides a browser interface for logging hours and viewing project summaries, plus an MCP server that lets AI assistants access the same data.

## Requirements

- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/)

## Run the Application

From this directory:

```powershell
uv sync
uv run uvicorn main:app --reload
```

Open:

- Website: <http://127.0.0.1:8000>
- MCP endpoint: <http://127.0.0.1:8000/mcp>

## Features

- Log employee time entries with a date, project, hours, and description
- View all entries
- View totals for each project
- Filter MCP timesheets by employee and date range
- Store data in `timetrack.db`

The database is initialized automatically. If it contains no entries, TimeTrack adds a small set of sample entries.
