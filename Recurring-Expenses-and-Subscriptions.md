# Recurring Expenses and Subscriptions

Subscriptions, rent, gym, insurance — anything that charges you on a schedule. Minus models each one as a **recurring template** that generates **charges** on its due dates, deducts them from your budget automatically, and reminds you with a notification.

**On this page**

- [Creating a recurring expense](#creating-a-recurring-expense)
- [How due dates are calculated](#how-due-dates-are-calculated)
- [How charges affect your budget](#how-charges-affect-your-budget)
- [Mark as paid vs Skip](#mark-as-paid-vs-skip)
- [Where recurring items appear](#where-recurring-items-appear)
- [The Subscriptions screen](#the-subscriptions-screen)
- [Editing and deleting](#editing-and-deleting)
- [Notifications](#notifications)

---

## Creating a recurring expense

1. Type the amount and (recommended) a category such as `Netflix`.
2. Tap the **Recurrent** toggle (repeat icon) that appears next to the Budget Pill while you're typing.
3. Tap the checkmark. The **Recurrent expense dialog** opens:
   - **Frequency** — Weekly, Biweekly or Monthly.
   - **Day N of each month** — for monthly subscriptions, the billing day (1–31). Defaults to today's day, capped at 28.
   - **Limit date** — the last day the subscription is valid. Defaults to three months after the end of the current period; up to one year ahead. A charge is never generated after this date.
4. **Save**.

> 🖼️ **Image placeholder** · `assets/components/recurrent-create.gif`
> _Suggested capture: typing 9.99, "Spotify", toggling Recurrent, picking Monthly on day 15, saving._

If you leave the category empty the template is called "Weekly / Biweekly / Monthly subscription without name".

You can also turn an existing expense into a recurring one from the [Transaction editor](Components#transaction-editor) (swipe the item right → Recurrent toggle).

---

## How due dates are calculated

The template stores a **start date** (the day you created it — for monthly ones, the billing day of the current month) and generates charges forward from there:

| Frequency | Charges on… |
|---|---|
| **Weekly** | start date, +7 days, +14 days, … |
| **Biweekly** | start date, +14 days, +28 days, … |
| **Monthly** | the billing day of every month. If a month is shorter (day 31 in April), the charge lands on the last day of that month. |

The **next charge** shown in History and Subscriptions is the first due date strictly after today. Generation stops at the limit date.

---

## How charges affect your budget

- On its due date a charge is **deducted automatically** from the period budget, whether or not you open the app or confirm it. In History it appears inside that date with a repeat badge; in Analytics it's part of "Recurring expenses".
- Charges due **later in the period** are listed under *Recurrent payments on this period* so you can see what's still coming, but they are **not** deducted yet.
- Charges due **after the period** are listed under *Upcoming recurrent payments* for information only.

This is what makes the daily allowance realistic: on the 15th your Spotify money is gone from the pool even if you never touch the app. See [[Budget Logic]] for the full formula.

---

## Mark as paid vs Skip

Each generated charge (an *occurrence*) can be resolved in one of two ways. Both are available from the expanded row in History and from the Subscriptions screen.

| Action | What Minus does | Budget effect |
|---|---|---|
| **Mark as paid** | Records that this occurrence was paid, and creates a **real transaction** with the template's amount, category and credit flag, dated **the moment you tap** (so it shows up on that day in History and Analytics). The automatic charge disappears. | None — the amount was already deducted; it just turned into a regular ledger entry. |
| **Skip on this period** | Records that this occurrence was skipped. No transaction is created. | The money comes back to the period. |

A resolved occurrence is never generated again, and the notification for that date is suppressed. "Mark as paid" is available as soon as the charge is due; you can also mark a future occurrence paid from the Subscriptions screen if you paid early.

---

## Where recurring items appear

- **History → Recurrent payments on this period** — charges still to come before the period ends, with "Today / Tomorrow / In N days / In N weeks". Vertical list or horizontal ticket cards (Settings → Recurrent payments view mode).
- **History → dated groups** — charges that already came due (and any "Mark as paid" transactions).
- **History → Upcoming recurrent payments** — next charges that fall after the period.
- **Analytics** — the *Recurring* card (total committed this period), the Savings recommendation (recurring vs one-time split) and the category chart.
- **Subscriptions screen** — below.

---

## The Subscriptions screen

Open it from the **Recurring** card in Analytics.

> 🖼️ **Image placeholder** · `assets/components/subscriptions-views.gif`
> _Suggested capture: the hero card, then switching Whole period → Weekly → Category._

- **Hero card** — your **monthly commitment**: weekly amounts × 4.33, biweekly × 2.17, monthly × 1, summed. Plus "N active · next up in X days".
- **Due today** card, when something is due.
- **Due soon** — charges due today or in the next 7 days, each with **Mark paid** and **Skip** buttons. Resolved ones show a *Paid* / *Skipped* badge.
- **Upcoming** — everything else, sorted by date.
- **"X of your budget this period"** — how much of the current period's total is committed to recurring charges.
- **View modes:** *Whole period* (list), *Weekly* (a calendar of the period's weeks with the bills scheduled in each and a category distribution), *Category* (a chart of recurring spend by category).
- **By billing frequency** — the monthly commitment broken down into weekly / biweekly / monthly.

Tap an item to expand it (same actions as in History).

---

## Editing and deleting

- **Edit** (swipe right, or the pencil in the expanded row) opens the transaction editor with a **recurrence sheet**: change amount, category, frequency, billing day, limit date or the credit flag. Charges are regenerated from the new settings and the notification is rescheduled.
- **Delete** asks for confirmation: *"This action will remove the whole recurrent expense configuration and you will not receive more notifications."* Deleting the template removes its future charges; transactions you already marked as paid stay in your history because they are ordinary transactions.

---

## Notifications

Each template gets its own reminder, fired on every due date at the **Recurring payments time** (Settings → Notifications, default 08:00): *"Your recurring expense of $9.99 for Spotify is today."* Occurrences you already marked as paid don't notify. Details and troubleshooting in [[Notifications and Reminders]].
