# T‑MINUS — The Last‑Minute Life Saver

An AI productivity co‑pilot that doesn't just remind you about deadlines — it prioritizes your day, breaks big tasks into doable steps, and pushes you toward actually finishing.

## The problem

Students, professionals, and entrepreneurs miss deadlines constantly — not because they don't have reminders, but because reminders are passive. A notification that says "report due tomorrow" doesn't tell you what to do in the next hour, what to skip, or how to start. Existing tools track time; they don't help you spend it.

## The approach

T‑MINUS treats every commitment as a **fuse**, not a checkbox. Each task has a visual countdown that burns from green to amber to red as the deadline closes in, so urgency is felt at a glance instead of buried in a list. On top of that, an AI co‑pilot (Claude) actively participates in planning rather than just storing data:

- **Intelligent prioritization** — one click sends all active tasks to Claude, which ranks them by urgency and impact and recommends a concrete next 60 minutes of work.
- **Autonomous task breakdown** — for the most pressing task, Claude generates a sequenced, checkable plan (e.g. "Submit grant proposal" → outline, draft, get feedback, revise, submit) sized to fit before the deadline.
- **Voice-enabled capture** — speaking "submit visa form by Friday 5pm" is parsed by Claude into a structured task with a real deadline, so capturing a commitment takes seconds, not a form.
- **Context-aware visual reminders** — the fuse-bar and the live "T‑minus" hero clock surface what's about to blow past its deadline without the user having to ask.
- **Calendar integration** — a 7-day view shows what's due each day, and tasks can be exported as a standard `.ics` file to import into Google Calendar, Outlook, or Apple Calendar.
- **Goal and habit tracking** — daily habits with streak counters, to build the supporting behaviors (planning, inbox triage) that prevent last-minute scrambles in the first place.
- **Persistence** — tasks and habits are saved automatically (via the app's built-in storage) so progress survives a refresh or closing the tab.

## Why this moves beyond "reminders"

The core bet of this project is that **AI's value here is in the decision layer, not the data layer**. Anyone can build a to-do list with due dates. The harder, more useful problem is: given everything on someone's plate right now, what should they actually do next, and how should a big scary task be broken into something startable. That's where Claude is used — not to decorate the UI, but to make real prioritization and planning decisions on the user's behalf.

## How it's built

- Single-page app (HTML/CSS/JS), no build step required — runs directly in the browser.
- AI features call the Claude API (`claude-sonnet-4-6`) directly from the client for: voice task parsing, daily prioritization, and task breakdown.
- Voice input uses the browser's native Web Speech API (Chrome-based browsers recommended).
- Calendar export uses the standard `.ics` format for compatibility with any calendar app.
- State persistence uses simple key-value storage scoped to the user, no backend server required.

## What's intentionally out of scope (next steps)

- Real two-way calendar sync (currently one-way export via `.ics`)
- Multi-device/account sync (current storage is local to the browser session)
- Push notifications outside the browser tab
- Team/shared task collaboration

## Files

- `last-minute-life-saver.html` — the full working app. Open it directly in a browser.
- `README.md` — this document.
