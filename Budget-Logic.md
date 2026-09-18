# Budget Logic

How Minus turns a total budget and a pile of transactions into the numbers you see on the Budget Pill, in History and in Analytics. Everything here is recomputed live every time a transaction or setting changes.

**On this page**

- [Vocabulary](#vocabulary)
- [What counts as "spent"](#what-counts-as-spent)
- [Income and deductions](#income-and-deductions)
- [Static vs Dynamic split](#static-vs-dynamic-split)
- [Daily, weekly, biweekly and monthly views](#daily-weekly-biweekly-and-monthly-views)
- [The "next block" projection](#the-next-block-projection)
- [Over-budget rules](#over-budget-rules)
- [Which transactions belong to the current period](#which-transactions-belong-to-the-current-period)
- [Worked example](#worked-example)

---

## Vocabulary

| Term | Meaning |
|---|---|
| **Period** | The date range you set up: a start date, an end date, and therefore a number of days (`totalDays`). |
| **View period** | Daily / Weekly / Biweekly / Monthly — the granularity the Budget Pill displays. Chosen in the wallet; can be changed any time. |
| **Total budget** | The amount you typed when setting up the period, **plus** any rollover from the previous period, **plus** income adjustments, **minus** deductions. |
| **Spent in period** | Everything that counts as spending (next section). |
| **Days remaining** | Today through the end date, inclusive. On the last day it's 1. |
| **Daily budget** | The per-day allowance — computed differently in Static and Dynamic mode. |
| **Allocation** | The amount available for the current *block* of the view period (this day, this week, …). |

---

## What counts as "spent"

Spent in period =

1. every **one-time expense** dated inside the period (positive amounts, not adjustments), **plus**
2. every **recurring charge that has already come due** inside the period and that you haven't marked as *paid* or *skipped* yet.

Point 2 is important: a subscription is deducted from your budget **on its due date, automatically**, even if you never open the app. When you later tap **Mark as paid**, Minus records a real transaction (dated at that moment) and hides the automatic charge — so the total doesn't change, it just becomes a regular ledger entry. **Skip on this period** removes the charge and gives the money back. Details in [[Recurring Expenses and Subscriptions]].

What does **not** count as spending:

- Adjustments (`+` income, `−` deductions) — they move the *budget*, not the spending.
- Recurring charges whose due date is still in the future (they show under "Recurrent payments on this period" so you can see them coming, but they're not deducted yet).
- Deleted transactions.

Credit-card expenses **do** count as spending like any other expense; the credit flag only adds the "owed" tracking on top. See [[Credit Card Tracking]].

---

## Income and deductions

Start the numpad input with an operator (enter calculation mode with a swipe up, tap `+` or `−` before any digit):

| Input | Stored as | Effect |
|---|---|---|
| `+ 200` | An **income** transaction (shown as "Income Added") | Total budget for this period grows by 200. Daily/weekly allocations grow accordingly. |
| `− 50` | A **deduction** transaction (shown as "Deducted budget") | Total budget for this period shrinks by 50. |

Both are attached to the current period only. They appear in History and in Analytics ("Income added" / "Deducted budget" cards) but never in the spending charts.

---

## Static vs Dynamic split

Chosen per period in the wallet (**Split mode**).

### Static

```
dailyBudget = (totalBudget − rolloverCarriedToFirstDay) ÷ totalDays
```

A fixed allowance for every day of the period, computed from the total you set up (plus any rollover). Overspending on Monday doesn't change Tuesday's allowance; the difference simply shows up as "exceeded" and in the whole-period progress bar. Income and deductions logged with `+`/`−` change the period total and the progress bar, but **not** this fixed per-day figure.

For the other views: `weekly = totalBudget ÷ (totalDays ÷ 7)`, `biweekly = totalBudget ÷ (totalDays ÷ 14)`, `monthly = totalBudget ÷ (totalDays ÷ 30)` (integer division, at least one block).

### Dynamic (recommended)

```
allowance      = (totalBudget − spentInPeriod − rolloverCarriedToFirstDay) ÷ daysRemaining
remaining today = allowance − spentToday        (never below 0)
```

Recomputed after every transaction. Two things to notice:

- `spentInPeriod` **already includes today's spending**, so every expense you log lowers the pool *and* the allowance derived from it — and then it's subtracted from today's allowance as well. Spending exactly yesterday's allowance therefore leaves today's remaining figure slightly negative (→ "Daily amount exceeded"), which is the intended, conservative behaviour: the money you spend today is no longer part of what can be distributed.
- If you spend less than the allowance, the untouched part stays in the pool and every remaining day gets a bit more tomorrow; overspend and every remaining day gets a bit less.

Once the pool hits zero all allocations become 0 and the pill shows "Daily budget spent".

For the other views, the pool is divided by the number of **blocks left** (`ceil(daysRemaining ÷ 7)` for weekly, `÷ 14` biweekly, `÷ 30` monthly) and the current block's spending is subtracted.

> **Rollover note.** When a surplus from the previous period is added with **Add to today**, that carry is excluded from the daily split and dropped entirely onto the first day, so day one is bigger and the rest of the period is unaffected. With **Spread across all days** the surplus is simply part of the total. See [[Period Lifecycle and Rollover]].

---

## Daily, weekly, biweekly and monthly views

Weeks, biweeks and months in Minus are **counted from your period's start date**, not from the calendar. If your period starts on a Wednesday:

- "This week" = Wednesday → next Tuesday (block 1), then Wednesday → Tuesday (block 2), …
- "This month" = the first 30 days from the start date, then the next 30, …

For each view the pill shows:

```
remaining (view) = allocation (view) − spent in the current block (view)
```

- **Static:** `allocation = dailyBudget × blockDays` (7, 14 or 30).
- **Dynamic:** `allocation = remaining money ÷ blocks left`, floored at 0.

"Spent in the current block" includes one-time expenses *and* due recurring charges dated inside that block. Today's figure also includes recurring charges due today.

The **progress fill** on the pill is always whole-period: `spentInPeriod ÷ totalBudget`, capped at 100 %.

---

## The "next block" projection

Under the remaining amount the pill shows **"For tomorrow $X"** (or next week / next biweek / next month). It answers: *if I stop spending right now, how much will the next block get?*

```
next block allocation = remaining money ÷ number of blocks after the current one
```

It becomes 0 when the current block is the last one of the period. While you type an amount, the projection updates live so you can see the effect of the expense on tomorrow before saving.

---

## Over-budget rules

| Condition | Where it shows |
|---|---|
| `spentInPeriod > totalBudget` | Pill label "Budget amount exceeded"; the wallet's Spend card and Analytics' period header go red. |
| Static: block spent > block allocation | "Daily / Weekly / Biweekly / Monthly amount exceeded" (several can be listed at once: "Daily and Weekly amount exceeded"). |
| Dynamic: today's spend > today's allocation, or block allocation is 0 | "Daily amount exceeded" / "Daily budget spent". |

**Nothing blocks you from saving an expense when you're over budget — the labels are informational.**

---

## Which transactions belong to the current period

Every transaction is stamped with the **id of the period it was created in**. The current period's numbers use only transactions with the current stamp. This is why:

- Editing the **date** of an expense doesn't move it into another period — it stays where it was logged.
- Expenses logged **after the period ended but before you set up the next one** are held in a *queue* and stamped with the next period when you create it (the wallet shows a "pending expenses" count).
- Transactions imported from a CSV made **before** period stamping existed have no stamp; on startup Minus slices them into estimated periods (see [[Data Handling and Privacy]]).

Recurring **templates** are the exception: a subscription created in an earlier period keeps generating charges in every later period, as long as it hasn't reached its limit date.

---

## Worked example

Period: **14 days**, total **$700**, view **Daily**, **Dynamic** split, one subscription (Music, **$10**, monthly on the 5th; the 5th falls on day 3). Figures are what the Budget Pill shows in the Daily view.

| Day | Event | Spent in period | Pool left | Days left | Allowance | Pill shows (today) | "For tomorrow" |
|---|---|---|---|---|---|---|---|
| 1 | Nothing yet | 0 | 700.00 | 14 | 700 ÷ 14 = 50.00 | **50.00** | 700 ÷ 13 = 53.85 |
| 1 | Coffee 4.50 + Lunch 12 | 16.50 | 683.50 | 14 | 48.82 | 48.82 − 16.50 = **32.32** | 683.50 ÷ 13 = 52.58 |
| 2 | Groceries 90 | 106.50 | 593.50 | 13 | 45.65 | 45.65 − 90 → **0.00**, "Daily amount exceeded" | 593.50 ÷ 12 = 49.46 |
| 3 | Music due — auto-deducted | 116.50 | 583.50 | 12 | 48.63 | 48.63 − 10 = **38.63** | 53.05 |
| 3 | `+ 100` income | 116.50 | 683.50 | 12 | 56.96 (total budget is now 800) | 56.96 − 10 = **46.96** | 62.14 |
| 5 | Mark Music as paid | 116.50 | 683.50 | 10 | 68.35 | 68.35 − 10 = **58.35** — the paid charge is a real $10 transaction dated today | 75.94 |

The "For tomorrow" projection assumes you stop spending now: `pool ÷ days after today`.

In **Static** mode the allowance would be a flat **50.00** every day (the `+ 100` raises the period total to 800 but not the per-day figure), day 2 would still say "Daily amount exceeded" (90 > 50), and the whole-period progress bar would be the only thing carrying the overspend forward.
