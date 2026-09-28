# Getting Started

This page walks you from a fresh install to your first saved expense.

## Install

Pick a variant (details on [[Home]]):

- **FOSS** — [IzzyOnDroid](https://apt.izzysoft.de/packages/com.serranoie.app.minus) or [GitHub Releases](https://github.com/isaacsa51/Minus/releases).
- **WearOS** — [Google Play](https://play.google.com/store/apps/details?id=com.serranoie.app.minus) or the `Minus-WearOS-*.apk` on GitHub Releases. Only needed if you want the watch companion.

Minus asks for two things at most: **notification permission** (so period-end and subscription reminders can be shown) and, on Android 12+, **exact alarms** (so those reminders fire at the exact time you picked). Both can be granted later from **Settings → Notifications**.

## First launch: onboarding

The first screen is a short welcome that summarizes what Minus does — set a budget, track expenses, recurring expenses, calculate on the fly, analytics, spend wisely. Tap **Continue** to set up your budget.

<img width="488" height="1061" alt="image" src="https://github.com/user-attachments/assets/32ef52dd-73f4-4a73-b3ab-f5426ca39cf2" />

## Set up your budget

Budget setup happens in the **Budget Period Sheet** (also called the _wallet_). You'll see the same sheet later whenever you tap the Budget Pill and choose **Edit Budget**, or when a period ends and you create the next one.

| <img width="389" height="501" alt="image" src="https://github.com/user-attachments/assets/6bddb9e9-481f-4a4d-b31c-c9fa9ef861d2" /> | <img width="591" height="1091" alt="image" src="https://github.com/user-attachments/assets/9f4aaa29-4a7b-42af-90b6-9119a1cb3033" /> |
|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|


Fill in, top to bottom:

#### 1. Budget

The total amount you have for the whole period (your paycheck, allowance, or whatever you want to constrain yourself to).

#### 2. Period

Tap the period field to open the **date range picker**. Select a start and an end date — the sheet shows `N days · start – end` as you go. Any length works: 5 days, 14 days, a calendar month, 45 days.

Below the calendar, answer **"How do you want to view your budget?"** by picking **Daily**, **Weekly**, **Biweekly** or **Monthly**. This is the _view_ granularity: it decides which number the Budget Pill shows by default ("safe to spend today" vs "this week" vs …). Only options that fit inside your range are offered — Weekly needs at least 7 days, Biweekly 14, Monthly 30. You can switch views at any time later from the pill.

> **Tip:** if you get paid every two weeks, set a 14-day range that starts on payday and view it **Daily** — you'll get a per-day allowance that resets each payday. See [[Examples and Use Cases]].

#### 3. Remaining (surplus strategy)

What should happen with money you _didn't_ spend when the period ends:

| Option                      | Behaviour                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------- |
| **Ask me always** (default) | At the end of the period Minus shows a dialog and lets you decide.                     |
| **Spread across all days**  | The surplus is added to the next period's total and spread evenly over its days.       |
| **Add to today**            | The surplus is added to the next period's total, but all of it lands on the first day. |

Full details in [[Period Lifecycle and Rollover]].

#### 4. Split mode

How the per-day / per-week amount is computed:

| Mode                      | Formula                            | Feels like                                                                                   |
| ------------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------- |
| **Static**                | Total ÷ days in period             | A fixed daily allowance. Overspending one day doesn't lower the next days.                   |
| **Dynamic** (recommended) | (Total − spent so far) ÷ days left | Recalculates every day. Overspend and tomorrow's allowance shrinks; underspend and it grows. |

The math is explained in [[Budget Logic]].

#### 5. Currency

Pick from ~85 currencies. This only changes the symbol, its position and the number of decimals shown (yen, won, rupiah, etc. have none — and the numpad grows a `000` shortcut key for those). Minus never converts amounts.

Tap **Apply**. You're in.

## Your first expense

1. Type the amount on the numpad.
2. (Optional) tap the **category tag** in the editor and type a category like `Coffee`. *It's saved for the next time*.
3. Tap the green **checkmark**.

The Budget Pill drops by that amount right away. Pull the editor down to see the expense in **History**.

<img width="591" height="1184" alt="changelog_1_3_0_41" src="https://github.com/user-attachments/assets/76b7a12d-a4a3-4a03-9399-a3580f9b610b" />


## The guided tutorial

On the first run Minus overlays a short tutorial on top of the real screen and advances as you complete each step:

1. **Tap any number** on the numpad.
2. **Tap the checkmark** to save.
3. **Tap the Budget Pill** to see the wallet.
4. **Open Analytics**.
5. **Numpad gestures** — Swipe up from the numpad to show arithmetic operators.

Along the way small hint cards explain the numpad (swipe up to calculate), the category tag, the Budget Pill, the recurrent toggle, privacy mode (cover the proximity sensor), the `+`/`-` budget adjustments and, if enabled, the credit-card toggle. The Analytics screen has its own one-time hints.

You can replay everything from **Settings → Tutorial → Reset tutorial**.

## Where to go next

- [[Components]] — every screen and gesture.
- [[Budget Logic]] — what the numbers mean.
- [[Recurring Expenses and Subscriptions]] — subscriptions and bills.
- [[Settings Reference]] — everything you can tweak.
