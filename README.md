# 321 PUTT 2.0 — GitHub Pages

## Deploy
1. Create a GitHub repository (or make a backup branch of your existing app first).
2. Upload every file in this folder to the repository root.
3. Commit to `main`.
4. Open Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.
5. Open the published HTTPS URL in Safari and choose Share → Add to Home Screen.

## Features
- Distance in paces or feet; 1 pace = 3 feet.
- Stimp entry and original personal distance formula.
- Three-point longitudinal/lateral sensor capture with stability-based auto-save.
- Manual grade-entry fallback.
- 76 BPM three-beat tempo protocol.
- Local history, slope-estimation practice and sensor zero/sign settings.
- PWA/offline shell.

## Important limitations
- This is the GitHub Pages web/PWA version, not a compiled native iOS app. Native iOS/Core Motion is a later implementation.
- iOS sensor permission and behavior vary by browser/version. Use Safari over HTTPS and grant motion/orientation permission when prompted.
- The app cannot know whether the phone is at the ball, midpoint or cup. It prompts you to move between locations.
- The phone's top edge should point toward the hole at all three points. Validate axis signs on known slopes; invert an axis in Settings if needed.
- Orientation readings are relative to the saved zero. Set zero on a known level reference and use consistent phone placement. Turf, case/camera bump and placement can introduce error. A flat measurement plate is recommended for repeatable practice testing.
- Three local readings approximate the path; they are not a full green scan and can miss ridges or slope transitions.
- The elevation calculation is an experimental uniform-grade rolling approximation. The lateral break estimate preserves the user's personal heuristic. Neither is a validated universal putting formula or guaranteed aim recommendation. Validate against actual putts.

## Original formula preserved
For D in feet: backswing = D if D <= 20; otherwise 20 + 0.5 × (D - 20). Subtract (Stimp - 9) inches. Follow-through = half the adjusted backswing. At 8 paces (24 ft), Stimp 9: 22 inches back, 11 inches through.
