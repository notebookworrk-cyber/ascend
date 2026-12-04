# ASCEND — Phase 04 notes

## What changed

- **Loading screen:** premium splash — NOVA orb with soft pulse rings over the master wallpaper, ASCEND wordmark, thin progress bar, "Created and developed by Zoya" credit. Fades out on load; static under reduced motion.
- **De-slop:** disciplined Liquid Glass (identity kept), editorial hierarchy, plain helpful copy, decorative noise and fake metrics removed.
- **Personalisation:** hardcoded Lucky / Class 11 identity, seeded tasks, timetable, notes, study log, projects and fixed subject list removed. Fresh start is a neutral "Welcome to ASCEND". Users add their own name, subjects (known subjects get editable starter topics, anything else starts blank), projects and goals. All screens read the active user's data.
- **Demo removal:** no demo provider, no canned answers, no demo labels anywhere. Verified by grep: every remaining "demo" mention is a statement that there is no demo mode.
- **Real local AI:** Model Manager (Settings → AI & Models) with the Qwen2.5-Instruct catalogue (0.5B / 1.5B / 3B / 7B), device preflight, download progress/speed/ETA, pause/resume/cancel/retry, load/unload/switch, cache check, download removal, and a health check that runs a real inference and reports the reply + time. Personal Learning Context toggles control what the on-device AI may use.
- **Zoya credit:** "Created and developed by Zoya" in Settings → About, the splash screen, What's New v1.4, README.md and this file. No surname, bio, photo or links invented.
- **Legal operator/contact:** kept as set in v1.3 at the user's explicit instruction — operator "Lucky", contact luckykumar201210@gmail.com. (Phase 04's neutral first-run is about the default *student* identity, not the legal operator.)
- **Fixes found during this phase:** first-run crash (Study rendered with zero subjects — divide by zero / null weakest subject) fixed with an empty-subjects guard and a Phase 04 empty-state renderer; Model Manager remove-download flow fixed (a fallback toast could be followed by a false success toast).

## How personalisation works

Profile and preferences are entered by the user (onboarding / Settings → Profile). Home, Calendar, Study, Notes, Focus, Quiz, notifications and AI context all read from that profile — nothing is read from hardcoded constants. Session-based storage with JSON export/import, as the user chose (static PWA, no server).

## Local AI architecture

Runtime: WebLLM (MLC) in the browser, WebGPU acceleration, Qwen2.5-Instruct weights from the official MLC/Hugging Face distribution. See `docs/MODEL_CATALOGUE.md`. No cloud fallback; no data leaves the device. The loader tries jsDelivr (+esm), esm.run and unpkg in sequence with timeouts and retries (fixed in v1.3 — the old dist/web-llm.js URL 404s everywhere).

## Tests run

- All 7 inline script blocks parse (node check).
- Grep audits: "Lucky" only in legal operator text; zero Ghaziabad fallbacks; seeded-data code and sample records removed; no demo provider or canned answers.
- First-run crash reproduced in review and fixed; empty-subjects guard verified in source.
- **Not verified in the build sandbox:** an actual ~900 MB model download and live inference on a real device (no WebGPU in the sandbox). The in-app health check (real inference, reports reply + ms) is the on-device verification path; WebGPU availability is honestly reported by the preflight.

## Remaining limitations

- Data is session-based; JSON export/import is the backup (deliberate choice).
- Docs live in this repo, not in the app (the static artifact serves only index.html + assets); the in-app What's New and Legal pages carry the user-facing record.
- Legal documents are operationally complete drafts, not reviewed legal advice; liability wording and governing law remain flagged placeholders.
