# Components

A tour of every screen, control and gesture in Minus. Each section has an image placeholder — see the note at the bottom of [[Home]] for how to fill them in.

**On this page**

- [Main screen layout](#main-screen-layout)
- [Budget Pill](#budget-pill)
- [Numpad](#numpad)
- [Editor](#editor)
- [Category picker](#category-picker)
- [Budget Period Sheet (wallet)](#budget-period-sheet-wallet)
- [History](#history)
- [Expense item](#expense-item)
- [Transaction editor](#transaction-editor)
- [Recurrent expense dialog](#recurrent-expense-dialog)
- [Rollover dialog](#rollover-dialog)
- [Analytics screen](#analytics-screen)
- [Subscriptions screen](#subscriptions-screen)
- [Settings & Extra features](#settings--extra-features)
- [What's New sheet](#whats-new-sheet)
- [Privacy mode](#privacy-mode)
- [Widgets, tile and watch](#widgets-tile-and-watch)

---

## Main screen layout

The main screen is a single **top sheet** stacked over the numpad. The sheet has two positions:

| Position | What you see | How to get there |
|---|---|---|
| **Half expanded** (default) | The **Editor** (Budget Pill + amount + category) on top, the **Numpad** below. | App start, or come back from History. |
| **Expanded** | **History** fills the screen. | Drag the editor down. |

To return from History to the numpad: **swipe sideways** anywhere on the list (a horizontal swipe longer than ~120 px re-opens the editor ready to type), keep scrolling up once you've reached the bottom of the list (the sheet snaps back), or use the system **Back** gesture.

On tablets and wide screens the layout switches to two panes: a navigation rail (Analytics / Settings) plus the editor and numpad side by side, with History always visible.

> 🖼️ **Image placeholder** · `assets/components/main-screen-states.gif`
> _Suggested capture: dragging the editor down into History and swiping back._

---

## Budget Pill

The rounded card at the top of the editor. It is the app's single most important indicator.

> 🖼️ **Image placeholder** · `assets/components/budget-pill.gif`
> _Suggested capture: the pill with its progress fill, then tapping it to open the wallet._

**What it shows**

- The **amount left** for the current *view period* — "Per day", "Per week", "Biweekly" or "Per month" depending on what you chose (see [[Getting Started]]).
- A **progress fill** growing from the left as you spend through the *whole* period.
- A projection line — "For tomorrow $X" / "For next week $X" — showing what the next block will get under the current pace (see [[Budget Logic]]).
- Status labels when something is exceeded: "Daily amount exceeded", "Weekly and Biweekly amount exceeded", "Budget amount exceeded", or "Daily budget spent" when an allocation hits zero in Dynamic mode.

**Live preview while typing.** As soon as you type an amount on the numpad the pill previews the result: the remaining figure counts down, the fill moves, and the labels react — before you save. When you're adding an adjustment with a leading `+` or `-`, it says "$X will be added" / "$X will be subtracted" instead.

**Tap** it to open the [Budget Period Sheet](#budget-period-sheet-wallet). If there's a **pending surplus** from a previous period that you haven't decided on, the pill turns into a "Pending extra money — tap to manage" banner and tapping it re-opens the [Rollover dialog](#rollover-dialog).

**No budget yet?** The pill says "No budget — Set up your budget" and tapping it opens the setup sheet.

---

## Numpad

A familiar keyboard that takes up the bottom half of the screen.

> 🖼️ **Image placeholder** · `assets/components/numpad-calc-mode.gif`
> _Suggested capture: swiping up on the numpad to reveal ÷ × + − and =, running a calculation, saving._

**Keys**

| Key | Action |
|---|---|
| `0`–`9`, `.` | Type the amount. Only one decimal point per number. |
| `000` | Appears only for currencies without decimals (JPY, KRW, VND, IDR…) and a few high-denomination ones (INR, ARS, COP, PKR). Appends three zeros. |
| **Backspace** | Deletes one character. **Long-press** clears everything. |
| **Checkmark** (green) | Saves the expense. In calculation mode it evaluates the expression first, then saves. |

**Calculation mode**

Swipe **up** on the numpad to reveal a row with `÷ × + −` and an `=` key. Type `12.5×3` or `80/4` and either press `=` to see the result or tap the checkmark to evaluate and save in one go. Division rounds to two decimals; multiplication and division take precedence over addition and subtraction (PEMDAS rule). Swipe **down** (when no operator has been typed yet) or clear the input to leave calculation mode.

Tapping an operator from the normal keypad (e.g. via a hardware keyboard) enters calculation mode automatically.

**Budget adjustments with a leading sign**

Start the input with `+` or `−` (enter calculation mode first, then tap the operator before any digit):

- `+ 200` → registers **income**: adds 200 to this period's total budget.
- `− 50` → registers a **deduction**: removes 50 from this period's total budget.

These show up in History as "Income Added" / "Deducted budget" and never count as *spending* in your stats. See [[Budget Logic]].

**Hardware keyboards.** Digits, `.`, Backspace, Enter (save), `+`, `-`, `*`, `/`, `=` and Esc (clear) all work from a physical or Bluetooth keyboard. With a keyboard connected you can also collapse the on-screen numpad (drag it down or tap the empty area) to give History more room.

---

## Editor

The top half of the sheet. It has two faces:

> 🖼️ **Image placeholder** · `assets/components/editor-idle-vs-editing.png`
> _Suggested capture: side by side — idle (blinking cursor) and editing (amount typed, toggles visible)._

**Idle** — the Budget Pill on the left, the **Analytics** (bar chart) and **Settings** (gear) buttons on the right, and a blinking cursor where the amount will appear.

**Editing** — as soon as there's input:

- The pill centers the remaining amount and previews the effect of what you're typing.
- The Analytics/Settings buttons slide out and the **Recurrent** toggle (repeat icon) slides in. If the credit-card feature is on, a **Credit** toggle (card icon) appears next to it. See [[Recurring Expenses and Subscriptions]] and [[Credit Card Tracking]].
- The typed amount is shown large, formatted with your currency. With a calculation in progress the raw expression is shown and the pill shows the evaluated preview.
- The **category tag** and, if enabled in Extra features, the **Note** field appear under the amount.

Tap the amount area at any time to focus the numpad.

---

## Category picker

Categories are free-text labels ("Coffee", "Groceries", "Rent"). Minus stores them and ranks them by how often you use them.

> 🖼️ **Image placeholder** · `assets/components/category-picker.gif`
> _Suggested capture: tapping the tag, typing "Gro", picking "Groceries" from the suggestions._

- **Tag row.** Your saved categories appear as chips, most-used first. Tap one to apply it. **Long-press** a chip to hide it from the list (a hidden category comes back automatically the next time you type its exact name).
- **Typing.** Tap the tag and type. Suggestions filter as you type; tapping a suggestion fills it in. Saving an expense with a new name creates the category.
- **Show categories on tap** (Extra features): opens the full suggestions popup the moment you tap the tag, instead of after the first letter.
- **Category list mode** (Extra features, experimental): tapping the tag opens a **grid of all saved categories** instead of the inline editor. While this mode is on, the numpad's calculation swipe is disabled.
- **Extra note** (Extra features): an additional free-text "Note" next to the category, for details the category alone doesn't capture ("Commute → taxi to airport").

Categories feed the category chart, the subscriptions category view and the CSV export.

---

## Budget Period Sheet (wallet)

Opens when you tap the Budget Pill. It has a **view** mode and an **edit** mode.

> 🖼️ **Image placeholder** · `assets/components/wallet-view-mode.png`
> _Suggested capture: the wallet in view mode with the split toggle and calculated amount card._

**View mode**

- **Total budget** header with an edit (pencil) button → edit mode.
- **Spend vs budget** card, the **Total budget** card (highlighted when it includes a rollover) and the **Days left** card.
- **"How do you want to split the budget?"** — a Daily / Weekly / Biweekly / Monthly toggle. This changes the pill's view period instantly; only options that fit in the period are shown.
- The **Calculated amount** card: "You will have $X to spend every day/week/…", with the formula used (`Total ÷ period days` for Static, `(Total − Spent) ÷ days left` for Dynamic).
- A **rollover preview** banner telling you what will happen to the money you haven't spent, based on your surplus strategy.
- **Finalize budget period early** — closes the current period today. See [[Period Lifecycle and Rollover]].
- A **pending expenses** counter if you logged expenses after the period ended (they're waiting for the next period).

**Edit mode** — the form described in [[Getting Started]]: Budget, Period (date range + view period), Remaining strategy, Split mode, Currency. When you're editing an existing period the previous values are shown for reference. The sheet title is "New Budget Period" when a period has ended and you're creating the next one.

> 🖼️ **Image placeholder** · `assets/components/wallet-edit-mode.png`
> _Suggested capture: edit mode with the date range picker open._

---

## History

The full-screen ledger you get by dragging the editor down. From top to bottom:

> 🖼️ **Image placeholder** · `assets/components/history-overview.gif`
> _Suggested capture: scrolling through the sections; expanding a date group._

1. **Budget display** — total budget, spent, days left, and (if credit tracking is on) the total owed.
2. **Recurrent payments on this period** — subscriptions that will still charge before the period ends, each with "Today / Tomorrow / In N days". Shown as **vertical list** rows or **horizontal ticket cards** (Settings → Recurrent payments view mode). Collapsible.
3. **Transactions grouped by date** — newest first. Each date header shows the day total; tap it to collapse/expand. Recurring charges that already came due appear inside their date with a repeat badge.
4. **Upcoming recurrent payments** — subscriptions whose next charge falls *after* this period. Collapsible.
5. **Past periods** — only if **Show past transactions** is on in Extra features. A toggle reveals the previous period's transactions, grouped by date like the current ones.

---

## Expense item

Every transaction row in History (and in Analytics' day and category views).

> 🖼️ **Image placeholder** · `assets/components/expense-item-swipes.gif`
> _Suggested capture: swipe right (edit), swipe left (delete + Undo snackbar), tap to expand._

| Gesture | Result |
|---|---|
| **Tap** | Expands the row: full date & time, description, note, frequency / charge day for recurring items, credit cutoff countdown, and action buttons. |
| **Swipe right** | Opens the [Transaction editor](#transaction-editor). |
| **Swipe left** | Deletes it. A snackbar with **UNDO** appears; the row is gone for good once the snackbar disappears. Recurring templates ask for confirmation instead, because deleting one removes the whole schedule and its notifications. |

Rows carry small badges: a repeat icon for recurring charges, **CREDIT** for card payments (with "Cutoff in N days"), and "Income Added" / "Deducted budget" styling for adjustments. Expanded recurring rows add **Mark as paid** and **Skip on this period**; expanded credit rows add **Mark as paid**.

---

## Transaction editor

A full-screen editor for a single transaction, opened by swiping an item right.

> 🖼️ **Image placeholder** · `assets/components/transaction-editor.png`
> _Suggested capture: editing an expense with the date picker open._

You can change the **amount** (numpad, calculation mode included), the **date** and **time**, the **category**, the **note** (if enabled), toggle **credit**, and toggle **recurrent** — turning recurrence on opens the recurrence sheet with frequency, end date and billing day. The trash key deletes the transaction. An amount of zero can't be saved.

Editing an expense that belongs to a **past period** (from Analytics → Past periods) asks for confirmation and then a **biometric** (fingerprint/face) unlock.

---

## Recurrent expense dialog

Shown when you save with the **Recurrent** toggle on.

> 🖼️ **Image placeholder** · `assets/components/recurrent-dialog.png`
> _Suggested capture: the dialog with Monthly selected and the billing-day stepper._

- **Frequency:** Weekly, Biweekly or Monthly.
- **Day N of each month:** a stepper (1–31) for the billing day, shown for Monthly. Defaults to today's day of month (capped at 28).
- **Limit date:** when the subscription ends. Defaults to three months after the current period's end; max one year ahead.
- A summary line confirms the schedule ("It will be charged every week until …"). If you left the category empty, the expense is named "Weekly/Biweekly/Monthly subscription without name".

Full behaviour in [[Recurring Expenses and Subscriptions]].

---

## Rollover dialog

Appears on app start after a period has ended with money left over and your strategy is **Ask me always** (or when you finalize a period early).

> 🖼️ **Image placeholder** · `assets/components/rollover-dialog.png`
> _Suggested capture: the "Period finished" dialog with the three options._

Options: **Split equally** (spread the surplus over every day of the next budget), **Add to today** (all of it on the first day) or **Discard remaining budget** (go straight to Analytics). If you dismiss the dialog, the surplus stays *pending* and the Budget Pill shows a "Pending extra money" banner until you decide. See [[Period Lifecycle and Rollover]].

---

## Analytics screen

Opened from the bar-chart button in the editor. Covered in full in [[Analytics]].

> 🖼️ **Image placeholder** · `assets/components/analytics-overview.gif`
> _Suggested capture: scrolling the analytics cards; opening Past periods._

---

## Subscriptions screen

Opened from Analytics (the "Recurring" card). A dedicated view of all recurring payments with a monthly-commitment info, due-soon list, weekly calendar and category breakdown. Covered in [[Recurring Expenses and Subscriptions]].

> 🖼️ **Image placeholder** · `assets/components/subscriptions-screen.png`
> _Suggested capture: the hero card and the "Due soon" list._

---

## Settings & Extra features

Opened from the gear button. Grouped into Appearance, Features, Savings, Notifications, Data backup, Tutorial and App information. Every item is documented in [[Settings Reference]].

**Extra features** (a.k.a. the *Feature Lab*) is the sub-screen with optional and experimental toggles: credit-card payments, past transactions, category behaviour, category list mode and the extra note. Each card explains exactly what it changes.

> [!NOTE]
> While this features are present, 100% of them just change small things regarding the calculation and logic of the app itself, apart from the proximation of CC spending usage.

> 🖼️ **Image placeholder** · `assets/components/settings-feature-lab.png`
> _Suggested capture: the Extra features screen with two toggles on._

---

## What's New info

After you update the app, a bottom sheet lists the features, improvements and bug fixes of the new version (shown once per version). You can re-open it any time from **Settings → What's New**, which also keeps a history of previous versions.

> 🖼️ **Image placeholder** · `assets/components/changelog-sheet.png`

---

## Privacy mode

Blurs every amount in the app so you can open Minus in public.

> 🖼️ **Image placeholder** · `assets/components/privacy-mode.gif`
> _Suggested capture: covering the top of the phone with a hand; amounts blurring; a "Privacy mode enabled" toast._

Two ways to toggle it:

- **Cover the proximity sensor** (top edge of the phone, near the front camera) for about a second. Cover it again to turn it off.
- **Settings → Appearance → Privacy mode** switch.

A small card on the main screen reminds you it's active. Privacy mode is a display toggle only; nothing is stored differently.

---

## Widgets, tile and watch

Home-screen widgets, the Quick Settings tile and the Wear OS app are covered on their own pages: [[Widgets and Quick Actions]] and [[Wear OS Companion]].
