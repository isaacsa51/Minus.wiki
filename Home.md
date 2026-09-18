## Minus Wiki

Welcome to the official **Minus** wiki — the user guide and the "how does it actually work" reference for the app.

Minus is a calculator-style budget tracker. You type an amount, tap the checkmark, and the app immediately tells you how much you can still spend **today**, **this week**, **this biweek** or **this month**. Everything runs on your device — no account, no server, no sync.

> 🖼️ **Image placeholder** · `assets/screens/home-hero.png`
> _Suggested capture: the main screen with the Budget Pill, editor and numpad visible._

## Where to start

| I want to…                                                     | Go to                                                 |
| -------------------------------------------------------------- | ----------------------------------------------------- |
| Install the app and set up my first budget                     | [[Getting Started]]                                   |
| Know what every screen, button and gesture does                | [[Components]]                                        |
| Understand how the "safe to spend" numbers are calculated      | [[Budget Logic]]                                      |
| Know what happens when a period ends (and what rollover means) | [[Period Lifecycle and Rollover]]                     |
| Track subscriptions and recurring bills                        | [[Recurring Expenses and Subscriptions]]              |
| Track what I owe on my credit card                             | [[Credit Card Tracking]]                              |
| Understand or fix notifications                                | [[Notifications and Reminders]]                       |
| Read my spending charts and the savings recommendation         | [[Analytics]]                                         |
| Back up, restore, or know where my data lives                  | [[Data Handling and Privacy]]                         |
| See every setting explained                                    | [[Settings Reference]]                                |
| Put Minus on my home screen, quick settings or watch           | [[Widgets and Quick Actions]] · [[Wear OS Companion]] |
| See real-world setups                                          | [[Examples and Use Cases]]                            |
| Something is not working                                       | [[FAQ]]                                               |

## The offline-first philosophy

Minus is built with privacy at its core. Your data is yours:

- Every expense, budget and setting is stored **only on your device** (a local SQLite database plus app preferences).
- The app has **no network code**. The FOSS build declares no `INTERNET` permission at all, and there are no analytics or crash-reporting SDKs.
- There is no account, no cloud sync and no telemetry. If you switch phones, you move your data yourself with the CSV backup (see [[Data Handling and Privacy]]).
- Optional privacy extras: a **privacy mode** that blurs every amount on screen, and **biometric confirmation** before editing expenses from past periods.

## Get the app

Minus ships as two APK variants on every release:

| Variant    | Where                                                                                                                                                                            | Notes                                                                     |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **FOSS**   | [IzzyOnDroid](https://apt.izzysoft.de/packages/com.serranoie.app.minus), [GitHub Releases](https://github.com/isaacsa51/Minus/releases)                                          | No Google Play Services. No Wear OS bridge.                               |
| **WearOS** | [GitHub Releases](https://github.com/isaacsa51/Minus/releases) (`Minus-WearOS-vX.Y.Z.apk`), [Google Play](https://play.google.com/store/apps/details?id=com.serranoie.app.minus) | Includes the phone ↔ watch sync bridge, which needs Google Play Services. |

Both variants share the same features otherwise. See [[Wear OS Companion]] for the difference in detail.

## Contributing & translations

- Bugs and ideas: [open an issue](https://github.com/isaacsa51/Minus/issues) or use **Settings → Found a bug?** inside the app, which packs the details (and an error log) into an email for you.
- Code: read the [Contributing Guidelines](https://github.com/isaacsa51/Minus/blob/master/CONTRIBUTING.md) and the [Project Overview](https://github.com/isaacsa51/Minus/blob/master/PROJECT_OVERVIEW.md) for the architecture (Jetpack Compose, MVI, Hilt, Room, WorkManager + AlarmManager).
- Translations: Minus is available in 13 languages through [Crowdin](https://crowdin.com/project/minus-budget-tracker-app). Any help checking or fixing translations is appreciated.

## About the images in this wiki

Pages in this wiki contain image placeholders that look like this:

> 🖼️ **Image placeholder** · `assets/components/example.gif`
> _Suggested capture: what the screenshot or GIF should show._

They mark the spot where a screenshot or GIF goes. To fill one in, add the file to the `assets/` folder of the wiki repository and replace the placeholder with:

```html
<p align="center"><img src="assets/components/example.gif" width="280" alt="Example"></p>
```
