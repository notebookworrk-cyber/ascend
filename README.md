# ASCEND

**Your Life. Your Learning. Your Ascent.**

ASCEND is a liquid-glass student operating system in a single page: Home (live clock, tasks, projects, quote), Calendar (day/week/agenda, timetable, study heatmap), AI Hub, Study (mastery from real quiz results), Notes (search, filters, editor), Focus Mode (Pomodoro timer) and Quiz.

## Install as an app (PWA)

1. Open the live site (GitHub Pages) in Chrome on Android.
2. Tap the menu → **Add to Home screen** (or **Install app** when offered).
3. ASCEND opens full-screen like a native app and works offline after the first visit.

Desktop: open the site in Chrome/Edge → click the install icon in the address bar.

## The AI Hub — honest note

The AI Hub runs **Qwen2.5-1.5B-Instruct** entirely in your browser via [WebLLM](https://github.com/mlc-ai/web-llm) — no account, no API key, no data sent to a server.

- **First load downloads ~900 MB of model weights** (cached in the browser afterwards).
- It needs **WebGPU**. On devices/browsers without WebGPU, or if the model fails to load, the app clearly switches to a **labelled demo mode** with built-in study answers — it never pretends the demo is the model.

## Your data

Everything is stored locally in your browser. Use **Settings → Export / Import** (JSON backup) to move your data between devices. Nothing is uploaded anywhere.

## Deploy

This folder is the whole site. Push its contents to the root of a GitHub repo (e.g. `ascend`) and enable **GitHub Pages → Deploy from branch → `/ (root)`**. The app uses only relative paths, so it works from `https://<user>.github.io/ascend/`.

To ship an update: bump the `CACHE` name in `sw.js` (e.g. `ascend-v2`) so installed apps pick up the new version.
