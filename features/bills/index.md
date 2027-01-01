---
layout: default
title: Bills
description: Adding, viewing, paying, skipping, correcting and ending bills in Kalends.
---

# Bills

## Adding a bill

Tap or click **+** in Bills. On Mac you can also choose **File → New Bill** (⌘N).

| Field | What it's for |
|---|---|
| **Name** | What you call the bill |
| **Amount is** | **Fixed** for the same amount every time, or **Varies** if it changes. A bill that varies asks for the amount when you mark it paid |
| **Repeats** | Doesn't repeat, Weekly, Monthly, Every 3 months, Every 6 months, Yearly, or Custom (every so many days, weeks or months) |
| **First due** | The first due date (**Due** for a bill that doesn't repeat) |

Under **More Options**:

| Field | What it's for |
|---|---|
| **Payee** | Who you pay. Choose one, or make one with **New Payee…** See [Payees]({{ '/features/payees/' | relative_url }}) |
| **Autopay** | For a bill that's paid automatically. See [Autopay]({{ '/features/reminders/#autopay' | relative_url }}) |
| **Remind me** | How many days before, or **Default** to use the one in Settings |
| **Tag** | A group for reports, such as *Utilities*. Choose one, or **New Tag…** |
| **Notes** | Anything worth remembering. Don't keep account or card numbers here |

**Due on the 31st?** In a shorter month, the bill falls on the last day, then goes back to
the 31st.

## Viewing your bills

- **On iPhone:** open the **Bills** tab and choose a view at the top.
- **On Mac:** choose a view in the sidebar.

**Upcoming** lists everything overdue or due in the next 30 days, with a total for each
group. A bill due more than once in that time has a row for each date. Pay the earliest
first: the later ones are dimmed until you do.

**Month** shows one month at a time: what's still due, and what's been paid or skipped. Use
the arrows to change month.

**Paid** lists every payment and skip, newest first. Dates from another year include the year.

To see only some of them, use the **filter** button at the top of Paid and choose a **Tag**, a
**Payee**, or both. A line above the list shows how many payments match and their total. Choose
**No tag** or **No payee** for bills without one. **Clear** shows everything again, and so does
leaving Paid.

**On Mac** there are two more: **Overdue**, and **All bills**, which lists each bill once,
however far off it's due.

An amount with **~** is an estimate: the last amount you paid. A bill that varies says
**Varies** until you've paid it once.

## Calendar

With [Kalends Pro]({{ '/features/pro/' | relative_url }}), **Calendar** shows the month as a
grid, with each bill on its due date.

![The Mac calendar, with each bill on the day it's due](calendar.jpg)

- **On iPhone:** each day has a dot for each bill, up to three. Tap a day to list its bills
  below.
- **On Mac:** each day lists its bills by name. Click one to see its details beside the
  calendar, or right-click it to mark it paid. If a day has more than fit, click
  **2 more** (or however many).

Overdue bills are orange. If you turn on **Differentiate Without Color** in your device's
Accessibility settings, the iPhone's dots become different symbols.

## Marking a bill paid

Any of these works:

- Tap or click the **circle** next to the bill.
- Open the bill and choose **Mark as Paid**.
- **On iPhone:** swipe right on the bill and tap **Paid**.
- **On Mac:** right-click the bill and choose **Mark as Paid**.
- Use **Mark Paid** on its [reminder]({{ '/features/reminders/#mark-paid-from-a-reminder' | relative_url }}).

If the amount **varies**, Kalends asks what you paid and when, starting with last time's
amount. A **fixed** bill is recorded with its own amount and today's date. You can
[change either afterwards](#correcting-a-payment).

A message at the bottom confirms it and says when the bill is next due. **Undo** is there
for a few seconds.

## Skipping a bill

If a bill doesn't apply this time, skip it. It moves on to its next date, and the skipped
one counts as neither paid nor still due.

- **On iPhone:** swipe left on the bill and tap **Skip**.
- **On Mac:** right-click the bill and choose **Skip This One**.

## A bill's details

Tap or click a bill to see its amount, due date, payee, settings and **History**. If the
payee has a website or phone number, you can open or call it from here.

## Editing a bill

- **On iPhone:** open the bill and tap **Edit**, or touch and hold it in the list and choose
  **Edit Bill**.
- **On Mac:** select the bill and click the pencil, or right-click it and choose
  **Edit Bill…**.

A new amount applies from the next payment on; payments you've already recorded keep theirs.
When you change **Next due**, it has to be after the last date you paid or skipped.

## Correcting a payment

Open the bill and find the payment in **History**.

- **On iPhone:** tap it to change the amount or the date. To delete it, swipe left and tap
  **Delete**.
- **On Mac:** double-click it, or right-click it and choose **Edit Payment…** or
  **Delete Payment…**.

Deleting the **latest** payment makes the bill due again for that date. Deleting an older one
removes it from History and the totals, and Kalends won't ask for it again.

## Ending a bill

Cancelled a service? Open the bill and choose **Delete Bill…** at the bottom. If it has
payments, you can choose:

- **Archive Bill**: the bill is no longer due and has no more reminders, but its payments
  stay in Paid and Reports. Usually the one you want.
- **Delete Bill and History**: removes the bill and all its payments, from all your devices.
  This can't be undone.

**To bring back an archived bill**, open it and choose **Restore Bill**. You'll find it under
**Archived** on its payee's page. If it has no payee, open **Month**, go to a month when you
paid it, and choose it there. Any dates that passed while it was archived come back as
overdue; skip the ones that didn't apply.
