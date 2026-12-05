SMART MAINTENANCE HUB — PWA / GITHUB PAGES PACKAGE

Required files (keep these names together in the same folder):
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png

Optional brand asset:
- amara-raja-logo.png

GitHub Pages steps:
1. Upload all required files to your repository root (or Pages folder).
2. Enable GitHub Pages from Settings -> Pages.
3. Open the HTTPS site in Chrome.
4. Wait 10–20 seconds for the service worker to activate.
5. Open Chrome menu -> "Install app" (or "Add to Home screen").

If Chrome still says "This app cannot be installed":
- Hard refresh the page.
- Close every tab of the site and reopen it.
- Clear the site data/cache once, then reopen.
- Confirm manifest.webmanifest, sw.js, icon-192.png and icon-512.png return HTTP 200.
