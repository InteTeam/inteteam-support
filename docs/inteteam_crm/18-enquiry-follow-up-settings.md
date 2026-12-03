# Enquiry Follow-up Settings

Tell the CRM how long to wait for a customer's answer after you reply to an enquiry, and which of your
Incoming statuses mean "this is still an enquiry" and "a visit is booked".

**Bookings -> Settings -> Stage Statuses**, or navigate to `/admin/bookings/settings/stage-statuses`

---

## Before You Start

- **The card is switched on by Inte.Team.** If you don't see an **Enquiry follow-up** card at the
  bottom of the Stage Statuses screen, ask us to switch it on for your company
- You need two **Incoming** statuses, for example "Enquiry" and "Booked". Create them on the same
  screen first (see [Stage Statuses](14-booking-statuses.md))
- The follow-up time counts from when you reply, so also set the **Incoming** "When we reply to the
  customer" status (see [Status Follows the Conversation](17-status-follows-conversation.md))

## Setting It Up

Only **Admins** can save this card. Other roles can see it.

1. Go to **Bookings -> Settings -> Stage Statuses**
2. Scroll to the card **Enquiry follow-up**
3. **Follow up after (hours):** how long to wait for the customer's answer before the enquiry needs
   chasing. Any whole number from **1** to **168** (one week). It starts at **24**
4. **Enquiry status:** the Incoming status for bookings that are still a question, with no visit booked
5. **Booked status:** the Incoming status an enquiry moves to once a visit is booked for it
6. Click **Save**

Each dropdown lists only your **Incoming** statuses. Choose **Not set** to leave one empty.

## Rules

- **Hours** must be between 1 and 168 (one week)
- The **enquiry status** and the **booked status** must be **different**. Otherwise a booked enquiry
  would still look like an enquiry
- If you **delete** a status used here, the card shows **Not set** for it. Choose another one and save
- Changing the hours later applies to every enquiry that is waiting, straight away

---

## Common Questions

**Where do I change how long we wait before chasing a customer?**
Bookings -> Settings -> Stage Statuses, card **Enquiry follow-up**, field **Follow up after (hours)**.
Admins only.

**I can't see the Enquiry follow-up card.**
It's switched on per company by Inte.Team. Ask us to turn it on.

**The Save button is greyed out.**
Check that the hours are a whole number from 1 to 168, and that the enquiry status and the booked
status are not the same.

**Can I wait longer than a week?**
Not with this setting: one week is the most.
