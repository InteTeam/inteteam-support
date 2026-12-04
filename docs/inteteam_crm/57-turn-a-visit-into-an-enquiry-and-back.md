# Turn a Visit into an Enquiry and Back

When a customer can't come and says they'll get back to you, turn the visit into an enquiry so it
shows on the scheduler's Enquiries. When they're ready, book a visit straight from the Enquiries.

**Scheduler -> a visit -> Make enquiry**
**Scheduler -> Enquiries -> a card -> Book a visit**

---

## Before You Start

- You need the Enquiries on the scheduler (see [Scheduler: Enquiries](55-scheduler-enquiries.md))
- **Make enquiry** needs an **Enquiry status**, picked by an admin in **Bookings -> Settings ->
  Stage Statuses**, card **Enquiry follow-up**
- **Book a visit** moves the enquiry to your **New booking with a visit** status (or your New booking
  status when that is not set), on the card **New booking status** (see
  [New Booking Status](19-new-booking-status.md))
- A button is hidden while its status can't be used: no enquiry status, or the status Book a visit
  would use is itself one of your enquiry statuses
- You need the **Full Access** role or higher

## Make Enquiry: the Customer Can't Come

1. On the scheduler, click the visit
2. Click **Make enquiry**
3. Read the line: the visit is cancelled and the booking moves to your enquiry status
4. Leave **Notify customer** unticked if the customer already knows (they usually told you). Tick it
   only if you want them to get the "visit cancelled" message
5. Click **Make enquiry**

What happens:

- The visit is cancelled, so the slot is free again
- If the visit had no booking yet, one is made for it
- The booking moves to your enquiry status and shows on the **Enquiries**
- The booking's **History** shows what happened and whether the customer was told

You can't do this for a visit that is already **completed** or **cancelled**, or when the booking has
already moved past **Incoming**.

## Book a Visit: the Customer Is Ready

1. On the scheduler, open **Enquiries** (right-hand menu, or press **E**)
2. On the card, click **Book a visit**
3. Fill in the **Add Visit** form (the same one as on the booking page) and click **Add Visit**

What happens:

- The visit is booked, with the normal confirmation to the customer
- The booking moves to your **New booking with a visit** status and leaves the **Enquiries**
- Any **Follow up on…** date on it is removed

Adding a visit from the booking page does the same for a booking that is an enquiry. A booking that
is not an enquiry keeps its status.

---

## Common Questions

**The customer can't come and will call back, what do I do with the visit?**
Click the visit on the scheduler, then **Make enquiry**. Leave **Notify customer** unticked, then
click **Make enquiry**. It moves to the Enquiries so you can chase it.

**How do I book a visit for an enquiry?**
Scheduler -> Enquiries, click **Book a visit** on the card, fill in the form, click **Add Visit**.

**I don't see Make enquiry or Book a visit.**
For **Make enquiry**, an admin needs to pick the enquiry status (Bookings -> Settings -> Stage
Statuses, card Enquiry follow-up). For **Book a visit**, pick a **New booking with a visit** status
that is not one of your enquiry statuses (card New booking status). You also need the Full Access role
or higher.
