# 321 PUTT 2.0 — GitHub Pages

## Publish
Upload the contents of this folder to the root of your GitHub repository. Keep `index.html`, `styles.css`, `app.js`, `sw.js`, the manifest, and icons together in the repository root. The `legacy-321-putt/` folder is a preserved copy of the original app and is not used by the live root app.

In GitHub, open **Settings → Pages** and select **Deploy from a branch → main → /(root)**.

## Updated green-read workflow
1. Enter putt distance and green Stimp.
2. Tap **Start green read** and allow motion/orientation access if prompted.
3. The dedicated live-read screen shows the current sensor tilt and a phone placement guide. Keep the phone flat and use the same orientation at all three locations. The phone's **TOP** edge should point toward the hole at the ball, midpoint, and cup.
4. At each point, wait until the phone is settled, then tap **Read now**. There is no automatic countdown or automatic capture.
5. Move to the next point only when ready, then tap the continue button. Finish after the third reading.
6. If sensors are unavailable, use the manual entry option.

The sensor reads device orientation, not the true shape of the green. Keep the phone's placement and orientation consistent and validate sensor sign/zero settings on a known surface and practice green.

## Three-beat putting metronome
The metronome runs at the user's saved target of **76 BPM**. It repeats three distinct tones:
- Beat 1: start the stroke / takeaway
- Beat 2: reach the backswing apex
- Beat 3: contact

The beats are approximately 0.79 seconds apart. The visual tempo line is shown with the prescription. Audio starts only after tapping the metronome button because browsers require a user gesture.

## Important model note
The distance formula and 76 BPM target are the user's personal practice system. Elevation and lateral break outputs remain experimental estimates and should not be treated as a calibrated green-reading instrument. Three phone readings approximate a local profile; they do not map every contour of a putting surface.

## Cache refresh
The service-worker cache version is incremented with this release. If an older screen remains visible, close the installed web app, open the GitHub Pages URL in Safari, refresh, and if needed remove the old Home Screen shortcut and add it again after the new version loads.
