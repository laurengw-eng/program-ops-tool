# Claude prompt pack

The tracker holds the state. Claude holds the work you don't want to do: reading it, and writing the thing a human needs to read.

Each prompt below takes the export from **Data → Download JSON** (or the CSV) and returns something you can paste into an email, a Slack channel or a board update. Keep the JSON in your context, name the file `program-ops.json`, and paste the prompt.

Replace anything in `[square brackets]` before you send it.

---

## 1. The weekly status update

> Read `program-ops.json`. Using only what is in that file, write a 120-word status update for the programme lead. Lead with readiness percentage and seats confirmed. Then the next dated session and how many days out it is. Then open items, split into **overdue** and **due in the next 7 days**. Name the owner of every overdue item. Close with the one thing that would most change the number by Friday. Plain prose, no headings, no emoji, no hedging. If a number isn't in the file, say "not tracked" rather than guessing.

---

## 2. Speaker chase

> From `program-ops.json`, list every session with a speaker where "Slides received" is not done. For each, write a short email to the speaker: the session title, the date, the deadline, and the two or three things you still need from them (slides, bio, headshot, any accessibility needs). Warm and specific, under 120 words, sign-off "Thanks,". Output as a separate email per speaker.

---

## 3. Participant comms that aren't a template

> Read `program-ops.json`. There are participants whose seat status is `invited` but who have not confirmed. Write each one a short, individual message that names the programme, their organisation, the start date, and one concrete thing to do before it starts. Do not use the same opening line twice. Under 80 words each.

---

## 4. Vendor follow-up

> From `program-ops.json`, find every vendor where the due date has passed and the status is still `pending`. For each, write a chase note to the owner named in the file — not to the vendor — saying what is overdue, what the deliverable is, and asking them to either confirm a date or escalate. Under 60 words.

---

## 5. The week-ahead risk brief

> Read `program-ops.json` and write a risk brief for the programme lead covering the next 14 days. For each risk, give: what could go wrong, how likely it looks from the data, what it would cost in time, and the earliest moment it becomes a problem. Rank by earliest-moment. If the data doesn't support a risk, don't include it — I would rather have four real risks than ten invented ones.

---

## 6. Turn a status into a slide

> Read `program-ops.json`. Write five bullet points for a leadership slide titled "Programme status". One line each, no more than 12 words per line, each starting with a number or a date. Then one sentence for the ask: the single decision or resource you need from leadership this week.

---

## 7. Clean the tracker

> Read `program-ops.json`. Identify: checklist items with no owner; tasks that are done but whose parent session is in the past; duplicate vendors with the same name; and participants marked `confirmed` who have no organisation. List what you found and what you would change — don't change it. If you're unsure whether something is a duplicate, ask me instead of guessing.

---

## 8. Pre-mortem

> Read `program-ops.json`. Pretend the programme failed and everyone is asking why. Write the five most likely explanations, ranked, using only what the data makes plausible. For each, name the specific item in the file that would have warned us. Then list the three items you would check tomorrow morning.

---

## A note on why these are written this way

Every prompt asks for **no hedging, no invention, and a "not tracked" escape hatch**. A status update that quietly guesses at a number is worse than one that admits a number isn't tracked, because the number gets repeated to a leadership team on the strength of the update.

That's also the rule I run my own trackers by: if it isn't in the file, it isn't a fact yet.
