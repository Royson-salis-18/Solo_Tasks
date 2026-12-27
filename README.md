# Solo Tasks

A gamified, cyberpunk-themed task manager built with **Flask** and vanilla **HTML/CSS/JavaScript**, turning everyday to-dos into "quests" with live level progression, power-rank badges (`E` through `S`), and an interactive neon grid background.

---

## Use Case & How It Works

Solo Tasks provides a lightweight, single-page quest board backed by a Flask REST API. Every task you add and complete updates your player stats in real time:

1. **Initial Load (`GET /`)**: Flask serves `templates/index.html` along with `static/styles.css` and `static/script.js`. On `DOMContentLoaded`, `script.js` calls `GET /tasks` to populate the quest list, total/completed counters, level bar, and power rank.
2. **Adding Quests (`POST /add`)**: Enter a task in `#todo-input` and press `Enter` or click **ADD**. The backend validates non-empty text, assigns an incremental `id`, stores `{ id, text, completed: false }` in memory, and returns the created task.
3. **Completing & Deleting (`PUT /tasks/<id>`, `DELETE /tasks/<id>`)**:
   - Clicking a task's text toggles its `completed` state via `PUT /tasks/<id>` and recalculates your level and power rank.
   - Clicking the trash button fades the item out and removes it via `DELETE /tasks/<id>`.
4. **Client-Side Filtering**: Filter buttons (**ALL**, **ACTIVE**, **COMPLETED**) toggle task visibility directly in the DOM using `data-completed` attributes.
5. **Gamification Mechanics**:
   - **Level**: `max(1, floor(completed / 5) + 1)` — every 5 completed tasks advances you 1 level, with a live progress bar (`(completed % 5) / 5 * 100%`). Reaching Level 5+ adds the `.high-level` class to the main container.
   - **Power Rank**: `E`, `D`, `C`, `B`, `A`, `S` — computed from `floor(level / 2)` (capped at `S`).
6. **Interactive Background Grid (`#bg-grid`)**: Responsive square tiles (`56px` desktop, `32px` tablet, `18px` mobile) react to cursor movement with a neon active cell, an 8-step fading trail, and 4-way neighbor displacement.

---

## Architecture & Visuals

![Solo Tasks Architecture](docs/architecture.svg)

```mermaid
sequenceDiagram
    participant U as User / Browser
    participant JS as static/script.js
    participant API as app.py (Flask)
    participant Mem as tasks = [] (In-Memory)

    U->>API: GET /
    API-->>U: templates/index.html + static assets
    JS->>API: GET /tasks
    API->>Mem: Read tasks
    API-->>JS: JSON task list
    U->>JS: Add task & press Enter / ADD
    JS->>API: POST /add { task }
    API->>Mem: Append { id, text, completed: false }
    API-->>JS: { status: "ok", task }
    U->>JS: Click task text to complete
    JS->>API: PUT /tasks/<id> { completed }
    API->>Mem: Update task.completed
    API-->>JS: { status: "ok", task }
```

---

## API Endpoints

| Method | Endpoint | Request Body | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | — | Serves the main `index.html` interface |
| `GET` | `/tasks` | — | Returns the JSON array of all current tasks |
| `POST` | `/add` | `{"task": "string"}` | Creates a new task (`400` if empty) |
| `PUT` | `/tasks/<int:task_id>` | `{"completed": boolean}` | Updates completion status (`404` if not found) |
| `DELETE` | `/tasks/<int:task_id>` | — | Deletes a task by ID (`404` if not found) |

---

## Tech Stack

- **Backend**: Python, Flask `2.3.3`, Flask-CORS `4.0.0`, Gunicorn
- **Frontend**: HTML5 (`templates/index.html`), CSS3 (`static/styles.css`), Vanilla JavaScript ES6+ (`static/script.js`)
- **UI Assets**: Font Awesome `6.4.0` (CDN), Google Fonts (`Rajdhani`, `Orbitron`)

---

## Repository Structure

```text
Solo_Tasks/
├── app.py                  # Flask server, CORS setup, and REST routes
├── data.json               # Sample JSON task fixture (not loaded by app.py)
├── requirements.txt        # Python dependencies (Flask, Flask-CORS, gunicorn)
├── docs/
│   └── architecture.svg    # System architecture & data-flow diagram
├── static/
│   ├── script.js           # Fetch CRUD, filtering, gamification, and #bg-grid effects
│   └── styles.css          # Cyberpunk neon styling and responsive grid rules
└── templates/
    └── index.html          # Main application template
```

> **Note**: `app.py` stores tasks in an in-memory Python list (`tasks = []`), so tasks reset when the server restarts. `data.json` is present as a sample data file only.

---

## Setup & Usage

### Prerequisites
- Python 3.x and `pip`

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/Royson-salis-18/Solo_Tasks.git
cd Solo_Tasks
pip install -r requirements.txt
```

### 2. Run Locally (Development)

```bash
python app.py
```

Flask starts in debug mode on `http://127.0.0.1:5000` (default port `5000`).

### 3. Run with Gunicorn (Production)

```bash
gunicorn app:app --bind 0.0.0.0:5000
```
