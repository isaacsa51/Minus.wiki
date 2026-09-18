# FAQ

Quick answers. Longer explanations live on the linked pages.

**Budget & numbers**

- [Why is my daily amount different from budget ÷ days?](#why-is-my-daily-amount-different-from-budget--days)
- [I spent exactly my allowance and the pill says "exceeded". Why?](#i-spent-exactly-my-allowance-and-the-pill-says-exceeded-why)
- ["This week" doesn't match my calendar week](#this-week-doesnt-match-my-calendar-week)
- [How do I add money to my budget mid-period?](#how-do-i-add-money-to-my-budget-mid-period)
- [Can I change the currency?](#can-i-change-the-currency)
- [I changed an expense's date and it's still in this period](#i-changed-an-expenses-date-and-its-still-in-this-period)

**Periods & rollover**

- [The period ended. Where did my leftover money go?](#the-period-ended-where-did-my-leftover-money-go)
- [I logged expenses after the period ended — are they lost?](#i-logged-expenses-after-the-period-ended--are-they-lost)
- [Can I end a period early?](#can-i-end-a-period-early)
- [How do I see previous periods?](#how-do-i-see-previous-periods)

**Recurring & credit**

- [A subscription was deducted before I paid it](#a-subscription-was-deducted-before-i-paid-it)
- [I paid a subscription early / it didn't charge this month](#i-paid-a-subscription-early--it-didnt-charge-this-month)
- [Where is the credit card option?](#where-is-the-credit-card-option)
- [Is the credit card due date accurate?](#is-the-credit-card-due-date-accurate)

**Notifications**

- [Why aren't my notifications firing?](#why-arent-my-notifications-firing)
- [The period-end notification came at midnight, not at the time I set](#the-period-end-notification-came-at-midnight-not-at-the-time-i-set)

**Data & privacy**

- [What happens if I change my phone?](#what-happens-if-i-change-my-phone)
- [Does Minus send my data anywhere?](#does-minus-send-my-data-anywhere)
- [Can I open the CSV in Excel / Google Sheets?](#can-i-open-the-csv-in-excel--google-sheets)
- [All my amounts are blurred!](#all-my-amounts-are-blurred)
- [Why does editing an old expense ask for my fingerprint?](#why-does-editing-an-old-expense-ask-for-my-fingerprint)

**Other**

- [What's the difference between the FOSS and WearOS APKs?](#whats-the-difference-between-the-foss-and-wearos-apks)
- [Found a bug / have an idea](#found-a-bug--have-an-idea)

---

### Why is my daily amount different from budget ÷ days?

You're probably in **Dynamic** split mode, where the allowance is `(total − spent) ÷ days left` and changes every day. Switch to **Static** in the wallet for a flat `total ÷ days`. A rollover added with *Add to today* also lands entirely on the first day. See [[Budget Logic]].

### I spent exactly my allowance and the pill says "exceeded". Why?

In Dynamic mode today's spending both lowers the pool and is subtracted from today's allowance, so spending yesterday's full allowance leaves today slightly negative. It's intentional — that money is no longer distributable. [[Budget Logic]] has a worked example.

### "This week" doesn't match my calendar week

Weeks, biweeks and months in Minus are counted **from your period's start date**, not from Monday or the 1st. Start your period on the day you want weeks to begin.

### How do I add money to my budget mid-period?

Swipe up on the numpad, tap `+`, type the amount, save. It's recorded as **Income Added** and raises this period's total. `−` does the opposite (**Deducted budget**). Or edit the total in the wallet.

### Can I change the currency?

Yes: tap the **Budget Pill → Edit Budget → Currency**. It only changes the symbol and decimals — amounts are never converted.

### I changed an expense's date and it's still in this period

Expenses belong to the period they were **created** in, not to the date on them. Dates only affect grouping and charts. See *Which transactions belong to the current period* in [[Budget Logic]].

### The period ended. Where did my leftover money go?

It depends on the **Remaining** strategy of that period: *Ask me always* shows a dialog (and keeps the surplus pending — tap the "Pending extra money" pill if you dismissed it); *Spread across all days* / *Add to today* apply it to the next period you create. Full flow in [[Period Lifecycle and Rollover]].

### I logged expenses after the period ended — are they lost?

No. They're queued and attached to the next period when you create it. The wallet shows a pending-expenses count meanwhile.

### Can I end a period early?

Yes: **Budget Pill → Finalize budget period early**. Remaining money is handled like a normal period end.

### How do I see previous periods?

**Analytics → history icon → Past periods.** Tap one to browse it. Or enable **Show past transactions** in Extra features to see the previous period at the bottom of History.

### A subscription was deducted before I paid it

That's by design: recurring charges are deducted **on their due date** so your allowance is realistic. Tap the charge and **Mark as paid** to turn it into a regular transaction, or **Skip on this period** to get the money back. See [[Recurring Expenses and Subscriptions]].

### I paid a subscription early / it didn't charge this month

Open **Subscriptions** (from the Recurring card in Analytics) and use **Mark paid** or **Skip** on that occurrence. Skipped or paid occurrences don't notify and aren't generated again.

### Where is the credit card option?

It's off by default: **Settings → Extra features → Use Credit Card as payment**. Then the card toggle appears next to the Recurrent toggle while you're typing an amount. See [[Credit Card Tracking]].

### Is the credit card due date accurate?

It's an estimate: cutoff day + 20 days, moved to Monday if it falls on a weekend. Check your statement for the real date.

### Why aren't my notifications firing?

1. **Settings → Notifications → Notifications permission** must say *Granted*.
2. On Android 12+, enable **Exact alarms** there too.
3. On Xiaomi / Huawei / OnePlus / Samsung, set Minus to *Unrestricted* / *No restrictions* in battery settings and enable *Autostart* if present.
4. Test with the hidden trigger: tap `.` five times on the numpad, then the checkmark.

More in [[Notifications and Reminders]].

### The period-end notification came at midnight, not at the time I set

Expected. The midnight check posts it as soon as the period is over; the timed alarm is a backup.

### What happens if I change my phone?

Minus doesn't sync. Before switching: **Settings → Data backup → Back up data**, keep the CSV, then **Import CSV** on the new phone. Your budget, history and archived periods come back; theme and notification preferences don't. See [[Data Handling and Privacy]].

### Does Minus send my data anywhere?

No. The app has no network code and no analytics SDK; the FOSS build doesn't even hold the `INTERNET` permission. The only outbound paths are the ones you trigger: sharing a CSV or sending a bug-report email. Android's own device backup may include app data if you have it enabled.

### Can I open the CSV in Excel / Google Sheets?

Yes. It's a standard comma-separated file with one header row. Keep the header and the `__META__` / `__ARCHIVED__` rows if you plan to import it back.

### All my amounts are blurred!

**Privacy mode** is on — you probably covered the proximity sensor at the top of the phone. Cover it again for a second, or turn it off in **Settings → Privacy mode**.

### Why does editing an old expense ask for my fingerprint?

Expenses in **archived periods** are protected against accidental edits; editing or deleting one needs a biometric confirmation. The current period never asks.

### What's the difference between the FOSS and WearOS APKs?

Only the watch bridge. The **WearOS** build bundles Google Play Services for phone ↔ watch sync; the **FOSS** build (F-Droid-style stores) leaves it out. All other features are identical. See [[Wear OS Companion]].

### Found a bug / have an idea

Use **Settings → Found a bug?** — it packs a report with your device info and the app's error log into an email — or open an issue on [GitHub](https://github.com/isaacsa51/Minus/issues). Feature ideas are welcome as long as they fit the idea of the app: a fast, easy expense tracker. That always stays the priority.
