# New Booking Status

Choose the Incoming status a new booking starts in, and a different one for a booking that comes
with a visit, so you can see at a glance which new bookings already have a date.

**Bookings -> Settings -> Stage Statuses**, card **New booking status**, or navigate to
`/admin/bookings/settings/stage-statuses`

---

## The Two Statuses

- **New booking:** every new booking starts here, for example a booking form sent without a time.
  This is your **Default** status
- **New booking with a visit:** a booking that comes with a visit starts here instead:
  - a customer books a time on your booking form
  - you click **Convert to booking** on a visit in the scheduler
  - you book a visit for an enquiry (**Book a visit** on the scheduler's Enquiries, or **Add Visit**
    on the booking page). See [Turn a Visit into an Enquiry and Back](57-turn-a-visit-into-an-enquiry-and-back.md)

If **New booking with a visit** says **Same as new booking**, bookings with a visit start in your
New booking status, as before.

## Setting It Up

You need the **Full Access** role or higher to save. Other roles can see the card.

1. Go to **Bookings -> Settings -> Stage Statuses**
2. Create the **Incoming** statuses you want first, for example "New" and "Booked in" (see
   [Stage Statuses](14-booking-statuses.md))
3. In the card **New booking status**, pick a status in **New booking** and in **New booking with a
   visit**
4. Click **Save**

Only your **Incoming** statuses are listed. Picking the same status in both means **Same as new
booking**.

## Rules

- **New booking with a visit** can't be your **enquiry status** (Enquiry follow-up card): a booking
  with a visit is not an enquiry. Pick another one
- If you delete the status picked in **New booking with a visit**, bookings with a visit start in your
  New booking status again
- Only new bookings use it. Bookings you already have keep their status
- Adding a visit to a booking that is not an enquiry does not change its status

---

## Common Questions

**How do I give bookings with a visit their own status?**
Bookings -> Settings -> Stage Statuses, card **New booking status**, pick a status in **New booking
with a visit**, click **Save**.

**How do I change the default status for new bookings?**
Same card, field **New booking**. Full Access or higher.

**A converted visit used to have no status. Why does it have one now?**
**Convert to booking** now gives the booking your **New booking with a visit** status (or your New
booking status when that is not set).

**What happened to the Booked status setting?**
It is now **New booking with a visit** on this card. If you had set a Booked status, it was copied
here for you.
