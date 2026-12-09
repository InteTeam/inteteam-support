# Message the Technician from a Booking

Ask the technician working on a job a question, see when they answer, and see who hasn't answered yet,
all inside the CRM. The message is a note on the booking.

**Bookings -> open a booking -> Notes tab**

---

## Before You Start

- **Somebody is assigned to the booking.** Only the technicians assigned to it are notified. With nobody
  assigned, the tick box is greyed out and says **(Nobody is assigned)**
- **Optional, to follow it on the Enquiries:** pick the team statuses for each stage on
  **Bookings -> Settings -> Stage Statuses**, card **Status when messaging the customer or the team**:
  - **When we message the team**, for example "Technician notified"
  - **When the technician answers**, for example "Technician replied"

  See [Status Follows the Conversation](17-status-follows-conversation.md). Without them the messages and
  bells still work; only the status doesn't change.

## Sending a Message

1. Open the booking and go to the **Notes** tab
2. Write your question
3. Tick **Notify assigned team** (it starts unticked)
4. Click **Add Note**

What happens:

- Each assigned technician gets a **bell** notification in the CRM and a **push** notification if
  they have push switched on. You don't get one for your own message
- The note is visible to everyone who can open the booking. While the box is ticked, the
  **Who can see this note** choice is locked to everyone: an admin-only note can't be sent to a technician
- If you set a "When we message the team" status for this stage, the booking moves to it

Without the tick, a note is saved as before and nobody is told.

## When the Technician Answers

The technician opens the booking from their bell (or their job list) and adds a note.

- The booking moves to your "When the technician answers" status, **but only if it is still in the
  "When we message the team" status**. If someone has already moved the job on, the answer doesn't change it
- **Admins** and **Full Access** team members get a bell: **Technician replied on booking …**. This
  happens for every note a technician adds, not only answers. To stop these bells, switch off
  **Notify admins when a technician replies** on the **Enquiry follow-up** card (same screen). The
  answers still show on the Enquiries

## Following It on the Enquiries

If Enquiry follow-up is switched on for your company and the team statuses are set:

- A job waiting for the technician shows under **Waiting**, then **Overdue** after your follow-up hours,
  with a **Team** label on the card
- Once the technician answers, it moves to **Replied** (the same group as customers who answered)

See [Scheduler: Enquiries](55-scheduler-enquiries.md).

## What Never Happens

- **Nothing is sent to the customer.** These are internal notes
- **The technician never sees admin-only notes**, ticked or not
- **Marking an item "Received" notifies nobody**: it is only written to the booking's History

---

## Common Questions

**How do I ask the technician a question about a job?**
Open the booking, go to **Notes**, write the question, tick **Notify assigned team** and click
**Add Note**. The assigned technicians get a bell and a push notification.

**How do I see which technicians haven't answered?**
Pick a "When we message the team" status for the stage (Bookings -> Settings -> Stage Statuses).
Jobs in it show on the scheduler's **Enquiries** with a **Team** label, under **Waiting** and then
**Overdue** after your follow-up hours.

**Can a technician see my admin-only notes?**
No. A message to the team is always a note everyone on the booking can see; admin-only notes are never
shown to technicians.

**The Notify assigned team box is greyed out.**
Nobody is assigned to the booking. Assign a technician first.

**I get too many bells when technicians write notes.**
Switch off **Notify admins when a technician replies** on the **Enquiry follow-up** card. The answers still
move the booking's status and show on the Enquiries.
