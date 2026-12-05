PoolExternal 4.1 — source project

New in 4.1:
- Four-tap playable-table rectangle calibration.
- Six-tap pocket-centre calibration.
- Heuristic ball type estimates: cue-like, stripe-like, solid-like, eight-like, or unknown.
- Offline 2-D shot simulation with ball collisions, rail reflections, friction and pocket capture.
- Break rack/aim preview.

Other features:
- Floating 8 shortcut and game launcher.
- User-approved one-shot screenshot capture through Android MediaProjection.
- Manual cue-ball placement.
- Prediction paths drawn over the captured screenshot.

Important limitations:
- The detector/classifier is heuristic and can mislabel objects, especially when balls overlap,
  are small, or are affected by glare/UI graphics. Review detections visually.
- Table calibration is manual: tap the four inside corners of the playable rectangle.
  Pocket calibration is manual: tap the centres of all six pockets.
- The physics is a generic 2-D equal-mass model with approximate friction and rail restitution.
  It is not the game's proprietary physics and will not exactly reproduce Miniclip behaviour.
- The "break simulator" currently shows a simplified rack and break-direction preview; it does
  not calculate a full realistic break outcome.
- The app does not read or modify game memory/files, does not inspect network traffic, and does
  not aim, shoot, or automate gameplay.
- Android asks the user to approve each screen-capture session.
- Kotlin-only project, no native libraries. It can run on a 32-bit Android runtime, but it does
  not generate an ARM32-only APK.

Build:
1. Open this folder in Android Studio.
2. Install Android SDK Platform 35 and use JDK 17.
3. Sync Gradle.
4. Build > Build APK(s).
5. If you want command-line builds, first generate/add a Gradle Wrapper from Android Studio
   (this source archive does not include gradlew.bat or the wrapper JAR).
6. APK: app\build\outputs\apk\debug\app-debug.apk

Build/test status:
- Source is supplied for Android Studio. It has not been compiled or tested on a device here.


PoolExternal 4.2 screenshot-based calibration update:
- Adds "Auto-Calibrate 8 Ball Pool Table" for the landscape layout in the three
  supplied reference screenshots (1536x709; normalized coordinates are used).
- Estimates the playable cloth rectangle and six pocket centres from that layout.
- The calibration is a starting point: verify the markers against each captured
  screenshot. Different UI scaling, aspect ratio, camera/view, or table theme can
  shift the geometry. Manual calibration remains available.
- Shot simulation now stops its time-step loop once all simulated balls stop.

Reference layout measured from the supplied screenshots:
- Playable area approx. x=20.12%-79.82% of image width,
  y=22.57%-87.20% of image height.
- Six pocket centres approx. (19.40%,20.73%), (50.00%,19.04%),
  (80.53%,20.73%), (19.40%,88.86%), (50.00%,90.27%), (80.53%,88.86%).

The ball detector and ball-type classifier remain heuristic. The screenshots
are useful references, but a single visual layout cannot guarantee robust
detection across all phone resolutions, animations, reflections, overlapping
balls, and game themes. Review detected circles and manually set the cue ball.
