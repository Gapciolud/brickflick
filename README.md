# Brickflick 🧱🎬

**A free, open-source stop-motion studio for your phone — made for brick-built movies.**
No install, no account, no ads. Open it in your phone's browser, add it to your Home Screen, and start animating.

## Features

| | |
|---|---|
| **Live camera + onion skin** | See the last two frames as a ghost over the live view, with adjustable strength. |
| **Anti-flicker lock** | Locks exposure, focus and white balance (on cameras that support it). |
| **Self-timer** | 2 s / 5 s countdown so your tap never shakes the shot. |
| **Rule-of-thirds grid** | Frame your scenes like a cinematographer. |
| **Timeline editing** | Select any frame: hold it longer (×2, ×3…), duplicate, move, delete, or shoot new frames after it. |
| **Unlimited undo** | Every edit can be undone (Ctrl/⌘+Z on a keyboard). |
| **Title cards** | Brick-studded title and credit cards in four colours. |
| **Soundtrack** | Add any audio file — it plays in preview and is mixed into the export. |
| **HD export** | 1280×720 MP4 (Safari) or WebM (Chrome/Android), then save or share straight to your gallery. |
| **Hands-free shutter** | Shout “STOP!”, clap or snap — any short loud sound takes a frame. Offline and instant, with a live level meter and sensitivity slider. (Speech-recognition “stop” is available too.) |
| **Sound effects** | 14 built-in sounds (explosions, crash, squeaks, tiny scream, laser, boing, footsteps…) attached to any frame. |
| **Record your voice** | Record dialogue or your own effects (up to 30 s) straight onto a frame, or add any audio file. |
| **Sound layers** | Sounds show as bars under the frames, stacked in layers. Drag a bar to move it, tap it to cut where it stops or change its volume. |
| **Remote shutter** | Space / Enter / volume-up keys trigger the shutter — works with most Bluetooth selfie remotes. |
| **Offline + private** | Installable PWA. Every frame stays on your device (IndexedDB). |
| **Any frame rate** | 5, 8, 10, 12, 15 or 24 fps. |

## Get the Android app

1. On your Android phone, open **[Releases → Brickflick for Android](https://github.com/Gapciolud/brickflick/releases/tag/android-latest)** and tap **Brickflick.apk**.
2. Open the downloaded file. If Android asks, allow your browser to install apps.
3. Open Brickflick and allow the camera.

The APK is rebuilt automatically by GitHub Actions on every push (`.github/workflows/android.yml`, using [Capacitor](https://capacitorjs.com)).
On iPhone, open the web app in Safari and choose **Share → Add to Home Screen**.

## Use it

1. **Try it now: https://gapciolud.github.io/brickflick/** — or host your own copy over **HTTPS** (camera access needs it) with GitHub Pages:
   *Settings → Pages → Deploy from branch → `main` / root*.
2. Open the URL on your phone and choose **Add to Home Screen**.
3. Tape the phone down, set up your scene, and tap the red shutter for every frame.

Running locally: `npx serve .` then open the printed address (localhost counts as secure).

## Tech

One `index.html` with zero dependencies (just Google Fonts), plus `manifest.json`, `sw.js` and `icon.svg`.
Camera via `getUserMedia`, export via `canvas.captureStream()` + `MediaRecorder`, storage via IndexedDB.

## Not affiliated

Brickflick is an independent fan tool. It is not made, sponsored or endorsed by any toy company.
LEGO® is a trademark of the LEGO Group.

## License

MIT
