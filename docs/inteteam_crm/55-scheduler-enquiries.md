# Scheduler: Enquiries

See every customer you replied to who hasn't answered yet, everyone who is overdue for a chase, and
everyone who has just answered, in one place on the scheduler. This covers new enquiries, jobs you
are working on (for example you sent the customer an update and need an answer) and finished jobs
(for example waiting for collection or payment).

**Scheduler -> right-hand menu -> Enquiries**, or press **E** on the scheduler

---

## Before You Start

- **Enquiry follow-up is switched on by Inte.Team.** If the scheduler has no **Enquiries** item and
  **E** does nothing, ask us to switch it on for your company
- At least one status must be set up, otherwise there is nothing to list:
  - the **enquiry status** and the follow-up hours (see [Enquiry Follow-up Settings](18-enquiry-follow-up-settings.md))
  - the "When we reply to the customer" and "When the customer answers" statuses for **Incoming**,
    and for **Undergoing** and **Completed** if you want jobs on the list too (see
    [Status Follows the Conversation](17-status-follows-conversation.md))

## Opening the Enquiries

- Open the right-hand menu on the scheduler and click **Enquiries**, or
- press **E** anywhere on the scheduler (not while typing in a box or with a window open)

The calendar is replaced by the Enquiries. To go back, click **Back to calendar**, press **E** again,
or choose **Back to calendar** in the right-hand menu.

## The Three Groups

| Group | Who is in it | What to do |
|---|---|---|
| **Replied** | Bookings in your "When the customer answers" or "When the technician answers" status | The customer or the technician answered: act now |
| **Overdue** | Bookings in your enquiry status, a "When we reply" or a "When we message the team" status for longer than your follow-up hours | Chase them |
| **Waiting** | The same statuses, but the follow-up time hasn't passed yet | Nothing yet |

- Each card has a small label: **Enquiry** (Incoming), **Job** (Undergoing) or **Completed**, plus
  **Team** when it is waiting on, or was answered by, the technician rather than the customer
  (see [Message the Technician](13b-message-the-technician.md))
- Each card shows the customer's name, the booking reference, the status (with its colour) and
  either **Due** (when it turns overdue) or **Replied** (when the customer answered)
- Times are shown in your company's time, whatever the clock on your computer says
- The oldest are at the top of each group
- Click a card to open the booking

## Which Bookings Are Shown

- **Incoming** bookings in your enquiry status or the Incoming reply statuses
- **Undergoing** and **Completed** bookings in the reply statuses you picked for that stage. A job
  appears when you reply to the customer with the "set status" box ticked, or when you set that
  status yourself
- **Book a visit** is shown on enquiries only, not on jobs
- Bookings of the **branch** you have open on the scheduler, plus bookings that have **no branch**
  (for example enquiries from your website form), so nobody is missed
- Up to 50 per group at first. Click **Show more** under a group to see the next 50

## How the Due Time Works

Due = the moment the booking entered its current status + your follow-up hours (24 unless you
changed it). Enquiries and jobs use the same hours. If you change the hours, every waiting enquiry moves to the new time straight away.

Bookings that were already in a status before this feature was switched on count from the last time
the booking was changed.

Nothing is sent to the customer and nothing is cancelled automatically: the list only shows you who
needs attention.

---

## Common Questions

**How do I see customers we replied to who never answered?**
On the scheduler, open the right-hand menu and click **Enquiries** (or press **E**). Look at the
**Overdue** group: those are the customers who haven't answered within your follow-up time.

**A technician sent the customer an update on a job. How do I see if they never answered?**
Pick the **Undergoing** statuses first (Bookings -> Settings -> Stage Statuses, card **Status when
messaging the customer or the team**, Undergoing row). Then reply to the customer with the "set status" box ticked. The job appears
under **Enquiries** with the label **Job**, and moves to **Overdue** if they don't answer in time.

**Can I chase customers whose repair is finished but not collected?**
Yes. Pick the **Completed** statuses (same card, Completed row), for example "Ready, waiting for
collection". Those bookings appear with the label **Completed**.

**A customer I replied to isn't on the list.**
Check that the booking is in one of the statuses above for its stage (Incoming, Undergoing or Completed), and that it belongs to
the branch you have open (or to no branch).

**How do I change when an enquiry becomes overdue?**
Bookings -> Settings -> Stage Statuses, card **Enquiry follow-up**, field **Follow up after (hours)**.
Admins only.

**Pressing E does nothing.**
Click on an empty part of the page first (E is ignored while typing in a box), close any open window,
and check that Inte.Team has switched Enquiry follow-up on for your company.
