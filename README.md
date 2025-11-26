Belajar Mandarin – HSK (Full site starter)
Files:
- index.html            : main app (offline-ready)
- hsk_all.json          : sample HSK data (replace with full list if available)
- sw.js                 : service worker for offline caching
How to use on iPhone:
1. Download the ZIP and unzip in Files app.
2. Open index.html in Safari (tap the file -> Share -> Open in Safari).
3. When loaded, the site will register a service worker and cache files for offline use.
To add full HSK data:
- Replace hsk_all.json with a JSON containing an array "levels" where each level has "level","vocab" (array of {h,p,m}) and optional "quiz".
