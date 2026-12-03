MEGABYTE TRADING CLOCK — Android installable web app

PACKAGE CONTENTS
- index.html: complete responsive app
- manifest.webmanifest: install metadata
- sw.js: offline cache service worker
- icon.svg: app icon

INSTALL ON ANDROID
1. Upload/extract this folder to a static HTTPS host (for example, your own website or a static hosting provider).
2. Open the hosted HTTPS address in Chrome on Android.
3. Open Chrome menu (⋮) and choose "Install app" or "Add to Home screen".
4. Launch MEGABYTE Trading Clock from your home screen.

BROKER TIME
The broker clock is configured as a fixed UTC offset. Check your broker's server time/offset and select it in the app. Some brokers change between UTC+2 and UTC+3 seasonally; adjust the setting when their server offset changes.

SESSION MODEL
Session hours are based on standard local market conventions:
Sydney 08:00–17:00 local; Tokyo 09:00–18:00 local;
London 08:00–17:00 local; New York 08:00–17:00 local.
The app converts these using the device browser's IANA timezone database, so DST shifts are reflected in Zimbabwe time.

XAUUSD WINDOWS
The displayed gold windows are reference trading periods, not trade signals or guarantees. Confirm spreads, economic releases, price action and risk limits.

NOTIFICATIONS
Grant browser notification permission. Browser/platform restrictions may mean alerts are most reliable while the app is open.

REMINDER SETTINGS (V1.1)
- Turn on Session opening reminders and/or XAUUSD window reminders.
- Choose 5, 10, 15 or 30 minutes before the event.
- Press Enable notifications and grant permission.
- The app checks reminders while it is open. Android/browser background limits can prevent scheduled notifications when the app is fully closed.

SESSION START / END BELL UPDATE
- Session start bell: rings at the opening time of Sydney, Tokyo, London and New York.
- Session end bell: rings at the closing time of each session.
- Enable both switches in Alerts & app settings.
- Tap "Enable notifications & sound" once to grant notification permission and unlock audio playback.
- Keep the app running for reliable in-app audio reminders. Android/browser background restrictions may prevent sound when the app is fully closed.
