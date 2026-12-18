<p align="center"><img src="screenshots/icon.png" width="96" alt="Focus Garden app icon"></p>
<h1 align="center">Focus Garden</h1>
<p align="center"><b>A focus timer that grows a garden.</b><br>An iPhone app by Swaroop (<a href="https://github.com/sgurivilli">@sgurivilli</a>)</p>

<p align="center"><img src="screenshots/screen-1.jpg" width="200" alt="Focus Garden screen 1"> <img src="screenshots/screen-2.jpg" width="200" alt="Focus Garden screen 2"> <img src="screenshots/screen-3.jpg" width="200" alt="Focus Garden screen 3"> <img src="screenshots/screen-4.jpg" width="200" alt="Focus Garden screen 4"> <img src="screenshots/screen-5.jpg" width="200" alt="Focus Garden screen 5"> <img src="screenshots/screen-6-dark.jpg" width="200" alt="Focus Garden screen 6"></p>

## About

Focus Garden turns deep work into something you can see. Start a focus session and, when it ends, a new plant takes root in your garden. Each plant is generated from the session itself, so no two are alike, and its color shows what you were working on.

Work in focus and break cycles, choose 15, 25, 45 or 60 minutes, tag sessions as work, study, create or life, and add calming brown noise, rain or waves. Your stats show minutes today, your daily streak, total sessions and a chart of the past week.

The home screen features a living 3D tree that grows fuller as your garden grows.

## Features

- Focus, short-break and long-break cycle
- A unique procedural plant for every finished session
- Session tags with colors
- Brown noise, rain and ocean ambience
- Streaks, daily minutes and a weekly chart
- Haptic and chime when a session ends
- Live 3D tree that grows with your garden

## Try it

- **In a browser:** open `index.html`, or visit https://sgurivilli.github.io/focus-garden-/ once GitHub Pages is turned on.
- **On your iPhone:** you need a Mac with Xcode 15 or later and Node 20 or later.

```bash
git clone https://github.com/sgurivilli/focus-garden-.git
cd focus-garden-
npm install
npm run ios
```

In Xcode, select the **App** target, open **Signing & Capabilities**, choose your Apple ID as the team, pick your iPhone or a simulator and press **Run**.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript with iPhone-style navigation, including a tab bar, large titles, swipe-down sheets and swipe-back.
- The 3D home-screen model is built from Three.js primitives. The iOS build bundles Three.js so it works offline.
- Capacitor 7 with Swift Package Manager, plus the Haptics, Status Bar and Splash Screen plugins.
- The app icon and launch screen are generated and live in `ios/App/App/Assets.xcassets`.
- All data is stored on the device. There are no accounts and no tracking.

| | |
|---|---|
| Bundle ID | `com.sgurivilli.focusgarden` |
| Category keywords | pomodoro, focus timer, productivity, study, deep work, habit, garden |
| App Store listing text | [APP_STORE.md](APP_STORE.md) |

## License

MIT © Swaroop
