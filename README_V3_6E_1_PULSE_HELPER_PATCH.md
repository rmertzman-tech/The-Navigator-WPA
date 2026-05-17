Navigator v3.6E.1 — Complete Pulse Helper Fixed Build
==========================================================

This is a complete ready-to-upload ZIP based on the original v3.6E Visual Polish and Accessibility package.

Fixed issue
-----------
The v3.6E Student Reflection Export panel called getPulseLowestSignal(...) during startup, but that helper was missing. Because renderAll() attempts to render the output panel during startup, the app could appear visually loaded while the script failed before navigation functions such as showWorkspace() were fully available.

Files patched
-------------
- index.html: added getPulseSignalEntries(...), getPulseLowestSignal(...), and getPulseHighestSignal(...); updated Student Reflection Export to use the highest-signal helper; added a navigator-build marker.
- check.js: patched the same helper logic for source consistency.
- sw.js: updated the PWA cache name to navigator-v3-6e-1-pulse-helper-shell so stale cached app shells are replaced.
- manifest.json: updated description for the v3.6E.1 complete build.

Upload instructions
-------------------
Upload/replace these files in the GitHub Pages/PWA repo:
- index.html
- manifest.json
- sw.js
- README_V3_6E_1_PULSE_HELPER_PATCH.md

Keep or replace as needed:
- icons/
- .nojekyll
- existing guide/readme files

After upload
------------
1. Open the GitHub Pages app.
2. Refresh once.
3. If the old version persists, open Help and use the PWA cache clear/unregister option, then reopen the app.
4. Check Home, Pulse, Twin, Moves, Memory/Student Reflection Output, and Help.

Validation performed in build
-----------------------------
- Confirmed index.html contains getPulseLowestSignal(...).
- Confirmed index.html contains getPulseHighestSignal(...).
- Confirmed sw.js contains the updated v3.6E.1 cache name.
- Confirmed inline script syntax with node --check after extraction.
- Confirmed check.js syntax with node --check.
