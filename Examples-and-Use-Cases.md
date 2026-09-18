# Examples and Use Cases

Ready-made setups for common situations. Each one lists the wallet settings and the habits that make it work. Terms are explained in [[Budget Logic]] and [[Period Lifecycle and Rollover]].

**On this page**

- [Biweekly paycheck with 50/30/20](#biweekly-paycheck-with-503020)
- [Monthly salary, fixed bills first](#monthly-salary-fixed-bills-first)
- [Student or weekly allowance](#student-or-weekly-allowance)
- [Zero-based budgeting (force savings)](#zero-based-budgeting-force-savings)
- [Trip or vacation budget](#trip-or-vacation-budget)
- [Credit-card-first spender](#credit-card-first-spender)
- [Splitting a bill on the spot](#splitting-a-bill-on-the-spot)
- [Cash-only envelope for one category](#cash-only-envelope-for-one-category)

---

## Biweekly paycheck with 50/30/20

*The developer's own setup.*

| Setting | Value |
|---|---|
| Budget | The **Wants** share of the paycheck — e.g. 30 % of a $2,000 paycheck = **$600** |
| Period | The 14 days from payday to the day before the next one |
| View | **Daily** |
| Remaining | **Ask me always** |
| Split mode | **Dynamic** |

How it works: rent and fixed bills (the 50 % *Needs*) are paid straight from the bank and never enter Minus; the 20 % *Savings* is moved to a savings account on payday. Only the discretionary $600 is tracked, so the daily allowance ($42.86) is genuinely "safe to spend". Subscriptions that are wants (streaming, gym) are added as recurring so they're deducted on their day. At the end of the period, a surplus is usually **Discarded** — it's already saved by construction — or rolled with **Split equally** for a slightly looser next fortnight.

Set **Settings → Savings preferences** to *Balanced* so the Analytics card measures your period against the same 50/30/20 rule.

---

## Monthly salary, fixed bills first

| Setting | Value |
|---|---|
| Budget | The **whole** net salary |
| Period | The calendar month (or salary day → salary day) |
| View | **Weekly** |
| Remaining | **Spread across all days** |
| Split mode | **Dynamic** |

Add every fixed bill as a **Monthly** recurring expense on its billing day: rent, utilities, phone, insurance, subscriptions. Keep in mind that Minus deducts each bill **on its due date**, not up front — so early in the month the pill can look generous while big bills are still ahead. If you'd rather see the money gone from day one, log the large fixed bills on payday as one-time expenses and keep only the small subscriptions recurring. Either way, the **Subscriptions** screen shows the monthly commitment total and what's still coming, and the weekly view keeps the remaining money paced across the month.

---

## Student or weekly allowance

| Setting | Value |
|---|---|
| Budget | The weekly allowance |
| Period | 7 days starting on the day you receive it |
| View | **Daily** |
| Remaining | **Add to today** |
| Split mode | **Static** |

Static keeps the daily figure predictable ("I get $15 a day, period"). Anything left at the end of the week lands on the first day of the next one as a small reward. Turn on **Show past transactions** to compare weeks in History.

---

## Zero-based budgeting (force savings)

Set the **Budget** slightly *below* what you actually have — e.g. $1,400 when $1,600 hit your account. The $200 difference never exists in Minus, so you can't spend it; move it to savings at once. Use **Dynamic** split so overspending early is corrected automatically rather than piling up. Watch the **Savings recommendation** card: "Current savings" is the money the app thinks is untouched *within* the $1,400; your real savings are that plus the $200.

---

## Trip or vacation budget

| Setting | Value |
|---|---|
| Budget | The trip's spending money |
| Period | Exactly the travel dates (e.g. 9 days) |
| View | **Daily** |
| Currency | The destination's currency |
| Remaining | **Ask me always** |

Set it up the day you land (the previous period will end early — use **Finalize budget period early** on your normal budget, then create the trip one). Log in the local currency; Minus never converts, so keep amounts in what you actually pay. The `000` key appears automatically for currencies without decimals. When you're back, finalize the trip period and create your regular budget again; the trip stays in **Past periods** with its own analytics.

---

## Credit-card-first spender

Turn on **Settings → Extra features → Use Credit Card as payment** and enter your card's cutoff day. Flag every card purchase with the credit toggle. Your budget behaves exactly as with cash — the money is deducted when you spend it — but Analytics keeps a **Total owed** so you know what the statement will be, and each item shows "Cutoff in N days". When you pay the bank, open the Total owed card and **Mark all as paid**. Details in [[Credit Card Tracking]].

---

## Splitting a bill on the spot

Dinner was $96.40 for four people. Swipe up on the numpad, type `96.40 ÷ 4`, tap the checkmark: Minus saves $24.10. Adding tip? `96.40 × 1.15 ÷ 4`. Multiplication and division are evaluated before addition and subtraction, so `50 + 10 × 2` is 70.

---

## Cash-only envelope for one category

You don't have to track everything. Some people only track the category they struggle with — eating out, for instance. Set the budget to that category's monthly cap, log only those expenses, and let the pill tell you how much "eating-out money" today still has. Because periods are just date ranges, the same trick works for a "no-spend week" challenge with a tiny budget.
