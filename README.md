# Deutsch Daily

A small iPhone-first Progressive Web App for German A1–B1 vocabulary.

## What's included
- A1, A2 and B1 starter vocabulary (45 cards)
- German → English and English → German modes
- Noun articles and plural forms, example sentences and translations
- "Missed it" resets the card and schedules it to return in about 2 minutes
- "Got it" moves it through review intervals of 1, 3, 7, 14, 30 and 60 days
- Daily goal, review stats, vocabulary list
- Local progress storage and offline cache after first visit

## Publish it so you can install it on iPhone
This folder must be hosted at an HTTPS address for iPhone Home Screen installation and service-worker offline support.

A simple free option:
1. Create a GitHub account if you don't already have one.
2. Create a new public repository named `deutsch-daily`.
3. Upload all files from this folder to the repository root.
4. In repository Settings → Pages, choose "Deploy from a branch", select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Your URL will look like `https://YOUR-USERNAME.github.io/deutsch-daily/`.
6. Open that URL in Safari on your iPhone → Share → Add to Home Screen.

Progress is saved in Safari storage on that iPhone. It is not synced between devices in this starter version.

## Important
The 45 words are a starter deck, not a complete or officially certified Goethe/telc A1–B1 vocabulary list. The review scheduler is a simple Leitner-style implementation.
