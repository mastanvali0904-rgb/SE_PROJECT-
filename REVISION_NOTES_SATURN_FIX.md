# Nexus DMS — Presentation Stability & Saturn Background Update

This update addresses the issues shown in the user's screenshots.

## Visual updates
- Fixed the light-theme sidebar contrast. A generic `.glass-surface` background rule had been overriding the dark-green sidebar; the more-specific `.sidebar.glass-surface` rule now preserves the report-aligned forest-green identity in both themes.
- Removed the DEMO MODE / FIREBASE MODE environment pill and its separator from the top bar. The footer no longer repeats the demo/live label.
- Replaced the small floating orb pseudo-elements with a larger animated Saturn scene: a warm glass planet with layered rings, independent ring rotation, subtle surface/cloud movement, and a slow path that moves around the page.
- Kept the Saturn behind the application surfaces and non-interactive so it does not block page controls or reduce text contrast.
- Respects `prefers-reduced-motion` and scales down on small screens.

## Stability updates
- Removed the full-screen loading gate from the authenticated app layout. Pages now render while Firestore collections synchronize.
- Added an eight-second Firestore first-sync watchdog. If initial listeners stall, the workspace remains visible with a non-blocking sync warning rather than an endless full-screen loader.
- Added a bounded authentication/profile loading fallback so a stalled Firebase request cannot leave the whole browser on a permanent splash screen.
- Added a React error boundary with a visible recovery screen and reload action instead of silently rendering a blank canvas after a page render exception.

## Run locally
From the inner `dms_rebuilt` folder (the folder containing `package.json`):

```powershell
npm.cmd install
npm.cmd run dev
```

For users whose PowerShell execution policy blocks `npm.ps1`, call `npm.cmd` or the full `C:\Program Files\nodejs\npm.cmd` path.

## Important
The source was updated and statically reviewed, but this environment could not complete dependency installation or run a production Vite build. Please run `npm.cmd run build` on the local Windows machine after dependencies have installed. If the new error-recovery screen appears, copy its displayed error message for targeted diagnosis.
