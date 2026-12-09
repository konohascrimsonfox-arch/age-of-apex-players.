AGE OF APEX PLAYERS — IPHONE PWA DEMO (v164 BASE)

PACKAGE CONTENTS
- index.html: v164 game prototype with iPhone safe-area and touch-control presentation adjustments.
- manifest.webmanifest: installable standalone app metadata.
- sw.js: service worker for offline shell caching after first successful load.
- icons/: iOS Home Screen and PWA icons.

IMPORTANT: INSTALLATION REQUIRES HTTPS HOSTING
A ZIP or local HTML file cannot be installed as a PWA directly. Upload the CONTENTS of this folder to a static web host that serves HTTPS, keeping the folder structure intact. The service worker must be served from the same origin and path scope as index.html.

IPHONE INSTALL STEPS
1. Open the hosted HTTPS address in Safari on the iPhone.
2. Allow the first load to finish while online (this installs the offline cache).
3. Tap Share (square with upward arrow).
4. Choose Add to Home Screen.
5. If shown, enable Open as Web App, then tap Add.
6. Launch Age of Apex from the new Home Screen icon.

NOTES
- Designed for landscape play; rotate the iPhone for the intended game view.
- Touch D-pad and RUN / E controls are enlarged for iPhone.
- The existing game save remains in browser-local storage for this origin. Use the in-game BACKUP tools periodically; browser storage is not a cloud save.
- Offline launch is intended after the first successful online load and service-worker installation. First-time install and any future updates require internet access.
- This is a PWA wrapper around the existing HTML prototype, not a native App Store application.
- No live iPhone Safari installation or device gameplay test has been performed yet.
