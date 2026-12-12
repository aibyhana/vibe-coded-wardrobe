# Wardrobe ✨ a vibe coded wardrobe app

![vibe coded](https://img.shields.io/badge/100%25-vibe%20coded-d9487c) ![built with Claude](https://img.shields.io/badge/built%20with-Claude-fde8ef)

**This whole app is vibe coded.** I described what I wanted in plain words, Claude wrote every line, and I kept saying "make it better" until it felt right. No hand-written code, just vibes and a lot of feedback.

It's my personal wardrobe app: it knows every piece I own, checks the weather, tells me what to wear, and gives me brutally honest styling advice.

## What it does

- **Today:** picks an outfit from the real forecast (temperature, feels-like and rain), from a library of looks scored out of 10. Every look says "Already a 10/10" or exactly what would make it one. There's a week plan, a shuffle button and "Wear this" logging.
- **Wardrobe:** every piece by category, with search, filters, favourites and a colour story of the whole closet.
- **Stylist:** an honest style report with a score, what's working, what to fix, outfit formulas and a shopping list. A chat stylist is on every page, and "Rate my fit" scores a mirror selfie.
- **Clear out:** a keep, sell, donate or recycle verdict on every piece, estimated Vinted prices, and a Vinted listing writer.
- **Add pieces:** upload photos and the stylist tags them (name, category, colour, warmth) and gives a verdict.
- Works on phones (built for iPhone), with light and dark mode.

## How it's built (by vibes)

- One file, [`index.html`](index.html): plain HTML, CSS and JavaScript. No framework and no build step.
- It runs as a [Claude artifact](https://claude.ai), which gives it a database (pieces, outfit plans, the style report, the looks library), photo uploads, and Claude for the stylist features.
- Fonts: Instrument Serif and Manrope. One rose accent, soft blush and garment-tinted tiles.
- **Weather:** artifact pages can't call weather APIs themselves, so a daily scheduled Claude task looks up the forecast for my city each morning and writes it into the app's database. The page turns it into weather bands (freezing, cold, mild, warm, hot, plus rain) and picks looks to match.

## Running it

- **Best:** publish `index.html` as a Claude artifact with the `db`, `assets` and `sample` capabilities.
- **Quick look:** open `index.html` in a browser. It runs in local mode, saves to your browser only, and the AI stylist features are off.

## No wardrobe photos here

My clothes photos are deliberately not in this repo, and neither is my wardrobe data. The folders the app uses for product images (`photos/`, `clean/` and `cut/`) are git-ignored. A fresh copy starts empty: add your own pieces with your own photos.

---

*Vibe coded with [Claude](https://claude.ai). Expect good vibes, not unit tests.*
