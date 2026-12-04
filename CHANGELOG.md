# CHANGELOG — ASCEND

All releases are dated 4 December 2026 (single-day build sprint).

## v1.6 — Phase 06: visible polish redo

The user looked at v1.5 and said he noticed very little change, so this pass makes the improvement visible the moment each screen opens.
- Home now leads with Today's Plan and its Add Task button; clock and time cards moved below; empty state shrunk to one line.
- AI Hub opens with a compact model status row — the big install panel starts collapsed behind "Model details" — and the Conversation card with its composer sits right underneath, reachable before any download; quick actions, suggestions and files moved below it; NOVA orb smaller.
- Calendar gains a working Today button and a much clearer selected-day ring.
- Study empty state reads "No mastery data yet" with a real Add Subject action; the Recommended card stays hidden until there is real data.
- Notes shows a live note count under the title and a second "Ask NOVA to draft" action in its empty state.
- Across all screens: secondary text brighter, headings solid white with a marker dot, denser spacing, active bottom-nav tab has a clear ring.
- Everything preserved: shell/safe-area contract, local day-key calendar fix, Zoya credit, neutral first-run, no demo mode, real local Qwen model only.
- Blocked (unchanged): on-device WebGPU download/inference and physical Android keyboard behaviour.

## v1.5 — Phase 05: final mobile experience polish

- Shared mobile shell: one layout contract — CSS tokens for nav height and safe-area insets drive page bottom clearance, floating nav, quick-add FAB/menu, toast and sheet padding (dvh-aware). Content scrolls fully clear of the navigation on every screen; the FAB steps aside when the keyboard opens and the focused field scrolls into view.
- Calendar date correctness fixed at source: day keys were built with UTC `toISOString()` from local dates, so the selected day and timetable heading could disagree by one day. Every date site (grid, selected day, Day/Week/Agenda headings, upcoming lists, heatmap, focus log, weekly repeats) now uses local day-key helpers; week-start preference honoured; month-animation direction bug across year boundaries fixed. Date helpers verified with 17 assertions in each of 5 timezones (Asia/Kolkata, America/New_York, Pacific/Kiritimati, Australia/Sydney, UTC), including leap-year February and month/year crossings.
- AI Hub: model card collapses to a compact status row once the real model is ready — conversation first; loader logic untouched; duplicate welcome copy trimmed.
- Home: Projects uses a compact Add Project toggle instead of an always-visible form; per-project delete added.
- Study: empty state reads "No mastery data yet" instead of "—%"; Start button hidden when no valid recommendation exists; crash fixed for topic-less custom subjects.
- Secondary-text contrast raised; standard/elevated glass blur slightly reduced for legibility; the repeated large NOVA mascot in Calendar, Notes and search empty states replaced with restrained contextual icons.
- Identity, wallpaper, NOVA, the on-device model and "Created and developed by Zoya" all preserved.
- Blocked (sandbox limits, not claimed): physical-device WebGPU inference and live keyboard/gesture behaviour.

## v1.4 — Phase 04: authenticity, personalisation & real local AI

- Premium loading screen: NOVA orb with pulse rings, ASCEND wordmark, progress bar, "Created and developed by Zoya" credit; static under reduced motion.
- Neutral first run: no hardcoded student identity. Fresh installs show "Welcome to ASCEND"; users add their own name, subjects, projects and goals.
- Seeded sample data removed (sample tasks, notes, projects, timetable, study log, starter-plan label).
- Real Model Manager: Qwen2.5-Instruct catalogue (0.5B / 1.5B / 3B / 7B) with sizes and licences, device preflight, download progress/speed/ETA, pause/resume/cancel/retry, load/unload/switch, cache check, download removal, and a health check that runs a real inference.
- Personal Learning Context toggles: the user controls exactly what the on-device AI may use.
- Zoya credited as creator/developer in Settings → About, the splash screen, What's New and this README.
- De-slop pass: restrained glass, plainer helpful copy, no fake metrics.
- Fixed: first-run crash when no subjects exist; Model Manager false-success toast after a removed download.
- Known limitation: data is session-based with JSON backup (deliberate for this static PWA). Real-device ~900 MB model download and live inference are verified on-device via the in-app health check, not in the build sandbox.

## v1.3 — Model-load fix

- Root cause found: the old WebLLM library URL (dist/web-llm.js) 404s on every CDN — WebLLM ships as an ES-module-only package. The loader now uses dynamic import across jsDelivr (+esm), esm.run and unpkg, with per-CDN timeouts, 3 retry rounds and a Retry button.
- Demo mode fully removed: canned-answer function deleted; chat and quick actions stay disabled until the real model is running.
- Legal placeholders filled: operator "Lucky", contact luckykumar201210@gmail.com.
- NOVA orb mascot animated: blinking eyelids, glancing, soft float, listening/thinking/responding/success/error reactions; frozen under reduced motion.
- Fixed: model-card text overlap on narrow phone screens.

## v1.2 — Phase 03: final product completion

- Settings control centre (profile, appearance, accessibility, language & region, notifications, study, AI, privacy, storage, danger zone).
- Help & Support, What's New (versioned release notes), Legal & Policies centre (Terms, Privacy, AI Use, Acceptable Use, third-party notices).
- Calendar event edit/duplicate/conflict flags; AI conversations save/rename/delete; Notes archive/restore and .md export/import; custom topics in Study.
- Session-based storage disclosed honestly as the top launch blocker, with JSON export/import as backup.

## v1.1 — Visual polish

- Real liquid-glass material (specular sheen, pointer glare, rim light, violet refraction, parallax wallpaper).
- Spring-eased motion throughout; real weather from Open-Meteo (no API key, Ghaziabad fallback — later removed in v1.4).
- PWA-ready touches: theme colour, home-screen meta tags, app icon.

## v1.0 — Initial build

- Home, Calendar, AI Hub, Study, Notes, Focus Mode, Quiz, onboarding, Settings.
- On-device AI Hub with Qwen2.5-1.5B-Instruct via WebLLM and a labelled demo fallback (demo mode removed in v1.3).
- Generated master wallpaper, mountain-lake Focus wallpaper, NOVA orb mascot.
