# Enquiry Follow-up Settings

Tell the CRM how long to wait for a customer's answer after you reply to an enquiry, and which of your
Incoming statuses means "this is still an enquiry".

**Bookings -> Settings -> Stage Statuses**, or navigate to `/admin/bookings/settings/stage-statuses`

---

## Before You Start

- **The card is switched on by Inte.Team.** If you don't see an **Enquiry follow-up** card at the
  bottom of the Stage Statuses screen, ask us to switch it on for your company
- You need an **Incoming** status for enquiries, for example "Enquiry". Create it on the same screen
  first (see [Stage Statuses](14-booking-statuses.md))
- The follow-up time counts from when you reply, so also set the **Incoming** "When we reply to the
  customer" status (see [Status Follows the Conversation](17-status-follows-conversation.md))

## Setting It Up

Only **Admins** can save this card. Other roles can see it.

1. Go to **Bookings -> Settings -> Stage Statuses**
2. Scroll to the card **Enquiry follow-up**
3. **Follow up after (hours):** how long to wait for the customer's answer before the enquiry needs
   chasing. Any whole number from **1** to **168** (one week). It starts at **24**
4. **Enquiry status:** the Incoming status for bookings that are still a question, with no visit booked
5. **Notify admins when a technician replies** (on unless you switch it off): Admins and Full Access
   team members get a bell for every note a technician adds. Off: answers still show on the Enquiries;
   other technician notes only show on the booking (see [Message the Technician](13b-message-the-technician.md))
6. Click **Save**

The dropdown lists only your **Incoming** statuses. Choose **Not set** to leave it empty.

Once a visit is booked for an enquiry, it moves to your **New booking with a visit** status, set on
the **New booking status** card (see [New Booking Status](19-new-booking-status.md)).

## Rules

- **Hours** must be between 1 and 168 (one week)
- The **enquiry status** can't be your **New booking with a visit** status. Otherwise a booked
  enquiry would still look like an enquiry
- If you **delete** the status used here, the card shows **Not set**. Choose another one and save
- Changing the hours later applies to every enquiry that is waiting, straight away

---

## Common Questions

**Where do I change how long we wait before chasing a customer?**
Bookings -> Settings -> Stage Statuses, card **Enquiry follow-up**, field **Follow up after (hours)**.
Admins only.

**I can't see the Enquiry follow-up card.**
It's switched on per company by Inte.Team. Ask us to turn it on.

**The Save button is greyed out.**
Check that the hours are a whole number from 1 to 168.

**Where did the Booked status go?**
It is now **New booking with a visit** on the **New booking status** card, on the same screen. If you
had set one, it was copied there for you.

**Can I wait longer than a week?**
Not with this setting: one week is the most.
