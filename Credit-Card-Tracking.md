# Credit Card Tracking

Minus can flag expenses as **paid with a credit card**, keep a running **total owed**, and remind you before the card's payment is due — without ever connecting to your bank.

> [!IMPORTANT]
> **This is an optional feature.** Turn it on in **Settings → Extra features → Use Credit Card as payment**. Until then the credit toggle, the owed cards and the reminder are hidden.

**On this page**

- [Concepts: cutoff day and due date](#concepts-cutoff-day-and-due-date)
- [Marking an expense as credit](#marking-an-expense-as-credit)
- [How credit affects your budget](#how-credit-affects-your-budget)
- [Total owed and paying it off](#total-owed-and-paying-it-off)
- [The reminder notification](#the-reminder-notification)
- [Changing the cutoff day](#changing-the-cutoff-day)

---

## Concepts: cutoff day and due date

Minus models a credit card with two numbers:

| Term | Meaning | Where it comes from |
|---|---|---|
| **Cutoff day** | The day of the month your statement closes (1–31). | You type it the first time you flag a credit expense. |
| **Payment due date** | The day you must pay to avoid interest. | Computed: **cutoff date + 20 days**. If that lands on a Saturday it moves to Monday; on a Sunday, to Monday. |

Example: cutoff day **25**. The statement closing on 25 March is due on **14 April**; if the 14th is a Saturday, on **16 April**.

### **T*he 20-day grace period is fixed and the due date is an estimate — banks differ, so double-check against your actual statement.***

---

## Marking an expense as credit

1. Type the amount. The **Credit** toggle (card icon) appears next to the Recurrent toggle.
2. Tap it. The **first time**, Minus asks for your **cutoff day** (1–31) and stores it with the budget settings.
3. Save as usual.

> 🖼️ **Image placeholder** · `assets/components/credit-toggle.gif`
> _Suggested capture: toggling the card icon, the cutoff-day dialog, and the CREDIT badge on the saved item._

The item shows a **CREDIT** badge in History with *"Cutoff in N days"* (or *"Cutoff today"*). Recurring expenses can be credit too — every generated charge inherits the flag, and "Mark as paid" creates a credit transaction. You can toggle the flag later from the transaction editor.

---

## How credit affects your budget

A credit expense is still an expense: it is deducted from the period budget the moment you save it, exactly like cash. The flag adds a second layer on top:

- **Total owed** = the sum of all credit expenses you have not yet marked as *paid to the bank*, across all periods.
- **Debt-adjusted balance** = your remaining budget minus the total owed — how much you'd have left if you paid the card today.

Both are shown in the History budget display and in Analytics.

---

## Total owed and paying it off

In **Analytics** the **Total owed** card lists what you currently owe. Tap it to open the **credit transactions sheet**:

- every unpaid credit transaction, with its date and amount,
- **Mark as paid** on each one,
- **Mark all as paid** to clear the whole statement at once.

Marking a credit transaction as paid doesn't create a new transaction or change your budget — it only removes it from the owed total. (You already deducted the money when you spent it; paying the bank is the same money leaving your account.)

> 🖼️ **Image placeholder** · `assets/components/credit-owed-sheet.png`
> _Suggested capture: the Total owed card and the sheet with "Mark all as paid"._

---

## The reminder notification

Channel **Credit Card Reminders**: *"Upcoming credit card payment — Your payment due date is 14 Apr. It is recommended to pay $X to avoid any interest."* It is meant to fire **3 days before the due date** and sums the unpaid credit expenses dated up to that statement's cutoff.

> **Current limitation.** In the current version this reminder is only produced by the app's internal recurring-expense scan, which is not scheduled on its own — it runs when the test notifications are triggered (tap `.` five times, then the checkmark on the numpad). Until that changes, rely on the in-app *Cutoff in N days* labels and the Total owed card.

---

## Changing the cutoff day

Open **Analytics → Total owed** and edit the cutoff day at the top of the credit sheet. The new value is used immediately for the *Cutoff in N days* labels and the due-date estimate.

The cutoff day is saved as part of the budget settings (it survives new periods) and is included in the CSV backup (`credit_card_cutoff_day`). Turning the feature off in Extra features hides the credit controls but keeps the day and the flags on your transactions.
