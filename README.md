# Deutsch Daily v3

## Included
- 278 previous distinct German entries plus 546 new cards.
- 824 unique headwords after de-duplication, with two legacy duplicate cards retained for progress compatibility.
- Level mix: A1 299, A2 267, B1 260 cards (includes two repeated headwords in the older collection).
- Random card selection across whichever levels are selected, including All levels.
- German ↔ English, noun plurals where supplied, spaced repetition and missed-word return.
- Offline cache: the full app and vocabulary are embedded in `index.html`; the service worker precaches the app shell and claims clients.
- Existing progress uses the same localStorage key (`deutschDaily_v1`) so it should be retained when replacing files at the same website origin.

## Update your existing GitHub Pages app
1. Download and unzip this package.
2. Upload/replace `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, and `icon-512.png` in the same repository and same folder where your current app lives.
3. Keep the same website URL. Do not delete the repository or change the URL.
4. Wait for GitHub Pages to publish.
5. On your iPhone, close the installed Deutsch Daily web app completely, then reopen it while online. If it still shows the old version, open the site in Safari and reload once.
6. In Deutsch Daily → Progress, check the Offline use note. After the first successful reload, enable Airplane Mode and reopen the Home Screen app to test.

## Offline notes
- Requires HTTPS hosting (GitHub Pages provides HTTPS).
- The first successful online visit is required to install the service worker and cache the app.
- Flashcards and progress work offline after caching.
- Progress is stored locally on this iPhone/browser and is not synced to other devices.
- Clearing Safari website data can erase progress and the offline cache.

## Vocabulary coverage and attribution
This is a large curated A1–B1 study collection, not an official complete telc word list and not a guarantee of every possible exam word. telc publishes level-specific vocabulary lists for its *Einfach gut!* materials; the CEFR/telc level labels in this app are study guidance rather than official certification. See https://www.telc.net/lehrmaterialien/downloadbereich/ and the A1/A2/B1 alphabetic lists linked there.
