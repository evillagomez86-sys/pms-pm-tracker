# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this is

**PMS Spring 2026 PM Tracker** — a single-page web app for Progressive
Mechanical Services (PMS) to track preventive-maintenance (PM) jobs in real
time. Technicians and dispatchers view the job list, mark jobs
complete/pending, and see live stats (total / completed / pending). Data is
backed by a Supabase (hosted Postgres) table, and the UI updates live via
Supabase realtime subscriptions.

There is **no build step, no framework, and no server** of our own — the
entire application is one static file, `index.html`, that talks directly to
Supabase from the browser.

## Repository layout

```
.
├── index.html      # The entire application: markup + CSS + JS
└── CLAUDE.md       # This file
```

That is the whole repo. If you are adding functionality, default to keeping it
inside `index.html` unless there is a clear reason to introduce a build
toolchain (see "Making changes" below).

## Architecture

`index.html` has three parts, all inline:

1. **`<style>`** — all CSS. Purple gradient theme (`#667eea` → `#764ba2`),
   a centered white `.container`, three `.stat-card`s, and a sticky-header
   `<table>`. Completed rows get the `.complete-row` class (green tint).
2. **Markup** — the stat cards, a `#loading` placeholder, and a
   `#jobsTable` (hidden until data loads).
3. **`<script>`** — the app logic (plain browser JS, no modules, no
   bundler). Supabase JS v2 is loaded from a CDN `<script>` tag.

### Key JS pieces (all in the inline `<script>`)

- `SUPABASE_URL` / `SUPABASE_KEY` — connection constants. The key is the
  **anon/public** key (safe to ship to the browser *only* when row-level
  security is configured correctly — see Security below).
- `supabase` — the initialized client (`window.supabase.createClient`).
- `jobs` — in-memory array mirroring the `pm_jobs` table; the single source
  of truth for rendering.
- `loadJobs()` — fetches all rows from `pm_jobs` ordered by `id`, stores them
  in `jobs`, then re-renders and updates stats. Toggles the loading/table
  visibility.
- `renderJobs()` — rebuilds the table body from `jobs`. Each row has a status
  checkbox wired to `toggleStatus`.
- `toggleStatus(jobId, isComplete)` — optimistically updates one row's
  `status` in Supabase (`'Complete'` / `'Pending'`), updates local state, and
  re-renders. On error it alerts and reloads to resync.
- `updateStats()` — recomputes the total/complete/pending counts from `jobs`.
- **Realtime** — a channel subscribed to all `postgres_changes` on
  `public.pm_jobs`; any change re-runs `loadJobs()`, so multiple users stay in
  sync.
- On load, `loadJobs()` runs immediately.

### Data model — `pm_jobs` table (Supabase / Postgres)

Columns referenced by the UI:

| Column     | Meaning                                   |
|------------|-------------------------------------------|
| `id`       | Primary key, used for ordering & updates  |
| `status`   | `'Complete'` or `'Pending'`               |
| `account`  | Customer / account name                   |
| `location` | Job site location                         |
| `pm_tech`  | Assigned PM technician                     |
| `pm_date`  | Scheduled PM date                          |
| `notes`    | Free-text notes                           |

`status` is compared against the exact string `'Complete'` throughout — keep
that value consistent if you change it. If you add columns to the app, add the
matching `<th>` header and the corresponding `<td>` in `renderJobs()`.

## Running it locally

No install, no build. Either:

- Open `index.html` directly in a browser, **or**
- Serve the folder (needed if you want a proper origin for realtime/websocket
  behavior):

  ```bash
  python3 -m http.server 8000
  # then visit http://localhost:8000
  ```

The page connects to the live Supabase project on load, so a working
`pm_jobs` table and network access are required to see data.

## Making changes

- **Keep it single-file.** This project's whole value is that it's one
  portable HTML file. Add features inline rather than splitting into modules
  or adding a bundler, unless the user explicitly wants a build system.
- **No dependencies to install.** Supabase is pulled from a CDN. If you must
  add a library, prefer another CDN `<script>` tag over introducing npm.
- **Match the existing style** — plain browser JS (no TypeScript, no
  frameworks), the existing naming (`camelCase` JS, `snake_case` DB columns),
  and the purple gradient theme.
- **Escaping / XSS:** `renderJobs()` builds rows with template-literal
  `innerHTML` and interpolates DB values directly. Data currently comes from a
  trusted internal table, but if you accept untrusted input or want to be
  safe, escape values before interpolating (or use `textContent`).
- After editing, verify by opening the page and confirming: the table loads,
  the checkboxes toggle status (and persist after refresh), the stat counts
  are correct, and no errors appear in the browser console.

## Security notes

- The **anon key is intentionally public** and committed in `index.html`;
  that's how Supabase browser clients work. Protection depends entirely on
  **Row-Level Security (RLS)** policies configured in the Supabase project.
  Do **not** treat this key as a secret, but also do **not** paste the
  `service_role` key (or any other secret) into this repo — it would be
  exposed to every visitor.
- Any read/write the browser can perform, so can anyone with the page. Access
  control lives in Supabase RLS, not in this file.

## Git workflow

- Development branch for AI-assisted work: `claude/claude-md-docs-8rp3wk`
  (create locally from latest `main` if needed).
- Default branch: `main`.
- Commit with clear, descriptive messages. Push with
  `git push -u origin <branch-name>`.
- Do **not** open a pull request unless explicitly asked.
