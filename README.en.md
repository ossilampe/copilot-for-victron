![VoltPilot](bilder/titel.png)

# VoltPilot

[Deutsch](README.md) · **English**

Developed by [ossilampe](https://github.com/ossilampe).

*Until December 2026 the app was called “Copilot for Victron”.*

Your Victron system on your phone and in **Android Auto**: solar, battery, grid and consumption at a glance, at home, in your motorhome and on your boat. Free and without ads.

> [!NOTE]
> **Testers wanted!** The app is not in the Play Store yet. See [Become a tester](#become-a-tester) to join.

| Overview | Details | Favourites | Light theme |
|:---:|:---:|:---:|:---:|
| ![Overview with daily yield](bilder/en-tag.png) | ![Temperatures and battery](bilder/en-unten.png) | ![Switching favourites](bilder/en-favoriten.png) | ![Overview in the light theme](bilder/hell.png) |

All pictures show invented demo values.

## What the app does

- **Live values:** power of solar, battery, grid and consumption, plus state of charge, voltage, current and temperature of the battery
- **Energy:** yield, consumption, grid import and export per day, week, month and year
- **Temperatures:** sensors connected to your GX device
- **Switch favourites:** switches on the GX device, such as a Shelly for a light, pump or garage door
- **Protection against mistakes:** optional confirmation, and on the phone also fingerprint or PIN
- **Android Auto:** large tiles that you choose yourself
- **Languages:** German, English, French, Italian, Dutch, Swedish, Spanish, Turkish
- **Theme:** light, dark or same as the device

## In the car

![Start page in Android Auto](bilder/auto-en.png)

*Taken in the Android Auto simulator, with labels and values replaced by demo values.*

Your favourites are under “Switches”. The app is set up on the phone only, preferably while parked. The car decides how many tiles fit on the start page, usually six.

## What you need

- a phone with **Android 8 or later**
- a **GX device** (such as a Cerbo GX) connected to the internet and the [VRM portal](https://vrm.victronenergy.com)
- a free **VRM access token**
- for the car display: **Android Auto**

No system at hand? Use the **demo** on the first screen to try everything with invented values, without an account.

## Setup

### 1. Create an access token

The token is a key that lets the app read your installation. It does not need your VRM password.

1. Sign in to the [VRM portal](https://vrm.victronenergy.com).
2. Open the preferences, then **Integrations → Access tokens**.
3. Add a new token, for example with the name “Phone”.
4. Copy it right away. If you lose it, simply create a new one.

### 2. Connect the app

1. Enter the e-mail address of your VRM account in the app.
2. Paste the token and tap **Connect**.
3. If you have several installations, choose the right one.

### 3. Add favourites

1. Enable the Shelly on the GX device under **Settings → Integrations → Shelly devices**.
2. Set VRM access on the GX device to full access, otherwise the app can only show values and not switch.
3. Open **Favourites** in the app and tap **Add** next to the switch.

> [!WARNING]
> For gates and doors: choose the push-button option (short pulse) and also set “Auto off” in the Shelly. Only switch when you can see the gate. The app confirms that the GX device has switched. It cannot see whether the gate has really moved.

## Troubleshooting

| Problem | What helps |
|---|---|
| VRM refuses the sign-in | Check the e-mail address or create a new token |
| Values are outdated | Check that the phone and the GX device are online |
| No probe detected | Check the plug of the temperature sensor on the GX device |
| No switch visible | Enable the Shelly on the GX device, see above |
| Daily values lag a little | Normal, VRM does not store them every second |

## Your data

- The app talks directly to the servers of Victron Energy over an encrypted connection.
- The developer does not receive any of your data through the app. There is no server of our own, no ads and no tracking.
- The access token is stored encrypted on your phone. Do not share it, and do not put it in a bug report.
- Lost your phone? Delete the token in the VRM portal to block access.

Read the full [privacy policy](https://ossilampe.github.io/copilot-for-victron/datenschutz.html#en).

## Become a tester

Before the app may enter the Play Store, Google requires a test with at least 12 people over 14 days.

1. Send an e-mail to **copilotforvictron@gmail.com** with the Google address you use in the Play Store. It is only used to give you access to the test.
2. You will get the link as soon as the test starts.
3. Use it to join as a tester, install the app and please stay for **at least 14 days**.
4. Tell me what you like, what is missing and what does not work.

Testers with Android Auto and native speakers of French, Italian, Dutch, Swedish, Spanish and Turkish are especially welcome.

## Legal

This is a private, **unofficial** app. It is not made by Victron Energy and is not affiliated with Victron Energy. “Victron” is a trademark of its respective owner, as are “Android Auto”, “Google Play” and “Shelly”.

This is the documentation. The source code of the app is not included.
