# Wear OS Companion

A lightweight Minus for your wrist: log an expense in a few taps and glance at what's left for the period. The watch never holds your database — the phone remains the single source of truth.

> [!WARNING]
> **Early development.** The companion works but is still evolving; some things may not behave perfectly on every watch.

**On this page**

- [Which phone build you need](#which-phone-build-you-need)
- [Installing](#installing)
- [What the watch app does](#what-the-watch-app-does)
- [How syncing works](#how-syncing-works)
- [Notifications on the watch](#notifications-on-the-watch)
- [Troubleshooting](#troubleshooting)

---

## Which phone build you need

The phone ↔ watch bridge uses the Google Play Services *Wearable* API, which FOSS stores don't allow. That's why every release has two phone APKs:

| Phone build | Wear bridge |
|---|---|
| **FOSS** (IzzyOnDroid, `Minus-vX.Y.Z.apk`) | Not included. The watch app can't reach it. |
| **WearOS** (Google Play, `Minus-WearOS-vX.Y.Z.apk`) | Included. |

Everything else about the two builds is identical.

---

## Installing

1. Install the **WearOS** phone build.
2. Install **Minus Wear** on the watch — from Google Play on the watch, or sideload the wear APK from [GitHub Releases](https://github.com/isaacsa51/Minus/releases).
3. Open the watch app. It asks the phone for the current budget state and your recent expenses; the overview appears once the phone answers.

> 🖼️ **Image placeholder** · `assets/screens/wear-overview.png`
> _Suggested capture: the watch overview screen with the budget pill and days left._

---

## What the watch app does

Three screens, navigated by tapping (with the usual Wear OS swipe-back gesture):

| Screen | Content |
|---|---|
| **Overview** | A watch-sized Budget Pill with what's *left today*, the period type ("Daily budget", "Weekly budget", …), total budget, start/end dates and days left (or "ends today"). Buttons: **Add expense** and **Sync now**. Shows *"Syncing with phone…"* while waiting and *"No budget set on the phone yet"* if there is none. |
| **Amount** | A round/square-friendly numpad with decimal point and a *Clear amount* action. |
| **Category** | Your most recent categories from the phone as a tap-to-pick list, or type one. **Save** sends the expense. |

> 🖼️ **Image placeholder** · `assets/screens/wear-numpad.png`
> _Suggested capture: the watch numpad and the category picker._

---

## How syncing works

```mermaid
sequenceDiagram
    participant W as Watch
    participant P as Phone (WearOS build)
    W->>W: Save expense to local queue
    W->>P: /expense/add (id, amount, comment, time)
    P->>P: Ignore if id already seen, else insert into current period
    P-->>W: /expense/ack (id, OK or ERROR)
    W->>W: Remove from queue
    W->>P: /budget/state/request
    P-->>W: /budget/state/response (left today, totals, dates…)
    W->>P: /expense/snapshot (limit 20)
    P-->>W: /expense/snapshot/response (recent expenses → category suggestions)
```

- **Offline-safe.** Every expense you save on the watch is written to a local queue first. A background job sends the queue whenever the phone is reachable, retries on failure, and a periodic job (every 15 minutes) catches anything left. You can log expenses on a run without the phone and they'll arrive later.
- **No duplicates.** Each watch expense carries a unique id. The phone keeps a ledger of ids it has already stored and ignores repeats, so retries are harmless.
- **Which period?** The phone stamps the expense with the period that is active *when it arrives*. Expenses are dated with the time you saved them on the watch.
- **What comes back.** The phone answers with the budget state (left today, spent, total, dates, days left) and the 20 most recent expenses, whose categories fill the watch's suggestion list. The watch caches the last budget state so the overview shows something even when the phone is out of range.
- **Sync now** on the overview forces an immediate round trip.

The watch never receives your full history or settings, and nothing is sent anywhere but the paired phone.

---

## Notifications on the watch

Period-end and recurring-expense notifications are created by the **phone**; Wear OS mirrors them to the watch through Android's standard notification bridging. The watch app itself doesn't schedule anything.

---

## Troubleshooting

**"Syncing with phone…" forever.** Make sure the phone has the **WearOS** build (Settings → Version in the phone app; FOSS builds can't answer). Open Minus on the phone once so Play Services registers the listener, then tap **Sync now** on the watch.

**Expenses from the watch don't appear.** Check the watch is connected in the Wear OS / Galaxy Wearable app. Queued expenses are delivered as soon as the link is back; give it a few minutes or open the watch app to trigger an immediate attempt.

**An expense arrived twice.** It shouldn't — the phone de-duplicates by id. If it does, please file a bug from Settings → Found a bug? with the approximate time.
