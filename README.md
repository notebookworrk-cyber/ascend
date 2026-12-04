# ASCEND

**Your Life. Your Learning. Your Ascent.**

**Created and developed by Zoya.**

ASCEND is a liquid-glass student operating system in a single page: Home (live clock, tasks, projects, quote), Calendar (day/week/agenda, timetable, study heatmap), AI Hub with a real on-device model, Study (mastery from real quiz results), Notes (search, filters, editor), Focus Mode (Pomodoro timer) and Quiz.

A fresh install opens with a neutral "Welcome to ASCEND" — no default student identity. Each user sets their own name, subjects, timetable and preferences in onboarding and Settings.

## Install as an app (PWA)

1. Open the live site (GitHub Pages) in Chrome on Android.
2. Tap the menu → **Add to Home screen** (or **Install app** when offered).
3. ASCEND opens full-screen like a native app and works offline after the first visit.

Desktop: open the site in Chrome/Edge → click the install icon in the address bar.

## The AI Hub — real local model, no demo mode

The AI Hub runs a real model entirely in your browser via [WebLLM](https://github.com/mlc-ai/web-llm) (MLC) — no account, no API key, nothing leaves the device.

- **Model Manager** (Settings → AI & Models, or AI Hub): catalogue of Qwen2.5-Instruct models — 0.5B, 1.5B (recommended), 3B, 7B — with download progress, speed and ETA, pause/resume/cancel/retry, load/unload/switch, disk usage, and a health check that runs a real inference.
- **Qwen2.5-1.5B-Instruct (default) downloads ~900 MB** on first load, cached by the browser afterwards. Other models' sizes are shown in the in-app Model Manager.
- It needs **WebGPU**. The preflight check reports honestly whether the device supports it.
- **There is no demo mode.** If the model is not installed, the AI Hub shows a setup state with a button to open the Model Manager. It never serves canned answers or pretends to be the model. If a load fails, it shows the error and a Retry button.

## Your data

Data lives in the browser session. Use **Settings → Your data → Export / Import** (JSON backup) to keep your work across restarts and devices. Nothing is uploaded anywhere. This is a deliberate choice for this build (static PWA, no server).

## Deploy

This folder is the whole site. Push its contents to the root of a GitHub repo (e.g. `ascend`) and enable **GitHub Pages → Deploy from branch → `/ (root)`**. The app uses only relative paths, so it works from `https://<user>.github.io/ascend/`.

To ship an update: bump the `CACHE` name in `sw.js` (currently `ascend-v3`) so installed apps pick up the new version.

## Credits

- **Created and developed by Zoya.**
- Third-party notices: WebLLM / MLC (Apache-2.0), Qwen2.5 model weights (per Alibaba's model licence), Open-Meteo weather API, Inter & JetBrains Mono fonts (OFL). No analytics, no ads, no tracking in this build.
