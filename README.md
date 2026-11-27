<p align="center">
  <h1 align="center">ATTENOVA — Student Attention Monitoring System</h1>
  <p align="center">
    <strong>Real-time, privacy-first, browser-based AI attention tracking and classroom analytics</strong>
  </p>
  <p align="center">
    <a href="#what-is-attenova">About</a> •
    <a href="#languages--tech-stack">Languages &amp; Tech Stack</a> •
    <a href="#project-structure--file-guide">File Guide</a> •
    <a href="#how-it-works-end-to-end">How It Works</a> •
    <a href="#database--api-reference">Database &amp; API</a> •
    <a href="#quick-start">Quick Start</a> •
    <a href="#license--attribution">License</a>
  </p>
</p>

---

## What Is ATTENOVA?

**ATTENOVA** is a full-stack **Student Attention Monitoring System** built as a monorepo with four integrated web surfaces:

1. **Control Hub (`/`)** — Landing page, student quick-join form, and Admin readiness console (`/hub/admin.html`).
2. **Student Client (`/student`)** — Zero-install browser webcam analyzer powered by Google MediaPipe FaceMesh that computes attention, gaze, head pose, blink rate, drowsiness, yawns, and emotion locally on the student's device.
3. **Teacher Dashboard (`/teacher`)** — Real-time classroom monitoring with live student cards, 6 interactive Chart.js visualizations, live alerts, automated teaching recommendations, built-in **Demo Mode** (`DEMO01`), and a **Post-Session Analytics** report (`analytics.html`) with CSV and PDF export.
4. **Backend Server (`apps/api`)** — Node.js + Express + Socket.IO + SQLite server that serves all frontends, manages live sessions over WebSockets, aggregates class summaries, and persists 5-second student snapshots to disk.

### Privacy-First Design
- **No video or audio leaves the student's browser.** All computer vision runs locally on the student's machine using WebAssembly/WebGL via MediaPipe FaceMesh.
- Only lightweight JSON telemetry summaries (numerical scores, gaze percentages, head pose angles, emotion labels, and alert flags) are sent every 5 seconds over Socket.IO.

---

## Screenshots

### Control Hub — Landing Page
<p align="center">
  <img src="docs/screenshots/landing-page.png" alt="ATTENOVA Landing Page" width="100%"/>
</p>

### Teacher Dashboard — Live Session Monitoring
<p align="center">
  <img src="docs/screenshots/teacher-dashboard.png" alt="Teacher Dashboard" width="100%"/>
</p>

### Student Client — Real-time Attention Tracking
<p align="center">
  <img src="docs/screenshots/student-monitoring.png" alt="Student Monitoring Interface" width="100%"/>
</p>

### Student Join — Session Entry
<p align="center">
  <img src="docs/screenshots/student-join.png" alt="Student Join Session" width="100%"/>
</p>

---

## Languages & Tech Stack

This project is written in **HTML5, CSS3, JavaScript (ES Modules in the browser & CommonJS in Node.js), and SQL (SQLite)** — with zero frontend bundler/transpiler required.

### Programming Languages Breakdown

| Language | Where Used | Purpose |
|---|---|---|
| **JavaScript (ES6+ Modules)** | `apps/student/js/*.js`, `apps/teacher/js/*.js`, `apps/hub/js/main.js`, inline `<script>` in HTML | Client-side CV calculations, 5-second aggregation, Socket.IO clients, Chart.js rendering, post-session analytics, UI logic |
| **JavaScript (Node.js / CommonJS)** | `apps/api/server.js`, `apps/api/routes/sessions.js`, `apps/api/db/database.js` | Express HTTP/static server, REST API routes, Socket.IO `/student` and `/teacher` namespaces, Demo Mode simulator, SQLite queries |
| **HTML5** | `apps/hub/*.html`, `apps/student/*.html`, `apps/teacher/*.html` | Page structure, semantic layout, `<video>`/`<canvas>` elements for webcam mesh overlay |
| **CSS3** | `apps/hub/css/styles.css`, `apps/student/css/student.css`, `apps/teacher/css/dashboard.css` | Dark-theme UI, CSS Grid/Flexbox layouts, responsive styling, print-ready PDF styles |
| **SQL (SQLite dialect)** | `apps/api/db/database.js` | Relational schema (`sessions`, `students`, `snapshots`), indexes, WAL journal mode, prepared statements |
| **JSON & Markdown** | `package.json`, `apps/api/package.json`, `README.md`, `docs/*.md` | Monorepo configuration, npm lockfiles, architecture documentation |

### Libraries, Frameworks & Runtime Dependencies

| Layer | Technology / Package | Version / Source | Role in ATTENOVA |
|---|---|---|---|
| **Runtime** | Node.js & npm | `>= 18.0.0` (`package.json`) | Executes backend server and monorepo scripts |
| **Web Framework** | `express` | `^4.18.2` | Serves static frontends (`/`, `/hub`, `/student`, `/teacher`) and `/api/*` REST endpoints |
| **Real-Time WebSockets** | `socket.io` (server & CDN client) | `^4.7.4` | Bi-directional live telemetry (`/student` and `/teacher` namespaces) |
| **Database** | `better-sqlite3` | `^12.8.0` | Synchronous embedded SQLite database with WAL mode |
| **Computer Vision** | `@mediapipe/face_mesh` & `@mediapipe/camera_utils` | jsDelivr CDN | 468-landmark face mesh + 10 refined iris landmarks (`468–477`) in browser |
| **Data Visualization** | `chart.js`, `chartjs-plugin-datalabels` (`2.2.0`), `chartjs-plugin-annotation` (`3.0.1`) | jsDelivr CDN | Real-time sparklines, live dashboard charts, and post-session deep-dive charts |
| **Middleware & Utils** | `cors` (`^2.8.5`), `dotenv` (`^17.3.1`), `uuid` (`^9.0.0`) | npm (`apps/api`) | CORS origin control, `.env` loading, UUID v4 session ID generation |
| **Typography** | Inter font | Google Fonts CDN | UI typography across student and teacher apps |

---

## Project Structure & File Guide

```text
ATTENOVA/
├── LICENSE                         # Apache License 2.0 (retains upstream notice + Sujit ATTENOVA notice)
├── NOTICE                          # Apache 2.0 attribution and derivative work notice
├── README.md                       # Complete project documentation (this file)
├── .gitignore                      # Ignores .env, node_modules, dist/, *.db, logs
├── package.json                    # Root monorepo scripts (`setup`, `dev`, `start`, `dev:api`, etc.)
├── package-lock.json               # Root npm lockfile
├── docs/
│   ├── Documentation1.md           # Deep dive Part 1: Architecture, monorepo, backend API & DB
│   ├── Documentation2.md           # Deep dive Part 2: Student client CV pipeline & aggregation
│   ├── Documentation3.md           # Deep dive Part 3: Teacher dashboard, analytics, hub & demo mode
│   └── screenshots/                # UI screenshots used in README
└── apps/
    ├── api/                        # Backend Express + Socket.IO + SQLite application
    │   ├── .gitignore              # Ignores node_modules and SQLite DB/WAL/SHM files
    │   ├── package.json            # `@attenova/api` dependencies and scripts
    │   ├── package-lock.json       # API dependency lockfile
    │   ├── server.js               # Main server: static hosting, Socket.IO namespaces, Demo Mode
    │   ├── db/
    │   │   └── database.js         # SQLite initialization, WAL mode, tables, prepared statements
    │   └── routes/
    │       └── sessions.js         # REST endpoints for sessions, students, snapshots & summaries
    ├── hub/                        # Control Hub & Admin readiness surface
    │   ├── README.md               # Hub notes & planned enhancements
    │   ├── index.html              # Marketing landing page + student quick-join form
    │   ├── admin.html              # Admin console UI preview + live endpoint health checklist
    │   ├── css/styles.css          # Landing page & admin styles
    │   └── js/main.js              # Navigation, counter animations, endpoint health polling
    ├── student/                    # Student webcam monitoring client
    │   ├── index.html              # Two-field join page (Student Name + 6-char Session Code)
    │   ├── monitor.html            # Live webcam overlay, 8 metric cards, ring gauge & sparkline
    │   ├── css/student.css         # Student portal styling
    │   └── js/
    │       ├── faceAnalyzer.js     # MediaPipe FaceMesh CV pipeline + attention/emotion formulas
    │       ├── dataCollector.js    # 5-second interval statistics aggregator & alert generator
    │       └── socketClient.js     # Socket.IO `/student` client with offline queue buffering
    └── teacher/                    # Teacher analytics & monitoring application
        ├── index.html              # 3-column Live Teacher Dashboard
        ├── analytics.html          # Post-session analytics & printable PDF/CSV report page
        ├── css/dashboard.css       # Dark-theme dashboard & print styles
        └── js/
            ├── dashboard.js        # Session controls, Socket.IO handling, live alerts & recommendations
            ├── socketHandler.js    # Socket.IO `/teacher` wrapper + 15s connection health monitor
            ├── charts.js           # 6 live Chart.js visualizations & student click highlighting
            ├── studentGrid.js      # Left-sidebar student cards, spark bars & live data table
            └── analytics.js        # 60-column attention heatmap, comparative charts, CSV/PDF export
```

---

## How It Works (End-to-End)

```text
┌─────────────────────────┐   5s JSON Telemetry    ┌──────────────────────────────┐
│     Student Client      │ ─────────────────────► │       API Server (`apps/api`)│
│  (`apps/student/`)      │   Socket.IO `/student` │  Express + Socket.IO + SQLite│
│                         │ ◄───────────────────── │                              │
│ 1. Webcam (640x480)     │   join / session:ended │ • Session store (`Map`)      │
│ 2. MediaPipe FaceMesh   │                        │ • Class summary aggregation  │
│ 3. EAR / MAR / Gaze /   │                        │ • Snapshot storage (SQLite)  │
│    Head Pose / Emotion  │                        │ • REST API (`/api/sessions`) │
│ 4. 5s DataCollector     │                        └──────────────┬───────────────┘
└─────────────────────────┘                                       │
                                          Live Updates + Summaries │ REST Post-Session
                                          Socket.IO `/teacher`     │ Summary & Snapshots
                                                                  ▼
                                                   ┌──────────────────────────────┐
                                                   │     Teacher Dashboard        │
                                                   │      (`apps/teacher/`)       │
                                                   │                              │
                                                   │ • 4 Overview KPI cards       │
                                                   │ • 6 Real-time Chart.js plots │
                                                   │ • Student cards + data feed  │
                                                   │ • Alerts + Recommendations   │
                                                   │ • Post-session analytics     │
                                                   └──────────────────────────────┘
```

### 1. Student Computer Vision Pipeline (`apps/student/js/faceAnalyzer.js`)
For every webcam frame (`640x480`), `FaceAnalyzer` runs **MediaPipe FaceMesh** (`maxNumFaces: 1`, `refineLandmarks: true`, `minDetectionConfidence: 0.5`, `minTrackingConfidence: 0.5`) and computes 8 metric groups:

1. **Face Presence & Bounding Box:** Checks `results.multiFaceLandmarks`; if absent, increments `awayTimeSeconds` and resets `focusStreak`.
2. **Gaze & Iris Tracking:** Uses refined iris centers (`468` left, `473` right) relative to eye corners (`33`, `133`, `362`, `263`) and vertical eyelid span (`159`, `145`) to compute normalized `gazeX`, `gazeY`, `gazeDeviation`, and boolean `gazeOnScreen` (`avgIrisRelX` in `(0.35, 0.65)` and `|gazeY| < 0.4`).
3. **Head Pose Estimation:** Estimates `headPoseYaw`, `headPosePitch` (calibrated with `+30` offset), and `headPoseRoll` using nose tip (`1`), chin (`152`), and outer eye corners (`33`, `263`), classifying into 6 categories: `forward`, `looking_down`, `looking_left`, `looking_right`, `tilted`, or `looking_up`.
4. **Eye State, EAR, Blinks & Drowsiness:**
   - Computes **Eye Aspect Ratio (EAR)** on left eye `(33, 160, 159, 133, 145, 144)` and right eye `(362, 385, 386, 263, 374, 373)`.
   - Tracks a 10-frame ring buffer (`earBufferLeft`) to detect blinks (`prevEarL < 0.15` recovering to `currEarL > 0.25`) and calculates `blinkRate` (blinks/min), categorizing `< 8` (after 1 min) as `deep_focus`, `> 25` as `high_stress`, otherwise `normal`.
   - Computes `drowsinessScore` (`1.0` when both eyes have `EAR < 0.2`, otherwise `max(0, 0.4 - eyeOpennessAvg) * 2.5`).
5. **Mouth State & Yawn Detection (MAR):** Computes Mouth Aspect Ratio using vertical (`13`, `14`) over horizontal (`61`, `291`) lip landmarks; triggers `yawnDetected` when `mar > 0.5` persists for `> 1.5` seconds.
6. **Rule-Based Emotion Classification:** Scores 6 states (`focused`, `confused`, `bored`, `engaged`, `distracted`, `drowsy`) plus `neutral` fallback (brow distance `107`–`336`, head pose, eye openness, yawn, and `> 3s` distraction timer).
7. **Attention Score Formula (`0–100`):**
   ```text
   attentionScore = clamp(0, 100, round(
       (gazeOnScreen ? 35 : 0) +
       (headPoseCategory === 'forward' ? 25 : 0) +
       (1 - drowsinessScore) * 20 +
       (1 - min(1, gazeDeviation)) * 10 +
       ((emotion === 'focused' || emotion === 'engaged') ? 10 : 0)
   ))
   ```
   - Categories: `>= 80` `highly_focused`, `>= 60` `focused`, `>= 40` `neutral`, `>= 20` `distracted`, `< 20` `disengaged`.
8. **Canvas Mesh Overlay:** Renders green face mesh points, cyan iris markers, color-coded face bounding box (`green > 60`, `orange > 40`, `red <= 40`), attention label, and head-pose direction line.

### 2. 5-Second Aggregation & Alert Flags (`apps/student/js/dataCollector.js`)
Every **5000 ms**, `DataCollector.flush()` aggregates buffered frames into:
- Numeric statistics (`mean`, `min`, `max`, `stdDev`, and linear-regression `trend` over up to 12 points)
- Percentage metrics (`gazeOnScreen %`, `faceDetected %`, `eyesClosed %`)
- Emotion distribution across all 7 emotions (`focused`, `engaged`, `neutral`, `confused`, `bored`, `distracted`, `drowsy`)
- **7 Automatic Alert Flags:**
  - `GAZE_OFF` — `gazeOnScreen < 40%` while face is present
  - `HEAD_TURNED` — mode head pose is not `forward`
  - `DROWSY` — mean drowsiness score `> 0.5`
  - `YAWNING` — yawn detected during interval
  - `HIGH_DISTRACTION` — interval attention score `< 35`
  - `LOW_BLINK` — blink rate `< 8/min` while attention `< 60`
  - `EYES_CLOSED` — eyes closed `> 20%` of interval

If the student temporarily disconnects from the server, `SocketClient` buffers up to **100 payloads** in memory and flushes them automatically upon reconnecting and rejoining.

### 3. Live Teacher Dashboard & Post-Session Analytics (`apps/teacher/`)
- **Live Dashboard (`index.html`):**
  - **4 Overview Cards:** Class Average Attention, Students Focused (`highly_focused + focused / online`), Dominant Emotion, Active Alerts count.
  - **6 Live Chart.js Visualizations (`charts.js`):**
    1. *Attention Timeline* (Line chart, 60-point / 5-min sliding window, class average dashed line, Focus `60` & Concern `40` annotation lines)
    2. *Emotion Distribution* (100% Stacked Bar per student)
    3. *Gaze on Screen %* (Horizontal Bar per student)
    4. *Blink Rate (per min)* (Bar chart with Low `< 8` & High `> 25` threshold lines)
    5. *Head Pose Distribution* (Radar chart across 6 directions)
    6. *Drowsiness Timeline* (Inverted Y-axis Line chart: `0` alert at top, `1` drowsy at bottom, thresholds at `0.5` & `0.75`)
  - **Interactive Student Sidebar & Detailed Table (`studentGrid.js`):** Click any student card to highlight their series across charts.
  - **Live Alerts & Smart Recommendations (`dashboard.js`):** Displays up to 50 recent alerts and up to 3 real-time class teaching tips.
  - **Built-in Demo Mode (`DEMO01`):** Spawns 4 simulated students (`Arjun Sharma`, `Priya Patel`, `Rahul Gupta`, `Sneha Verma`) updating every 5 seconds so you can test the full dashboard without needing webcams.
- **Post-Session Analytics (`analytics.html`):**
  - Triggered automatically when the teacher clicks **End Session** (`analytics.html?sessionId=<uuid>`).
  - Includes Session Overview cards, **60-column Class Attention Heatmap** (last 5 minutes in 5s blocks), Comparative Bar/Scatter/Full-Timeline charts, Per-Student Deep Dive tabs (5 KPI cards, 6 per-student charts, full snapshot table, automated insights), **CSV export** per student, and **Export PDF** via print stylesheet.

---

## Database & API Reference

### SQLite Schema (`apps/api/db/database.js`)
SQLite runs in **WAL mode** (`journal_mode = WAL`) at `apps/api/data/sessions.db` (or `SESSION_DATABASE_PATH`):
- **`sessions`**: `id` (PK), `teacher_id`, `session_code` (UNIQUE 6-char uppercase), `start_time`, `end_time`, `student_count`, `total_snapshots`
- **`students`**: `id` (PK), `session_id` (FK), `name`, `join_time`, `last_seen`, `is_active`
- **`snapshots`**: `id` (PK), `session_id`, `student_id`, `student_name`, `timestamp`, attention metrics, gaze coordinates/percentages, head pose stats, eye openness/blink rate, mouth/yawn flags, drowsiness, 7 emotion percentages, face detection stats, `alert_flags`, `alert_count`, `frame_count`, `interval_duration_ms` (indexed on `session_id` and `student_id`).

### REST Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health check (`{ status: 'ok', time }`) used by Control Hub |
| `GET` | `/api/sessions` | List all recorded sessions ordered by `start_time DESC` |
| `GET` | `/api/sessions/:sessionId/students` | List students registered in a session |
| `GET` | `/api/sessions/:sessionId/snapshots/:studentId` | Fetch chronological 5s snapshots for one student |
| `GET` | `/api/sessions/:sessionId/summary` | Compute class averages, emotion distribution, alert totals, and student summaries |
| `POST` | `/api/sessions/:sessionId/end` | Mark session ended and update session counts |
| `POST` | `/api/demo/start` | Start simulated `DEMO01` session with 4 students |
| `POST` | `/api/demo/stop` | Stop demo intervals and clean up `DEMO01` records |

### Socket.IO Events

| Namespace | Direction | Event | Purpose |
|---|---|---|---|
| `/teacher` | Client → Server | `teacher:start-session` | Creates session UUID + 6-char code, writes to DB, joins room |
| `/teacher` | Client → Server | `teacher:join-session` | Rejoins an active session and receives `session:state` |
| `/teacher` | Client → Server | `teacher:end-session` | Ends session in DB and broadcasts `session:ended` to `/student` |
| `/teacher` | Server → Client | `session:created`, `session:state`, `teacher:student-joined`, `session:student-update`, `session:class-summary`, `teacher:student-disconnected` | Real-time classroom telemetry and presence updates |
| `/student` | Client → Server | `student:join` | Validates 6-char session code, registers student in memory & DB |
| `/student` | Client → Server | `student:data` | Submits 5-second aggregated telemetry payload |
| `/student` | Server → Client | `student:joined`, `session:error`, `session:ended` | Join confirmation, invalid code error, and teacher end-of-session notice |

---

## Quick Start

### Prerequisites
- **Node.js** `>= 18.0.0` (v20+ recommended)
- **npm** `v9+`
- Modern Chromium-based browser (**Chrome** or **Edge** recommended) with webcam permission for the Student Client
- Note: `better-sqlite3` is a native Node addon (prebuilt binaries are downloaded during install for standard Node LTS versions; C++ build tools are only needed if no prebuilt binary exists for your Node version/OS)

### Installation & Run

```bash
# 1. Clone the repository
git clone https://github.com/sujitksk007-beep/ATTENOVA.git
cd ATTENOVA

# 2. Install backend dependencies (`apps/api`)
npm run setup

# 3. Start the server (API + Socket.IO + static frontends)
npm run dev
```

Or for production-style execution without extra dev options:
```bash
npm run start
```

### Root npm Scripts (`package.json`)

| Command | Action |
|---|---|
| `npm run setup` / `npm run install:api` | Runs `npm install --prefix apps/api` |
| `npm run dev` / `npm run dev:api` | Runs `npm run dev --prefix apps/api` (`node server.js`) |
| `npm run start` / `npm run start:api` | Runs `npm run start --prefix apps/api` (`node server.js`) |

### Application URLs

| Surface | URL | Purpose |
|---|---|---|
| **Control Hub** | `http://localhost:3000/` | Landing page & quick join |
| **Admin Preview** | `http://localhost:3000/hub/admin.html` | System status checker (`/api/health`, `/teacher`, `/student`) & demo login UI |
| **Teacher Dashboard** | `http://localhost:3000/teacher` | Start live class or Demo Mode, monitor students |
| **Student Portal** | `http://localhost:3000/student` | Enter name + 6-character session code to join |
| **Health Check API** | `http://localhost:3000/api/health` | JSON uptime status |

> **Note:** `apps/student/monitor.html`, `apps/teacher/js/dashboard.js`, and `apps/teacher/js/analytics.js` currently connect to `http://localhost:3000` by default. If deploying to a remote host, update those origin URLs (and `CORS_ALLOWED_ORIGINS` in `.env`) accordingly. Also note that `apps/hub/admin.html` is a UI preview only (it does not provide real authentication).

---

## Environment Variables

Create a `.env` file in the repository root if you want to customize defaults (`apps/api/server.js` loads `../../.env` via `dotenv`):

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Express & Socket.IO server listening port |
| `CORS_ALLOWED_ORIGINS` | `*` | Comma-separated allowed origins (e.g. `http://localhost:3000,http://localhost:5173`) |
| `SESSION_DATABASE_PATH` | `apps/api/data/sessions.db` | Path to SQLite database file (absolute or relative to `apps/api`) |

---

## License & Attribution

Licensed under the **Apache License, Version 2.0** (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).

- **ATTENOVA** modifications, rebranding, and maintenance by **Sujit** (`sujitksk007-beep`).
- Based on the open-source upstream project [Student-Attention-Monitoring-System](https://github.com/alphaZytx/Student-Attention-Monitoring-System) by Alok Chandra, licensed under Apache-2.0.

---

<p align="center">
  Made with care for better classrooms
</p>
