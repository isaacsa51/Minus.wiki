# Analytics

The Analytics screen (bar-chart button in the editor) turns the current period — or any archived one — into cards, charts and a savings recommendation. Everything is computed on the device from your transactions; nothing is uploaded.

> <img width="591" height="1153" alt="image" src="https://github.com/user-attachments/assets/d8a84e58-d53c-4c26-9927-c55b111a3456" />


**On this page**

- [Header](#header)
- [Spending graph](#spending-graph)
- [Cards](#cards)
- [Category chart](#category-chart)
- [Calendar heatmap](#calendar-heatmap)
- [Savings recommendation](#savings-recommendation)
- [Past periods](#past-periods)
- [Other actions](#other-actions)
- [One-time hints](#one-time-hints)

---

## Header

- **Mid-period:** the period dates, days left, and a **history icon** that opens [Past periods](#past-periods).
- **Period finished:** a summary banner — *"Here are the stats for all your spending"*, *"Watch out! You went over budget in this period"* or *"Huh? You didn't spend anything this period"* — and a **New budget period** button at the bottom of the page that opens the wallet to set up the next one. If you finalized early, the header also shows the original end date and how many extra days the remaining money could have covered.

---

## Spending graph

A line/bar graph of your spending across the period, with:

- **Granularity:** *Days*, *Week*, *Biweek*, *Month* or *Total*. Weeks and months are counted from the period start (see [[Budget Logic]]).
- **View mode:** *Trend* (cumulative spending over the period, with the **previous period** drawn as a comparison line) or *Categories* (bars per category).
- **Navigation:** swipe or use the arrows to move between blocks; at *Days* granularity, tap a day to open that day's expenses.

> <img width="591" height="1183" alt="changelog" src="https://github.com/user-attachments/assets/5fcf97d0-95f3-4a7e-8b8f-3cc51450ae4f" />


---

## Cards

| Card | Shows |
|---|---|
| **Spend vs budget** | Total spent against the total budget, with the over-budget state in red. |
| **Total budget** | The period total (highlighted when it includes a rollover) and its number of days. |
| **Min / Max spent** | Your smallest and largest single expense, with date and time — handy for spotting outliers. |
| **Spends count** | Number of expenses this period. **Tap it** to open the *Transaction history* sheet — the full list of the period's expenses, with the same gestures as History. |
| **Average per day spent** | Total spent ÷ the period's length in days. |
| **Recurring** | Total of recurring charges in this period; tap to open the [Subscriptions screen](Recurring-Expenses-and-Subscriptions#the-subscriptions-screen). |
| **Total owed** | Unpaid credit-card total; tap to open the credit sheet. Only with the credit feature on. See [[Credit Card Tracking]]. **Show image here** |
| **Income added** / **Deducted budget** | Sum of `+` and `−` adjustments this period. Only shown when there are any. **Show image here** |

---

## Category chart

A donut of spending per category with a ranked list. Expenses saved without a category are grouped as **Uncategorized**; small slices are grouped as **Remaining**. Tap a slice or a name to open the **category details** sheet with that category's expenses and a detailed chart. Recurring charges are included under their category.

> <img width="591" height="1183" alt="changelog" src="https://github.com/user-attachments/assets/71d48bf2-21bb-4e77-bee8-386b2f72f188" />

---

## Calendar heatmap

A month calendar where darker cells mean higher spending (legend: *Less → More*). Tap any day to see every expense registered on that date.

> <img width="576" height="399" alt="image" src="https://github.com/user-attachments/assets/5b6ad733-2298-49cc-8014-9bb621dbcb7a" />

---

## Savings recommendation

Based on the **50/30/20 rule** by default — or whatever split you set in **Settings → Savings preferences**:

- **Needs** and **Wants** together define the *spending ceiling* (80 % by default). A horizontal bar shows recurring expenses, one-time expenses and the current savings against that ceiling; it turns red when spending crosses it.
- **Ideal savings** = your savings percentage × total budget. **Current savings** = total budget − everything spent so far.
- A projection: *"If you save the 20 % each period for about 6 months, you could build: $X × 6 = $Y"*. If you set a **savings goal** (target amount + months) in Settings, this becomes *"To reach $G in N months, save $Z per period"*.

Presets: **Balanced** 50/30/20, **Aggressive saver** 40/20/40, **Conservative** 70/20/10, or **Custom** with sliders (must add up to 100 %).

> <img width="579" height="495" alt="image" src="https://github.com/user-attachments/assets/bb9d9918-279d-4f54-8101-2db70e56e685" />


---

## Past periods

Tap the **history icon** in the header. Every archived period is listed with its **Spent**, **Limit**, status (**On Track** / **Over Budget**) and **Money Saved**. Periods reconstructed from data that predates period tracking appear below an *Estimated periods below* divider with an **Estimated** badge.

Tap a period to switch the whole Analytics screen to it (a *historical view*): same graph, cards and charts, plus its transaction history. To **edit or delete** an expense there, Minus asks *"Modify Past Period Expense?"* and then requires **biometric authentication** (fingerprint / face). The unlock lasts until you leave the historical view.

> <img width="585" height="767" alt="image" src="https://github.com/user-attachments/assets/b0993f24-f4a1-48cb-9231-2a742fa6f413" />

---

## Other actions

- **New budget period** — only when the period is finished; opens the wallet to set up the next one.
- **Close** — back to the main screen.

---

## One-time hints

On the first visit Analytics highlights each area (*Historical Periods*, *Budget Status*, *Spending Trends*, *Spending Intensity*, *Category Breakdown*, *Savings Recommendation*, *Credit Card Management*, *Transaction History*). There are two variants — one for an empty period and one once you have expenses — so you may see them twice. Reset them from **Settings → Tutorial**.
