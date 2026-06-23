# special-eureka

A self-contained, single-file **job search tracker** built around a focused 30-day plan for landing a DevOps Manager / Claude Platform Manager–Architect role. Everything lives in one HTML file — no build step, no server, no dependencies. Just open it in a browser.

## Features

- **📅 30-Day Plan** — A structured day-by-day roadmap across four phases: Research & Market Intelligence, Anthropic Academy + Hands-On learning, CV Refinement & Dispatch, and Active Pipeline Management.
- **🎓 Learning Tracker** — Check off Anthropic Academy courses (Claude Code, Agents, MCP, API, Bedrock, Vertex AI, AI Fluency) and watch your overall progress bar fill in.
- **📄 CV Tracker** — Log every CV submission with company, role, date, CV version, status, follow-up date, and notes. Update status inline as applications progress.
- **🏢 Job Pipeline** — Track target companies through stages (Researching → Applied → Phone Screen → Technical → Final Round → Offer/Rejected), with tiers and next actions.
- **📊 Dashboard** — At-a-glance stats: CVs sent, interviews, offers, courses completed, plus a breakdown of applications by status and learning progress.
- **⬆️ Export / ⬇️ Import** — Back up all your data to a JSON file and restore it later — useful for moving between browsers or devices.

## Usage

Open `job_search_plan.html` in any modern web browser. That's it — no installation required.

```sh
open job_search_plan.html        # macOS
xdg-open job_search_plan.html    # Linux
start job_search_plan.html       # Windows
```

## Data & Storage

All data is persisted in your browser's **`localStorage`** under three keys:

| Key        | Contents                                  |
| ---------- | ----------------------------------------- |
| `jsp_cvs`  | CV submission records                     |
| `jsp_jobs` | Job pipeline entries                      |
| `jsp_lrn`  | Course completion flags                   |

Because storage is per-browser and per-origin, data does **not** sync across browsers or devices, and clearing browser data will erase it. Use the **Export** button to create a JSON backup, and **Import** to restore it elsewhere.

## Tech

Plain HTML, CSS, and vanilla JavaScript in a single file — no frameworks, no build tooling, no external requests.
