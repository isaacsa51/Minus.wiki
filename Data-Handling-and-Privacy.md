# Data Handling and Privacy

Where your data lives, how to back it up and restore it, and the privacy features built into the app.

**On this page**

- [Offline by design](#offline-by-design)
- [What is stored, and where](#what-is-stored-and-where)
- [Deleting data](#deleting-data)
- [CSV backup](#csv-backup)
- [CSV import](#csv-import)
- [Moving to a new phone](#moving-to-a-new-phone)
- [Privacy mode](#privacy-mode)
- [Biometric lock for past periods](#biometric-lock-for-past-periods)
- [Bug reports and what they contain](#bug-reports-and-what-they-contain)
- [Android system backup](#android-system-backup)

---

## Offline by design

- Minus has **no network code**, no account system and no sync. The FOSS build doesn't even declare the `INTERNET` permission. There are no analytics, ads or crash-reporting SDKs.
- The only things that leave the device are the ones **you** share: a CSV backup through the share sheet, or a bug-report email you send yourself.
- The Wear OS build talks to your watch over the Bluetooth/Wi-Fi link managed by Google Play Services (see [[Wear OS Companion]]); nothing goes to a server.

---

## What is stored, and where

Everything is inside the app's private storage on the phone (not readable by other apps):

| Store | Contents |
|---|---|
| **Database** (`minus_budget.db`, SQLite via Room) | `transactions` (every expense, income, deduction and recurring template — amount, category, note, date, period id, recurrence settings, credit flags) · `budget_settings` (the current period: total, dates, currency, split mode, surplus strategy, credit cutoff day) · `category` (names with usage counts, hidden flag) · `archived_budgets` (one row per closed period) · `paid_recurrent_occurrences` (which recurring charges were marked paid or skipped) · `queued_transactions` (expenses waiting for the next period). |
| **Preferences** (DataStore) | Everything in Settings, the period id and start timestamp, rollover state, notification times, tutorial progress, the last version whose changelog you saw, and per-day de-duplication keys for recurring notifications. |
| **Files** | The last 20 recorded errors (exported as `diagnostics/error_log.txt` inside a bug report) and, when the Downloads folder isn't available, a temporary copy of a CSV export in the cache. The Wear build also keeps a small ledger of watch expenses it has already received, to avoid duplicates. |

Amounts are stored as exact decimal strings (no floating-point rounding). Dates are stored as timestamps and interpreted in the device time zone.

---

## Deleting data

- **One expense:** swipe left in History. It's gone permanently once the **UNDO** snackbar disappears.
- **A recurring template:** confirm the dialog; the template and its future charges are removed, transactions already marked paid stay.
- **A category:** long-press its chip to hide it. Hidden categories aren't deleted (their transactions keep the label) and reappear if you type the same name again.
- **Everything:** uninstall the app, or clear its storage from Android's app settings. There is no in-app "reset all" — export a CSV first if you want to keep anything.

---

## CSV backup

**Settings → Data backup → Back up data.**

Minus writes one `.csv` file, saves it to your **Downloads** folder (Android 10+) and opens the share sheet so you can also send it to Drive, email, a cable transfer, etc. The file is named after your current period:

```
minus_backup-BP<period number>_<start>-<end>.csv     e.g. minus_backup-BP5_01sep-14sep.csv
```

### File format

One header row, then three kinds of rows that share the same columns:

| Row kind | How to recognize it | What it carries |
|---|---|---|
| **Transaction** | `id` is a number, `comment` is your category | `date` (`yyyy-MM-dd HH:mm`), `amount`, `comment`, `note`, `is_recurrent`, `frequency`, `end_date`, `sub_day`, `id`, `is_credit`, `is_credit_paid`, `period_id`, `created_at` |
| **Metadata** | `comment` = `__META__` | The active budget: `budget_total`, `budget_period`, `budget_start_date`, `budget_end_date`, `currency_code`, `days_in_period`, `rollover_enabled`, `rollover_carry_forward`, `remaining_budget_strategy`, `current_period_started_at_millis`, `current_period_id`, `credit_card_cutoff_day`, `split_mode` |
| **Archived period** | `comment` = `__ARCHIVED__` | One row per closed period: `period_id`, spent amount, total, dates, currency, period type |

Positive `amount` values are expenses, negative ones are income adjustments. Recurring rows are the templates (one row per subscription), not the individual charges.

The file opens directly in Excel, Google Sheets or LibreOffice. If you edit it there, keep the header row and the `__META__` / `__ARCHIVED__` rows intact so it can be re-imported.

---

## CSV import

**Settings → Data backup → Import CSV** → pick a file. The import runs in the background and:

1. **Transactions with an `id`** replace any existing transaction with the same id (so re-importing your own backup doesn't duplicate anything). Rows with `id` = 0 or empty are inserted as new.
2. **Categories** are created from the `comment` column when they don't exist yet.
3. **Archived periods** from `__ARCHIVED__` rows are added or updated.
4. The **`__META__` row** restores the budget settings and the current period, and marks onboarding as done — on a fresh install you land directly on the main screen with your budget in place.
5. Rows that can't be parsed are skipped and counted.

Transactions that arrive without a `period_id` (backups from older versions) are handled on the next launch: Minus slices them into cadence-aligned windows based on the imported budget settings and records each window as an **Estimated** archived period, so they show up in Analytics → Past periods.

> **Tip:** import into a fresh install *before* setting up a budget, and the `__META__` row will do the setup for you.

---

## Moving to a new phone

1. Old phone: **Settings → Data backup → Back up data**, share the file somewhere you can reach from the new phone.
2. New phone: install Minus, skip nothing — just open **Settings → Data backup → Import CSV** and pick the file.
3. Check the Budget Pill: your period, currency and history should be back. Notification times, theme and other preferences are *not* in the CSV — set them again.

Recurring reminders for imported subscriptions are scheduled the next time the app starts (every launch re-schedules all of them).

---

## Privacy mode

Blurs every amount across the app — pill, history, analytics, subscriptions. Home-screen widgets are not affected.

- **Gesture:** cover the **proximity sensor** at the top of the phone for about a second. A toast confirms *Privacy mode enabled*; repeat to disable. The sensor is only monitored while Minus is on screen.
- **Switch:** Settings → Appearance → **Privacy mode**.

A small card on the main screen reminds you that it's on and how to turn it off. It's purely visual — nothing is encrypted or hidden from the database.

---

## Biometric lock for past periods

Editing or deleting an expense that belongs to an **archived period** (Analytics → Past periods) requires confirming a dialog and then passing the device's **biometric prompt** (fingerprint or face). The current period is never locked. Minus doesn't store anything about your biometrics — it only asks Android for a yes/no.

---

## Bug reports and what they contain

**Settings → App information → Found a bug?** opens a form for a **bug** (title, description, optional numbered steps, screenshots) or a **feature request** (problem, proposed solution, alternatives, context). **Submit** builds a `.zip` and hands it to your email app addressed to the developer, with the report as the body:

```
report.md                     ← the filled-in template, GitHub-issue style
attachments/…                 ← the screenshots you picked
diagnostics/error_log.txt     ← the last 20 errors the app caught internally (stack traces, no amounts)
```

The metadata section lists the app version, the device manufacturer/model and the Android version. It never includes your transactions. Prefer GitHub Issues? The form links to them, and **Settings → Version** copies the same app/device metadata to your clipboard for pasting.

---

## Android system backup

Minus allows Android's standard **device backup / transfer**. If you have Google backup or a manufacturer transfer tool enabled, the system may copy the app's database and preferences as part of that process — that's Android's mechanism, not Minus's, and it's the only way app data could reach a cloud. If you want to be certain nothing leaves the device, disable app backup in your Android settings and rely on the CSV.
