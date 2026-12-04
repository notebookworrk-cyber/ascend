# ASCEND — Final Mobile Experience Polish Tracker

Phase 05 (4 December 2026). Statuses: Open / In Progress / Verified / Blocked.
Evidence is the builder's reported verification (source grep + Node execution); physical-device items are Blocked, not claimed.

## P0 — Shared app shell

| Item | Status | Evidence |
|---|---|---|
| One layout contract: CSS tokens for nav height + safe-area insets drive page bottom clearance, floating nav, quick-add FAB/menu, toast and sheet padding (dvh-aware) | Verified | Source + full HTML parse (balanced structure); all 8 script blocks pass node --check |
| Content scrolls fully clear of the navigation on every screen | Verified | Layout contract in source |
| FAB steps aside when the keyboard opens; focused field scrolls into view | Blocked | Needs a physical device / live keyboard — sandbox has no browser keyboard |
| Modals, drawers, sheets fit short screens and stay scrollable | Verified | Source |

## P0 — Calendar date correctness

| Item | Status | Evidence |
|---|---|---|
| Root cause: day keys were built with UTC `toISOString()` from local dates (selected Dec 4, heading Dec 3) | Verified | Grep: no `toISOString().slice(0,10)` day-key remains |
| Every date site (grid, selected day, Day/Week/Agenda headings, upcoming lists, heatmap, focus log, weekly repeats) uses local dkey/parseDay helpers | Verified | Source |
| Selected day equals timetable heading ("Friday, 4 December 2026") | Verified | Date helpers asserted in Node under 5 timezones — 17 assertions each, all pass |
| Today marker uses configured local timezone; month/year boundaries; leap-year February (29 in 2028, 28 in 2026); weekly-repeat +7d; Mon/Sun week-start offsets | Verified | Same 5-timezone assertion run (Asia/Kolkata, America/New_York, Pacific/Kiritimati, Australia/Sydney, UTC) |
| Month-animation direction bug across year boundaries | Verified | Fixed in source |

## P1 — Home / AI Hub / Study / Notes

| Item | Status | Evidence |
|---|---|---|
| AI Hub: model card collapses to a compact status row once the real model is ready; conversation first; loader logic untouched; duplicate welcome copy trimmed | Verified | Source; all pre-existing element IDs referenced by the WebLLM loader, Model Manager and settings logic preserved inside the new #modelBody wrapper |
| Home: Projects uses a compact Add Project toggle instead of an always-visible form; per-project delete added | Verified | Source |
| Study: empty state "No mastery data yet" instead of "—%"; Start hidden with no valid recommendation; crash fixed for topic-less custom subjects | Verified | Source |
| Notes: layout/editor usability, nav clearance for editor controls | Verified | Source (layout contract) |

## P2 — Typography, contrast, glass, motion, performance

| Item | Status | Evidence |
|---|---|---|
| Secondary-text contrast raised; standard/elevated glass blur slightly reduced for legibility | Verified | Source |
| Repeated large NOVA mascot in Calendar, Notes and search empty states replaced with restrained contextual icons | Verified | Source |
| Reduced motion honoured; identity, wallpaper, NOVA, on-device model and "Created and developed by Zoya" preserved | Verified | Source |

## Blocked

- Live WebGPU model inference on a physical device (no WebGPU in the build sandbox).
- Physical-device keyboard/gesture behaviour (no live keyboard in the sandbox).

# Phase 06 redo (4 December 2026) — visible on first open

The user said v1.5 showed very little visible change, so this pass re-did the polish for first-glance impact.

| Item | Status | Evidence |
|---|---|---|
| Home leads with Today's Plan + Add Task button; clock and time cards moved below; empty state shrunk to one line | Verified | Home markup confirmed plan-first with valid nesting |
| AI Hub opens with a compact model status row; big install panel starts collapsed behind "Model details"; Conversation card + composer right underneath, reachable before any download; quick actions, suggestions and files below; NOVA orb smaller | Verified | Section order confirmed: model status → Conversation → quickGrid → suggestions → files; model toggle initial collapsed state synced with JS |
| Calendar gains a working Today button and a much clearer selected-day ring | Verified | Source |
| Study empty state "No mastery data yet" with a real Add Subject action; Recommended card hidden until real data exists | Verified | Source |
| Notes shows a live note count under the title; second "Ask NOVA to draft" action in its empty state | Verified | Source |
| Across all screens: brighter secondary text, solid white headings with a marker dot, denser spacing, active bottom-nav tab has a clear ring | Verified | Source |
| All touched element IDs unique (chatBox, modelBody, taskList, overallPct, recCard, studyEmpty, btnCalToday, noteCountLine, etc.) | Verified | Grep: each appears exactly once |
| All 9 inline scripts pass node --check | Verified | Node check |
| Blocked (unchanged): on-device WebGPU download/inference; physical Android keyboard behaviour | Blocked | Sandbox has no WebGPU / live keyboard |

## Remaining limitations (carried from earlier phases)

- Data is session-based; JSON export/import is the backup (deliberate choice for this static PWA).
- Legal documents are operationally complete drafts, not reviewed legal advice.
