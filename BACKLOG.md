# Backlog

Known gaps from the code review (Dec 2026). Tick items off as they're done.

## Done
- [x] **Copy a day's entries as plain text** — "Copy" button in the day popup, plus a copy icon on every calendar day that has entries. Copies one entry per line, with no checkmarks or strike-through.

## Bugs
- [ ] **Esc while editing a task closes the whole popup.** The edit's Esc handler doesn't stop the event, so the page-wide Esc handler closes the popup too.
- [ ] **Empty band at the bottom of the calendar.** The grid always reserves 6 week rows; most months need 5 (Feb 2026 needs 4).
- [ ] **Malformed saved data crashes the app.** If `localStorage` holds `null` or a non-object, the overdue panel throws and the calendar comes up blank. Validate data on load (tasks and notes).
- [ ] **Two open tabs overwrite each other.** Each tab saves its whole in-memory copy; the last save wins. Listen for the `storage` event and reload.

## Logic / behaviour
- [ ] **Everything logged becomes "overdue" the next day.** Entries are logged as done work but start unticked. Decide: start entries as done, or separate "done" from "to-do".
- [ ] **No refresh at midnight.** The today highlight and overdue list only update on interaction.
- [ ] **Overdue dates have no year** ("Dec 3"), which is ambiguous across years.
- [ ] **Days from the previous/next month show tasks but can't be opened.**
- [ ] **Note colours follow position**, so deleting a note changes the colours of the ones after it.
- [ ] **No confirmation or undo** when deleting a task or note.
- [ ] **Failed notes save is silently ignored** (task saves do show a message).

## Accessibility / mobile
- [ ] Day cells and overdue items are click-only `div`s; make them keyboard-reachable.
- [ ] Popup lacks `role="dialog"` / `aria-modal`, doesn't trap focus, and doesn't return focus on close.
- [ ] Editing a task is double-click only, which is hard to discover and unreliable on touch.
- [ ] Note delete button is invisible until hover, so it never shows on phones.
- [ ] `+` / `✕` buttons have tooltips but no `aria-label`.

## Features
- [ ] **Backup / sync** — data lives in one browser only. At minimum, JSON export/import.
- [ ] Move an overdue task to today.
- [ ] Search, tags or categories; time/hours tracking.
- [ ] Weekly or monthly summary (beyond the "N entries" count); copy a whole week.
- [ ] Reorder tasks, recurring tasks, week view.
- [ ] Add a version number to the saved data format.

## Repo / content
- [ ] Add a README (what it is, how it's hosted) and a licence.
- [ ] Name "Sai's" is hard-coded in the title and heading.
- [ ] Review quotes: some look invented or misattributed, a few are dark for a motivation bar, and some entries name a series instead of a character.
