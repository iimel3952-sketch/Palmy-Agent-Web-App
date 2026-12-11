# Palmy Agent — Web App

[![Web app repo](https://img.shields.io/badge/GitHub-Palmy--Agent--Web--App-black)](https://github.com/iimel3952-sketch/Palmy-Agent-Web-App)
[![Website repo](https://img.shields.io/badge/GitHub-Palmy--Agent--Website-black)](https://github.com/iimel3952-sketch/Palmy-Agent-Website)
[![App repo](https://img.shields.io/badge/GitHub-Palmy--Agent-blue)](https://github.com/iimel3952-sketch/Palmy-Agent)
[![Release](https://img.shields.io/github/v/release/iimel3952-sketch/Palmy-Agent?label=Release)](https://github.com/iimel3952-sketch/Palmy-Agent/releases)
[![Downloads](https://img.shields.io/github/downloads/iimel3952-sketch/Palmy-Agent/total?label=Downloads)](https://github.com/iimel3952-sketch/Palmy-Agent/releases)
![Windows](https://img.shields.io/badge/Windows-Palmy--Agent.exe-blue)
![iPhone](https://img.shields.io/badge/iPhone-Expo%20Go-black)

**This repository is only for the Palmy Agent web app** — use Palmy in
your browser, like a chat website. Keep it separate from the other two:

- **App** (Expo / React Native, backend, Windows .exe source):
  [iimel3952-sketch/Palmy-Agent](https://github.com/iimel3952-sketch/Palmy-Agent)
- **Main website** (what the app is / where to get it):
  [iimel3952-sketch/Palmy-Agent-Website](https://github.com/iimel3952-sketch/Palmy-Agent-Website)
  · live at https://iimel3952-sketch.github.io/Palmy-Agent-Website/
- **Web app** (this repo): live at
  **https://iimel3952-sketch.github.io/Palmy-Agent-Web-App/**
  once GitHub Pages is enabled (Settings → Pages → Source: GitHub
  Actions) and this package is pushed to `main`.

**Links:** [Web app repo](https://github.com/iimel3952-sketch/Palmy-Agent-Web-App) ·
[Live web app (GitHub Pages)](https://iimel3952-sketch.github.io/Palmy-Agent-Web-App/) ·
[Main website](https://iimel3952-sketch.github.io/Palmy-Agent-Website/) ·
[App repo](https://github.com/iimel3952-sketch/Palmy-Agent) ·
[Latest release / Windows .exe](https://github.com/iimel3952-sketch/Palmy-Agent/releases/latest)

![Palmy Agent app](docs/screenshot.png)

![Palmy Agent app modes](docs/palmy-agent.gif)

## What it does today (honest status)

- Chat-style web UI with Palmy / WhatsApp / ChatGPT / Grok / Gemini /
  Coding modes, matching the app's mode names.
- **No public backend is deployed yet**, so live AI replies are not
  connected on this static page. Messages save only in your browser
  (localStorage), the page says so plainly, and no reply is faked.
  ChatGPT mode is not connected; Grok is not connected until a server
  key is set — same as the app.
- Clear local chats on the page; account/data deletion by email or
  in-app (Settings → Support → Delete account & data).
- Privacy, Terms, support, and download links on the page.

## Get the app

- **Windows:** download `Palmy-Agent.exe` from the
  [latest release](https://github.com/iimel3952-sketch/Palmy-Agent/releases/latest)
  (release asset, one file). No secrets inside; chat/login use the
  backend URL set in the app — no public backend is deployed yet.
- **iPhone:** Expo Go preview. TestFlight / App Store / Google Play
  are not live yet; links will be added only when they are real.
- **Price:** currently free. No paid plan, subscription, or in-app
  purchase today.

## This repo

- `index.html` — the whole web app (static, no build step)
- `assets/icon.png`, `assets/favicon.png` — app icon + favicon
- `docs/screenshot.png`, `docs/palmy-agent.gif` — app photo + GIF
  (same real files as the app/website repos; no broken images)
- `PRIVACY.md`, `TERMS.md`, `COMPLIANCE_CHECKLIST.md` — Apple App
  Store + Google Play compliance: original Palmy branding only, no
  OpenAI/xAI/Google/Meta logos, "not affiliated" disclaimer, honest
  free pricing, deletion path, permissions explained. Do not claim
  store compliance until the checklist's remaining items are verified.
- `LICENSE.md` — © 2026 Palmy Flask LLC, all rights reserved
- `.github/workflows/pages.yml` — deploys to GitHub Pages on push to
  `main` (enable once: repo Settings → Pages → Source: GitHub Actions)

ChatGPT, Grok, Gemini, and WhatsApp are names of their respective
owners. Palmy Agent is not affiliated with, endorsed by, or claiming
to be OpenAI, xAI, Google, or Meta.

Support: palmyflask@outlook.com · © 2026 Palmy Flask LLC. All rights reserved.
