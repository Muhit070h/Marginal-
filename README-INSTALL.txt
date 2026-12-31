MARGINALIA — INSTALLABLE PWA PACKAGE

WHAT'S INCLUDED
- index.html: Marginalia app (existing Supabase-connected version)
- manifest.webmanifest: install identity, standalone display and app icons
- sw.js: service worker for installability and app-shell offline fallback
- icons/: 192px, 512px, maskable 512px and 1024px black/white M icon
- _headers and netlify.toml: correct manifest/service-worker response headers

IMPORTANT
A ZIP file cannot itself be installed from Chrome. Chrome only offers Install app
after the site is hosted on HTTPS (or localhost for development), the manifest
loads correctly, and the service worker registers successfully.

EASIEST DEPLOYMENT (NETLIFY DROP)
1. Extract this ZIP on your phone.
2. Open https://app.netlify.com/drop in Chrome and sign in.
3. Upload the extracted folder's CONTENTS (index.html, manifest.webmanifest,
   sw.js, icons, _headers, netlify.toml). Do not upload the ZIP itself.
4. Wait for Netlify to publish the site and copy the HTTPS URL.
5. Open that URL in Chrome. Wait a few seconds, then reload once.
6. Open Chrome's three-dot menu. Choose "Install app" or "Add to Home screen".

IF INSTALL DOES NOT APPEAR
- Confirm the URL starts with https:// and opens index.html.
- Open https://YOUR-SITE/manifest.webmanifest and check that JSON appears.
- Open https://YOUR-SITE/sw.js and check that JavaScript appears.
- In Chrome, reload the app page and wait for service-worker registration.
- Try Chrome menu > Add to Home screen if "Install app" is not shown.

SUPABASE
The app's Supabase configuration is retained. The service worker deliberately
does not cache requests to *.supabase.co, so authentication and cloud data
continue to use the live backend and require an internet connection.

This package has been structurally checked locally. A live HTTPS deployment
and Chrome install test still require publishing it to a hosting provider.
