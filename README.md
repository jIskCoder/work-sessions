# Work Sessions

[![Tests](https://github.com/jIskCoder/work-sessions/actions/workflows/tests.yml/badge.svg)](https://github.com/jIskCoder/work-sessions/actions/workflows/tests.yml)

A small, free, self-hosted time-tracking board with a report dashboard — a local
alternative to a monday.com time-tracking board. It runs on your own machine with
nothing but Python's standard library. Your data stays in one SQLite file.

![Report](docs/report-light.png)

## Features

- **Board** grouped like monday — edit every field in place: name, group, start/end
  date and hour, priority, project, task, status.
- **▶ / ■ timer** on every row — one at a time. Pressing ▶ while another timer runs shows that
  item and asks whether to switch. The running timer is always shown in the header, with a stop
  button. Live totals for today and this week.
- **Day timeline:** every timer session for a day on a time axis, one row per item, coloured by
  project. Gaps (5 min or more) are hatched and overlaps marked; click a gap to log time to an
  item (or a new one), click a bar to edit that session.
- **Views:** Main table · Today · This week · Last week · Next week · Last month · By task,
  with search and status / project filters. A period tab shows items that started *or* had
  time logged in that period; **This week** also carries over every open item until it's
  Done, and **Today** shows the same open items (Done hidden).
  Inside each group, items are sorted by **priority** (Critical → Low) by default; the
  Sort menu also offers board order or newest start date, and remembers your choice.
- **Projects & tasks:** each task belongs to a project, and choosing a task on an item fills in
  its project (like monday's linked Projects / Tasks boards). Type a new task or project name
  on any item to add it. The **Projects & tasks** tab manages the lists — project status and
  timeline, which project a task belongs to, renames (applied to every item), add and delete.
- **Weekly repeating groups:** click **↻ Repeat weekly** on a group header (e.g. regular
  meetings). At the start of each week its previous week's items are copied into the new
  week — same day, time, project and task, not started, no tracked time. Names already in the
  new week aren't duplicated, and each week is filled only once.
- **Merge items:** tick the checkbox on two or more rows (across groups and tabs), then
  **Merge…** in the bar at the bottom and choose the item to keep. It gets all the others'
  timer sessions, notes, subitems and tracked time, and its dates span them all (earliest
  start, latest end); the others are removed. A backup of the database is saved to
  `data/backups/` first.
- **Item details:** full time log (edit or add sessions by hand), subitems, notes,
  duplicate, delete, plus any extra columns brought in from an import.
- **Report:** today / week / month totals, hours-by-project donuts for this week,
  last week, this month and last month, month-by-month stacked bars for this year and
  last year, and a table view.
  By default each timer session counts on the day it was *logged*; you can switch to counting
  a task's whole time in the period its *start date* falls in (monday.com's dashboard rule).
- **Import** any monday.com board exported to Excel, including the time-tracking log,
  updates and subitems — columns are detected automatically.
- **CSV export** of items and of the full time log. Daily database backups.
- Light and dark mode. Works offline. Listens on `127.0.0.1` only, and refuses requests
  from other websites open in your browser (Origin / Host checks).

![Board](docs/board-dark.png)

![Projects & tasks](docs/projects-light.png)

## Quick start

Requires Python 3.8+ (on macOS, `python3` comes with the Command Line Tools).

```bash
git clone <this repo> work-sessions
cd work-sessions
python3 app.py --demo        # try it with generated sample data
python3 app.py               # start your own (empty) board
```

On macOS you can also double-click **`Start Work Sessions.command`**
(the first time, right-click → Open to get past Gatekeeper).

### Dock icon (macOS)

Build a real app with its own icon that you can keep in the Dock:

```bash
./macos/make-mac-app.sh          # creates ~/Applications/Work Sessions.app
```

Open it once from `~/Applications` (in Finder, **Go → Go to Folder…** → `~/Applications`),
then right-click its Dock icon → **Options → Keep in Dock**. It behaves like other apps:

- Opening it starts the server (if it isn't already running) and shows the board in your
  browser — an already-open Work Sessions tab is brought to the front rather than opening
  another. No Terminal window.
- A dot under the Dock icon means it's running; clicking the icon shows the board again.
- **Quit** (Dock menu or ⌘Q) stops the server. If the server stops some other way
  (`./macos/stop.sh`, a crash), the app quits by itself within 30 seconds.
- The first time, macOS asks whether Work Sessions may control your browser — that's what
  lets it switch to the open tab (Safari and Chromium-based browsers).

Server output goes to `data/app.log`. Rebuilding keeps the
previous app in `data/previous-builds/` as `*.app.previous` (git-ignored, and not treated
as an app by macOS — rename it to `Work Sessions.app` to restore it). If you move the
repo, run the script again.

## Moving from monday.com

1. In monday, open the board → **⋯** → **More actions** → **Export board to Excel**.
2. Import it (openpyxl is only needed for this step):

```bash
pip3 install openpyxl
python3 import_monday.py ~/Downloads/My_Board_1234567890.xlsx --dry-run   # check the column mapping
python3 import_monday.py ~/Downloads/My_Board_1234567890.xlsx
python3 app.py
```

If your work board links to separate **Projects** and **Tasks** boards (monday "connect boards"
columns), export those boards too and pass them, so each task keeps its project and each project
its status and timeline:

```bash
python3 import_monday.py My_Work_Sessions.xlsx --projects My_Projects.xlsx --tasks My_Tasks.xlsx
# or, to add/refresh just the lists in a database you've already imported:
python3 import_monday.py --projects My_Projects.xlsx --tasks My_Tasks.xlsx
```

Without them, the lists are built from your items (a task's project is the one it's used with most).

The importer:

- keeps every item in its monday group, with each item's tracked total exactly as monday had it;
- reads the **Time tracking** sheet so every timer session keeps its real date and time;
- turns **updates** into notes and keeps **subitems**;
- writes `data/config.json` with your board's title, groups, statuses, priorities and
  column names, so the app looks like your board.

Columns are matched by header name (`Start Date`, `Start Hour`, `End Date`, `End Hour`,
`Priority`, `Status`, `Time tracking`, `Item ID`, and the first headers containing
"project" and "task"). Override any of them:

```bash
python3 import_monday.py export.xlsx --map project="Client" --map task="Workstream"
```

Other columns are kept per item and shown read-only in the item's details.

## Configuration

Settings live in `data/config.json` (see [`config.example.json`](config.example.json)
for every option). Anything you leave out uses the default.

| Key | What it does |
| --- | --- |
| `title` | Name shown in the header and browser tab |
| `port` | Local port (default 8765) |
| `week_starts` | `"monday"` or `"sunday"` |
| `labels.project`, `labels.task` | Column names for the two category fields |
| `groups`, `default_group` | Board groups, and where new items go |
| `statuses` | `[{"name", "tone"}]` — tone is `neutral`, `warning`, `success` or `critical` |
| `default_status`, `start_status`, `done_status` | New items; set when a timer starts; marks done (stops timers, stamps end date) |
| `priorities`, `default_priority` | `[{"name", "tone"}]` — tone is `critical`, `high`, `moderate` or `low` |
| `project_statuses` | Statuses for projects and tasks — tone adds `info` to the status tones |
| `report_basis` | Default report rule: `"logged"` (default) or `"start"` |
| `history_year_from_month` | First month on the previous-year chart (1–12) |

## Your data

Everything is in the `data/` folder (git-ignored):

- `worksessions.db` — the SQLite database (open it with any SQLite tool)
- `config.json` — your settings
- `backups/` — one copy of the database per day the app is started

Use `--data /some/folder` or `WORKSESSIONS_DATA=/some/folder` to keep data elsewhere,
for example in a cloud-synced folder. Only run one copy of the app against a database at a time.

## Development

```bash
python3 -m unittest discover -s tests
```

To generate a local HTML coverage report, install the development dependency in a
virtual environment, then run the coverage target. The report is written to
`coverage-report/index.html`.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-dev.txt
make coverage
```

`requirements-dev.txt` also installs openpyxl, which the importer tests need; without it
those tests are skipped.

`app.py` is the whole server (standard-library `http.server` + `sqlite3`);
`static/index.html` is the whole front end (vanilla JS + Chart.js, vendored under its MIT licence).

### Continuous integration

Every pull request and every push to `main` runs [`.github/workflows/tests.yml`](.github/workflows/tests.yml):
the test suite with coverage (fails under 80%) on Ubuntu with Python 3.9, 3.12 and 3.13 and on macOS.
The coverage table appears on each run's summary page, and the HTML report is attached as an
artifact. [`.github/workflows/shell.yml`](.github/workflows/shell.yml) runs `bash -n` and ShellCheck
on the shell scripts, only when one of them changes. Run either by hand from the **Actions** tab.

## Acknowledgement

This project was vibe coded with [Claude](https://claude.ai) (Anthropic): the app,
the monday.com importer, the tests and this README were written by Claude through
conversation, then reviewed and tested on real data.

## Licence

MIT. Not affiliated with or endorsed by monday.com.
