2027 Personal Life Dashboard — PWA package

Files:
- index.html: dashboard app
- manifest.json: Home Screen app name, icon and appearance
- sw.js: offline caching service worker
- icon-192.png and icon-512.png: app icons

Important:
To use Add to Home Screen as a full web app and enable service-worker offline caching, host these files at a public HTTPS address. Opening index.html directly from Files works as a local HTML document but cannot install the service worker. On iPhone, open the hosted URL in Safari, tap Share, choose Add to Home Screen, keep Open as Web App enabled, then tap Add.

Dashboard data is stored locally in the browser/app web storage. Export JSON backups from the dashboard regularly; browser storage can be cleared by device/browser settings.
