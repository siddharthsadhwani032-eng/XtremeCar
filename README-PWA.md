# Siddharth Drive PWA

This folder contains the updated single-file game plus PWA assets.

## Deploy
Upload/push the contents of this folder to the **root** of the existing static site repository and keep the existing Render build/publish settings. Ensure `/service-worker.js` is served from the site root with a JavaScript MIME type and `/manifest.webmanifest` is served as JSON/manifest.

## Install
- Android: open the HTTPS site in Chrome, use the Install app prompt or browser menu > Install app / Add to Home screen.
- Windows: open the HTTPS site in Edge or Chrome and use the install icon or browser menu > Install this site as an app.

## Offline limitation
The service worker caches the app shell only. The game depends on Three.js from jsDelivr and may need internet for that dependency and other remote resources. Full offline gameplay is not guaranteed.
