CONVERSATION LAB — 1,000-HOUR MASTERY

WHAT THIS IS
A mobile-first, installable website built from the 17-page 1,000-hour Communication Mastery Roadmap PDF. It includes:
- 7 phases and all hour gates
- 450h live transfer / 250h drills / 150h study / 150h review allocation
- Daily and weekly practice plan (30, 45, 60-minute modes)
- 30+ guided exercises across conversation, storytelling, humor, improvisation, expression and social calibration
- Daily prompt generator
- Story bank
- Baseline tests, 0–5 rubric, milestone gates
- Daily worksheet and humor-analysis worksheet
- Curated books, podcasts, video study, courses and Tashkent Toastmasters lead
- Local progress storage with JSON export/import backup

IMPORTANT DATA NOTE
Your progress is stored in your browser's local storage on the device you use. There is no account, server, cloud sync or analytics. Clearing browser data can erase progress. Use Export Backup regularly and keep the JSON file somewhere safe. Import replaces the current local data after confirmation.

RUN LOCALLY
1. Unzip the package.
2. Open index.html in a modern browser. The app works as a normal website; progress is saved in that browser.
3. For offline/PWA installation on iPhone, serve it over HTTPS (see below). Opening a local HTML file is not enough to enable the service worker or Add to Home Screen PWA behavior.

PUBLISH / USE ON IPHONE
Option A — Netlify Drop:
1. Visit https://app.netlify.com/drop
2. Drag the unzipped communication_mastery_app folder onto the page. The folder itself should contain index.html, manifest.webmanifest and sw.js at its top level.
3. Netlify provides an HTTPS website address.
4. Open that address in Safari on iPhone.
5. Tap Share -> Add to Home Screen -> Add.

Option B — GitHub Pages:
1. Create a repository and upload index.html, manifest.webmanifest, sw.js and icon.svg to the repository root.
2. Enable GitHub Pages in repository Settings -> Pages.
3. Open the generated HTTPS URL in Safari on iPhone.
4. Tap Share -> Add to Home Screen.

LIMITATIONS
- This is a client-side practice app, not a native iOS App Store application.
- It does not sync between devices. Export/import is the backup/migration route.
- Voice notes are not recorded or uploaded by this app. Use the iPhone Voice Memos app or your browser's recorder; store recordings privately.
- External course/resource links require internet access and current course fees/schedules may change.
- The Toastmasters Tashkent Telegram link is a practice lead; verify current meeting details before attending.
