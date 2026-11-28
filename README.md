# Program Ops Tracker

An open-source tracker for running **cohort, residency and event programmes** — the kind where a dozen things are live at once and one of them is always about to go wrong.

Built by [Lauren Williams](https://www.linkedin.com/in/lg-williams/) for the job I actually have: making sure that when a speaker cancels, or a participant's flight moves, or a vendor invoice lands in the wrong quarter, there is one place that already knows, one person who owns it, and one tracker that says so.

**Live demo:** open `index.html` in a browser. No build, no server, no dependencies.

---

## Why it exists

Running a programme means holding four lists at once and keeping them honest:

- **Who** is coming — participants, their org, their seat, their logistics.
- **What's** happening — sessions, speakers, formats, and whether each one is actually ready.
- **Who we're waiting on** — vendors, deliverables, due dates, invoices.
- **What's left** — the checklist items with an owner and a date, so nothing is everyone's job and therefore nobody's.

Most programme trackers are a spreadsheet with a bit of colour. This one is a single file you can open, edit, and keep, with the parts that usually fall through the cracks modelled explicitly.

## What it does

| Area | What you get |
|---|---|
| **Dashboard** | Readiness per programme, open items by owner, items at risk (due within 7 days or overdue), next session countdown, and a one-paragraph written status you can paste into an update |
| **Participants** | Name, org, role, seat status, cohort, logistics notes, and a per-participant progress count across the programme's modules |
| **Sessions & speakers** | Date, format, speakers, capacity, and a readiness checklist per session (venue, slides, AV, comms, recording consent, accessibility) |
| **Vendors** | Supplier, deliverable, owner, due date, status, invoice state — with an "awaiting invoice" view for finance |
| **Checklist** | Universal programme checklist with owner, due date and status, so the loose ends have names on them |
| **Export / import** | Everything to CSV or JSON and back; state persists in the browser so it's yours alone |
| **Claude prompts** | A prompt pack in `PROMPTS.md` for the parts worth automating: status summaries, speaker chases, vendor follow-ups, and participant comms |

## Design choices

- **One file, no build step, no dependencies.** It opens from `file://`, it works offline, and it will still work in five years because there is nothing to upgrade. Same philosophy as the marketing site in [`../tryrama-website`](../tryrama-website).
- **Local storage only.** Nothing leaves the browser. Programme data is sensitive — participant names, orgs, travel, invoices — so there is no server, no account, and no analytics.
- **Explicit ownership.** Every checklist row has an owner and a due date. "The team" is not an owner.
- **Readiness is computed, not typed.** You mark tasks done; the percentage is derived, so it cannot drift from reality.
- **Keyboard-friendly and quick.** Adding a participant is one keystroke into a filtered table, not a form submission.

## Files

```
index.html      the entire application
PROMPTS.md      Claude prompt pack for automating the repetitive parts
README.md       this file
LICENSE         MIT
```

## Licence

MIT. Use it, fork it, break it — if you improve it, send it back.
