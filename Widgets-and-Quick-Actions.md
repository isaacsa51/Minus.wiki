# Widgets and Quick Actions

Ways to see or log your budget without opening the app.

**On this page**

- [Home-screen widgets](#home-screen-widgets)
- [Adding a widget](#adding-a-widget)
- [How widgets refresh](#how-widgets-refresh)
- [Quick Settings tile](#quick-settings-tile)

---

## Home-screen widgets

Nine widgets, all following your theme. Tapping any of them opens the app.

> 🖼️ **Image placeholder** · `assets/screens/widgets-all.png`
> _Suggested capture: a home screen with several widgets placed, or the in-app Widgets gallery._

| Widget | Shows |
|---|---|
| **Add Expense** | A single "Add new expense" button. Opens the app straight to the numpad. |
| **Expense Summary** | *Total Spent* this period. Responsive: from a tiny 1×1 amount up to a 3×1 bar with label and amount. |
| **Budget Overview** | Total budget, period start and end dates, and days left. |
| **Complete Budget** | Total spent, total budget, dates, days left — plus a quick-add button. |
| **Days Countdown** | Big number of days remaining in the period. |
| **Average Spend** | Average per day for the period, with the expense count and day count. |
| **Min/Max Spent** | Your smallest and largest expense of the period with their dates. |
| **Spending Heatmap** | A multi-month calendar heatmap of spending intensity. |
| **Month Heatmap** | The current month as a heatmap with the month total. |

---

## How widgets refresh

Widgets are re-rendered:

- **every time the app's budget state changes** (saving, editing or deleting an expense, changing the budget, a rollover) — the main screen pushes fresh data to all widgets;
- **every 30 minutes** by Android's periodic widget update (hourly for Days Countdown; the Add Expense widget is static and never needs it).

Widgets show the same figures as the app: the whole-period totals, not the daily allowance. Privacy mode does not blur widgets.

---

## Quick Settings tile

Pull down the notification shade, edit the tiles and add **Minus**. Tapping the tile opens the app (unlocking the phone first if needed) directly on the numpad. Handy for logging something in two taps.

> 🖼️ **Image placeholder** · `assets/components/quick-settings-tile.png`
