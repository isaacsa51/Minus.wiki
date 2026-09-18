# Period Lifecycle and Rollover

A budget period is born when you tap **Apply** in the wallet and ends on its end date (or earlier, if you finalize it). This page explains what Minus does at each step, what happens to unspent money, and where expenses go in the gap between two periods.

**On this page**

- [The lifecycle at a glance](#the-lifecycle-at-a-glance)
- [How Minus notices a period ended](#how-minus-notices-a-period-ended)
- [What happens on the next app start](#what-happens-on-the-next-app-start)
- [Surplus strategies](#surplus-strategies)
- [Pending surplus](#pending-surplus)
- [Creating the next period](#creating-the-next-period)
- [Expenses logged between periods](#expenses-logged-between-periods)
- [Finalizing a period early](#finalizing-a-period-early)
- [Archived periods](#archived-periods)

---

## The lifecycle at a glance

```mermaid
flowchart LR
    A[Set up period<br/>Apply in wallet] --> B[Active period<br/>expenses stamped with period id]
    B -->|midnight after end date| C[Period ended]
    B -->|Finalize early| C
    C -->|nothing left over| D[Analytics summary]
    C -->|money left over<br/>Ask me always| E[Rollover dialog]
    C -->|money left over<br/>Spread or Add to today| F[Surplus queued]
    E -->|Split or Add to today| F
    E -->|Discard| D
    F --> D
    D -->|New budget period| G[Previous period archived<br/>surplus applied<br/>queued expenses attached]
    G --> B
```

---

## How Minus notices a period ended

Two mechanisms work together, so the transition happens even if you don't open the app:

1. **The midnight alarm.** Every day at 00:00 local time an alarm wakes the app in the background. If the date is now past the period's end date (and the period hasn't already been handled), Minus:
   - computes the remaining amount for the period,
   - posts the **"Budget period finished"** notification ("The period ended with $X remaining" / "You spent $X extra" / "You didn't spend anything"),
   - stores a snapshot (end date + remaining) and flags that a transition happened.

2. **The app-start check.** Whenever the app comes to the foreground it checks whether the period is over — by the snapshot from the midnight alarm, or simply because today is past the end date (in case the alarm never fired: reboot, battery restrictions, denied exact alarms). A separate **period-end notification** is also scheduled with the alarm manager for the day after the end date at your **Period end time** (Settings, default 09:00), as a second reminder.

---

## What happens on the next app start

Once a finished period is detected:

| Remaining money | Strategy | What you see |
|---|---|---|
| **≤ 0** (spent everything or over budget) | any | You're taken to **Analytics** with the "Period finished" header. Nothing to roll over. |
| **> 0** | **Ask me always** | The **Rollover dialog** ("Period finished — What do you want to do with the remaining money?"). |
| **> 0** | **Spread across all days** or **Add to today** | The surplus is queued automatically with that strategy and you're taken to Analytics. |

From Analytics, tap **New budget period** to set up the next one (this opens the wallet in edit mode, pre-filled with the previous values).

---

## Surplus strategies

Set per period in the wallet under **Remaining**; can be changed before the period ends.

| Strategy | What happens to $X left over | Effect on the next period |
|---|---|---|
| **Ask me always** (default) | You choose in the dialog: *Split equally*, *Add to today* or *Discard remaining budget*. | Depends on your choice. |
| **Spread across all days** (= *Split equally*) | Added to the next period's total budget. | Every day of the new period gets `X ÷ days` more. The wallet's Total budget card is highlighted to show it includes a rollover. |
| **Add to today** | Added to the next period's total budget, but flagged as *carry to first day*. | The whole X is available on the first day only; the per-day split for the rest of the period is computed without it. If you set up the new period late, "first day" means the day you create it. |
| **Discard** (dialog only) | Dropped. | Nothing. |

---

## Pending surplus

If you **dismiss** the rollover dialog without choosing, the surplus doesn't disappear — it's marked *unresolved*:

- The **Budget Pill** turns into a **"Pending extra money — tap to manage"** banner. Tapping it re-opens the dialog ("From a previous period").
- Choosing a strategy while a **new period is already active** applies the surplus to that period immediately (total budget grows; *Add to today* lands on today).
- Choosing a strategy while **no period is active** queues it for the next period you create.
- Choosing **Discard** clears it.

---

## Creating the next period

When you apply a new period after the previous one ended, in this order:

1. The previous period is **archived**: its real end date (or the early-finish date), total budget and total spent are saved as a history row (see [[Analytics]] → Past periods).
2. The **rollover** is computed from the archived data — total budget minus what was actually spent — and applied according to the queued strategy.
3. The new period gets a fresh **period id**; from now on every new expense is stamped with it.
4. **Queued expenses** (next section) are attached to the new period.
5. The **period-end notification** and midnight alarm are (re)scheduled.

Editing a period that is *still running* (changing the amount, dates, currency…) does **not** create a new period, doesn't archive anything and keeps the same id.

---

## Expenses logged between periods

If you keep logging expenses after the end date but before you've set up the next period, they can't be stamped with a period that doesn't exist yet. Minus puts them in a **queue**:

- They're saved with the date and time you logged them.
- The wallet shows a *pending expenses* count.
- When you create the next period, they're moved into it and appear in History and Analytics like any other expense.

---

## Finalizing a period early

**Wallet → Finalize budget period early → Finalize** closes the period today instead of on its end date. Minus then:

1. records today as the actual end date (the original end date is kept for Analytics),
2. computes the remaining money and handles it exactly like a normal period end — rollover dialog for *Ask me always*, automatic queueing otherwise,
3. shows the finished-period Analytics, including how many **extra days** the remaining money could have covered.

The next period is created the usual way. The archived period keeps the early end date, so its "days" and daily averages are based on the days it actually ran.

---

## Archived periods

Every closed period is kept as an **archived budget**: period id, total budget, amount spent, start and end dates, currency and period type. They power:

- **Analytics → Past periods** (the history icon in the header): a list with *Spent*, *Limit*, *On track* / *Over budget* and *Money saved* per period. Tap one to browse its transactions and charts; editing anything there needs a biometric unlock.
- The **CSV backup**, which includes them as `__ARCHIVED__` rows so a restore keeps your history.

Periods reconstructed from old, unstamped data (for example a CSV made before period tracking existed) are shown separately as **Estimated**.
