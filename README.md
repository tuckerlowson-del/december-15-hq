# DECEMBER 15 HQ

**One date. One hope. One new chapter.**

Personal headquarters app: countdown to 15 December 2026, story, family, prayer, Bible (Isaiah 6:8), notes, journal, sleepover planner (awaiting parents' decision), goals, and more.

## Web

Open [`www/index.html`](www/index.html) or the GitHub Pages site after it is enabled.

## Android APK

GitHub Actions builds a debug APK on every push to `main` and on version tags.

1. Open **Actions** → latest **Build APK** workflow → download **december-15-hq** artifact  
2. Or open **Releases** for `december-15-hq.apk`

Install on Android (allow install from unknown sources / this browser).

### Updates

- **Content updates:** the app loads live content from GitHub when online, so notes UI and countdown stay current without a new APK.
- **APK shell updates:** Settings → Check for updates reads `version.json` and opens the latest Release APK when `versionCode` is higher.

## Project layout

```
www/index.html          # the HQ web app
android/                # WebView shell
.github/workflows/      # APK build + release
version.json            # update metadata
```

## License

Personal project — use freely for your own December 15 HQ.
