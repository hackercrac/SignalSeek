# SignalSeek

Find a better network signal, fast. SignalSeek scans the signal around you as you walk, warns you in dead zones, and guides you to the strongest spot with an arrow, vibration pulses and directional sound.

## Download

**Android:** [Download SignalSeek.apk](https://github.com/hackercrac/SignalSeek/releases/download/latest/SignalSeek.apk)

iPhone: not available yet.

## How to install on Android
1. Download the APK from the link above.
2. Tap the file. If asked, allow your browser to install unknown apps.
3. If Play Protect says "unrecognized app", tap **More details → Install anyway**.
4. Open SignalSeek and allow the location and phone permissions. Android needs them to read signal strength.

## Features
- Real Wi-Fi (dBm) and cellular signal readings on Android
- Poor-signal alert with sound and vibration
- Live radar map that records signal quality as you move
- Guidance arrow to the strongest spot found
- Vibration pulses that speed up as you get closer
- Directional sound: beeps come from the side the target is on
- Dark blue liquid glass interface
- Demo mode with a simulated room, so you can try it anywhere

## How it works
1. Every second or so the app reads your signal strength and saves it with your estimated position.
2. Position comes from step detection (motion sensors) and heading from the compass.
3. If the signal stays poor, the app picks the strongest spot it has mapped and points you to it.
4. When you reach a strong spot, it plays a chime and vibrates.

## Limits
- Android only for now.
- Indoor positioning drifts over long walks, so it works best over short distances.
- The current APK is a debug build, so Android shows a warning when installing..

## Build it yourself
Push to GitHub. The **Build APK** workflow in the Actions tab produces `app-debug.apk`.
Stack: Android WebView, Java, HTML/CSS/JavaScript, GitHub Actions.

## Roadmap
- iPhone web version
- Signed release build and Play Store listing
- More accurate indoor positioning
- Signal history and saved maps

## Author
Onuegbu Patrick Chijioke
B.Eng. Telecommunications Engineering, FUTO
[LinkedIn](https://www.linkedin.com/in/onuegbu-patrick)
