<p align="center">
  <img src="docs/logo.svg" width="120" alt="Textower logo">
</p>

<h1 align="center">Textower</h1>

<p align="center">
  <b>Your phone is your SMS tower.</b><br>
  Send OTP and notification SMS from your own Android phone through a simple REST API,<br>
  using the SIM and SMS plan you already have.
</p>

<p align="center">
  <a href="https://github.com/samiran-biswas/textower-releases/releases/latest">
    <img src="https://img.shields.io/badge/Download-APK-B8F35A?style=for-the-badge&logo=android&logoColor=0A0E0D&labelColor=1B2A14" alt="Download APK">
  </a>
  &nbsp;
  <a href="https://github.com/samiran-biswas/textower-releases/releases/download/v1.1.0/textower-explainer.mp4">
    <img src="https://img.shields.io/badge/Watch-3--min%20explainer-EAF2EE?style=for-the-badge&logo=youtube&logoColor=0A0E0D&labelColor=1B2A14" alt="Watch the explainer video">
  </a>
</p>

<p align="center">
  <img src="docs/screenshots/02-live.png" width="250" alt="Textower main screen">
  &nbsp;
  <img src="docs/screenshots/04-curl-panel.png" width="250" alt="Built-in curl examples">
  &nbsp;
  <img src="docs/screenshots/01-offline.png" width="250" alt="Gateway off">
</p>

This repository hosts the **Textower Android app downloads**. The source code is private.

▶️ New here? **[Watch the 3-minute explainer video](https://github.com/samiran-biswas/textower-releases/releases/download/v1.1.0/textower-explainer.mp4)**: how Textower works, setup, the app, the API and tips.

## Install

1. Download **`Textower-x.y.z.apk`** from the [latest release](https://github.com/samiran-biswas/textower-releases/releases/latest) on your Android phone (Android 7.0 or newer).
2. Open it and allow **Install unknown apps** when asked.
3. Open Textower and tap **Start gateway**.
4. Allow the **SMS** permission. On Android 13 and newer, sideloaded apps first need one extra step:
   *Settings → Apps → Textower → ⋮ → Allow restricted settings*, then *Permissions → SMS → Allow*.
   The app shows you these steps.
5. Tap **Keep alive** so Android doesn't stop the gateway, and keep the phone charging on Wi-Fi.
6. Tap **Send a test SMS** to check your SIM works.

**Verify the download (optional):** each release lists the APK's SHA-256. On a computer, check it with `shasum -a 256 Textower-1.1.0.apk`.

## Use it

Your computer must be on the same Wi-Fi as the phone. The app's **API · curl** panel gives you a ready command for every endpoint, already filled in with your phone's address:

```bash
curl -X POST \
  "http://PHONE_IP:8080/api/sms" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_API_KEY" \
  -d '{
    "to": "+91XXXXXXXXXX",
    "message": "Use 482913 to sign in",
    "request_id": "login-1001"
  }'
```

| Method | Path | What it does |
|---|---|---|
| POST | `/api/sms` | Send one SMS (repeating a `request_id` never sends twice) |
| POST | `/api/sms/bulk` | Send up to 50 SMS |
| GET | `/api/sms/{id}` | Status: PENDING → SENT → DELIVERED, or FAILED with a reason |
| GET | `/api/sms?limit=20` | Recent messages |
| GET | `/api/stats` | Counters and remaining rate limit |
| GET | `/api/health` | Is the gateway up (no key needed) |

Send the key in the `X-API-Key` header. Open `http://PHONE_IP:8080` in a browser for a small web console.

## Good to know

- **Carrier filters:** Indian carriers block SMS containing **"OTP"** or **"verification code"** when sent from a personal SIM. The phone reports *generic failure*. Wording like *"Use 482913 to sign in to My App"* is delivered.
- **Limits:** "unlimited" SMS packs usually cap at about 100 SMS a day. The app adds its own per-minute, hourly and daily limits.
- **Best for** personal projects, internal tools, prototypes and testing. For OTPs to customers at scale, Indian regulation (TRAI DLT) requires a registered sender ID through an SMS provider.
- The app is **send-only**: it never reads your SMS inbox or contacts, and nothing is included in backups.

## Permissions

| Permission | Why |
|---|---|
| Send SMS | To send the messages you request through the API |
| Internet / Wi-Fi state | To run the local API server |
| Foreground service, wake lock, start at boot | To keep the gateway running, including after a reboot |
| Notifications | To show the "gateway running" status |
| Ignore battery optimizations | Optional, asked only when you tap **Keep alive** |

© 2026 Samiran Biswas. All rights reserved.
