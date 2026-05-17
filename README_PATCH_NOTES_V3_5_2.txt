Navigator v3.5.2 — EBB Capability Syntax/Icon Package Patch

This patch fixes the v3.5.1 script-stopping syntax error caused by unescaped apostrophes in the Franklin / Structural Racism and Maathai / Green Belt Movement case prompts.

Because the syntax error stopped the main JavaScript bundle from loading, app navigation functions such as showWorkspace were unavailable and the visible buttons did not respond.

This package also includes the icons folder and updated service-worker cache name. Upload the full ZIP contents to the repo root, not only index.html, to avoid PWA icon/cache issues.

Deploy root should include:
index.html
manifest.json
sw.js
.nojekyll
icons/icon-180.png
icons/icon-192.png
icons/icon-512.png
icons/maskable-512.png

After deployment, open Navigator -> Help -> Clear PWA cache / unregister service worker, then reload.
