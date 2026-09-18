# Notifications and Reminders

Minus sends three kinds of notifications, all generated on the device — there is no push server.

**On this page**

- [The three channels](#the-three-channels)
- [Period end](#period-end)
- [Recurring expenses](#recurring-expenses)
- [Credit card reminder](#credit-card-reminder)
- [The midnight check](#the-midnight-check)
- [Permissions](#permissions)
- [After reboots, time changes and updates](#after-reboots-time-changes-and-updates)
- [Testing your setup](#testing-your-setup)
- [Troubleshooting](#troubleshooting)

---

## The three channels

You can mute or re-prioritize each one in Android's app notification settings.

| Channel | When | Configured by |
|---|---|---|
| **Budget Period End** | The day after a period's end date. | Settings → Notifications → **Period end time** (default 09:00). |
| **Recurring Expenses** | On each due date of every recurring expense. | Settings → Notifications → **Recurring payments time** (default 08:00). |
| **Credit Card Reminders** | Three days before the estimated payment due date. | See [[Credit Card Tracking]]. |

---

## Period end

Scheduled with Android's **AlarmManager** for `end date + 1 day` at your period-end time, and re-scheduled whenever you change the period or the time. If the app finds the period already over when it opens (or when the alarm is being scheduled), the notification is sent immediately instead.

Message variants:

- *"The period ended with $X remaining. Tap to see details."*
- *"The period ended. You spent $X extra. See more details."*
- *"The period ended. You didn't spend anything. See more details."*

Tapping it opens the app, which detects the finished period and shows the rollover dialog or Analytics (see [[Period Lifecycle and Rollover]]).

The [midnight check](#the-midnight-check) also posts this notification as soon as midnight passes the end date, so in practice you usually get it at 00:00 and it is not repeated at your chosen time.

---

## Recurring expenses

Each recurring template gets its own one-shot **WorkManager** job pointing at its **next unpaid due date** at the recurring-payments time. When it fires:

1. The template is re-read; if it was deleted or is no longer recurring, nothing happens.
2. If today isn't a due date (e.g. the phone slept through it), nothing is shown.
3. If you already **marked that occurrence as paid**, nothing is shown.
4. Otherwise: *"Your recurring expense of $9.99 for Spotify is today."* — once per template per day (a de-duplication key prevents repeats).
5. The job re-schedules itself for the following due date.

Jobs are (re)created when you add, edit, restore or delete a recurring expense, when you change the time in Settings, and at every app start. They don't need network and survive Doze, but WorkManager may deliver them a little late on aggressive battery-saver ROMs.

---

## Credit card reminder

*"Upcoming credit card payment — Your payment due date is 14 Apr. It is recommended to pay $X to avoid any interest."* Sent three days before the due date with the unpaid credit total up to that cutoff. See the limitation note in [[Credit Card Tracking]].

---

## The midnight check

An exact alarm fires at **00:00 local time** every day (re-armed after each run) so period transitions happen even when you don't open the app:

1. If there is no budget, or the period was already handled (finalized early, or the end already processed), it does nothing.
2. If today is past the end date, it computes the remaining money, posts the **Budget period finished** notification and stores a snapshot for the app to pick up.

If exact alarms are not allowed, an inexact alarm is used and Android may fire it some minutes later.

---

## Permissions

| Permission | Why | Where |
|---|---|---|
| **Notifications** (Android 13+) | Show anything at all. | Requested on first launch; **Settings → Notifications → Notifications permission** shows *Granted* / *Denied* and opens the system page. |
| **Exact alarms** (Android 12+) | Fire the period-end and midnight alarms at the exact minute. | **Settings → Notifications → Exact alarms**: *Enabled* / *Disabled; Android may delay the notification*. Tapping opens the system page. |
| **Run at boot** | Re-schedule everything after a restart. | Granted automatically. |

Minus does not ask to be excluded from battery optimization, but on some manufacturers' ROMs you may need to allow it manually (see Troubleshooting).

---

## After reboots, time changes and updates

A receiver listens for **device boot**, **time set**, **time-zone change** and **app update** and re-runs the whole scheduling routine: recurring jobs, period-end alarm and midnight alarm. You don't need to open the app.

---

## Testing your setup

On the numpad, tap `.` **five times** and then the **checkmark**. Minus shows a "Test notifications triggered!" snackbar and immediately posts a sample of each channel (period end, recurring expense, and the credit reminder if a cutoff day is set). If nothing appears, notifications are blocked at the system level.

---

## Troubleshooting

**Nothing ever shows.** Check *Settings → Notifications → Notifications permission*. On Android 13+ the permission can be denied silently if you dismissed the prompt twice — open the system page and enable it.

**Reminders are late or missing on Xiaomi / Huawei / OnePlus / Samsung.** These ROMs kill background work. Set Minus to *No restrictions* / *Unrestricted* in the battery settings, enable *Autostart* where it exists, and lock the app in Recents. Then check *Exact alarms* is enabled in Minus.

**The period-end notification arrived at midnight, not at my chosen time.** Expected — the midnight check posts it as soon as the period is over; the timed alarm is the backup.

**A recurring reminder fired for something I already paid.** Mark the occurrence as paid *in Minus* (History or Subscriptions); paying it in real life isn't something the app can see.

**I changed the time in Settings — when does it apply?** Immediately: every recurring job is rebuilt with the new time. If today's due time has already passed, the next reminder is on the next due date.
