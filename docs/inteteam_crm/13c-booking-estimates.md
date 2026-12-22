# Give a Customer an Estimate

Save a price on a booking, show it to the customer in their account, and tell them about it by SMS or
email. When the price changes, the old one stays in the list, so you can always see what you told the
customer and when.

**Bookings -> open a booking -> Estimate tab** (just before Costs)

---

## Before You Start

- **The tab is switched on by Inte.Team.** If you don't see **Estimate** on your bookings, ask us to
  switch it on for your company
- **Full Access and Admin** can add prices, show them and send messages. Other office roles that can
  open the booking can only read them
- The Estimate tab is what you tell the **customer**. The **Costs** tab is for your own team; customers
  don't see it

## Saving a Price

1. Open the booking and click the **Estimate** tab
2. Type the **Price (£)**, for example `120` or `120.50` (no commas)
3. In **What it is for**, say what the price covers, for example "Diagnosis and repair: new screen".
   The note is required and the customer sees it
4. Click **Save price**

The customer **can't see it yet**. The price is marked **Not shown**, so you can call them first.

**VAT:** if your company has VAT switched on, the price you type is what the customer pays, and they see
"£120.00 including VAT". If it isn't, VAT isn't mentioned.

## Showing It to the Customer

1. Click **Show to customer** on the newest price
2. Check the price and confirm

The customer now sees it when they open this booking in their online account. **No message is sent.**
You can't hide a price again. If it was wrong, save a new price and show that one.

If the tab says **This customer has no portal account**, they can't look the price up online. You can
still send it to them by SMS or email.

## Telling the Customer

You can do this once the price is shown. It's always your choice; nothing is sent by itself.

1. Click **Notify customer**
2. Choose **SMS** or **Email**
3. Read the message. It is exactly what the customer gets. You also see who it goes to and, for a long
   SMS, how many texts it takes
4. Click **Send SMS** or **Send email**

If you send texts with an InteBox, the price shows as "120.00 GBP" in the SMS, because the box can't send the
£ sign. Emails and the customer's account show £.

A sent message can't be taken back. Each price can be sent once by SMS and once by email. A new price can
be sent again.

Under the price you see what happened:

| You see | What it means |
|---|---|
| **Shown, customer not notified** | The price is in their account, but no message was sent |
| **SMS waiting to be sent** | It is in the queue. With an InteBox, it changes once the text has gone out |
| **SMS sent** with a time | It was sent |
| **SMS failed** with a reason | It didn't go out, or only part of a long text did. Click **Notify customer** to try again, or use the other way |

Email shows the same.

## Changing a Price You Already Told the Customer

You don't edit the old price. You add a new one:

1. On the **Estimate** tab, type the **New price (£)** and say why it changed
2. Click **Save new price**
3. Click **Show to customer**. Until you do, the customer still sees the old price, and the tab tells you so
4. Click **Notify customer** if you want to tell them

The customer sees the new price, with the ones they were shown before under **Earlier prices**.

## Recording That the Customer Agreed

If the customer says yes, click **Customer agreed**, choose **By phone**, **In person** or
**By message**, and click **Save**. It is saved with your name and can't be changed later.

This is optional. The customer can't press an "agree" button in their account.

## Changing the Message (Admins)

Click **Change your company's message** in the Notify customer window, or go to
`/admin/settings/booking-estimates`.

- One text is used for both SMS and email, for every estimate
- Use the buttons to add the **Customer name**, **Company name**, **Booking reference**, **Price**,
  **Note** and **Link to the booking**. They are filled in for each customer
- The **Example** shows how it will look
- The price must be in the message, or it can't be saved
- **Back to default** brings our text back. Click **Save** to keep it

A customer without a portal account gets the message without the sentence that has the link.

---

## Common Questions

**Why can't I send the estimate by SMS?**
The Notify customer window says why:

- *This booking has no phone number.* Add it on the Customer tab
- *SMS is not set up for your company.* An admin needs to set up SMS first (see [SMS](62-sms.md))
- *The customer turned off SMS updates in their account.* Only the customer can switch them back on
- *The customer replied STOP to your texts.* Use email or call them
- *This price was already sent this way.* A price is sent once by SMS

**Why can't I send it by email?**
The reasons are similar: no email address on the booking, email not set up for your company, the customer
turned off email updates, or this price was already emailed.

**It says "The price was changed by someone else".**
A colleague added a price while you had the page open. The list is now up to date. Read their price first,
then add yours if it's still needed.

**The customer can't see the price.**
Check that it isn't marked **Not shown**, and that the tab doesn't say "This customer has no portal
account".

**Does the customer see who entered the price?**
No. They see the price, the note and the date it was shown.

**It says the estimate comes from another app.**
It was made in a connected app, so it can only be changed there.

**Can I enter a price range?**
There is one price. Put the range in the note, for example "Up to £180 if the battery needs replacing".
