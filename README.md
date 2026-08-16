# 🎯 Interview Tracker

Interactive dashboard for the **Candidates — Submission Log**, built from
`../data/Job_Application_Tracker_PRD.md`. Tracks requirements, candidates and
interviews end-to-end, then exports / shares the report with managers and stakeholders.

---

## Problem Statement

Recruiters manage candidates across spreadsheets, emails, and chat — there's no single source of
truth. Tracking a candidate through screening, L1/L2/final interviews, offers, and joining requires
constant manual updates, duplicates slip in unnoticed, interview schedules get lost, and sharing a
pipeline status with managers means re-typing numbers into email/Teams.

## Solution

**Interview Tracker** centralizes the entire Submission Log in one real-time dashboard:

- Import the existing Excel/CSV/PDF Submission Log as-is, then keep it live and shared.
- Watch pipeline health at a glance — open requirements, submitted, in interview, joined, rejected — and click any tile to drill into exactly those candidates.
- Update statuses inline as candidates move through the funnel; every change saves to a **shared MongoDB-backed database** instantly visible to all users.
- Schedule interviews and send per-candidate **calendar invites (.ics)** and **email notifications**.
- Export the full log to Excel, or share a summarized pipeline update via **Email** or **Teams** in one click.
- Delete with a required reason, kept in a recoverable **audit trail** so nothing is ever lost.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18 (Vite), vanilla CSS |
| **Data parsing** | SheetJS (xlsx), pdfjs-dist, docx-preview, jszip |
| **Backend** | Serverless API routes (Vercel Functions) |
| **Database** | MongoDB Atlas (`roster` collection + `deletions` audit trail) |
| **Deployment** | Vercel (`vercel.json` with SPA rewrites) |
| **Storage (client)** | localStorage cache + sessionStorage demo sandbox |
| **Sharing** | Excel export, `mailto:` pipeline summary, Microsoft Teams share dialog, `.ics` calendar invites |

## How to Run

```bash
cd "Interview Tracker/interview-tracker-ui"
npm install
npm run dev        # opens http://localhost:5173
```

Production build:

```bash
npm run build && npm run preview
```

Demo mode (anonymized data, no backend):

```bash
npm run demo        # opens http://localhost:5173/?demo=1
npm run demo:data   # regenerate the anonymized dataset from the real seed
```

> **Local dev without a database** works for viewing, importing, exporting, and sharing.
> The Audit tab needs the serverless API — run `vercel dev` (or use demo mode) to see it locally.
> On Vercel, set `MONGODB_URI` (and optionally `MONGODB_DB`) in the project environment variables.

## Demo (Live)

🔗 **Live demo:** <https://interview-tracker-three.vercel.app/>

> 💡 Append `?demo=1` to any URL for a guest walkthrough on anonymized data — changes stay in your
> browser and are discarded on reload. Safe to share with anyone.

## Screenshots

_To be added._ Capture the Dashboard, Candidates grid, Import, and Audit tabs and drop the images
into `docs/screenshots/` (or the project root), then reference them here:

```md
![Dashboard](docs/screenshots/dashboard.png)
```

---

## Features

- **Dashboard** — stat tiles + breakdowns: Candidate Status, Requirement Status, by Client, by Recruiter, and an **Interview Schedule** table (date, mode, duration, status). Every tile is clickable and jumps to the filtered candidate list.
- **Candidates grid** — every Submission Log column: Cand ID, Req ID, Client, Name, Phone, Email, Total/Relevant Experience, Notice Period, Location, Education, Source/Recruiter, Dates, CTC (current/expected/offered), Status, Interview mode & duration, Outcome, Reason, Notes.
- **Add / Edit** candidates manually (grouped form), with auto-generated Cand ID / Req ID.
- **Import** the Submission Log from **Excel (.xlsx/.xls), CSV, or PDF** — multi-sheet Excel is merged by `Cand ID + Name`, and unknown columns are preserved on round-trip.
- **Smart duplicate handling** on import: matched by email, phone (last 10 digits), or name + client — with **Skip**, **Fill-in-blanks**, and **Replace** merge modes.
- **Export Excel** — one-click `.xlsx` of the full log to share with managers.
- **✉ Mail** — opens your mail client pre-filled with a pipeline summary (attach the exported Excel).
- **Teams** — opens the Microsoft Teams *share* dialog pre-filled with the summary; pick the channel/chat.
- Per-candidate interview **email notify** (✉) and **calendar invite** (📅 `.ics`).
- **Inline status updates** — 28 candidate statuses (Screening → L1/L2 → Final → Offered → Joined) with instant persistence; legacy/imported labels are auto-normalized.
- **Deletion audit trail** — soft deletes are logged with reason, recruiter, and timestamp in the **Audit** tab (recoverable via **Undo**).
- **Shared database** — MongoDB-backed serverless API (`/api/candidates`, `/api/audit`) so every user sees the same live dataset.
- Search + status/date filter, column sorting, and offline resilience (`localStorage` cache + `sendBeacon` flush).

## Workflow

The typical recruiter loop looks like this:

1. **Import** the Submission Log (📥 tab) — drop `.xlsx` / `.csv` / `.pdf`, or use **Add** (➕) for manual entry.
2. **Review** the **Dashboard** — see pipeline health at a glance (Open Requirements, Submitted, In Interview, Joined, Rejected/Dropped). Click any stat tile or breakdown to jump straight to the filtered candidate list.
3. **Manage** candidates in the grid — inline **status** dropdowns, per-column **sorting**, **search** across every field, and **filter by status / date sourced**.
4. **Schedule** interviews — set date/time/mode/duration on a candidate, then send the **calendar invite (📅)** and **email notification (✉)** per candidate.
5. **Share** the report — **Export Excel (📊)** for the full log, **Mail (✉)** or **Teams (👥)** for a summarized pipeline update.
6. **Clean up** — delete duplicates/withdrawn candidates with a required reason (audit trail), and use **Undo** if you change your mind.

### Data sync model

- **Read/Write**: the app reads the shared roster from the MongoDB API and writes back debounced (400 ms) after edits — so all users see identical dashboard counts.
- **Offline cache**: `localStorage` keeps a local copy; a `beforeunload` beacon flushes pending edits so nothing is lost.
- **Demo isolation**: demo mode runs entirely in `sessionStorage` and never touches `/api/*`.

## Import modes

| Mode | When a row matches an existing candidate |
|------|------------------------------------------|
| **Skip** | Reject the duplicate and report it (default). |
| **Fill-in-blanks** | Add only missing details (phone, experience, CTC, recruiter…) to the existing record. Existing values are kept — except **Date Sourced**, which the file always sets. |
| **Replace** | The file wins on every column it fills — corrects wrong values. Blank cells never erase what's stored. |

Duplicates are matched on **email**, **phone (last 10 digits)**, or **name + client**. Soft-deleted records never match.

## Data folder

Place the real Submission Log spreadsheet in `../data/` (e.g. `../data/Candidates_Submission_Log.xlsx`),
then open the **Import** tab and select it. Seed sample rows (transcribed from the PDF) load on first run.

## Project structure

```
interview-tracker-ui/
├── api/                 # Serverless backend (Vercel)
│   ├── candidates.js    #   GET/PUT shared roster (MongoDB)
│   └── audit.js         #   GET/POST deletion audit trail (MongoDB)
├── scripts/
│   └── build-demo-data.mjs   # regenerates the anonymized demo dataset
├── src/
│   ├── components/      # Dashboard, CandidateTable, CandidateForm, FileUpload, AuditLog, AuthScreen
│   ├── config/          # fields/status taxonomy, auth, demo flags
│   ├── data/            # sampleCandidates (seed), demoCandidates (anonymized)
│   ├── utils/           # parseFile (Excel/CSV/PDF), share (Excel/mail/Teams), schedule (.ics/mail), store (API client)
│   ├── App.jsx          # state, filtering, import/delete logic
│   └── main.jsx         # entry point
└── vercel.json / vite.config.js
```
